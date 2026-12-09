# 🌐 Fleet Overview — Bot Selector & Performance Tiles (`/dashboard`, `/bot-focus`)

> [!IMPORTANT]
> **Page identity (corrected Dec 2026 review):** there is **no standalone fleet-grid page**. `/` is intercepted by the login middleware; `/dashboard`, `/bot-focus`, and `/nvda-focus` all serve the **Bot Focus** page (`templates/bot_focus.html` + `static/js/bot_focus.js`). `/bot/{bot_id}` 302-redirects to `/bot-focus?bot={bot_id}`. Fleet-level navigation is the **bot selector dropdown** on that page. The executive KPI-card grid lives on **P&L Reporting** (`templates/index.html` at `/pnl-reporting`) — see [[View-PnL-Reporting]].

---

## 🖥️ Layout & Visual Anatomy

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart TB
    subgraph Top["Top bar — bot selector · status pill · macro state"]
        SEL["🤖 Bot selector (7 enabled bots)<br/>ACTIVE · PAUSED · OFFLINE · DISABLED"]
    end
    subgraph Main["Bot Focus body (per selected bot)"]
        direction LR
        TILES["📊 Performance tiles<br/>Today P&L · Net P&L · Trades · Win Rate<br/>Sharpe · Max Drawdown"]
        CHART["📈 1h line chart<br/>Price + SMA 5/20/200 overlays<br/>50b / 100b / 200b range"]
        POS["📦 Active Position & Orders<br/>Last-25 trade history"]
    end
    subgraph Side["Right column"]
        PARAMS["🎛️ Strategy parameters<br/>incl. Opportunity Entry Quality"]
        LOGS["📜 Logs (All / Info / Warn / Error)"]
        CTRL["🚨 Controls<br/>Enable · Graduate · Reset to Config<br/>Pause All Bots · Fleet emergency"]
    end
    SEL --> TILES --> CHART --> POS
    Main --> Side
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    class SEL cloud
    class TILES,CHART,POS engine
    class PARAMS,LOGS store
    class CTRL danger
