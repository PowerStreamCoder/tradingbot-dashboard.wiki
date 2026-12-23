# 🧠 Nightly Learning Engine Review (`/learning-review`)

The **Learning Review** interface (`/learning-review`) is a **nightly digest**: it presents what the learning engine (23:00 ET) found in the last 30 days of trades, and lets operators record approve / modify / reject / archive decisions on those observations. Recording a decision does not by itself change any bot configuration — see the digest caveat under Decision Actions below. (Updated 23 Dec 2026 — previously worded as a "Tier 3 approval gate"; the November edition's invented `CAND-###` ids, category taxonomy, and `{decision:"ACCEPT"}` payload were already replaced with what the code actually does.)

---

## 🔬 Learning Engine Architecture

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart TD
    A["📥 Daily fills + exit telemetry<br/>engine trades only"] --> B["🧠 Nightly Learning Engine (23:00 ET)<br/>canonical all-legs P&L · regime analysis<br/>auditor findings merged only if open/recurring"]
    B --> C[("🗄️ learning_candidates (Firestore)")]
    C --> D["🧑‍⚖️ /learning-review<br/>approve · modify · reject · archive"]
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef ok fill:#12291c,stroke:#3fb68b,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    class A cloud
    class B engine
    class C store
    class D warn
```

### Routing rules (learned the hard way, #500)

- **Resolved auditor findings never enter this queue.** The nightly runner summarizes auditor findings with `include_resolved=False`, and `save_findings_to_firestore()` re-checks (skips rows whose evidence status is `resolved` or title is `[RESOLVED]`). The dashboard additionally hides resolved rows and **mirrors** `/audit-review` decisions onto learning rows (same `dedup_key`): suppressing an audit finding suppresses its learning twin, with `suppressed_at`/`restored_at` stamps.
- **Manual dashboard entries are excluded** from learning (single source of truth: `trading/entry_provenance.py` — explicit `entrySource` wins; a manually *closed* engine trade is **not** excluded). The same exclusion applies to performance statistics and auditor collectors.
- **Review state is preserved.** Before every nightly `set()`, settled decisions (`approved, modified, rejected, archived, expired, auto_applied, keep_as_is, backtest_buffer, fix_telemetry` + their `_at` timestamps, `user_notes`, `backtest_results`, `backtest_status`, `non_regression_checked`) are carried over onto the regenerated document, as are audit-suppression fields. Regeneration no longer resurrects decided candidates.

---

## 📋 The Candidate Observations Queue

`GET /api/learning-candidates` returns **active-queue rows by default** — pending plus decided-but-not-archived statuses, excluding archived/expired/`keep_as_is`/`backtest_buffer`/`fix_telemetry` and resolved-auditor rows (use `?status=all|archived|expired|pending_review` for retained history; it is **not** pending-only). `GET /api/learning-candidates/stats` returns aggregate counts. Each row shows the symbol, the proposed parameter change with before/after evidence, confidence/supporting-sample information, and provenance (which trades/regimes produced it). There is no fixed category taxonomy and no client-generated `CAND-` ids — rows are keyed by their Firestore document / finding id.

---

## ✅ Decision Actions & API Protocol (corrected)

`POST /api/learning-candidates/decision`:

```json
{
  "finding_id": "…",
  "decision": "approved",
  "user_notes": "Validated across last 3 earnings cycles."
}
```

- **`decision` ∈** `approved | modified | rejected | archived | expired | pending_review | keep_as_is | backtest_buffer | fix_telemetry` (lowercase, machine enums — the old uppercase `ACCEPT/REJECT` example was wrong).
- `approved` records the decision **and emits one `applied_changes` ledger record per `config_changes` field** (dashboard `_emit_learning_approval_ledger`). At its next governance refresh the bot applies learning-owned fields (`_apply_approved_learning_changes()`) under the live PF gate and marks foreign-owned fields `escalated`. Approving a candidate with empty `config_changes` emits nothing (decision recorded only). It never edits `bots.json` directly (applied values persist via the bot's runtime-override path — see [[View-Governance-Review]]). Decisions and reads require a browser session.
- **Digest caveat (23 Dec 2026):** as of this writing, **no nightly emitter produces learning-owned `config_changes`** — the regime / entry-hour / bucket / fleet-portfolio analyzers emit observation-tier cards whose `proposed_rule` text (e.g. "disable trading in BEAR", "skip entries at 13:00") has no corresponding config field, and the exit-telemetry arming fields (`use_atr_targets`, `threshold_coordination.*`) are decoder-owned, so they surface as escalations. The only path that can carry real changes onto this page is an auditor synthesis proposal (which requires a non-empty, learning-owned change set) — none currently passes its statistical floors. Queue totals bear this out: 67 active cards, 0 with `config_changes`, `potential_savings = $0`, and zero decisions ever recorded. Treat the page as a digest to triage from, not an apply gate; the card-level button states "record only — applies nothing" whenever a card carries no apply-eligible change.
- `rejected` settles the row (preserved across regenerations). There is no separate "negative memory pool" — suppression is the settled status plus dedup keys.
- Audit-origin rows mirror here automatically: deciding in `/audit-review` stamps `audit_status`/`suppressed_by_audit` on the twin learning row; auditor-side closures (aged-out etc.) mirror from the auditor itself, and reads join live `audit_findings` status by dedup key.
- `keep_as_is` / `backtest_buffer` / `fix_telemetry` are exit-surface review outcomes (the observation is understood; the fix is elsewhere or later) — the bots-side settled set **does** include all three, so their review state is preserved across regenerations like any other settled status.

---

## 🔍 Candidate Deep-Dive

The detail view surfaces: the evidence trades behind the candidate, counterfactual/backtest results (`backtest_results`, `backtest_status`, `non_regression_checked` — carried fields), and the exact parameter delta that would be persisted. Treat any candidate without a non-regression check as unproven.

---
*Next: [[View-StockPicker]] and [[View-Audit-Review]].*
