# 🔍 Bot Focus & Real-Time Telemetry (`/bot-focus`)

The **Bot Focus** view (`/bot-focus`, aliases `/dashboard` `/nvda-focus`, legacy `/bot/{bot_id}` → redirect) provides single-symbol telemetry, a 1-hour line price chart with SMA overlays, active positions/orders, option overlay tracking, and bot controls.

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

## 📈 1. Price Chart (1-hour line — corrected)

The chart is a **1-hour line chart** ("Price Chart: SYMBOL 1h"), *not* candlesticks:

- **Range selector**: **50b / 100b / 200b** (last N hourly bars; 100b default). There is no 1m/5m toggle.
- **Datasets**: Price, SMA 5, SMA 20, SMA 200 — each SMA is a toggleable indicator pill showing its current value.
- **No execution markers**: there is no buy/exit arrow dataset and no order-id hover. Fills live in the trade-history table (§2).

> [!TIP]
> **Chart Rendering Technical Rule:**
> SMA arrays must match the price dataset length exactly (pad with `null` values) or Chart.js throws index errors / lines shift.

## 📦 2. Active Position & Orders (engine buckets beneath)

The engine partitions allocation into independent **Buckets** (upward/downward tranches, each with its own entry, stop, and remaining quantity), but the Bot Focus table rendered is **"Active Position & Orders"** with columns:

`SELECT · SYMBOL · POSITION · UNREALIZED P&L · STOP LOSS · PROFIT TARGET · COVERED CALL · STRATEGY`

Below/right of it, per-bot **Last 25 trades** shows SEQ · MODE · SYMBOL · ENTRY $ · ENTRY TIME · EXIT $ · EXIT TIME · STOCK P&L · OPTION P&L · TOTAL P&L · OPTIONS · SIDE · QTY · REASON · ACTIONS.

