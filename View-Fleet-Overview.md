# 🌐 Fleet Overview & Multi-Bot Portfolio (`/`)

The **Fleet Overview** (`/` or `/dashboard`) is the executive control panel of the TradingBot platform. It aggregates telemetry across all active algorithmic trading bots into a single unified view.

---

## 🖥️ Layout & Visual Anatomy

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│  TOTAL CAPITAL     UNREALIZED P&L     REALIZED P&L       NET P&L       WIN RATE   SHARPE│
│  $125,450.00       +$1,240.50 (▲)     +$680.00 (▲)     +$1,920.50       68.4%      2.14 │
└────────────────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐
│ NVDA-SMA5-200  RUNNING │  │ IWM-SMA5-200   RUNNING │  │ MSFT-SMA5-200  RUNNING │
│ $146.50  +2.1%  [BULL] │  │ $224.10  -0.4% [NEUTR] │  │ $428.80  +0.8%  [BULL] │
│ Allocation: ██░░░ 2/5  │  │ Allocation: █░░░░ 1/5  │  │ Allocation: ███░░ 3/5  │
│ Unr P&L:      +$650.00 │  │ Unr P&L:       -$40.00 │  │ Unr P&L:      +$380.00 │
│ [ FOCUS ]    [ PAUSE ] │  │ [ FOCUS ]    [ PAUSE ] │  │ [ FOCUS ]    [ PAUSE ] │
└────────────────────────┘  └────────────────────────┘  └────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────────────────┐
│ 📈 FLEET INTRADAY EQUITY CURVE & P&L PROGRESSION (1-MIN AGGREGATION)                   │
│ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ │
└────────────────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────────────────┐
│ ⚡ RECENT FLEET FILLS & EXECUTIONS (LAST 25 TRADES ACROSS ALL BOTS)                    │
│ Time       Symbol   Side   Qty   Fill Price   Signal Price   Slippage   Status         │
│ 10:14:02   NVDA     BUY    10    $146.48      $146.45        +$0.03     CONFIRMED      │
│ 10:11:15   IWM      SELL   25    $224.20      $224.20         $0.00     CONFIRMED      │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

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
