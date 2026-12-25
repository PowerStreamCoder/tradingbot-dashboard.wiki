# 📋 Daily Trading Checklist & Operator Runbook

This runbook establishes standard operating procedures (SOP) for operators supervising the live algorithmic trading fleet.

---

## 🌅 1. Pre-Market Routine (08:30 – 09:30 ET)

The pre-market window runs on a fixed automation chain — verify each link rather than assuming it:

| Time (ET) | Automation | Operator check |
|:---|:---|:---|
| 08:30 | **Thesis Sentinel audit** (`sentinel-audit.timer`) re-scores open positions vs entry thesis | Review Tier-2 advisories on Bot Focus; decide `accept_exit` / `harvest_now` / `dismiss` (dismiss needs a reason). Flat bots suppress advisories. A `degraded` (non-FULL-quality) run publishes **no** baseline — do not trade on stale scores. |
| 08:35 | **Live IB Gateway pre-open start** (`:4001`, 2FA-safe) | Confirm `:4001` listening. Runs the **full smoke gate** (live `U...` account + SPY quote ≤5s, 3 retries; `services#62`). Settings persist on `~/.ibgateway-live-settings`. Paper quotes are read from this feed; if it is down at boot the fleet refuses to start. |
| 08:51 | **Fleet start** (`trading-bot-manager-start.timer`) | All 7 tiles → `RUNNING`, heartbeats <30s. |
| — | Fleet health probe (read-only) | See the probe command block below the table. ⚠️ Grep must be `UniversalSMABot.py`; stale docs saying `launcher.py` always report 0. |

```bash
IP=$(gcloud compute instances list --filter=name=trading-bot-vm --format='value(networkInterfaces[0].accessConfigs[0].natIP)')
ssh -i ~/.ssh/tradingbot_deploy i030983@$IP 'systemctl is-active trading-bot-manager; ps -eo cmd | grep "[U]niversalSMABot.py" | wc -l; systemctl list-timers --all | grep trading-bot-manager'
```
Off-hours the healthy state is manager `active` with **0** bots (trading window 08:51–16:39 ET).

### Pre-Market Checklist (continued)

| Check | Target State | Dashboard Verification / Action |
|:---|:---|:---|
| **Overnight Candidates** | `Reviewed` | Open `/learning-review`, `/governance-review`, and `/audit-review`. Accept/reject pending items; resolved audit findings no longer flood the learning queue. |
| **Fleet risk state** | Brakes armed | Daily-loss brake rests at 0% with a fresh ET-day baseline; gross exposure under the $250k cap. |
| **Macro Events** | `Noted` | Check economic calendar for FOMC, CPI, NFP releases that may trigger extreme volatility pauses. |

### Interpreting Bot Status Tiles

| 🤖 Bot | 🟢 Status | 💲 Price | 🌡️ Regime | 📦 Buckets | 📈 Unrealized P&L |
|:--|:--|:--:|:--:|:--:|--:|
| `NVDA-SMA5-200` | **RUNNING** | $146.50 (+2.14%) | BULL | 2/5 | +$450.00 |

- **`RUNNING` (Green)**: Process is healthy, communicating with IBKR, and updating Firestore every 60 seconds.
- **`PAUSED`**: Manager stopped or `is_trading=false` (market close, manual pause, or outside market hours).
- **`OFFLINE` (Yellow/Red)**: Heartbeat has not updated in >5 minutes (300s). Possible causes: VM network dropout, IBKR API gateway freeze, or Firestore permission issue.
- **`DISABLED`**: Bot disabled via bot control — see [[Bot-Control-Protocol]].

---

## 🔔 2. Market Open (09:30 – 10:00 ET)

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

## ☀️ 3. Intraday Active Monitoring (10:00 – 15:00 ET)

Intraday supervision focuses on risk bounds, covered call overlays, and adaptive governance drift.

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart TD
    A["Intraday Check (Hourly)"] --> B{"Any Bot UNKNOWN?"}
    B -- Yes --> C["Check VM & SSH logs<br/>Restart via Bot Control if hung"]
    B -- No --> D{"Drawdown > Max Limit?"}
    D -- Yes --> E["Evaluate Pause or Flatten"]
    D -- No --> F{"Governance Drift > ±35%?"}
    F -- Yes --> G["Review /governance-review<br/>Clamp drift threshold"]
    F -- No --> H["Session Normal"]
