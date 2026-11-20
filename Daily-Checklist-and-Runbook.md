# 📋 Daily Trading Checklist & Operator Runbook

This runbook establishes standard operating procedures (SOP) for operators supervising the live algorithmic trading fleet.

---

## 🌅 1. Pre-Market Routine (09:00 – 09:30 EST)

The pre-market window is dedicated to verifying connectivity, ensuring systemd services are healthy, and clearing overnight alerts before market liquidity opens.

### Pre-Market Checklist

| Check | Target State | Dashboard Verification / Action |
|:---|:---|:---|
| **VM Services** | `Active (running)` | Systemd timer `tradingbot-manager.timer` triggers at 09:00 EST. |
| **IBKR Gateway** | `Connected` | Verify no IBKR disconnect errors in the live log console. |
| **Bot Heartbeats** | `<30s Latency` | Check that all active bot tiles show `RUNNING` in green. If `UNKNOWN`, check VM process status. |
| **Overnight Candidates** | `Reviewed` | Open `/learning-review` and `/governance-review`. Accept or reject pending parameter adjustments. |
| **Macro Events** | `Noted` | Check economic calendar for FOMC, CPI, NFP releases that may trigger extreme volatility pauses. |

### Interpreting Bot Status Tiles

```
┌─────────────────────────────────┐
│ NVDA-SMA5-200           RUNNING │
│ Price: $146.50         +2.14%   │
│ Regime: BULL      Buckets: 2/5  │
│ Unrealized P&L:        +$450.00 │
└─────────────────────────────────┘
```

- **`RUNNING` (Green)**: Process is healthy, communicating with IBKR, and updating Firestore every 30 seconds.
- **`STOPPED` (Gray)**: Bot service has intentionally stopped (e.g. market close, manual pause, or outside market hours).
- **`UNKNOWN` (Yellow/Red)**: Heartbeat has not updated in >2 minutes. Possible causes: VM network dropout, IBKR API gateway freeze, or Firestore permission issue.

---

## 🔔 2. Market Open (09:30 – 10:00 EST)

The opening 30 minutes experience peak spread widening, order imbalances, and heightened volatility.

### Market Open Procedures
1. **Spread & Slippage Verification**:
   - Inspect the first fills on `/performance`.
   - Ensure slippage against the signal price remains below `0.05%`. If slippage exceeds `0.20%`, investigate broker liquidity routing.
2. **Regime Identification**:
   - Check the **Regime Indicator** on the Fleet Overview:
     - **BULL**: Fast SMA (5) > Medium SMA (20) > Trend SMA (200). Normal long trend-following entries permitted.
     - **NEUTRAL**: Mixed moving averages. Entries are evaluated by the runtime indicator gate (`RegimeFilter`); there is no include/exclude switch (D7 #503).
     - **BEAR**: Moving averages sloping downward. New long entries blocked; existing positions managed by trailing stops.
3. **Bucket Progression**:
   - Monitor the **Bucket Matrix** on `/bot-focus`. As trends develop, verify that bots stage entries across designated capital tranches rather than entering full size at once.

---

## ☀️ 3. Intraday Active Monitoring (10:00 – 15:45 EST)

Intraday supervision focuses on risk bounds, covered call overlays, and adaptive governance drift.

```mermaid
flowchart TD
    A["Intraday Check (Hourly)"] --> B{"Any Bot UNKNOWN?"}
    B -- Yes --> C["Check VM & SSH logs<br/>Restart via Bot Control if hung"]
    B -- No --> D{"Drawdown > Max Limit?"}
    D -- Yes --> E["Evaluate Pause or Flatten"]
    D -- No --> F{"Governance Drift > ±30%?"}
    F -- Yes --> G["Review /governance-review<br/>Clamp drift threshold"]
    F -- No --> H["Session Normal"]
```

### Intraday Key Checks:
- **Covered Call Delta & Expiration**: On symbols with option overlays (e.g. `NVDA`), inspect the Covered Call tile. Ensure written calls maintain target delta ($\Delta \approx 0.20 - 0.30$) and monitor roll thresholds if the underlying stock approaches the strike.
- **Adaptive Parameter Drift**: On `/governance-review`, check that closed-loop adjustments remain well within the $\pm35\%$ safety threshold. If an agent is aggressively tightening stops due to localized noise, review the adaptive log.
- **API Latency & Firestore Quotas**: Ensure header latency pill stays green (<2s).

---

## 🌆 4. Market Close Routine (15:45 – 16:15 EST)

Market close requires confirming end-of-day order execution, position flatness for intraday strategies, and P&L sign-off.

### Market Close Checklist

| Step | Time (EST) | Task & Verification |
|:---|:---|:---|
| **1. Stop New Entries** | 15:45 | Bots automatically transition to close-only mode. Verify no new upward/downward buckets initiate. |
| **2. Day Trade Liquidation** | 15:55 – 16:00 | Intraday day-trading bots flatten all positions to zero. Verify net quantity is `0` via `/api/bot-control/verify-flatness/{symbol}`. |
| **3. Swing Positions Check** | 16:00 | Confirm swing buckets held overnight have valid broker-side stop orders attached. |
| **4. Option Expirations** | 16:05 | For contracts expiring today, verify assignment or worthless expiration status in the option overlay panel. |
| **5. Daily P&L Sign-Off** | 16:15 | Open `/pnl-reporting` and cross-verify realized P&L against the Interactive Brokers daily account statement. |

---

## 🌙 5. Nightly Autonomous Jobs (16:30 – 20:00 EST)

After market hours, automated analytical engines execute to prepare the system for the next trading day:
1. **StockPicker Screener (`16:30 EST`)**:
   - Runs multi-symbol screening on S&P 500 / Russell 2000 universe.
   - Calculates momentum, liquidity, and integrates NewsAPI / Finnhub sentiment scores.
   - Outputs top-5 picks to `/stockpicker`.
2. **Nightly Learning Engine (`18:00 EST`)**:
   - Evaluates closed trades across all buckets.
   - Discovers trade cluster anomalies and writes candidate parameter improvements to Firestore.
   - Operators review candidates in `/learning-review` before 09:00 EST the following morning.

---
*Next: Learn how to handle emergencies and risk shutdowns in [[Emergency-Procedures]].*
