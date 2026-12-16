# 📡 Complete REST API Reference

The **TradingBot Dashboard** exposes **~90 routes** in its single FastAPI app (`tradingbot-dashboard/main.py`, no separate routers) — UI pages, telemetry APIs, bot-control proxies, and the newer agent-efficiency / audit / sentinel surfaces. All routes below were verified against the code on 9 Dec 2026. 🆕 marks surfaces added or materially changed since 19 Nov 2026.

> [!NOTE]
> **Access model:** unauthenticated page hits get the login HTML; unauthenticated `/api/*` hits get `401`. Public bypasses: `/static`, `/authenticate`, `GET /api/health`, `GET /api/bot-configs`, `GET /api/bot-params*`, `GET /api/historical-bars/*`, `GET /api/logs`, learning-candidates GET/stats, `GET /api/option-events/*`, current-profile, verify-flatness, OPTIONS. The sentinel-internal path is token-guarded (not session). All other machine-writer endpoints now require a session **or** a valid `X-API-Key` — with **one deliberate exception**: `POST /api/logs/update` is in `MACHINE_WRITE_PATHS` and remains **unauthenticated by design** (the bot's log client holds no session). The sentinel-internal path is token-guarded instead.

---

## 🔐 Authentication

### `POST /authenticate`
Google Authenticator **TOTP** login (6-digit, 30s step, ±1 step tolerance), constant-time compared, rate-limited 10/min. In production a missing `DASHBOARD_ACCESS_SECRET` fails closed — the legacy date code is dev-only. Success sets the HttpOnly `dashboard_session` cookie (24h) and records a `dashboard_sessions` doc.
```json
{ "access_code": "482913" }
```

---

## 📄 Pages

`GET /` · `GET /dashboard` · `GET /bot-focus` · `GET /nvda-focus` · `GET /bot/{bot_id}` · `GET /performance` · `GET /pnl-reporting` · `GET /learning-review` · `GET /governance-review` · 🆕 `GET /audit` + `GET /audit-review` · 🆕 `GET /agent-efficiency`

---

## 📊 Core telemetry & state

| Route | Purpose |
|:---|:---|
| `GET /api/health` | Public health: API + Firestore (`bot_status` probe) + config load. 200 / 503. |
| `GET /api/metrics` | Service metrics. |
| `GET /api/bot-overview` | Fleet aggregates, positions, covered-call overlay, per-bot capital. |
| `GET /api/bot-status/{symbol}` | Heartbeat + strategy state for one bot (incl. `thesis_advisory` when pending). |
| `GET /api/bot-configs` | Public registry view (canonical `tradingbot-bots/config/bots.json`, bundled mirror fallback, Firestore-provisioned merge). |
| `GET /api/bot-params/{symbol}`, `GET /api/bot-params` | Resolved per-bot parameters incl. runtime adaptive overlays + effective thresholds. |
| `GET /api/historical-bars/{symbol}` | OHLCV + SMA (5/20/200), **1-hour** bars. Param `bars` (default 50, max 250; frontend uses `?bars=200`). |
| `GET /api/logs` | Firestore log stream. `botId`, `limit`, `level`. |
| `GET /api/bot-metrics/{bot_id}` | Per-bot metrics bundle. |
| `GET /api/trade-history`, `GET /api/trade-history/all` | Closed+open trades. `symbol`, `limit`, `mode` filters. |
| `GET /api/trade-history/export` | CSV/JSON export. |
| `GET /api/option-events/{entry_order_id}` | Option lifecycle for an entry, with mark provenance → displayed P&L confidence (`LIVE\|STALE\|MODEL\|UNMARKED`). |

### 🆕 Machine-writer endpoints (session or `X-API-Key` required)
`POST /api/bot-overview/update` · `POST /api/bot-overview/delete-bucket` · `POST /api/pnl-sync` · `POST /api/trade-history/add` · `POST /api/pnl-statement/update` · `DELETE /api/trade-history/delete`

> ⚠️ `POST /api/logs/update` is **exempt** (`MACHINE_WRITE_PATHS`) — no session or key; the bot log client posts unauthenticated by design.

---

## 📈 Quantitative performance & P&L

### `GET /api/engine-performance`
`services/performance_engine.py`. Params: `period` (default `YTD`), `bot` (`ALL`), `mode` (`all|paper|live`), `benchmark` (`SPY`), `force`, 🆕 `include_manual` (default `false`).
- **Manual exclusion:** manual dashboard entries/closures are excluded from statistics by default and reported as `manual_trades_excluded` / `manual_trades_excluded_pnl`. Trade History & P&L endpoints are unaffected.
- Slippage is benchmarked from the **arrival mid** and requires arrival quotes (#499) — unmeasured is reported as unmeasured, never zero.

### `GET /api/pnl-statement` 🆕 (duplicate registration — first wins)
`period` (`today|wtd|mtd|ytd|custom`), `start_date`, `end_date`. Gross/net profit, option premiums, commissions, win rate, profit factor.

---

## 🕹️ Bot control & profile management

All mutations proxy to the VM Bot Control API with `X-API-Key: BOT_CONTROL_API_KEY` (VM side fails closed when unset in production) and return the VM's **synchronous `200`** payload (fleet commands return `command_id`/`generation` — poll `GET /api/bot-control/fleet/status`). `GET /api/bot-command-status/{client_id}` is **only** for Firestore `pending_command` results (create/close-position), not bot control.

| Route | Purpose |
|:---|:---|
| `POST /api/bot-control/stop` / `restart` | Stop/restart the **whole fleet** via the VM manager (`trading-bot-manager.service`). No request body. Per-bot pause is `disable` (below). |
| `POST /api/bot-control/reset/{bot_name}` | Reset a bot process. |
| `GET /api/bot-control/current-profile` | Current global profile (`paper.json`/`live.json`). |
| `POST /api/bot-control/switch-profile` | Switch profile (flatness pre-flight, fail-closed on missing overview doc). |
| `GET /api/bot-control/profile-audit` | Profile-switch audit trail (`profile_switch_audit`). |
| `POST /api/bot-control/bots/{bot_name}/enable` · `disable` · `reset-override` · `promote` · `demote` | Per-bot lifecycle. |
| `POST /api/bot-control/bots/{bot_name}/emergency-flatten-and-demote` | Market-liquidate + demote to paper. |
| `GET /api/bot-control/verify-flatness/{symbol}` (alias `GET /api/verify-flatness/{symbol}`) | Poll broker flatness. |

### 🆕 Fleet emergency controls (#493)
| Route | Purpose |
|:---|:---|
| `POST /api/bot-control/fleet/cancel-all` | Fleet-wide cancel-all kill switch (typed confirmation token; sticky entry halt until `clear`). |
| `POST /api/bot-control/fleet/flatten-all` | Flatten-all — requires an active cancel-all halt, else `409`. |
| `POST /api/bot-control/fleet/clear` | Clear the halt and re-enable entries. |
| `GET /api/bot-control/fleet/status` | Kill-switch ledger status (bots ack on heartbeat, ~5s). |

---

## 🛡️ Manual positions & sentinel decisions

### `POST /api/create-position` · `POST /api/close-position`
`409` outside the resolved bot's market hours (#98). Close requires scoped `(bucket_group, bucket_id)` (#65). Thesis note: the dashboard endpoint does **not** currently forward an operator `thesis` (the bots command processor accepts `params.thesis` → `entries.entry_metadata.thesis` when present); point-in-time opportunity features are stored separately at `entry_metadata.point_in_time_features`.

### 🆕 `POST /api/bot-status/{symbol}/thesis-advisory/decision`
Tier-2 sentinel decision. **Browser session required — `X-API-Key` is deliberately insufficient.**
```json
{ "decision": "accept_exit", "expected_last_evaluated": "…", "reason": "thesis broken" }
```
`decision ∈ accept_exit | harvest_now | dismiss` (dismiss requires `reason`; its `follow_up` is `null`). `409` if not pending, or — only when `expected_last_evaluated` is supplied — if it no longer matches. Writes an immutable `sentinel_advisory_decisions` record (`auto_executed: false`). The response returns a `follow_up` describing per-position `close-position` calls — the API **never queues an order**. `GET /api/sentinel-advisory-decisions?limit=&decision=` lists counts/records.

---

## ⚖️ Governance, learning & audit

| Route | Purpose |
|:---|:---|
| `GET /api/learning-candidates` · `GET /api/learning-candidates/stats` | Nightly learning queue (resolved audit findings excluded). |
| `POST /api/learning-candidates/decision` | `{finding_id, decision: approved\|modified\|rejected\|archived\|expired\|pending_review\|keep_as_is\|backtest_buffer\|fix_telemetry, user_notes?}` |
| `GET /api/exit-governance` | Offline `ExitDiff` proposals + structured exit-surface review decisions. |
| `GET /api/applied-changes` | Adaptive-change ledger (with provenance fields). |
| 🆕 `GET /api/adaptive-actions` | Raw `adaptive_action_log` (deduped, CF/provenance fields). |
| 🆕 `GET /api/exit-telemetry/snapshots` | Cascade branch telemetry snapshots (tick fires separated from realized exits). |
| 🆕 `GET /api/audit/runs` · `GET /api/audit/runs/{run_id}` | Auditor runs with per-check outcomes. |
| 🆕 `GET /api/audit/findings` · `POST /api/audit/findings/{key}/status` | Findings + operator status decisions. |
| 🆕 `GET /api/entry-decisions?limit=&symbol=` | Latest `entry_decisions` (ALLOWED/BLOCKED funnel, max 200). |

---

## 🤖 Agent efficiency 🆕

| Route | Purpose |
|:---|:---|
| `GET /api/agent-efficiency/summary` | Fleet agent scorecards. |
| `GET /api/agent-efficiency/bot/{symbol}` | Per-symbol scorecards. |
| `GET /api/agent-efficiency/history?agent=&window=` | Rolling S-score history. |
| `GET /api/agent-efficiency/alerts` | Governance/safety alerts. |
| `POST /api/agent-efficiency/daily-digest` | Trigger daily digest. |

Includes opportunity quality (`opportunity_candidate_count`, quality bands/reasons, `mean_opportunity_confidence`, latest thresholds) and `rvol_too_low` block attribution. See [[View-Agent-Efficiency]].

---

## 🎯 StockPicker & sentinel admin

| Route | Purpose |
|:---|:---|
| `GET /api/stock-picks` | Ranked picks + accepted/provisioned merge. |
| `POST /api/stock-picks/run` | Async scan (single-flight lock, hourly rate limit). |
| `POST /api/stock-picks/accept` · `reject` | Accept/reject a pick (thesis capture on accept). |
| `GET /api/stock-picks/parameter-advice` | SMA/sizing advice for a symbol. |
| `POST /api/stock-picks/provision-bot` | 🆕 Forwards **full `bot_params`** to VM `POST /provision-bot` — zero-config runtime provisioning, no `bots.json` edit, no restart (#592/#189). |
| `GET /api/stock-picks/feedback/status` · `POST .../feedback/run-audit` · `POST .../feedback/execution` | StockPicker feedback loop. |
| 🆕 `GET /api/stock-picks/sentinel/status` | Sentinel enable state + last run. |
| 🆕 `POST /api/stock-picks/sentinel/audit` | Session-triggered audit run. |
| 🆕 `POST /api/stock-picks/sentinel/audit/internal` | VM systemd trigger — `X-Sentinel-Token` header, `503` if server token unset, `401` on mismatch. |
| 🆕 `POST /api/stock-picks/sentinel/toggle` | Enable/disable sentinel. |

---
*Next: [[Bot-Control-Protocol]] and [[Firestore-Data-Dictionary]].*
