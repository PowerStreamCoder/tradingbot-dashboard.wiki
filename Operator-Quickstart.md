# ⚡ Operator Quickstart Guide

This guide enables operators, traders, and on-call engineers to access, authenticate, and safely operate the **TradingBot Dashboard** within 5 minutes.

---

## 🚀 1. Accessing the Dashboard

The dashboard is accessible via any modern desktop browser (Chrome, Brave, Edge, Firefox, Safari):

```
https://trading-dashboard-w2n5czslna-uc.a.run.app
```

> [!NOTE]
> The dashboard is strictly designed with an institutional **Dark Glassmorphic Theme**. Light mode is intentionally unsupported to minimize visual fatigue during prolonged market observation.

---

## 🔐 2. Authentication & Session Gate

To prevent unauthorized public access, the dashboard requires an authentication passkey upon initial entry.

> 🔐 **ACCESS CODE REQUIRED** — enter the current Google Authenticator TOTP (6 digits, rotates every 30s), then **[ UNLOCK ]**. Production fails closed without `DASHBOARD_ACCESS_SECRET` (see [[Security-and-Auth]]).

### Access Code Algorithm — TOTP (fail-closed in production)
Production login is a **Google Authenticator TOTP** (RFC 6238, 6 digits, 30-second step, ±30s drift tolerance), derived server-side from `DASHBOARD_ACCESS_SECRET` in GCP Secret Manager (`tradingbot-dashboard/access_code.py`):

1. Open Google Authenticator → the **TradingDashboard** entry → type the current 6-digit code.
2. **Fail-closed:** in production (Cloud Run `K_SERVICE` present) a missing secret makes every code invalid — there is **no** public date fallback. The legacy `ddmmyy` date code works only in unconfigured local dev/test.
3. API/automation clients instead send the `X-API-Key` header (`BOT_CONTROL_API_KEY`) — except sentinel Tier-2 decisions, which deliberately require a browser session.

Once authenticated, a secure `dashboard_session` cookie (HttpOnly, 24h) is stored in your browser; sessions are also recorded in Firestore `dashboard_sessions`.

---

## 🧭 3. Standardized Header UX & Telemetry Pills

Every view across the dashboard features a unified, real-time status header:

```
[ FLEET OVERVIEW ] [ BOT FOCUS ] [ PERFORMANCE ] [ AGENT EFFICIENCY ] [ GOVERNANCE ] [ LEARNING ] [ AUDIT ] [ P&L REPORTING ]
  ● PAPER TRADING    ● MARKET OPEN    ⚡ 240ms    🕒 10:15:32 ET    [ ⟳ 60s ▾ ]
```
> Illustrative header (Bot Focus / Performance variants differ slightly — nav has 8 links incl. Agent Efficiency, Trade Log Audit `/audit`, and P&L Reporting).

### Key Header Indicators

| Indicator | Status States | Meaning & Action |
|:---|:---|:---|
| **Environment Badge** | `PAPER` (Cyan) <br/> `LIVE` (Red / Pulsing) | Indicates whether active bots are trading paper test accounts or executing real capital. **Always verify before sending manual commands.** |
| **Market Status** | `open` / `closed` (ET clock beside it) | Evaluated against US Regular Trading Hours (RTH: 09:30–16:00 ET; 13:00 close on early-close days) and NYSE/NASDAQ holidays. Manual orders submitted outside market hours return `409 Conflict`. |
| **Heartbeat & Latency** | Raw API latency in **ms** + heartbeat ✓/age per bot | Bot Focus shows the measured `apiLatency` (ms) and each bot's heartbeat age (60s cadence; `offline` after >300s). A climbing latency/age means telemetry lags — verify VM network connectivity. |
| **Auto-Refresh Dropdown** | `Off / 30s / 60s / 5m` (Performance & Governance views) | Bot Focus polling is fixed in `static/js/config.js`: overview 15s, tables/logs 30s, charts 60s. The dropdown views default to 60s. |

---

## 📊 4. Primary Dashboard Views

| Tab Name | URL Path | What It Is Used For |
|:---|:---|:---|
| **Fleet Overview** | `/` or `/dashboard` | High-level portfolio summary, multi-bot grid, aggregate unrealized/realized P&L, fleet capital utilization. |
| **Bot Focus** | `/bot-focus` or `/bot/{id}` | Deep-dive telemetry for a single symbol (e.g. `NVDA`, `IWM`). 1h line chart with SMA overlays, positions/orders, option overlays, and log console. |
| **Performance** | `/performance` | Institutional performance scorecard: Sharpe, Sortino, Calmar, SEC Rule 605/606 execution benchmarking and slippage. Manual entries excluded unless `include_manual=true`. |
| **Agent Efficiency** | `/agent-efficiency` | 🆕 Per-agent scorecards: counterfactual attribution of adaptive nudges, opportunity quality (incl. `rvol_too_low` attribution), ML exit-arbitration metrics, safety alerts. |
| **Audit Review** | `/audit-review` | 🆕 Trade Log Auditor runs/findings (25 checks) with operator decisions. |
| **Governance** | `/governance-review` | Audit trail of closed-loop adaptive changes (`applied_changes`/`adaptive_action_log` with provenance), exit diff proposals, derived exit policy (read-only), and verification of ±35% parameter drift limits. |
| **Learning** | `/learning-review` | Review queue for nightly machine learning candidates, regime transition matrices, and trade cluster findings. |
| **StockPicker** | `/bot-focus?show=stockpicker` | Multi-symbol scanner with macro sentiment (Finnhub, NewsAPI, AlphaVantage) and single-click bot provisioning. (Tab on Bot Focus — there is no standalone `/stockpicker` page route.) |
| **P&L Reporting** | `/pnl-reporting` | Historical statements, trade logs, fee and commission accounting, and IBKR broker reconciliation reports. |

---

## ⚠️ 5. Essential Operator Golden Rules

1. **Check Environment First**: Always inspect the top-left badge. Never perform actions on `LIVE` mode without explicit operational sign-off.
2. **Observe Firestore Heartbeat**: If any bot tile shows `UNKNOWN` or latency turns red, the bot's background process may have hung or lost its Firestore connection. See [[Incident-Diagnostics-and-FAQ]].
3. **Market Hours Safeguard**: Do not attempt to close or open manual positions when the Market Status indicator reads `CLOSED` or `POST-MARKET`. The API will reject requests with `409 Conflict` (Issue #98).
4. **Fleet brakes are automatic**: at −5% fleet daily loss the restart-proof brake halts new entries for the ET day; the $250k gross cap and the fleet cancel-all switch bound exposure even if a single bot misbehaves. See [[Market-Hours-and-Safeguards]].
5. **Emergency Stop**: If an uncontrolled runaway order loop or unexpected broker disconnect occurs, proceed immediately to [[Emergency-Procedures]] (fleet cancel-all first, then per-symbol flatten).

---
*Next: Review the daily operational checklist in [[Daily-Checklist-and-Runbook]].*
