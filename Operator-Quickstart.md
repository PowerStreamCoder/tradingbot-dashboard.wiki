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

```
       ┌──────────────────────────────────────────────┐
       │             ACCESS CODE REQUIRED             │
       │                                              │
       │   Enter Today's Access Code: [  ______  ]    │
       │                                              │
       │                [ UNLOCK ]                    │
       └──────────────────────────────────────────────┘
```

### Access Code Algorithms
There are two valid ways to authenticate:
1. **Daily Rolling Access Code (Default)**:
   - Computed dynamically using the current calendar date in UTC/US Eastern.
   - Format: `ddmmyy`
   - *Example*: For November 19, 2026, the access code is `191126`.
2. **Master Access Secret (Override)**:
   - Configured in GCP Secret Manager as `DASHBOARD_ACCESS_SECRET`.
   - Used for automated testing, API clients, and permanent operator workstations.

Once authenticated, a secure HTTP cookie (`session_id`) is stored in your browser session for 24 hours.

---

## 🧭 3. Standardized Header UX & Telemetry Pills

Every view across the dashboard features a unified, real-time status header:

```
[ FLEET OVERVIEW ] [ BOT FOCUS ] [ PERFORMANCE ] [ GOVERNANCE ] [ LEARNING ] [ STOCKPICKER ]
  ● PAPER TRADING    ● MARKET OPEN (RTH)    ⚡ LATENCY: 240ms    🕒 UPDATED: 10:15:32 EST    [ ⟳ 15s ▾ ]
```

### Key Header Indicators

| Indicator | Status States | Meaning & Action |
|:---|:---|:---|
| **Environment Badge** | `PAPER` (Cyan) <br/> `LIVE` (Red / Pulsing) | Indicates whether active bots are trading paper test accounts or executing real capital. **Always verify before sending manual commands.** |
| **Market Status** | `PRE-MARKET` (Blue)<br/>`MARKET OPEN` (Green)<br/>`POST-MARKET` (Orange)<br/>`CLOSED` (Gray) | Evaluated against US Regular Trading Hours (RTH: 09:30–16:00 EST) and NYSE/NASDAQ holidays. Manual orders submitted outside market hours return `409 Conflict`. |
| **Heartbeat & Latency** | `LATENCY: <2s` (Green)<br/>`LATENCY: 2-5s` (Yellow)<br/>`STALE / DISCONNECTED` (Red) | Round-trip query latency to Google Firestore. If red (>5s), telemetry may be lagging; verify VM network connectivity. |
| **Auto-Refresh Dropdown** | `5s`, `15s`, `30s`, `60s`, `PAUSED` | Allows operator to tune polling cadence. Default is `15s` for overview, `30s` for tables/logs, and `60s` for charts. |

---

## 📊 4. Primary Dashboard Views

| Tab Name | URL Path | What It Is Used For |
|:---|:---|:---|
| **Fleet Overview** | `/` or `/dashboard` | High-level portfolio summary, multi-bot grid, aggregate unrealized/realized P&L, fleet capital utilization. |
| **Bot Focus** | `/bot-focus` or `/bot/{id}` | Deep-dive telemetry for a single symbol (e.g. `NVDA`, `IWM`). Live candlestick chart with SMA overlays, bucket allocations, option overlays, and log console. |
| **Performance** | `/performance` | Institutional performance scorecard: Sharpe, Sortino, Calmar, SEC Rule 605/606 execution benchmarking, slippage, and Fama-French beta. |
| **Governance** | `/governance-review` | Audit trail of closed-loop adaptive changes (`applied_changes`), exit diff proposals, and verification of ±35% parameter drift limits. |
| **Learning** | `/learning-review` | Review queue for nightly machine learning candidates, regime transition matrices, and trade cluster findings. |
| **StockPicker** | `/stockpicker` | Daily top-5 multi-symbol scanner with macro sentiment (Finnhub, NewsAPI, AlphaVantage) and single-click bot provisioning. |
| **P&L Reporting** | `/pnl-reporting` | Historical statements, trade logs, fee and commission accounting, and IBKR broker reconciliation reports. |

---

## ⚠️ 5. Essential Operator Golden Rules

1. **Check Environment First**: Always inspect the top-left badge. Never perform actions on `LIVE` mode without explicit operational sign-off.
2. **Observe Firestore Heartbeat**: If any bot tile shows `UNKNOWN` or latency turns red, the bot's background process may have hung or lost its Firestore connection. See [[Incident-Diagnostics-and-FAQ]].
3. **Market Hours Safeguard**: Do not attempt to close or open manual positions when the Market Status indicator reads `CLOSED` or `POST-MARKET`. The API will reject requests with `409 Conflict` (Issue #98).
4. **Emergency Stop**: If an uncontrolled runaway order loop or unexpected broker disconnect occurs, proceed immediately to [[Emergency-Procedures]].

---
*Next: Review the daily operational checklist in [[Daily-Checklist-and-Runbook]].*
