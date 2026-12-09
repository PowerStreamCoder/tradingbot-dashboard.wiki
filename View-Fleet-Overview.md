# 🌐 Fleet Overview & Multi-Bot Portfolio (`/`)

The **Fleet Overview** (`/` or `/dashboard`) is the executive control panel of the TradingBot platform. It aggregates telemetry across all active algorithmic trading bots into a single unified view.

---

## 🖥️ Layout & Visual Anatomy

### 📊 Fleet KPI strip

| 💰 Total Capital | 📈 Unrealized P&L | ✅ Realized P&L |
|:--:|--:|--:|
| **$125,450.00** | **+$1,240.50** ▲ | **+$680.00** ▲ |
| 🏆 **Net P&L** | 🎯 **Win Rate** | ⚡ **Fleet Sharpe** |
| **+$1,920.50** | **68.4%** | **2.14** |

> Values above are an illustrative reading of the six cards; definitions and formulas are in **Core Metric Cards** below.

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart TB
    subgraph Grid["🤖 Symbol fleet grid — one card per bot (7 enabled)"]
        direction LR
        C1["NVDA 🟢 RUNNING<br/>$146.50 +2.1% · BULL<br/>██░░░ 2/5 · +$650"]
        C2["IWM 🟢 RUNNING<br/>$224.10 −0.4% · NEUTRAL<br/>█░░░░ 1/5 · −$40"]
        C3["MSFT 🟢 RUNNING<br/>$428.80 +0.8% · BULL<br/>███░░ 3/5 · +$380"]
        C4["CAT 🟢 RUNNING<br/>$412.30 +0.3% · BULL<br/>██░░░ 2/5 · +$210"]
    end
    subgraph Grid2["🤖 Fleet grid — continued + 🚨 emergency controls"]
        direction LR
        C5["QQQ 🟢 RUNNING<br/>$612.75 +1.2% · BULL<br/>██░░░ 2/5 · +$340"]
        C6["AFRM 🟡 STOPPED<br/>$64.20 −1.1% · BEAR<br/>░░░░░ 0/5 · $0"]
        C7["INSW 🟢 RUNNING<br/>$58.90 +0.6% · NEUTRAL<br/>█░░░░ 1/5 · +$85"]
        EM["🚨 Fleet emergency<br/>Cancel-all · Flatten-all · Clear"]
    end
    subgraph Bottom["Fleet telemetry"]
        direction LR
        Curve["📈 Intraday equity curve<br/>(1m aggregation)"]
        Fills["⚡ Recent fleet fills — last 25<br/>time · symbol · side · qty<br/>fill · signal · slippage · status"]
    end
    Grid --> Grid2 --> Bottom
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    class C1,C2,C3,C4,C5,C7 engine
    class C6 warn
    class EM danger
    class Curve,Fills store
```

> **How to read it:** KPI strip (above) → per-symbol cards (status, regime, bucket allocation, P&L) → equity curve and the cross-fleet fill tape. Fleet emergency controls (🆕) sit in the header area — see below. Card readings are illustrative; live values come from `GET /api/bot-overview`.

---

## 📊 Core Metric Cards

The top dashboard row presents instantaneous capital and execution statistics:

| Card | Computation & Source | Meaning | Example reading |
|:---|:---|:---|--:|
| 💰 **Total Capital** | Sum of allocated capital across active bot instances (resolved from `bot_overview` + bot params) | Total equity committed to algorithmic strategies. | $125,450.00 |
| 📈 **Unrealized P&L** | Mark-to-market: open fills vs live IBKR tick prices | Paper profit or loss on current floating positions. | +$1,240.50 ▲ |
| ✅ **Realized P&L** | Cumulative closed-trade P&L for the current session (includes option premium) | Locked-in profits or losses realized today. | +$680.00 ▲ |
| 🏆 **Net P&L** | `Unrealized P&L + Realized P&L − Estimated Commissions` | True net session performance. | **+$1,920.50** |
| 🎯 **Win Rate** | `Winning Closed Trades ÷ Total Closed Trades × 100` | Strategy hit rate across the fleet. | 68.4% |
| ⚡ **Fleet Sharpe** | `(Fleet return − risk-free rate) ÷ portfolio σ × √252` — see [[View-Performance-Scorecard]] | Risk-adjusted efficiency of the combined portfolio. | 2.14 |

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
