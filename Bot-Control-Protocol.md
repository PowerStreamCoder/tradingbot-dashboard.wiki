# 🕹️ Remote Bot Control API & Proxy Gateway

The **Bot Control Protocol** defines how operators and supervisory agents issue authenticated commands from the serverless Cloud Run dashboard to the live bot execution engine running on the Google Cloud VM.

---

## 🏛️ Gateway Proxy Architecture

The VM Bot Control API binds `0.0.0.0:8080` on the VM (reachability is governed by the GCP firewall — it is not loopback-only), so the Cloud Run dashboard acts as the authenticated reverse-proxy gateway and no browser ever talks to the VM directly:

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
sequenceDiagram
    autonumber
    actor Operator as Human Operator / Web UI
    participant Dashboard as Cloud Run Dashboard (FastAPI)
    participant Secrets as GCP Secret Manager
    participant VM as GCP Trading VM (Bot Control API :8080)
    participant FS as Firestore bot_command_status

    Operator->>Dashboard: Click command (session cookie)
    Dashboard->>Dashboard: Verify session & market hours
    Dashboard->>Secrets: Fetch BOT_CONTROL_API_KEY
    Dashboard->>VM: POST command (Header: X-API-Key)
    VM-->>Dashboard: 200 synchronous result (fleet: accepted + command_id)
    Dashboard-->>Operator: Result shown in UI
    Note over Operator,FS: create/close-position commands only
    Operator->>Dashboard: poll GET /api/bot-command-status/{client_id}
    Dashboard->>FS: Read bots/bot_{id} command result
    FS-->>Dashboard: pending_command / last_command_result
    Dashboard-->>Operator: Updated execution status
```

---

## 🔐 Authentication & The `X-API-Key` Barrier

All control commands sent from Cloud Run to the VM require the `X-API-Key` header (the VM also accepts `Authorization: Bearer`):
- The secret key is stored in GCP Secret Manager under `BOT_CONTROL_API_KEY`; comparison is constant-time on both sides.
- **Fail-closed:** if `BOT_CONTROL_API_KEY` is unset in production, the VM rejects every command (`401`) and the dashboard forwards no key. A missing key is a misconfiguration alarm, not an open door.
- Plain web requests cannot execute bot control without passing through the dashboard's authenticated session layer.
- **One deliberate exception:** Tier-2 sentinel decisions require a browser session — `X-API-Key` alone is insufficient (see [[REST-API-Reference]]).

---

## 🎛️ Supported Control Operations

### 1. `Pause` / `Resume` (fleet-wide)
- **Endpoint**: `POST /api/bot-control/stop` and `restart` (VM: `stop-bots` / `restart-bots`)
- **Behavior**: These stop/restart the **whole** `trading-bot-manager.service` fleet — they are not per-bot signal pauses. For a single bot use `disable`/`enable` (below). Existing bracket stop-loss orders at the broker are unaffected by a manager stop.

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
- **Behavior**: Clears the bot's runtime-state override (`clear_bot_override()`), returning it to the Git baseline, then restarts that bot via a manager reload. (Separately, VM-local adaptive override *files* have derived/stale keys stripped with a warning at config load — a stale learning artifact must never crash the fleet; that is `config_loader` startup behaviour, not this endpoint.)

### 6. 🆕 Fleet Emergency Controls (#493)
- **Endpoints**: `POST /api/bot-control/fleet/cancel-all`, `.../flatten-all`, `.../clear`; `GET .../fleet/status`
- **Behavior**: `cancel-all` trips a restart-proof kill-switch ledger (`fleet_kill_switch_state.json`, OS-locked): every bot halts new entries and acks on its next heartbeat (~5s; there is no Firestore command queue). The halt is **sticky until an explicit `clear`** — the 300s TTL only bounds re-execution of the action, not the halt. `flatten-all` requires an active cancel-all halt (else `409`) and typed confirmation; `clear` re-enables entries. Corrupt ledger state fails closed (halted).
- **Staged contract:** cancel first, verify, then flatten — never flatten into a fleet that is still entering.

### 7. 🆕 Zero-Config Provisioning (#592)
- **Endpoint (VM)**: `POST /provision-bot` (`@require_api_key`)
- **Behavior**: Persists the dashboard-supplied full `bot_params` + registry entry into the VM-local runtime dir (`TRADINGBOT_RUNTIME_DIR`, normally `/home/i030983/.bot_runtime`). `bot_manager` discovers runtime-provisioned bots on its next start — **no git-tracked config edit and no bot restart**. Dashboard-side: `POST /api/stock-picks/provision-bot` forwards the complete parameter set (template + StockPicker advice + score/track context).

---

## ⏳ Command Execution & Polling (synchronous VM, polled Firestore results)

Bot-control calls are **synchronous `200`s** — there is no VM `202`/status endpoint:

1. Fleet/lifecycle commands return immediately, e.g. fleet kill-switch: `200 {status: "accepted", command_id, generation}`. Bots ack fleet commands on their next heartbeat (~5s).
2. Create/close-position commands write a Firestore command that the bot executes asynchronously; the dashboard polls `GET /api/bot-command-status/{client_id}` (integer bot client_id, reading `bots/bot_{id}`) every **1.5s** (`bot_focus.js`) until `pending_command` clears / `last_command_result` reports the outcome.
3. The UI spinner reflects that Firestore result — a stuck spinner means the bot has not consumed the command (check heartbeat), not that the VM is busy.

---

## ⚠️ Gateway Timeout & Failure Recovery

| Failure Mode | HTTP Status | Automatic Action |
|:---|:---|:---|
| **VM Unreachable** | `502 Bad Gateway` (stop/restart paths: `500`) | Dashboard proxy fails closed — yellow alert: "VM unreachable. Check systemd service or VPC firewall." |
| **Invalid Key** | `401 Unauthorized` | Command rejected at both layers. Verify `BOT_CONTROL_API_KEY` in Secret Manager. |
| **Market Hours Violation**| `409 Conflict` | Command blocked: Cannot submit manual order outside RTH (Issue #98). |

---
*Next: Learn about execution safeguards in [[Market-Hours-and-Safeguards]].*
