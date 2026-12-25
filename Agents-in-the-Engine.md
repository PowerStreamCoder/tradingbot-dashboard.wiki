# 🤖 Agents in the Trading Engine

The engine is a **multi-agent system**: small, single-responsibility components that observe the market/positions, emit **immutable dataclass directives**, and never each other's jobs. This page is the roster — who each agent is, what it reads, what it may decide, what it must never do, and where to observe it. (Canonical detail: `tradingbot-documentation/architecture/AGENT_ORCHESTRATION_SPEC.md`.)

> [!IMPORTANT]
> **Agents advise/tune; deterministic safety code decides.** Entries still pass the live filter chain (Regime + RVOL floor), exits still run the 11-level cascade, and no agent places orders directly — execution goes through `UnifiedEntryHandler` / `UnifiedExitHandler`. The one exception in spirit: in Phase 4 the `AgentOrchestrator` arbitrates the exit verdict stream into the single acting exit (default `parity` = legacy cascade behaviour).

---

## 🗺️ Hierarchy at a Glance

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart TD
    subgraph Runtime["Runtime — per bot process (UniversalSMABot)"]
        ORC["🎯 AgentOrchestrator<br/>intent · lots · portfolio budget<br/>exit arbitration (Phase 4)"]
        ENT["🚪 AdaptiveEntryAgent<br/>opportunity quality thresholds"]
        PNL["🛡️ AdaptivePnLAgent<br/>in-flight risk · shields · scale-out"]
        CC["🎛️ AdaptiveCoveredCallAgent<br/>live IV/ADX refinement of CC posture"]
        ML["🧠 MLExitArbitrator<br/>discretionary-branch arbitration"]
        OPP["🎯 OpportunityEngine + Allocator<br/>Phase 3 live (6 canaries)"]
    end
    subgraph Loop["Closed loop"]
        FB["🔁 AdaptiveFeedbackEngine<br/>scores actions · nudges thresholds"]
        GOV["⚖️ Governance gate<br/>clamps · step · provenance · CF coverage"]
    end
    subgraph Offline["Offline — nightly / scheduled"]
        LEARN["🧠 LearningEngine (23:00 ET)<br/>learning_candidates"]
        AUD["🕵️ TradeLogAuditor (16:45 ET)<br/>27 checks · OPT recon → findings"]
    end
    ORC --> ENT
    ORC --> PNL
    ORC --> CC
    ORC --> ML
    ENT --> OPP
    PNL -- "actions logged" --> FB
    FB --> GOV
    GOV -- "nudged thresholds<br/>(VM-local overrides)" --> PNL
    LEARN --> FB
    AUD -. "open findings only" .-> LEARN
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    class ORC engine
    class ENT,PNL,ML engine
    class CC warn
    class OPP cloud
    class FB store
    class GOV warn
    class LEARN,AUD cloud