- **`Stop Loss`**: trailing stop from the **11-level exit cascade** (`overnight_gap → emergency → stop_loss → atr_stop → peak_giveback_shield → trailing_stop → regime_flip → sma_slope → profit_target → max_hold → hold`). The trailing stop is clamped at the entry price once the break-even lock engages (`trailing_stop.py` break-even clamp) — and, separately, every exit *quantity* is clamped to the bucket's remaining quantity in the exit handler. A displayed stop that looks "loose" after a partial scale-out is correct bookkeeping, not drift.
- **`Close` (per bucket)**: scoped `(bucket_group, bucket_id)` is strictly required by `POST /api/close-position` (Issue #65), and manual liquidation rejects with `409 Conflict` outside market hours (Issue #98). See [[Market-Hours-and-Safeguards]].

## 🛡️ 3. Covered Call Overlay (runtime-derived)

CC eligibility is decided **at runtime** from live indicators and position quality (D7 #503) — there is no regime allow-list and no operator delta/roll knobs (the whole legacy CC knob family is rejected as stale config). What the tile shows now:

- **Active Contract**: strike/expiration chosen by the regime×mode posture matrix — **1-DTE tenor fleet-wide since 2026-12-12** (IV-surface tenor recommendations are overridden by the 1-DTE clamp; surface sampling unchanged); offsets clamped 0.1–8%, premium 0.05–1.50%.
- **Mark provenance → P&L confidence**: every option mark carries a basis (`BROKER_MID`, `STALE_BROKER_MID`, `BLACK_SCHOLES`, `INTRINSIC_FALLBACK`, `UNAVAILABLE`); the tile renders confidence `LIVE | STALE | MODEL | UNMARKED` (stale after 300s). A `MODEL`/`UNMARKED` P&L is an estimate — do not flatten on it without checking the chain.
- **Premium Captured / Mark-to-Market P&L**: as before, but read through the confidence above.
- **Posture**: default is hold-to-expiry/assignment with **no buy-to-close on ordinary stock exits — exits defer to call expiry** (risk exits / negative combined profit still BTC + sell) and no defensive roll (roll seam is dormant `NO_ROLL`); protective collars (#532) and PMCC spreads (#534) are **disabled pending IBKR Level 2/3 options permission** (bots PR #820 — account holds Level 1 only). The `VOLATILITY_LOCKOUT` sentinel action blocks *new* calls when active.
- **Tile/table P&L fix (21 Dec 2026, PR #246/#248):** tile/table now display the bot's combined `unrealizedPnL` directly (no JS `coveredCallGain` double-count), aggregate weighted-avg entry and total P&L across all active buckets, null-guard option MTM (`!= null`), and require `optionCurrentValue > 0` to avoid colliding with the `0` unmarked sentinel.
- **Suitability is always on**: calls are skipped on extreme ATR%, thin IV/HV, etc. — a missing call is usually the screen working, not a bug.

---

## 📜 4. Real-Time Log Console

- Streams live logs from Firestore (`bot_logs`) for the selected bot.
- **Severity filters**: **All / Info / Warn / Error** only. There is **no** search bar and **no** auto-scroll toggle in the current Bot Focus UI (older wiki revisions claimed both — they do not exist).

## 🎯 5. Opportunity & Entry-Quality Panel (🆕 #528/#202)

In **Strategy Parameters → Opportunity Entry Quality**, the card shows the bot's `opportunity_mode` and the base/relaxed/strict thresholds fed by `AdaptiveEntryAgent` (`min_confidence`, `rvol_floor`, `adx_soft_floor`, `breakout_atr_mult`). The latest `entry_quality_band` (relaxed/base/strict) is telemetry on opportunity candidates/entry decisions, **not** rendered on this card. Since **22 Dec 2026 (bots#528, PR #829)**, `opportunity_mode=live` runs **unrestricted** on all 6 canaries (AFRM, CAT, INSW, IWM, MSFT, NVDA; QQQ stays off) with calibration artifact `opp-cal-v1-37d05b94`, sharing the pending-entry/position lock and re-entry suppression with legacy SMA. There is no MTF veto to inspect anymore; legacy entries are gated by Regime + the 0.60× RVOL floor, and blocks attribute as `rvol_too_low` / `regime_mismatch` in `/api/entry-decisions`.

## 🛡️ 6. Thesis Sentinel Advisory (🆕 #214)

⚠️ **API-only today:** the decision endpoint exists (`POST /api/bot-status/{symbol}/thesis-advisory/decision` — session-authenticated, `accept_exit`/`harvest_now`/`dismiss` with reason, `409` if superseded, returns follow-up `close-position` steps; nothing auto-executes), but **no Bot Focus banner currently renders it** — check `bot_status.thesis_advisory` / `/api/sentinel-advisory-decisions` and decide via API. Tier-1 `TIGHTEN_STOPS` and `VOLATILITY_LOCKOUT` apply automatically in the engine (visible as tightened stops / blocked new calls).

## 🎛️ 7. Bot Controls (per-bot vs fleet-wide — corrected)

Header controls split into two scopes — conflating them restarts the wrong thing:

**Per-bot controls:**
- **Enable Bot** — enable this bot.
- **Graduate to Live** — per-bot promote modal (paper → live for this bot).
- **Reset to Config** (`reset-override`) — clear this bot's runtime override back to the Git baseline.
- **🚨 Emergency Flatten & Demote** — market-liquidate this bot's equity+options and demote it to paper. See [[Emergency-Procedures]].

**Fleet-wide controls (all bots, via VM manager):**
- **Pause All Bots / Resume** — `POST /api/bot-control/stop|restart` stops/restarts the whole `trading-bot-manager.service`; there is no per-bot signal pause.
- **Switch Profile** — fleet-wide `paper.json ↔ live.json` via `POST /api/bot-control/switch-profile`; **blocked while positions are open**, then updates the VM profile and restarts.
- **Fleet emergency** (compact bar, #166): Cancel-All (checkbox) → `FLATTEN ALL` (typed) → `CLEAR` (typed) — see [[Bot-Control-Protocol]] §6.

---
*Next: Learn how quantitative execution quality is measured in [[View-Performance-Scorecard]].*
