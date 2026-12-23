# 🚨 Emergency Procedures & Kill Switches

This guide provides authoritative procedures for halting trading, executing emergency portfolio liquidations, and responding to critical operational failures.

---

## ⚡ Emergency Action Matrix

| 🚨 Level | Trigger condition | Immediate action |
|:--|:--|:--|
| **1 · Symbol Pause** | Errant signals, news halt, data spike | ⏸️ Pause bot entries |
| **2 · Flatten & Demote** | Broker desync, catastrophic drawdown | 💥 Emergency flatten |
| **3 · Fleet Stop** | VM instability, macro flash crash, systemic event | 🛑 Cancel-all → flatten-all (restart-proof) |
| **4 · Broker Hard Kill** | API unresponsive, runaway order loop | 🔌 IB Gateway kill |

---

## 🛑 Level 1: Pausing a Single Bot

> [!IMPORTANT]
> The **Pause** button on Bot Focus is **fleet-wide** ("Pause All Bots" — it stops the whole `trading-bot-manager.service`). For a *single* bot use Disable instead.

1. Navigate to `/bot-focus` and select the target symbol.
2. **Single bot:** `POST /api/bot-control/bots/{bot_name}/disable` (or the bot's disable control) — suspends that bot's entries.
3. **Whole fleet:** click **Pause All Bots** in the Bot Focus drawer and confirm.
4. **What happens**:
   - The affected bot transitions to `PAUSED`/`DISABLED`.
   - All new entry signals are rejected for it.
   - **Active stop-loss orders and exit cascades remain active** to protect existing capital.

---

## 💥 Level 2: Emergency Flatten & Demote

Use this when an active bot must be liquidated immediately, removing all market exposure and demoting the bot so it cannot trade again until audited.

### Method A: Via Dashboard Web UI
1. Navigate to `/bot-focus` for the affected symbol.
2. Open the **Bot Control** drawer.
3. Click the red button: **`🚨 Emergency Flatten & Demote`**.
4. A confirmation modal (checkbox + **Liquidate & Demote Now**) will appear warning of immediate market liquidation. Confirm to execute — there is no typed-token step.

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart LR
    M0["☑️ Confirm first<br/>checkbox + Liquidate & Demote Now"] --> M1["1️⃣ MARKET SELL<br/>all NVDA shares submitted"] --> M2["2️⃣ Close open<br/>covered-call contracts"] --> M3["3️⃣ Demote to PAPER / DISABLED<br/>locked against new entries"]
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    class M0 engine
    class M1,M2 danger
    class M3 warn
```

### Method B: Via CLI / API (If Web UI Is Unavailable)
If the web UI is unreachable or frozen, execute the API curl command directly from a terminal:

```bash
curl -X POST "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/bots/NVDA/emergency-flatten-and-demote" \
  -H "Content-Type: application/json" \
  -H "Cookie: dashboard_session=<your session>"   # or X-API-Key: <BOT_CONTROL_API_KEY>
  -d '{"confirm_emergency_flatten": true, "symbol": "NVDA"}'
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
  "target_profile": "paper",
  "is_flat": true,
  "can_promote": true,
  "status": "FLAT",
  "blocking_reasons": [],
  "layers": {}
}
```

If `is_flat` is `false` (the endpoint returns HTTP 400 with `blocking_reasons` listing why), log into the Interactive Brokers Trader Workstation (TWS) or mobile app and manually close remaining shares.

---

## 🛑 Level 3: Fleet Emergency Stop (All Bots) — 🆕 cancel-all first

If the entire trading environment must be halted (e.g. system-wide pricing glitch, Google Cloud outage, or geopolitical black swan event), use the **fleet kill switch** (#493) — it is restart-proof and every bot acks on its next heartbeat (~5s):

### Step 1: Cancel-All (stop new entries fleet-wide)
```bash
curl -X POST "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/fleet/cancel-all" \
  -H "Content-Type: application/json" \
  -H "Cookie: dashboard_session=<your session>" \
  -d '{"confirm_fleet_cancel_all": true, "scope": "ALL"}'
curl -s "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/fleet/status"
```
The halt stays in effect across restarts until explicitly cleared — there is no auto-expiry. (Dashboard session required; the UI emergency bar on Fleet Overview / Bot Focus does the same with typed `FLATTEN ALL` / `CLEAR` tokens.)

### Step 2: Flatten-All (only with the halt active — else `409`)
```bash
curl -X POST "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/fleet/flatten-all" \
  -H "Content-Type: application/json" \
  -H "Cookie: dashboard_session=<your session>" \
  -d '{"confirm_fleet_flatten_all": true, "scope": "ALL"}'
```
### Step 3: Clear (re-enable entries) — only after the incident is understood
```bash
curl -X POST "https://trading-dashboard-w2n5czslna-uc.a.run.app/api/bot-control/fleet/clear" \
  -H "Content-Type: application/json" \
  -H "Cookie: dashboard_session=<your session>" \
  -d '{"confirm_fleet_clear": true, "scope": "ALL"}'
```

### Alternative: global manager stop via the VM Bot Control API
```bash
# Run ON the VM itself (or from any VPC host): since 2026-12-23 tcp:8080 has
# no public ingress — the internal IP is unreachable from the internet.
curl -X POST "http://<vm-internal-ip>:8080/stop-bots" \
  -H "X-API-Key: $BOT_CONTROL_API_KEY"
```
Individual bots can also be disabled or emergency-flattened via the Bot Control API (`/disable`, `/emergency-flatten-and-demote`). Note the automatic brakes may already have acted: at −5% fleet daily loss entries are halted for the ET day regardless.

### CLI Execution via Google Cloud VM:
If Cloud Run or the API is unreachable, SSH directly into the trading VM:

```bash
gcloud compute ssh trading-bot-vm --zone=us-central1-a --project=project-dfe26779-9849-4c97-9b6

# Immediately stop the trading bot manager systemd service
sudo systemctl stop trading-bot-manager.service

# Verify the service is inactive
sudo systemctl status trading-bot-manager.service
```

---

## 🔌 Level 4: Broker-Level Hard Kill (Nuclear Option)

If the bot execution processes are completely locked in an uncontrolled loop and unresponsive to API commands:

1. **Stop the IB Gateway containers on the VM** (gateways are Docker containers, not systemd units):
   ```bash
   docker stop ib-gateway-live ib-gateway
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
