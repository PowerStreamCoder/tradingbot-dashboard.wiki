# 🗄️ Firestore Collections & Data Dictionary

Google Cloud Firestore (Native Mode) is the persistence layer between the VM bot runtime (writer), the Cloud Run dashboard (reader + small control writes), and offline tools. Updated 9 Dec 2026 — collections verified against `.collection(...)` call sites in all three codebases.

> [!IMPORTANT]
> **Direction of travel:** bots write telemetry; the dashboard reads it. Dashboard writes are limited to sessions, profile-switch audit, learning decisions, sentinel decisions, audit-finding status, and runtime controls. Since November the writer endpoints are session/`X-API-Key` gated (see [[REST-API-Reference]]).

---

## 📚 Collection Summary
```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart LR
    subgraph VM["🖥️ Trading VM (bots)"]
        B["🤖 Bot runtime<br/>trades · entries · status<br/>opportunity · options"]
    end
    subgraph Off["🌙 Offline (tools)"]
        T["🕵️ Auditor + learning<br/>audit_runs · findings<br/>learning_candidates"]
    end
    FS[("🗄️ Firestore<br/>single source of truth")]
    subgraph Dash["☁️ Cloud Run dashboard"]
        D["📊 Reads telemetry<br/>writes sessions · decisions<br/>audit status · controls"]
    end
    B --> FS
    T --> FS
    FS --> D
    D -->|"X-API-Key bot control"| B
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef ok fill:#12291c,stroke:#3fb68b,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    class B engine
    class T warn
    class FS store
    class D cloud
```

---



### Written by bots (VM runtime)

