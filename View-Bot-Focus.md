# 🔍 Bot Focus & Real-Time Telemetry (`/bot-focus`)

The **Bot Focus** view (`/bot-focus` or `/bot/{bot_id}`) provides single-symbol telemetry, real-time technical candlestick charting, bucket allocation status, option overlay tracking, and direct bot control.

---

## 🖥️ Layout & Visual Anatomy

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart TB
    subgraph Header["🔍 Header — symbol selector · status · price · regime · buckets · unrealized P&L"]
        H["NVDA · IWM · MSFT · CAT · QQQ · AFRM · INSW&nbsp;&nbsp;|&nbsp;&nbsp;🔴 RUNNING"]
    end
    subgraph Main["Main panel"]
        Chart["📊 Candlestick chart (1m / 5m)<br/>SMA 5 · SMA 20 · SMA 200 overlays<br/>▲ buy fills &nbsp; ▼ exits — hover for order id"]
        Buckets["📦 Bucket position matrix<br/>Group · ID · Size · Avg cost · P&L · Stop · Target · Close"]
        CC["🛡️ Covered-call overlay<br/>contract · strike · premium · mark confidence"]
    end
    subgraph Side["Control column"]
        Ctrl["🎛️ Bot control drawer<br/>Pause · Restart · Switch profile<br/>🚨 Emergency flatten"]
        Log["📜 Live log console<br/>severity filters · search · auto-scroll"]
        Opp["🎯 Opportunity panel (🆕)<br/>mode · 4 Base thresholds · quality band"]
        Sentinel["🛡️ Sentinel advisory (🆕)<br/>Tier-2 decision banner when pending"]
    end
    Header --> Chart
    Chart --> Buckets --> CC
    Main -.-> Side
    classDef input fill:#1c2a3a,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef ok fill:#12291c,stroke:#3fb68b,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    classDef neutral fill:#21262d,stroke:#8b949e,color:#e6edf3
    class Chart,Buckets,CC engine
    class Ctrl,Log danger
    class Opp,Sentinel warn
    class H cloud
```
> **How to read it:** chart + buckets + covered calls drive the left ~⅔; controls, logs, opportunity quality, and sentinel decisions live in the right column. The sections below describe each region.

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
