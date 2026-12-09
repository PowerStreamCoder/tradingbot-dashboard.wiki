# ⚖️ Adaptive Governance & Exit Ledger (`/governance-review`)

The **Governance Review** interface (`/governance-review`) provides transparent auditability and oversight for all autonomous adjustments made by the multi-agent trading ecosystem. Updated 9 Dec 2026 for the #582 adaptive-feedback rebuild (1 Dec) — the November edition's "±35% reject badges" description no longer matches the code.

---

## 🏛️ Autonomous Governance Overview

Agents (Orchestrator, AdaptiveEntry, AdaptivePnL, AdaptiveCoveredCall, AdaptiveFeedbackEngine) propose threshold nudges; the feedback engine scores them against counterfactual outcomes and only persists writes that pass a **learned-write gate**:

```mermaid
flowchart LR
    A["Agents propose nudge"] --> B{"Write gate<br/>clamps · step · provenance<br/>CF coverage · mode/kill-switch"}
    B -- "Pass" --> D["Persist to VM-local<br/>`<symbol>.adaptive.json`"]
    B -- "Blocked (reason logged)" --> E["Counted in governance<br/>alerts / blocked_writes"]
    D --> F["`applied_changes` + `adaptive_action_log`<br/>(operator-feedback contract)"]
    F --> G["Governance Review + Agent Efficiency"]
```

Key semantics an operator must know:

- **Writes go to VM-local runtime overrides**, never to git-tracked `bots.json`. `Reset Overrides` discards them and reverts to canonical config; stale/derived keys in an override file are stripped with a warning so a learning artifact can never crash startup.
- **`feedback_mode`** ∈ `active | shadow | recommend_only` (any other value, incl. legacy `off`, is treated as kill-switched). Per-symbol pause/resume (`pause_symbol_learning`) and a global kill switch exist.
- Every write must carry **provenance** (`feedback_require_provenance_for_write=True`): config fingerprint, linked entry order id, reconciliation state, CF attribution mode. Missing provenance, non-finite values, out-of-clamp values, oversized steps (>15% internal / 20% configured), or CF coverage below the write gate **block the write** — with the reason surfaced in governance health.
- Outcomes are scored with **counterfactual attribution** (Shapley-style contributions preferred; per-action `realized_r` from canonical all-legs net P&L otherwise), Bayesian Jeffreys step sizing, and profit-factor pull-back guards. Dedup is deterministic per action+entry+stage, so replays cannot double-log.

---

## 🛡️ The ±35% Anchor — a clamp, not a reject (corrected)

The November wiki claimed a supervisor rejects changes beyond ±35% with 20/30/35% badge bands. **There are no such bands.** Reality:

- Learned thresholds persisted from the baseline are **clamped** to `[0.65, 1.35] × baseline` inside `_persist_learned_threshold` (baseline > 0). Clamping is silent at the UI level — check the ledger's old/new values instead.
- The binding constraints are the **absolute clamps** per parameter, e.g. `break_even_lock_r_multiple ∈ [0.5, 2.0]`, `scale_out_target_r ∈ [0.8, 3.0]`, `pyramid_trigger_r_multiple ∈ [0.8, 2.5]`, `time_decay_max_days ∈ [1, 15]`, `peak_giveback_min_r ∈ [0.5, 3.0]`, `gap_fade_shield_arm ∈ [0, 1]` — plus the per-write step and provenance gates above.
- Derived exit-policy keys (`use_sma_slope_exit`, `max_hold_hours`, `trend_capture_residence`, `exit_on_regime_flip_to_bear`, buyback knobs) can **never** be written by governance/learning — they are core policy derived from `cc_mode` (see [[Market-Hours-and-Safeguards]]).

### Governance health signals (what to watch)

| Signal | Alert | Meaning |
|:---|:---|:---|
| `unresolved_action_rate` | ≥25% (CRITICAL ≥50%) | Actions not linking to outcomes — linkage/reconciliation trouble |
| `cf_coverage_drop` | drop ≥25pp (CRITICAL ≥40pp or to 0) | Counterfactual evidence drying up; writes may block |
| `blocked_writes_count` / `recommended_only_count` | rising trend | The write gate is doing its job — but persistent blocks mean the learner is flying blind |

These roll into the [[View-Agent-Efficiency]] DEGRADED status. Legacy/open actions are filtered out of the governance view so stale rows don't distort the rates (#193).

---

## 📜 Closed-Loop Applied Changes Ledger

Sourced from `applied_changes` (dashboard view) + `adaptive_action_log` (canonical). Each record carries the **structured operator-feedback contract** (`schema_version 1.0`): before/after/delta, direction, score + sample size, CF coverage/confidence, top contributing outcomes, verdict (`helped`/`hurt`), a `why` block (`code`, `attribution_basis`, `dominant_driver`), and rollback state (`pending_verification → verified|reverted`).

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ 📋 CLOSED-LOOP PARAMETER ADJUSTMENT LEDGER                                             │
│ Timestamp   Symbol   Parameter           Old Val   New Val   Drift %   Agent    Reason │
│ 10:12:45    NVDA     trailing_stop_pct   0.025     0.021     -16.0%    Feedbk   Vol-Up │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔍 Exit Diff Proposals (`ExitDiff`) & exit-surface decisions

The offline laboratory (`tradingbot-tools`) periodically generates macro proposals:

1. Inspect the proposal and its backtest evidence (Sharpe improvement vs drawdown, sample size).
2. Record an **exit-surface review decision** — decisions are structured records, and the derived exit policy shown alongside is **read-only from `cc_mode`** (#164): topology changes are code/ADR decisions, not dashboard toggles.
3. Approved *parameter* changes deploy through the normal paired code+config deploy (see [[Ecosystem-Map]] §4) — there is no dashboard button that edits `bots.json` on the VM (provisioning is the one runtime exception, §7 of [[Bot-Control-Protocol]]).

---

## ⏪ Rollback & Override Protocol

1. Click **`Reset Overrides`** in the Bot Focus drawer (or `POST /api/bot-control/bots/{name}/reset-override`).
2. The bot discards VM-local adaptive overrides and reverts to `bots.json` + profile values.
3. The override is audit-logged; feedback records in `pending_verification` resolve to `reverted` when the rollback is measured.

---
*Next: nightly candidates in [[View-Learning-Review]]; measured outcomes in [[View-Agent-Efficiency]].*
