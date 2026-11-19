# 🔍 Bot Focus & Real-Time Telemetry (`/bot-focus`)

The **Bot Focus** view (`/bot-focus` or `/bot/{bot_id}`) provides single-symbol telemetry, real-time technical candlestick charting, bucket allocation status, option overlay tracking, and direct bot control.

---

## 🖥️ Layout & Visual Anatomy

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ SYMBOL SELECTOR: [ NVDA ]  [ IWM ]  [ MSFT ]  [ CAT ]  [ QQQ ]       STATUS: RUNNING ● │
│ Price: $146.50 (+2.14%)    Regime: BULL     Buckets Active: 2/5     Unr P&L: +$650.00  │
└────────────────────────────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────┐ ┌──────────────────────────────┐
│ 📊 INTERACTIVE CANDLESTICK CHART (1M / 5M)             │ │ 🎛️ BOT CONTROL DRAWER        │
│ [ 1m ] [ 5m ]   Overlays: [x] SMA5  [x] SMA20 [x]SMA200│ │                              │
│                                                       │ │ State: RUNNING (PID: 14820)  │
│      ┌──┐                ┌──┐                         │ │ Profile: LIVE_TRADING        │
│      │  │ ┌──┐           │  │ ▲ BUY FILL ($145.20)     │ │                              │
│  ┌──┐│  │ │  │ ┌──┐ ┌──┐ │  │                          │ │ [ PAUSE BOT ] [ RESTART ]   │
│  │  ││  │ │  │ │  │ │  │ │  │                          │ │ [ SWITCH PROFILE ]           │
│  └──┘└──┘ └──┘ └──┘ └──┘ └──┘                          │ │                              │
│  SMA 5: $146.20   SMA 20: $145.40   SMA 200: $142.10  │ │ [🚨 EMERGENCY FLATTEN]       │
└───────────────────────────────────────────────────────┘ └──────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────────────────┐
│ 📦 BUCKET POSITION MATRIX                                                              │
│ Group   ID   Size   Avg Cost   Current   Unr P&L     Stop Loss   Target     Action     │
│ UPWARD  #1   10 sh  $144.50    $146.50   +$20.00     $143.00     $152.00    [ CLOSE ]  │
│ UPWARD  #2   15 sh  $145.20    $146.50   +$19.50     $144.10     $154.00    [ CLOSE ]  │
│ DOWN    --   0 sh   --         --        --          --          --         --         │
└────────────────────────────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────┐ ┌──────────────────────────────┐
│ 🛡️ COVERED CALL OPTION OVERLAY                        │ │ 📜 LIVE LOG STREAM CONSOLE   │
│ Contract: NVDA 261127C00155000 (Exp: 27 Nov)          │ │ [INFO] 10:14:02 Signal SMA5  │
│ Strike: $155.00   Delta: 0.24   Premium: $2.45        │ │ [INFO] 10:14:03 Order filled │
│ Covered: 25 / 100 shares required                     │ │ [WARN] 10:14:05 Spread wide  │
└───────────────────────────────────────────────────────┘ └──────────────────────────────┘
```

---

## 📈 1. Interactive Technical Candlestick Chart

- **Timeframe Selector**: Toggle between **1-Minute** (rapid scalping execution) and **5-Minute** (trend context) bars.
- **Moving Average Indicators**:
  - **Fast SMA (5)**: Immediate price momentum indicator.
  - **Medium SMA (20)**: Short-term trend baseline.
  - **Trend SMA (200)**: Macro trend filter and regime determining line.
- **Execution Markers**:
  - Green upward arrows indicate historical buy executions.
  - Red downward arrows indicate profit takes or stop-loss exits.
  - Hovering over any marker reveals the order ID, fill price, and fill timestamp.

> [!TIP]
> **Chart Rendering Technical Rule:**  
> The SMA indicators are calculated dynamically. If you observe rendering gaps, verify that the SMA array length matches the candlestick dataset length exactly.

---

## 📦 2. Bucket Position Matrix

The trading system partitions position allocation into independent **Buckets** rather than entering a single monolithic position:

### Bucket Attributes:
- **`Group`**: Directional orientation (`UPWARD` trend bucket or `DOWNWARD` hedge bucket).
- **`Bucket ID`**: Sequential identifier (e.g. `#1`, `#2`).
- **`Size`**: Quantity of shares allocated to this specific tranche.
- **`Avg Cost`**: Execution fill price for this tranche.
- **`Stop Loss`**: Trailing stop level dynamically updated by the 10-level exit cascade.
- **`Target`**: Algorithmic profit-taking target.
- **`Close Button`**: Allows the operator to liquidate an individual bucket prematurely.
  - *Safety Guard*: Scoped `(bucket_group, bucket_id)` pairs are strictly required by the API to prevent accidental liquidation of opposing buckets (Issue #65).
  - *Market Hours Guard*: Rejects manual liquidation with `409 Conflict` outside regular market hours (Issue #98).

---

## 🛡️ 3. Dual-Mode Covered Call Overlay

When stock positions reach sufficient size (or cross threshold tranches), the **Dual-Mode Covered Call Engine** systematically writes short call options to capture volatility risk premium:
- **Active Contract**: Strike price and expiration date.
- **Option Delta ($\Delta$)**: Monitored between $0.20$ and $0.30$ to balance premium collection against upside forfeiture.
- **Premium Captured**: Initial cash credit received upon call sale.
- **Mark-to-Market P&L**: Current unrealized profit/loss on the option contract.
- **Roll / Assignment Status**: Signals if the call contract is entering the assignment danger zone.

---

## 📜 4. Real-Time Log Console

- Streams live logs from Firestore (`bot_logs` collection) specific to the selected `botId`.
- **Severity Filters**: Filter by `ALL`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL`.
- **Search Bar**: Real-time regex and string matching to trace specific order IDs or signal triggers.
- **Auto-Scroll Toggle**: Automatically pins the terminal to the latest line unless the user scrolls up.

---

## 🎛️ 5. Bot Control Drawer

Allows authorized operators to send remote control instructions to the VM runtime:
- **`Pause / Resume`**: Suspends signal generation without altering stops.
- **`Restart Bot`**: Restarts the systemd unit on the VM.
- **`Switch Profile`**: Switches configuration between `paper.json` and `live.json`.
- **`🚨 Emergency Flatten & Demote`**: Liquidates all equity and option positions at market price and drops the bot to paper mode. See [[Emergency-Procedures]].

---
*Next: Learn how quantitative execution quality is measured in [[View-Performance-Scorecard]].*
