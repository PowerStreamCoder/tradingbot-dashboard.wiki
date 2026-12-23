# 🕵️ Audit Review — Trade Log Auditor (`/audit-review`)

The **Audit Review** view (`/audit` or `/audit-review`) surfaces the output of the offline **Trade Log Auditor** (`tradingbot-tools/auditor/`, runs 16:45 ET via `trade-log-auditor.timer`). The auditor reconciles Firestore (`trades`, `entries`, `broker_executions`), VM state files, and comms spools, then writes runs/findings for operator review. It never places orders.

---

## 📡 Endpoints

| Route | Purpose |
|:---|:---|
| `GET /audit`, `GET /audit-review` | The page (`templates/audit_review.html`) |
| `GET /api/audit/runs` | List audit runs |
| `GET /api/audit/runs/{run_id}` | One run, with per-check outcomes |
| `GET /api/audit/findings` | Findings (filterable by `status`/`category`/`symbol`; sorted by severity — there is no severity query filter) |
| `POST /api/audit/findings/{key}/status` | Record an operator decision on a finding |

Every registered check reports an outcome on every run — a check that produced no evidence is reported as *not run / no data*, never silently dropped.

## 📋 Registered checks (27 since tools#225)

Registry: `tradingbot-tools/auditor/check_registry.json` (categories: **INTEGRITY**, **ANOMALY**, **TRADE_LOGIC**, **GOOD_PRACTICE**). *(The table below shows the 25 pre-investigation baseline checks; tools#225 added `missed_flat_trend_episode` and `entry_snapshot_completeness` for 27 total.)*

| Category | Checks | Visual |
|:--|:--:|:--|
| 🟦 INTEGRITY | 11 | `███████████░░░░░░░░░░░░░░` |
| 🟪 ANOMALY | 9 | `█████████░░░░░░░░░░░░░░░░` |
| 🟩 TRADE_LOGIC | 4 | `████░░░░░░░░░░░░░░░░░░░░░` |
| 🟨 GOOD_PRACTICE | 1 | `█░░░░░░░░░░░░░░░░░░░░░░░░` |
| **Total registered** | **25** | registry v1.1.0 · 1 critical · 14 high · 7 medium · 2 low · 1 opportunity |



**Integrity:** `pnl_mismatch`, `missing_exit`, `negative_time_held`, `naive_timestamp`, `duplicate_execution_id`, `state_drift`, `failed_trade_unreplayed`, `broker_missing_fill`, `entry_exit_qty_mismatch`, `stale_entry_timestamp`, `unconfirmed_fill_trade`.

**Anomaly:** `stop_loss_overrun`, `missing_exit_reason`, `extreme_trade_sizing`, `off_session_entry`, `hold_time_outlier`, `losing_scale_out`, `slippage_induced_stop`, `giveback_shield_at_loss`, `excessive_slippage`.

**Trade logic:** `regime_stop_cluster`, `exit_reason_concentration`, `cascade_supersedes_inversion`, `rapid_churn_reentry`.

**Good practice:** `winner_pattern`.

The Dec 2 detector batch added the loss-anomaly / slippage / churn / quantity-timestamp checks above; the ontology layer (`cascade_supersedes_inversion`, tools #184 / bots #632) validates that higher-priority cascade branches supersede lower ones as claimed.

## ⚙️ Rules operators must know

- **Slippage benchmark (#499):** `slippage_induced_stop` requires arrival quotes (both mids, realtime data, coherent bid/ask) and benchmarks from the arrival mid — no arrival quote ⇒ *unmeasured*, not zero. `excessive_slippage` is separate: it uses recorded slippage dollars and fires without arrival quotes.
- **Broker-missing-fill (#187/#616, OPT recon tools PR #277):** two sub-findings (`fs_no_broker`, `broker_no_fs`) reconciled per trading mode; an execution is accounted by exec-id, by any linked entry/exit order id, or by an `entries` doc carrying the order id. Since 22 Dec 2026 (`1857cc4`), `OPT` (and legacy `sec_type`-less) executions reconcile against fill-bearing `option_events` (±6h ET/UTC padding) without masking `STK` fills; genuinely untracked `OPT` fills label `[OPT]` with contract metadata. Two distinct `entries` routes exist — broker-adopted buckets (`entry_source=broker_adoption`, #617) and new **scale-in legs** (`entry_source="scale_in"` + `parentEntryOrderId`, #642); neither is learning/perf input. The covered-call floor (quantity ≤100 shares **where `cc_mode` is set**) is exempt from `extreme_trade_sizing` (#188).
- **E4 Q7 bar granularity (bots #834, tools #275):** Q7 reads `bars_2min` and labels granularity dynamically from `bar_size_seconds` (live fleet writes **5-min / `300s`** bars → `'5min bars (E4)'`).
- **Fix-status alert routing (bots #836, tools #277):** outgoing auditor alerts pass `event_time`, `check_id`, `source='trade-log-auditor'`, and `is_retrospective=True`. Pre-deploy fixes (`applied_pre_deploy`) downgrade to `[INFO]` and route into the Daily Digest spool (`queued_digest` recorded in `AlertMemory`).
- **Manual entries are excluded** from auditor collectors unless explicitly in scope (#163); resolved findings are routed out of the learning queue (#500) so the nightly learner only sees open items.
- **Alerting:** CRITICAL/HIGH findings use the auditor's one-shot send path (cross-host claim ledger + delivery-receipt check — this path deliberately **bypasses** the in-bot #628 rate limiter, #155 AUD-027); medium/low findings are folded into the **daily verification digest** (17:00 ET, merges auditor findings *and* VM-ops issues), not per-finding mail (#615/#177).
- **Memory:** Firestore is the authoritative audit-memory mirror; stale findings are reconciled against it on each run (a finding that no longer reproduces is closed, not re-alerted).

---
*Next: the daily operating rhythm is in [[Daily-Checklist-and-Runbook]].*