| Collection | Written by | Notes |
|:---|:---|:---|
| **`bot_overview`** (doc `current`) | bots + bot-control-api | Positions, buckets, unrealized P&L, allocated capital. Dashboard resolves allocated capital + unrealized P&L from bucketed records (#181/#182). |
| **`bot_status`** | `base.py` heartbeat | Health, regime, `thesis_advisory{action,status:PENDING_OPERATOR_REVIEW,auto_executed:false}`, frozen `initial_score*` baseline fields. |
| **`historical_bars`** | bar engine | 1m/5m OHLCV + SMA5/20/200. |
| **`trades`** | execution engine | Fills with arrival-mid slippage provenance (#499); manual entries flagged for exclusion. |
| **`entries`** | entry handler | 🆕 **Every entry-leg order id** recorded here (#642), incl. broker-adopted legs (`entry_source=broker_adoption`). Carries `entry_metadata.point_in_time_features`, `signalId`, `thesis`, `code_sha`, `config_sha`. |
| **`entry_decisions`** | dashboard client in bots | 🆕 Per-gate ALLOWED/BLOCKED funnel verdicts (feeds agent-efficiency + ontology checks). Distinct from `entries`. |
| **`opportunity_candidates`** | opportunity engine | 🆕 Shadow candidates: `shadow_only: true`, `order_placed: false`, `features.entry_quality_*`, one `signal_id` per episode. |
| **`opportunity_allocations`** | opportunity allocator | 🆕 Shadow allocation verdicts (caps/budget reasons). |
| **`opportunity_auto_paper_executions`** | Phase-3a path | Paper-label executions (internal path, default-off). |
| **`option_events`** | options manager | CC/collar/PMCC lifecycle; `option_mtm_basis ∈ {BROKER_MID, STALE_BROKER_MID, BLACK_SCHOLES, INTRINSIC_FALLBACK, UNAVAILABLE}` → display confidence `LIVE\|STALE\|MODEL\|UNMARKED` (stale after 300s). |
| **`bot_logs`** | logger (via `/api/logs/update`) | Live terminal. |
| **`bots`** (`bot_{client_id}`) | bots + provisioning | Registration + sentinel baseline snapshot (`sentinel_score_snapshot{score, quality_full, data_quality, …}`) + frozen `initial_score` per bucket. |
| **`learning_candidates`** | learning engine | Nightly queue; dashboard records decisions back. |
| **`adaptive_action_log`** | adaptive feedback engine | 🆕 Canonical adaptive ledger: structured operator feedback, CF attribution, `realized_r`, provenance, dedup keys. (`applied_changes` remains the dashboard-facing view.) |
| **`exit_telemetry_snapshots`** | exit telemetry | 🆕 Cascade-branch counters; tick fires separated from realized exits. |
| **`exit_governance`** | exit governance | `ExitDiff` proposals + review decisions. |
| **`broker_executions`** | auditor collectors (tools) | Same-day broker snapshot for `broker_missing_fill` reconciliation. |

### Written by dashboard

| Collection | Purpose |
|:---|:---|
| **`dashboard_sessions`** | Auth sessions (24h). |
| **`profile_switch_audit`** | Every profile switch/promote/demote. |
| **`bot_runtime_controls`** | Runtime control flags read by bots. |
| **`account_overview/current`** | Aggregated account view. |
| **`sentinel_advisory_decisions`** | 🆕 Immutable Tier-2 decision records (`{symbol}:{eval}:{action}`, `auto_executed:false`). |
| **`audit_runs` / `audit_findings`** | 🆕 Auditor output mirrored for `/audit-review`; finding-status decisions write back here. |
| **`stock_picks/current`** | Latest scan + accepted/provisioned merge (survives redeploys). |
| **`stockpicker_factor_ledger/current`** · **`stockpicker_rejection_analysis/current`** | StockPicker feedback aggregates. |
| **`execution_metrics`** | F1/F5 cascade+lock-hold timings (`cascade_ns`, `cascade_ns_cc`, funnel counters `entry_blocked_*`). |

### Ops

| Collection | Purpose |
|:---|:---|
| **`system_health/current`** | Published by the services ops-watchdog (gateway memory, swap, missed runs) for the daily verification digest. |

---

## 📑 Key document shapes (abridged)

### `bot_status/{symbol}`
```json
{
  "symbol": "NVDA", "status": "RUNNING",
  "last_heartbeat": "2026-12-09T14:24:00Z",
  "regime": "BULL", "mode": "paper",
  "initial_score": 81.2, "initial_score_quality_full": true,
  "thesis_advisory": { "action": "THESIS_INVALIDATION_EXIT",
    "status": "PENDING_OPERATOR_REVIEW", "auto_executed": false }
}
```

### `entries/{id}` (entry-leg record)
```json
{
  "symbol": "NVDA", "entry_source": "sma_crossover | broker_adoption | opportunity_engine",
  "order_id": "…", "signalId": "…", "thesis": "operator text (manual only)",
  "code_sha": "…", "config_sha": "…",
  "entry_metadata": { "point_in_time_features": { "mtf_alignment": 0.4, "rvol": 1.2 } }
}
```

### `opportunity_candidates/{id}` (shadow — never an order)
```json
{
  "signal_id": "…", "thesis": "trend_continuation", "shadow_only": true,
  "order_placed": false,
  "features": { "entry_quality_band": "base", "entry_quality_rvol_floor": 0.6,
                "entry_quality_min_confidence": 0.55 }
}
```

### `trades/{id}`
As before (fill/signal/slippage/commission/bucket scope), plus: slippage is benchmarked from the **arrival mid** (#499) and a verdict requires an arrival quote; manual-trade flags drive the `include_manual=false` exclusion everywhere except raw trade history.

---

## 🗃️ Indexing & performance notes

1. **Composite indexes** (unchanged): `trades (symbol, timestamp)`, `bot_logs (botId, timestamp)`, `applied_changes (symbol, timestamp)`.
2. **TTL:** `bot_logs` ~30 days; 1-minute `historical_bars` ~14 days (daily bars persist).
3. **Dashboard query discipline:** ordering fallbacks + daily rollups + LRU cache clamping keep polling queries bounded (#139 perf pass, Nov 21); Firestore-fetched bot params are cached in the OS tempdir, **outside** the repo (#192).
4. **Auditor memory mirror:** the Trade Log Auditor treats Firestore as authoritative and reconciles its local memory against it each run — stale findings close instead of re-alerting.

---
*Next: [[REST-API-Reference]] and [[Architecture-Deep-Dive]].*
