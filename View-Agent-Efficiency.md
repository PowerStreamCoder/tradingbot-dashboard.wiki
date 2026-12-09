# 🤖 Agent Efficiency & Monitoring (`/agent-efficiency`)

The **Agent Efficiency** view (`/agent-efficiency`, added Nov–Dec 2026, dashboard #139/#183–#186/#194/#202/#203) measures — rather than merely logs — what each adaptive agent's decisions did to outcomes. It is the measurement counterpart of [[View-Governance-Review]]: governance shows *that* a change was applied; agent efficiency shows *whether it helped*.

---

## 📡 Endpoints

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
- **ML exit arbitration (Pillar 1)** metrics (`ml_exit_arbitration_enabled`, invocations, critical-branch bypasses) are surfaced on the `AgentOrchestrator` scorecard (#264). ⚠️ Today the bundled model is a **stub** (`trained_at: 0, sample_count: 0`), so policy `auto` falls back to `parity` — ML arbitration is currently a no-op measurement path, and hard branches (`overnight_gap`, `emergency`, stops, `regime_flip`, `max_hold`, Friday/weekend) bypass it by construction in any case.
- **Safety health:** governance alerts for the adaptive feedback engine (#582 series) keyed on `unresolved_action_rate` (alert ≥25%, CRITICAL ≥50%), `cf_coverage_drop`, `governance_write_blocked`, plus counts of `recommended_only` and blocked writes — surfaced on the scorecards and folded into DEGRADED status. (Not drift proximity: the ±35% baseline anchor is an internal clamp, not a dashboard signal.)

## 🧭 Reading the scorecards

- A **rolling S-score** below its history band means recent nudges underperformed the counterfactual; check the per-action CF column before rolling anything back.
- `rvol_too_low` dominating blocks is *expected* behaviour since the live RVOL floor (0.60×) shipped (#640) — it is a filter doing its job, not an outage. A sudden spike in `legacy_*` buckets means old telemetry, not current gates.
- Manual dashboard entries are **excluded** from these statistics by default (they are operator actions, not agent decisions).

---
*Next: see what the nightly auditor found in [[View-Audit-Review]].*