```

### Intraday Key Checks:
- **Covered Call Posture & Expiration**: CC eligibility/strike are runtime-derived per regime×mode (**1-DTE tenor fleet-wide since 2026-12-12**; offsets clamped 0.1–8%) — there are no operator delta/roll knobs to check. Default posture is hold-to-expiry/assignment: ordinary stock exits defer to call expiry (no buy-to-close), so expect positions carrying an open call to sit until expiry (≤ ~1 trading day) unless a risk stop or a negative combined-profit check fires; verify premium and mark confidence (`LIVE` vs `STALE`/`MODEL`) on the tile instead of chasing deltas. Collars/PMCC are **disabled pending IBKR Level 2/3** (bots PR #820; account holds Level 1 only).
- **Adaptive Parameter Drift**: On `/governance-review`, check that closed-loop adjustments remain well within the $\pm35\%$ safety threshold. If an agent is aggressively tightening stops due to localized noise, review the adaptive log.
- **API Latency & Firestore Quotas**: Ensure header latency pill stays green (<2s).
- **Forecast shadow telemetry (from 25 Dec 2026 deploy, bots #873):** on OE-live bots, startup logs should show `Market forecast mode=shadow model=mf-v1-cde0f4ef status=unapproved` and new candidates should carry `features.market_forecast`. Shadow only — no action unless coverage collapses (<90%) or repeated `[FORECAST]` warnings appear; see the operator runbook's #873 section. Do not switch any bot to `advisory`/`live` (artifact is gate-unapproved, finding F21).

---

## 🌆 4. Market Close Routine (15:45 – 16:45 ET)

Market close requires confirming end-of-day order execution, the overnight-carry gates, and P&L sign-off.

### Market Close Checklist

| Step | Time (ET) | Task & Verification |
|:---|:---|:---|
| **1. Stop New Entries** | 15:00 (12:00 on 13:00 early-close days) | New entries stop 60 minutes before the close (overnight-entry cutoff, #607). Verify no new buckets initiate. Friday/early-close: carry only with ≥1.5R cushion. |
| **2. Overnight Carry Check** | 16:00 | Every overnight hold must pass the #607 gate (median gap ≤ 0.75× stop width, fresh realtime quote) and have a valid broker-side stop. Holds that fail are exited by the engine — investigate any surprise overnight exit in `/audit-review`. |
| **3. Swing Positions Check** | 16:00 | Confirm swing buckets held overnight have valid broker-side stop orders attached. |
| **4. Option Expirations** | 16:05 | For contracts expiring today, verify assignment or worthless expiration status in the option overlay panel. |
| **5. Fleet Stop** | 16:39 | `trading-bot-manager-stop.timer` runs the 25-second graceful shutdown (selective cancellation, atomic state persist). |
| **6. Daily P&L Sign-Off** | 16:45 | Trade Log Auditor runs (27 checks, OPT reconciliation via `option_events`). Open `/pnl-reporting` and cross-verify realized P&L against the Interactive Brokers daily account statement. |

---

## 🌙 5. Nightly Autonomous Jobs

After market hours, automated engines prepare the next trading day:
1. **Trade Log Auditor (`16:45 ET`)**: 27 integrity/anomaly/trade-logic checks (+ OPT reconciliation via `option_events`) → `/audit-review`. HIGH findings alert immediately (rate-limited; exit `5` on findings nights); pre-deploy fixes route as `[INFO]` to the daily digest; medium/low roll into the daily verification digest.
2. **Golden State Snapshot Harvester (`17:30 ET`)**: `golden-harvest.timer` (services PR #109) copies `trader_state_*.json` into `data/golden/<date>/` for parity-pilot restore runs (`tools#279`).
3. **StockPicker Screener**: news-driven multi-symbol screening (candidates ranked from NewsAPI/Finnhub/AlphaVantage/SEC/Yahoo sources — no fixed index universe) with momentum, liquidity, and sentiment. Outputs top picks to the StockPicker tab (`/bot-focus?show=stockpicker`). Provisioning is now zero-config (full `bot_params` forwarded to the VM) — see [[View-StockPicker]].
4. **Nightly Learning Engine (`23:00 ET`)**: evaluates closed trades across regimes, writes candidate improvements to `learning_candidates` (manual entries and resolved audit findings excluded). Review in `/learning-review` before the 08:30 sentinel run.

---
*Next: Learn how to handle emergencies and risk shutdowns in [[Emergency-Procedures]].*
