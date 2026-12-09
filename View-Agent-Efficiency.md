# 🤖 Agent Efficiency & Monitoring (`/agent-efficiency`)

The **Agent Efficiency** view (`/agent-efficiency`, added Nov–Dec 2026, dashboard #139/#183–#186/#194/#202/#203) measures — rather than merely logs — what each adaptive agent's decisions did to outcomes. It is the measurement counterpart of [[View-Governance-Review]]: governance shows *that* a change was applied; agent efficiency shows *whether it helped*.

---

## 📡 Endpoints
```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart LR
    L["📜 adaptive_action_log<br/>operator-feedback contract"] --> Svc["🤖 AgentEfficiencyService<br/>8 agent scorecards"]
    ED["🚪 entry_decisions<br/>ALLOWED/BLOCKED funnel"] --> Svc
    OC["🎯 opportunity_candidates<br/>entry_quality_* features"] --> Svc
    TR["💹 trades<br/>realized outcomes"] --> Svc
    Svc --> UI["📊 /agent-efficiency<br/>summary · bot · history · alerts"]
    Svc --> DG["✉️ daily digest"]
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef ok fill:#12291c,stroke:#3fb68b,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    class L,ED,OC,TR store
    class Svc engine
    class UI cloud
    class DG warn
```

---



| Route | Purpose |
|:---|:---|
| `GET /agent-efficiency` | The page (`templates/agent_efficiency.html`) |
| `GET /api/agent-efficiency/summary` | Fleet-wide agent scorecards |
| `GET /api/agent-efficiency/bot/{symbol}` | Per-symbol agent scorecards |
| `GET /api/agent-efficiency/history` | Rolling S-score history (chronologically sorted) |
| `GET /api/agent-efficiency/alerts` | Governance/safety alerts from the measurement pipeline |
| `POST /api/agent-efficiency/daily-digest` | Trigger the daily digest notification |

Backend: `services/agent_efficiency_service.py` (`AgentEfficiencyService`, `AgentScoreCard`) + `services/agent_efficiency_notifier.py`.

## 📊 What is measured

- **Adaptive feedback actions** (`adaptive_action_log`): structured operator-feedback contract, counterfactual (CF) attribution, per-action `realized_r`, and audit provenance. Legacy/open actions are filtered out of governance so stale rows do not distort scores (#193).
- **Adaptive entry agent:** wired to `entry_decisions` + `trades` (#194). Opportunity quality is read from `opportunity_candidates.features.entry_quality_*` (#202): headline **Opportunity Candidates** vs **Legacy Filter Selectivity**, with block attribution buckets `rvol_too_low` (#203), `legacy_mtf_blocked`, `legacy_min_edge_gate`, `legacy_entry_blocked_mtf`.
- **ML exit arbitration (Pillar 1)** has its own **🧮 MLExitArbitrator scorecard** (#646 visualization): headline = model status, submetrics = resolved policy, invocations, critical bypasses, model samples, profit heads, validation, trained date. Status reads `HEALTHY` only when a model is approved; the expected dormant stub reads `PAUSED` (fleet health unchanged), while `validation_revoked`/`load_error` read `DEGRADED`. The same fields also appear as submetrics on the `AgentOrchestrator` card (#264), shown as e.g. `Parity (stub)` instead of a bare "Enabled". ⚠️ The bundled model is still a **stub** (`trained_at: 0, sample_count: 0`), so policy `auto` falls back to `parity`; a first training attempt on harvested backtest decisions failed the shipped AUC/Brier gates, so no trained model is deployed and there is no shadow scoring yet (#646). Hard branches (`overnight_gap`, `emergency`, stops, `regime_flip`, `max_hold`, Friday/weekend) bypass ML by construction in any case.
- **Safety health:** governance alerts for the adaptive feedback engine (#582 series) keyed on `unresolved_action_rate` (alert ≥25%, CRITICAL ≥50%), `cf_coverage_drop`, `governance_write_blocked`, plus counts of `recommended_only` and blocked writes — surfaced on the scorecards and folded into DEGRADED status. (Not drift proximity: the ±35% baseline anchor is an internal clamp, not a dashboard signal.)

## 🧭 Reading the scorecards

- A **rolling S-score** below its history band means recent nudges underperformed the counterfactual; check the per-action CF column before rolling anything back.
- `rvol_too_low` dominating blocks is *expected* behaviour since the live RVOL floor (0.60×) shipped (#640) — it is a filter doing its job, not an outage. A sudden spike in `legacy_*` buckets means old telemetry, not current gates.
- Manual dashboard entries are **excluded** from these statistics by default (they are operator actions, not agent decisions).

---
*Next: see what the nightly auditor found in [[View-Audit-Review]].*
