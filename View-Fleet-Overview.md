# 🌐 Fleet Overview & Multi-Bot Portfolio (`/`)

The **Fleet Overview** (`/` or `/dashboard`) is the executive control panel of the TradingBot platform. It aggregates telemetry across all active algorithmic trading bots into a single unified view.

---

## 🖥️ Layout & Visual Anatomy

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart TB
    subgraph KPIs["📊 Fleet KPI strip"]
        K1["💰 Total Capital"] ~~~ K2["📈 Unrealized P&L"] ~~~ K3["✅ Realized P&L"] ~~~ K4["🏆 Net P&L"] ~~~ K5["🎯 Win Rate"] ~~~ K6["⚡ Sharpe"]
    end
    subgraph Grid["🤖 Symbol fleet grid — one card per bot"]
        C1["NVDA 🟢 RUNNING<br/>$146.50 +2.1% · BULL<br/>██░░░ 2/5 buckets · +$650"] ~~~ C2["IWM 🟢 RUNNING<br/>$224.10 −0.4% · NEUTRAL<br/>█░░░░ 1/5 · −$40"] ~~~ C3["MSFT 🟢 RUNNING<br/>$428.80 +0.8% · BULL<br/>███░░ 3/5 · +$380"]
    end
    subgraph Bottom["Fleet telemetry"]
        Curve["📈 Intraday equity curve (1m aggregation)"]
        Fills["⚡ Recent fleet fills — last 25<br/>time · symbol · side · qty · fill · signal · slippage · status"]
    end
    KPIs --> Grid --> Bottom
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef ok fill:#12291c,stroke:#3fb68b,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    classDef neutral fill:#21262d,stroke:#8b949e,color:#e6edf3
    class K1,K2,K3,K4,K5,K6 cloud
    class C1,C2,C3 engine
    class Curve,Fills store
```
> **How to read it:** KPI strip (capital & P&L) → per-symbol cards (status, regime, bucket allocation, P&L) → equity curve and the cross-fleet fill tape. Fleet emergency controls (🆕) sit in the header area — see below.

---

## 📊 Core Metric Cards

The top dashboard row presents instantaneous capital and execution statistics:

| Card | Computation & Source | Meaning |
|:---|:---|:---|
| **Total Capital** | Sum of allocated capital across active bot instances | Total equity committed to algorithmic strategies. |
| **Unrealized P&L** | Mark-to-market difference between open fill prices and live IBKR tick prices | Paper profit or loss on current floating positions. |
| **Realized P&L** | Cumulative closed trade P&L for the current session (includes option premium) | Locked-in profits or losses realized today. |
| **Net P&L** | $\text{Unrealized P&L} + \text{Realized P&L} - \text{Estimated Commissions}$ | True net session performance. |
| **Win Rate** | $\frac{\text{Winning Closed Trades}}{\text{Total Closed Trades}} \times 100$ | Strategy hit rate across the fleet. |
| **Fleet Sharpe** | Annualized excess return divided by portfolio standard deviation | Risk-adjusted efficiency of the combined portfolio. |

---

## 🤖 Symbol Fleet Grid

Each bot in the fleet is represented by a responsive card updating in real time:

### Card Elements:
1. **Header & Status Indicator**:
   - Bot Identifier (e.g. `NVDA-SMA5-200`). The fleet is the 7 enabled bots in `tradingbot-config/bots.json` (IWM, NVDA, MSFT, CAT, QQQ, AFRM, INSW) — all paper profile.
   - Status Badge: `RUNNING` (active loop), `STOPPED` (inactive), `UNKNOWN` (heartbeat timeout). A single offline bot must **not** mark the whole fleet paused (#188): fleet-level pause state is derived only from bots that actually report it.
2. **Current Market Regimes**:
   - **`BULL` (Green)**: Fast SMA > Medium SMA > Trend SMA. Long entries active.
   - **`NEUTRAL` (Yellow)**: Mixed indicators. Limited entries if neutral trading is enabled in `bots.json`.
   - **`BEAR` (Red)**: Downward trend. New long entries blocked; trailing stop protection active.
   - **`VOLATILE` (Purple)**: ATR or standard deviation threshold exceeded. Order size scaled down.
3. **Bucket Allocation Bar**:
   - Visual progress bar showing deployed capital tranches (e.g. `██░░░ 2/5 buckets deployed`).
4. **Action Buttons**:
   - **`FOCUS`**: Navigates directly to the symbol's dedicated [[View-Bot-Focus]] view.
   - **`PAUSE`**: Immediately sends a pause RPC command to suspend new entries for this bot.

---

## 📈 Fleet Intraday Equity Curve

- Displays the cumulative fleet P&L trajectory throughout the active trading day.
- Rendered using responsive canvas charting.
- Re-calculated at every polling tick by summing individual bot P&L snapshots.

---

## ⚡ Recent Fleet Fills Table

- Displays the last 25 orders executed across the entire fleet.
- **Key Columns**:
  - `Time`: Execution timestamp (EST).
  - `Symbol`: Ticker.
  - `Side`: `BUY` / `SELL` (or `BOT_CALL` / `SLD_CALL` for option overlays).
  - `Qty`: Number of shares or option contracts.
  - `Fill Price`: Actual price reported by IBKR execution report.
  - `Signal Price`: Price at which the bot algorithm generated the signal.
  - `Slippage`: Benchmarked from the **arrival mid** (#499-faithful execution metrics; requires arrival quotes — unmeasured cells stay unmeasured, never faked as zero).
  - Manual dashboard entries are excluded from fleet statistics (win rate, P&L pillars) unless explicitly included.
  - `Status`: `CONFIRMED` (verified against broker), `FALLBACK` (signal price used), `PENDING`.

---

## 🚨 Fleet Emergency Bar (🆕 #166/#493)

The overview carries compact fleet emergency controls: **Cancel-All** (typed confirmation), **Flatten-All** (requires the active halt, else `409`), and **Clear**, backed by `GET /api/bot-control/fleet/status`. The kill-switch ledger is restart-proof and bots ack on heartbeat (~5s). Reach for it before per-symbol flattening when the *fleet* is the problem — see [[Emergency-Procedures]].

## ⚙️ Backend Data Pipeline & Polling

- **Template**: `templates/index.html`
- **JavaScript Engine**: `static/js/dashboard.js`
- **Backend Route**: `GET /api/bot-overview`
- **Firestore Source**: `bot_overview` collection
- **Update Frequency**: Default 15 seconds (configurable via the header dropdown)
- **DOM Optimization**: Updates use diffing on `dataset.lastContent` to avoid unnecessary repaints.

---
*Next: Explore in-depth symbol telemetry in [[View-Bot-Focus]].*