```

> **How to read it:** pick a bot in the selector → its performance tiles, 1h chart, positions/orders, parameters, and logs update. There are no per-bot cards with FOCUS/PAUSE buttons; Pause/Restart are fleet-wide (see [[Bot-Control-Protocol]]).

---

## 📊 Core Metric Tiles (Bot Focus) & Executive KPI Cards (P&L Reporting)

The two surfaces show *different* card sets — do not conflate them:

### Bot Focus performance tiles (per selected bot)

| Tile | Computation & Source | Meaning |
|:---|:---|:---|
| 📈 **Today P&L** | Session realized + unrealized for the selected bot | Today's result for this bot. |
| 🏆 **Net P&L** | Cumulative net P&L for the selected bot (net of costs) | Bot's overall result. |
| 🔢 **Trades** | Closed-trade count in scope | Sample size behind the tile. |
| 🎯 **Win Rate** | Winning closed trades ÷ total closed trades | Hit rate (manual entries excluded unless included — see [[View-Performance-Scorecard]]). |
| ⚡ **Sharpe Ratio** | Daily excess returns vs 4.5% annual risk-free (converted daily), ×√252 | Risk-adjusted efficiency; suppressed until ≥20 daily observations. |
| 📉 **Max Drawdown** | Worst peak-to-trough decline in scope | Downside actually realised. |

### Executive KPI grid (P&L Reporting page, `templates/index.html`)

| Card | Sub-values shown |
|:---|:---|
| 💰 **Net Asset Value (NAV)** | NAV growth; starting NAV |
| 🏆 **Net Total P&L** | Realized split; unrealized split |
| 🎯 **Profit Factor & Win Rate** | Profit factor; win rate; total trades |
| 📊 **Alpha vs S&P 500 (SPY)** | Bot return; SPY return |
| ⚡ **Sharpe & Max Drawdown** | Sharpe; drawdown; Sortino |
| 🧾 **Free Cash & Margin** | Free cash; cash buffer; margin utilisation |

> Older wiki revisions invented a six-card "Total Capital / Unrealized / Realized / Net / Win Rate / Fleet Sharpe" strip with example dollar values — **that strip does not exist in the UI**. The tables above are the cards the templates actually render.

---

## 🤖 Bot Selector & Statuses

### Selector statuses (actual `bot_focus.js` states)

| Status | Meaning |
|:---|:---|
| 🟢 **ACTIVE** | Heartbeat fresh (≤300s), bot trading-enabled. |
| ⏸️ **PAUSED** | Manager stopped / `is_trading=false` (market closed, fleet pause, or per-bot disable path). |
| 🔴 **OFFLINE** | Heartbeat age >300s — process/network/Firestore trouble. |
| ⛔ **DISABLED** | Bot disabled via bot control. |

A single offline bot must **not** mark the whole fleet paused (#188).

### Market regimes (coarse: BULL / BEAR / NEUTRAL — there is no VOLATILE regime)

| Regime | Gate (summary) |
|:---|:---|
| 🟢 **BULL** | Price above SMA20/SMA200, SMA5>SMA20, slope deadbands pass, `vol_ok`, confirmation hysteresis |
| 🔴 **BEAR** | Mirror downside conditions (new longs blocked; stops manage exits) |
| 🟡 **NEUTRAL** | Mixed conditions **or** volatility gate fails (`vol_ok` false → BULL/BEAR blocked to NEUTRAL) |

## 📈 Price Chart

Per-symbol **1-hour line chart** (title "Price Chart: SYMBOL 1h") with Price + SMA 5/20/200 datasets and **50b / 100b / 200b** range buttons. There is no 1m/5m candlestick toggle and no execution-marker dataset. See [[View-Bot-Focus]] §1.

## ⚡ Trade History (per bot — "Last 25 trades")

Bot Focus shows the **selected bot's** last 25 trades with columns: SEQ · MODE · SYMBOL · ENTRY $ · ENTRY TIME · EXIT $ · EXIT TIME · STOCK P&L · OPTION P&L · TOTAL P&L · OPTIONS · SIDE · QTY · REASON · ACTIONS. There is no cross-fleet fill tape and no CONFIRMED/FALLBACK/PENDING status column on this page; execution-quality measurement (arrival-mid slippage, #499) lives in [[View-Performance-Scorecard]] and [[View-Audit-Review]], and manual-entry exclusion applies there (P&L statements include all trades).

## 🚨 Fleet Emergency Controls (🆕 #166/#493)

Header emergency controls: **Cancel-All** (checkbox confirmation), **Flatten-All** (typed `FLATTEN ALL`; requires the active halt, else `409`), and **Clear** (typed `CLEAR`), backed by `GET /api/bot-control/fleet/status`. The kill-switch ledger is restart-proof and bots ack on heartbeat (~5s). Reach for it before per-symbol flattening when the *fleet* is the problem — see [[Emergency-Procedures]].

## ⚙️ Backend Data Pipeline & Polling

- **Template**: `templates/bot_focus.html` · **JS**: `static/js/bot_focus.js` (shared helpers in `utils.js`; polling constants fixed in `static/js/config.js` — overview 15s, tables/logs 30s, charts 60s; there is no header refresh dropdown on this page)
- **Backend routes**: `GET /api/bot-overview`, `GET /api/bot-status/{symbol}`, `GET /api/historical-bars/{symbol}?bars=200`, `GET /api/logs`, `GET /api/bot-metrics/{bot_id}`
- **Firestore sources**: `bot_overview`, `bot_status`, `historical_bars`, `trades`, `bot_logs`
- **DOM updates**: `utils.js` compares `textContent` before writing; `bot_focus.js` guards whole panes (tbody/logs) with `dataset.lastContent` — see [[Architecture-Deep-Dive]] §3

---
*Next: Explore in-depth symbol telemetry in [[View-Bot-Focus]].*
