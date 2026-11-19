# 🕹️ Remote Bot Control API & Proxy Gateway

The **Bot Control Protocol** defines how operators and supervisory agents issue authenticated commands from the serverless Cloud Run dashboard to the live bot execution engine running on the Google Cloud VM.

---

## 🏛️ Gateway Proxy Architecture

Because the trading VM resides inside an internal Google Cloud Virtual Private Cloud (VPC) and does not expose open public ports, the Cloud Run dashboard acts as an authenticated reverse-proxy gateway:

```mermaid
sequenceDiagram
    autonumber
    actor Operator as Human Operator / Web UI
    participant Dashboard as Cloud Run Dashboard (FastAPI)
    participant Secrets as GCP Secret Manager
    participant VM as GCP Trading VM (Bot Control REST API)
    participant IBKR as Interactive Brokers Gateway

    Operator->>Dashboard: Click [ Pause Bot ] / [ Flatten ]
    Dashboard->>Dashboard: Verify Session & Market Hours
    Dashboard->>Secrets: Fetch BOT_CONTROL_API_KEY
    Dashboard->>VM: POST /api/bot-control/*<br/>(Header: X-API-Key: BOT_CONTROL_API_KEY)
    VM-->>Dashboard: 202 Accepted { "client_id": "cmd_94812", "status": "IN_PROGRESS" }
    Dashboard-->>Operator: Return client_id to UI
    loop Async Status Polling
        Operator->>Dashboard: GET /api/bot-command-status/cmd_94812
        Dashboard->>VM: GET /status/cmd_94812
        VM-->>Dashboard: { "status": "COMPLETED" }
    end
    Dashboard-->>Operator: Display Success Notification
```

---

## 🔐 Authentication & The `X-API-Key` Barrier

All control commands sent from Cloud Run to the VM require the `X-API-Key` header:
- The secret key is stored in GCP Secret Manager under `BOT_CONTROL_API_KEY`.
- Any command received by the VM without a matching key is immediately rejected with `403 Forbidden` and logged as a security alert.
- Plain web requests to the dashboard cannot execute bot control without passing through the dashboard's authenticated session layer.

---

## 🎛️ Supported Control Operations

### 1. `Pause` / `Resume`
- **Endpoint**: `POST /api/bot-control/stop` and `restart`
- **Behavior**: Pausing suspends signal evaluation loops. Existing bracket stop-loss orders remain alive at the broker. Resuming re-evaluates regime conditions and restores signal polling.

### 2. `Switch Profile` (`paper.json` ↔ `live.json`)
- **Endpoint**: `POST /api/bot-control/switch-profile`
- **Behavior**: Switches the global runtime profile between paper simulation and live capital.
- **Safety Pre-Flight**:
  - The VM supervisor verifies that all open positions are `0` before switching profiles. Profile switching is blocked if active positions exist.

### 3. `Promote` & `Demote`
- **Endpoints**: `POST /api/bot-control/bots/{bot_name}/promote` and `demote`
- **Behavior**: Promotes an individual bot from paper observation to live capital allocation, or demotes an underperforming bot back to paper mode.

### 4. `Emergency Flatten & Demote`
- **Endpoint**: `POST /api/bot-control/bots/{bot_name}/emergency-flatten-and-demote`
- **Behavior**: High-priority circuit breaker. Submits market liquidation orders for all shares and options, cancels all pending bracket orders, demotes the symbol to paper, and locks it against new entries.

### 5. `Reset Overrides`
- **Endpoint**: `POST /api/bot-control/bots/{bot_name}/reset-override`
- **Behavior**: Clears memory-cached adaptive parameters modified by the feedback agent and re-initializes the bot from canonical settings in `bots.json`.

---

## ⏳ Asynchronous Command Execution & Polling

Because broker operations (such as order cancellations and market fills) require time, commands execute asynchronously:

1. When a command is received, the VM returns an immediate `202 Accepted` with a tracking ID:
   ```json
   {
     "status": "ACCEPTED",
     "client_id": "cmd_94812",
     "target_bot": "NVDA",
     "initiated_at": "2026-11-19T10:24:00Z"
   }
   ```
2. The dashboard frontend polls `GET /api/bot-command-status/cmd_94812` every 1 second.
3. The UI progress spinner displays live status until the VM reports `COMPLETED` or `FAILED`.

---

## ⚠️ Gateway Timeout & Failure Recovery

| Failure Mode | HTTP Status | Automatic Action |
|:---|:---|:---|
| **VM Unreachable** | `504 Gateway Timeout` | Dashboard displays yellow alert: "VM unreachable. Check systemd service or VPC firewall." |
| **Invalid Key** | `403 Forbidden` | Command rejected. Verify `BOT_CONTROL_API_KEY` in Secret Manager. |
| **Market Hours Violation**| `409 Conflict` | Command blocked: Cannot submit manual order outside RTH (Issue #98). |

---
*Next: Learn about execution safeguards in [[Market-Hours-and-Safeguards]].*
