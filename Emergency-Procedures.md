# 🚨 Emergency Procedures & Kill Switches

This guide provides authoritative procedures for halting trading, executing emergency portfolio liquidations, and responding to critical operational failures.

---

## ⚡ Emergency Action Matrix

```
Severity Level                Trigger Condition                             Immediate Action
─────────────────────────────────────────────────────────────────────────────────────────────
Level 1: Symbol Pause         Errant signals, news halt, data spike         Pause Bot Entries
Level 2: Flatten & Demote     Broker desync, catastrophic drawdown         Emergency Flatten
Level 3: Fleet Stop           VM instability, macro flash crash, systemic   Stop All Bots
Level 4: Broker Hard Kill     API unresponsive, runaway order loop          IB Gateway Kill
```

---

## 🛑 Level 1: Pausing a Single Bot

Use this when a specific symbol exhibits abnormal behavior or pending news releases:
1. Navigate to `/bot-focus` and select the target symbol.
2. In the right-hand **Bot Control Drawer**, click **Pause Trading**.
3. **What happens**:
   - The bot transitions to `PAUSED`.
   - All new entry signals are rejected.
   - **Active stop-loss orders and exit cascades remain active** to protect existing capital.

---

## 💥 Level 2: Emergency Flatten & Demote

Use this when an active bot must be liquidated immediately, removing all market exposure and demoting the bot so it cannot trade again until audited.

### Method A: Via Dashboard Web UI
1. Navigate to `/bot-focus` for the affected symbol.
2. Open the **Bot Control** drawer.
3. Click the red button: **`🚨 Emergency Flatten & Demote`**.
4. A double-confirmation modal will appear warning of immediate market liquidation. Confirm the action.

```
┌────────────────────────────────────────────────────────┐
│  ⚠️ CONFIRM EMERGENCY FLATTEN & DEMOTE                 │
│                                                        │
│  This will:                                            │
│  1. Immediately submit MARKET SELL orders for NVDA.    │
│  2. Close any open covered call contracts.             │
│  3. Demote NVDA profile to PAPER / DISABLED mode.      │
│                                                        │
│  Type 'FLATTEN' to confirm: [ FLATTEN ]                │
│                                                        │
│             [ CANCEL ]   [ CONFIRM FLATTEN ]           │
└────────────────────────────────────────────────────────┘
```

### Method B: Via CLI / API (If Web UI Is Unavailable)
If the web UI is unreachable or frozen, execute the API curl command directly from a terminal:

```bash
curl -X POST "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/bots/NVDA/emergency-flatten-and-demote" \
  -H "Content-Type: application/json" \
  -H "Cookie: dashboard_session=<your session>"   # or X-API-Key: <BOT_CONTROL_API_KEY>
```

### Step 3: Verifying Net Flatness
Never assume orders filled without verification. Immediately check the flatness verification endpoint:

```bash
curl -s "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/verify-flatness/NVDA"
```

**Expected JSON Response:**
```json
{
  "symbol": "NVDA",
  "is_flat": true,
  "net_position": 0,
  "open_orders_cancelled": true,
  "verified_at": "2026-11-19T10:20:00Z"
}
```

If `is_flat` is `false`, log into the Interactive Brokers Trader Workstation (TWS) or mobile app and manually close remaining shares.

---

## 🛑 Level 3: Fleet Emergency Stop (All Bots) — 🆕 cancel-all first

If the entire trading environment must be halted (e.g. system-wide pricing glitch, Google Cloud outage, or geopolitical black swan event), use the **fleet kill switch** (#493) — it is restart-proof and every bot acks on its next heartbeat (~5s):

### Step 1: Cancel-All (stop new entries fleet-wide)
```bash
curl -X POST "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/fleet/cancel-all" \
  -H "Cookie: dashboard_session=<your session>" \
  -d '{"confirm_fleet_cancel_all": true}'
curl -s "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/fleet/status"
```
The halt stays in effect across restarts until explicitly cleared — there is no auto-expiry. (Dashboard session required; the UI emergency bar on Fleet Overview / Bot Focus does the same with typed `FLATTEN ALL` / `CLEAR` tokens.)

### Step 2: Flatten-All (only with the halt active — else `409`)
```bash
curl -X POST "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/fleet/flatten-all" \
  -H "Cookie: dashboard_session=<your session>" \
  -d '{"confirm_fleet_flatten_all": true}'
```
### Step 3: Clear (re-enable entries) — only after the incident is understood
```bash
curl -X POST "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/fleet/clear" \
  -H "Cookie: dashboard_session=<your session>"
```

### Alternative: global manager stop via the VM Bot Control API
```bash
curl -X POST "http://<vm-internal-ip>:5001/stop-bots" \
  -H "X-API-Key: $BOT_CONTROL_API_KEY"
```
Individual bots can also be disabled or emergency-flattened via the Bot Control API (`/disable`, `/emergency-flatten-and-demote`). Note the automatic brakes may already have acted: at −5% fleet daily loss entries are halted for the ET day regardless.

### CLI Execution via Google Cloud VM:
If Cloud Run or the API is unreachable, SSH directly into the trading VM:

```bash
gcloud compute ssh tradingbot-vm --zone=us-central1-a --project=project-dfe26779-9849-4c97-9b6

# Immediately stop the trading bot manager systemd service
sudo systemctl stop trading-bot-manager.service

# Verify the service is inactive
sudo systemctl status trading-bot-manager.service
```

---

## 🔌 Level 4: Broker-Level Hard Kill (Nuclear Option)

If the bot execution processes are completely locked in an uncontrolled loop and unresponsive to API commands:

1. **Stop the IB Gateway / TWS process on the VM**:
   ```bash
   sudo systemctl stop ibgateway.service
   # Or kill processes immediately
   pkill -9 -f "ibgateway"
   ```
2. **Close Orders via TWS / IBKR Mobile**:
   - Open Interactive Brokers Mobile App on an authorized mobile device.
   - Navigate to **Portfolio** -> **Close All Positions** or cancel all pending orders.
   - Disconnecting the API socket immediately halts programmatic order submissions.

---

## 📝 Post-Incident Audit & Recovery

Following any emergency flattening or kill switch invocation:
1. **Preserve Logs**: Export the current session logs from `/api/logs` before restarting services.
2. **Diagnose Incident**: Run the incident diagnostics tool from `tradingbot-tools`:
   ```bash
   cd ../tradingbot-tools
   python3 scripts/diagnose_incident.py -q "Emergency flatten triggered"
   ```
3. **Log Bug / Finding**: Document the trigger condition, root cause, and remediation steps in `tradingbot-documentation/bug-resolution/BUG_RESOLUTION_LOG.md`.
4. **Re-enabling Bots**: Do **not** restart bots in `LIVE` mode immediately. Always promote to `PAPER` first, run for a minimum of 1 full market session, and verify zero anomalies before returning to live trading.

---
*Next: Explore the core interface in [[View-Fleet-Overview]].*
