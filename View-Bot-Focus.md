# 🔍 Bot Focus & Real-Time Telemetry (`/bot-focus`)

The **Bot Focus** view (`/bot-focus` or `/bot/{bot_id}`) provides single-symbol telemetry, real-time technical candlestick charting, bucket allocation status, option overlay tracking, and direct bot control.

---

## 🖥️ Layout & Visual Anatomy

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ SYMBOL SELECTOR: [ NVDA ][ IWM ][ MSFT ][ CAT ][ QQQ ][ AFRM ][ INSW ]  STATUS: RUNNING ● │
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
- **`Stop Loss`**: Trailing stop level dynamically updated by the **11-level exit cascade** (`overnight_gap → emergency → stop_loss → atr_stop → peak_giveback_shield → trailing_stop → regime_flip → sma_slope → profit_target → max_hold → hold`). The trailing stop is clamped at the entry price once the break-even lock engages, and every exit quantity is clamped against the bucket's *remaining* quantity — a displayed stop that looks "loose" after a partial scale-out is correct bookkeeping, not drift.
- **`Target`**: Algorithmic profit-taking target.
- **`Close Button`**: Allows the operator to liquidate an individual bucket prematurely.
  - *Safety Guard*: Scoped `(bucket_group, bucket_id)` pairs are strictly required by the API to prevent accidental liquidation of opposing buckets (Issue #65).
  - *Market Hours Guard*: Rejects manual liquidation with `409 Conflict` outside regular market hours (Issue #98).

---

## 🛡️ 3. Covered Call Overlay (runtime-derived)

CC eligibility is decided **at runtime** from live indicators and position quality (D7 #503) — there is no regime allow-list and no operator delta/roll knobs (the whole legacy CC knob family is rejected as stale config). What the tile shows now:

- **Active Contract**: strike/expiration chosen by the regime×mode posture matrix (INCOME: 14d tenor; TOTAL_RETURN: 7d; offsets clamped 1–8%, premium 0.20–1.50%).
- **Mark provenance → P&L confidence**: every option mark carries a basis (`BROKER_MID`, `STALE_BROKER_MID`, `BLACK_SCHOLES`, `INTRINSIC_FALLBACK`, `UNAVAILABLE`); the tile renders confidence `LIVE | STALE | MODEL | UNMARKED` (stale after 300s). A `MODEL`/`UNMARKED` P&L is an estimate — do not flatten on it without checking the chain.
- **Premium Captured / Mark-to-Market P&L**: as before, but read through the confidence above.
- **Posture**: default is hold-to-expiry with no defensive roll (roll seam is dormant `NO_ROLL`); protective collars (#532) and PMCC spreads (#534) are default-off and **paper-only**. The `VOLATILITY_LOCKOUT` sentinel action blocks *new* calls when active.
- **Suitability is always on**: calls are skipped on extreme ATR%, thin IV/HV, etc. — a missing call is usually the screen working, not a bug.

---

## 📜 4. Real-Time Log Console

- Streams live logs from Firestore (`bot_logs` collection) specific to the selected `botId`.
- **Severity Filters**: Filter by `ALL`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL`.
- **Search Bar**: Real-time regex and string matching to trace specific order IDs or signal triggers.
- **Auto-Scroll Toggle**: Automatically pins the terminal to the latest line unless the user scrolls up.

---

## 🎯 5. Opportunity & Entry-Quality Panel (🆕 #528/#202)

Below the bucket matrix, the panel shows the bot's `opportunity_mode` and the four live `Base *` thresholds fed by `AdaptiveEntryAgent` (`min_confidence`, `rvol_floor`, `adx_soft_floor`, `breakout_atr_mult`) plus the latest `entry_quality_band` (relaxed/base/strict). Remember: the engine is **shadow-only** — this panel is measurement. There is no MTF veto to inspect anymore; entries are gated by Regime + the 0.60× RVOL floor, and blocks attribute as `rvol_too_low` / `regime_mismatch` in `/api/entry-decisions`. (CAT/IWM "paper labels" additionally require the VM env opt-in; the code default is off.)

## 🛡️ 6. Thesis Sentinel Advisory (🆕 #214)

If the 08:30 ET sentinel audit raised a Tier-2 advisory for this bot, a banner shows the pending action (`THESIS_INVALIDATION_EXIT` / `EARLY_CALL_HARVEST`) with positions in scope. Decide here: `accept_exit` / `harvest_now` / `dismiss` (reason required) — session-authenticated only, `409` if superseded. Accepting returns follow-up `close-position` steps; **nothing auto-executes**. Tier-1 (`TIGHTEN_STOPS`) and `VOLATILITY_LOCKOUT` apply automatically and are visible as tightened stops / blocked new calls.

## 🎛️ 7. Bot Control Drawer

Allows authorized operators to send remote control instructions to the VM runtime:
- **`Pause / Resume`**: Suspends signal generation without altering stops.
- **`Restart Bot`**: Restarts the systemd unit on the VM.
- **`Switch Profile`**: Switches configuration between `paper.json` and `live.json`.
- **`🚨 Emergency Flatten & Demote`**: Liquidates all equity and option positions at market price and drops the bot to paper mode. See [[Emergency-Procedures]].
- **Fleet controls** (compact emergency bar, #166): `FLATTEN ALL` (requires an active cancel-all halt) and `CLEAR` — see [[Bot-Control-Protocol]] §6.

---
*Next: Learn how quantitative execution quality is measured in [[View-Performance-Scorecard]].*