```

## 📋 The Roster

| Agent | File | Runs | Decides (outputs) | Never does |
|:---|:---|:---|:---|:---|
| 🎯 **AgentOrchestrator** | `trading/agent_orchestrator.py` | Runtime, per bot | `StrategyIntent`, CC confirmation directive, `lot_multiple`, `min_position_shares`; portfolio entry-budget verdicts; Phase-4 acting-exit arbitration | Place orders; override critical exits (ML bypasses them) |
| 🚪 **AdaptiveEntryAgent** | `trading/adaptive_entry_agent.py` | Runtime, per bar (opportunity path) | `DynamicOpportunityParams`: `min_confidence`, `rvol_floor`, `adx_soft_floor`, `breakout_atr_mult` (relaxed/base/strict bands) | Veto entries, size positions, touch risk caps, place orders |
| 🛡️ **AdaptivePnLAgent** | `trading/adaptive_pnl_agent.py` | Runtime, per tick | Break-even lock (+1.0R default), scale-out (+1.5R), time-decay, peak-giveback shield, ORB/gap-fade shields, volume-profile anchors, loss-streak sizing dampening | Become an entry gate; bypass the cascade's protected branches |
| 🎛️ **AdaptiveCoveredCallAgent** | `trading/adaptive_covered_call_agent.py` | Runtime, per bar (live CC eligibility/sale path) | `DynamicCoveredCallParams` proposals (IV/IV-rank premium scaling, ADX/regime-detail cushion, confirmation) folded into `compute_runtime_call_posture` as bounded deltas; `pre_scan_option_yield` | Own eligibility/tenor/strike/delta — `covered_call_policy` posture stays sole owner and clamps every proposal |
| 🧠 **MLExitArbitrator** | `trading/ml_exit_arbitrator.py` | Runtime, on exit verdicts | Weighted choice among *discretionary* fireable branches (`trailing_stop`, `profit_target`, `peak_giveback_shield`, `sma_slope`) | Suppress any exit; touch critical branches (`overnight_gap`, `emergency`, stops, `atr_stop`, `regime_flip`, `max_hold`, Friday/weekend, net-cost-basis) |
| 🔮 **MarketForecastAgent** | `trading/market_forecast_agent.py` | Runtime, per bar (opportunity path, shadow only) | Forecast telemetry on candidates (`p_up`, `expected_r`, `expected_atr_ratio`, uncertainty) in `opportunity_candidates.features.market_forecast`; bounded Monte Carlo drift only in advisory/live with a gate-approved artifact | Decide anything today: never sizes, sets thresholds, or touches exits; default `off`, shipped artifacts unapproved (#854/#873, F21) |
| 🎯 **OpportunityEngine (+TrendMomentumGenerator)** | `trading/opportunity_engine.py` + `sma_opportunity_execution.py` | Runtime, per bar | Live candidates (`trend_continuation`, `momentum_breakout`) on 6 canaries (`opportunity_mode=live`, no OE-specific flags) | Place orders directly — routes through `UnifiedEntryHandler` sharing legacy SMA's pending-entry lock |
| 🎯 **OpportunityAllocator** | `trading/opportunity_allocator.py` | Runtime, per candidate | Allocation verdicts & sizing (position cap, daily-loss/drawdown halts, VIX bands, correlation) | Bypass `UnifiedEntryHandler` invariants |
| 🔁 **AdaptiveFeedbackEngine** | `trading/adaptive_feedback_engine.py` | Runtime + on close | Logs every adaptive action, links outcomes (canonical all-legs P&L), CF attribution, nudged thresholds within clamps/write gate | Write outside the gate (clamps/step/provenance/CF/mode); edit `bots.json` (VM-local overrides only) |
| 🌙 **LearningEngine** | `trading/learning_engine.py` | Nightly 23:00 ET | `learning_candidates` proposals for operator review | Apply anything without the dashboard decision + bots-side approve path |
| 🕵️ **TradeLogAuditor** | `tradingbot-tools/auditor/` | Daily 16:45 ET | `audit_findings` (proposal-only) | Apply changes; enter the learning queue once resolved |

### Supporting providers (feed agents; make no trading decisions of their own)

| Provider | File | Supplies |
|:---|:---|:---|
| MacroSignalProvider | `trading/macro_signal_provider.py` | VIX regime, event freeze, macro stress, benchmark trend (SPY leg now fetched for single-name bots too), 48h event-anticipation ramp, cross-market alignment. No sizing output — the former `risk_multiplier` was removed 20 Dec 2026 (bots#814); `OpportunityAllocator` solely owns sizing |
| CrossMarketProvider | `trading/cross_market_provider.py` | Overseas-sibling lead-lag / session spillover context; sibling quotes populated in production since 25 Dec 2026 via the trader's throttled IBKR fetcher (stale-while-revalidate, fail-open `NEUTRAL`) — telemetry/context only, no decision consumer yet |
| SecurityProfileProvider | `trading/security_profile_provider.py` | Symbol archetype (e.g. `HIGH_GROWTH_EQUITY`) |
| PortfolioRiskCoordinator | `trading/portfolio_state_coordinator.py` | Cross-bot IPC portfolio budget state (used by the Orchestrator) |
| CorrectionLedger / CorrectionPolicy | `trading/correction_ledger.py`, `correction_policy.py` | Ownership + who-may-change-what rules for learned writes |

---

## 🎯 Strategy Intents (Orchestrator output)

`active_intent` is a **derived posture**, never an operator config value (the literal `COVERED_CALL_INCOME` is derived internally and rejected as config):

| Market state | Intent | Posture |
|:---|:---|:---|
| 🟢 BULL | `TREND_MOMENTUM_GROWTH` / `COVERED_CALL_INCOME` | Momentum capture; income overlay permitted |
| 🟡 NEUTRAL / RANGE | `NEUTRAL_RANGE_HARVEST` | Primary covered-call income window |
| 🔴 BEAR · VIX ≥ 25 · event freeze | `VOLATILITY_DEFENSIVE` | Defensive posture (entry quality tightened via the strict band; sizing stays with the allocator) |

Regime determines *posture*; `cc_mode` determines the *objective* (INCOME: retained net premium, no hold floor vs TOTAL_RETURN: risk-adjusted return, no fixed hold) — see [[Home]] fleet table. An option-enabled bot that cannot afford 100× price falls back to `TREND_MOMENTUM_GROWTH` rather than forcing an oversized trade.

## 📜 Communication Contracts

Agents exchange **immutable dataclasses**, not shared-mutable state:

- **`OrchestratedParams`** — `active_intent`, `min_position_shares`, `lot_multiple`, `reason` (audit text). Broadcast by the Orchestrator to the entry/PnL/CC agents.
- **`DynamicOpportunityParams`** — the four entry-quality thresholds + selected band + adaptation reason.
- **`OptionYieldFeedback`** — `is_yield_lucrative` (IV rank >50% or monthly yield >1.0%), expected yield, Bar-0 instant-overlay recommendation. Governs INCOME mode; in growth mode it must not truncate a valid momentum thesis.
- **Exit `verdict_stream`** — cascade branches emit `ExitVerdict`s; the Orchestrator (Phase 4) + ML arbitrator pick the single acting exit. Telemetry is the sole downstream listener (data flows strategy → telemetry, strictly one-way).

## 🛡️ Safety Bounds Every Agent Lives Inside

Self-tuning (FeedbackEngine nudges) may move thresholds only within **hard clamps** — the same table in `adaptive_feedback_engine.py:THRESHOLD_CLAMPS`:

| Parameter | Clamp |
|:---|:---|
| `break_even_lock_r_multiple` | 0.5 – 2.0 |
| `scale_out_target_r` | 0.8 – 3.0 |
| `pyramid_trigger_r_multiple` | 0.8 – 2.5 |
| `time_decay_max_days` | 1.0 – 15.0 |
| `peak_giveback_min_r` | 0.5 – 3.0 |
| `gap_fade_shield_arm` | 0.0 – 1.0 |

Plus the learned-write gate (step ≤ max(15%, configured 20%), config fingerprint + provenance required, CF-coverage floor when configured) and `feedback_mode` ∈ `active | shadow | recommend_only` (+ legacy `off` = kill-switched). Full mechanics: [[View-Governance-Review]]. Every decision must log timestamp, symbol, agent, decision, reason, and **the exact threshold consumed** (resolved per-regime — never a placeholder).

## 🔭 Current Status per Agent (25 Dec 2026)

| Agent | Status today |
|:---|:---|
| AgentOrchestrator | ✅ Live. Phase-4 exit arbitration in `parity` (legacy-cascade-identical) until a fresh approved ML model exists. |
| AdaptiveEntryAgent | ✅ Live for the opportunity path. Since 20 Dec 2026 (bots#814) the **strict band carries fleet-wide defaults** (min_confidence 0.55 · rvol_floor 0.8 · adx_soft_floor 20 · breakout_atr_mult 0.4; operator-set, no A/B yet) and is **forced ahead of data prints** when macro anticipation ≥0.5 (OPEX excluded); relaxed still inherits base. Legacy live entries are **not** gated by it. |
| AdaptivePnLAgent | ✅ Live; peak-giveback is a canonical cascade branch; volume-profile anchors + multi-day churn memory shipped (#266), churn memory default-off. |
| AdaptiveCoveredCallAgent | ✅ Live (#645 Option B, re-authorized): called by `CoveredCallManager` on the live path; posture applies its premium/cushion/confirmation proposals as bounded deltas (`-0.15%…+0.20%` premium, `±0.2×ATR` cushion) under its safety clamps, and never lets it cut confirmation at high realized vol. Enabled on paper (fleet paper orders on a live data stream); clean-HEAD A/B evidence is required before any switch to the live profile. |
| MLExitArbitrator | 🟡 Owner-promoted model (#646/#795, 16 Dec 2026): v2 artifact (`validation.approved=true`) was promoted **despite failing strict gates** (holdout AUC 0.555 ✓, Brier 0.283 ✗ vs 0.25, small-branch minimum waived) after the genuine Dec-9 attempt failed all gates (AUC 0.295). `auto` resolves to `ml_weighted` when the status ladder says approved (90-day staleness); telemetry publishes resolved policy. Critical branches bypass by construction. |
| OpportunityEngine/Allocator | ✅ Live on 6 canaries since 22 Dec 2026 (Phase 3 unrestricted, calibration artifact pinned); QQQ off, SPY off. See [[Trading-Engine-Whats-New]]. |
| MarketForecastAgent | 🔮 Shadow telemetry only (#854/#873): offline pooled experiment failed **all** promotion gates across base/extended/relative/sibling/macro features (finding F21) — shipped artifacts are unapproved. Pinned `shadow` on the six OE-live paper bots from the first deploy after 25 Dec 2026 for a pre-registered live-data collection (single analysis at N ≥ 400 resolved candidates AND ≥ 8 weeks). No decision authority in any mode today. |
| AdaptiveFeedbackEngine | ✅ Live (#582 rebuild): provenance, CF attribution, dedup, governance alerts. |
| LearningEngine / Auditor | ✅ Nightly/scheduled; resolved findings routed out of learning; manual entries excluded everywhere. |

## 👀 Where to Observe Agents

| Question | Surface |
|:---|:---|
| Did agent nudges help or hurt? | [[View-Agent-Efficiency]] (scorecards, CF, opportunity quality, governance alerts) |
| Who changed what threshold, and why? | [[View-Governance-Review]] (`applied_changes` operator-feedback contract) |
| Which gates blocked entries? | Bot Focus params card + `GET /api/entry-decisions` (`rvol_too_low`, `regime_mismatch`) |
| What did the nightly learner propose? | [[View-Learning-Review]] |
| What did integrity checks find? | [[View-Audit-Review]] |

---
*Related: [[Architecture-Deep-Dive]] · [[Trading-Engine-Whats-New]]*
