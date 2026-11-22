# 🗺️ Multi-Repository Ecosystem Map

The **TradingBots** ecosystem is an institutional multi-repository algorithmic trading platform engineered for Interactive Brokers (IBKR). The system decouples runtime execution, configuration, cloud observability, infrastructure, and offline analytics into focused repositories.

---

## 🏛️ Repository Catalog

| Repository | Role | Primary Tech Stack | Readme / Spec |
|:---|:---|:---|:---|
| **`tradingbot-dashboard`** *(This Wiki)* | Real-time monitoring, execution performance scorecard (Sharpe, latency, markout, SEC Rule 605/606), governance review, and authenticated bot controls | FastAPI, Jinja2, Vanilla JS/CSS, Cloud Run | [Repo Link](https://github.com/PowerStreamCoder/tradingbot-dashboard) |
| **`tradingbot-bots`** | Production trading bot runtime, 11-level exit cascade, adaptive multi-agent ecosystem (PnL, Entry, Covered Call, Feedback, Orchestrator), and execution engine | Python 3.11, `ib-insync`, `asyncio`, pandas | [Bots Spec](https://github.com/PowerStreamCoder/tradingbot-bots) |
| **`tradingbot-config`** | Central authority for bot registries (`bots.json`), volatility presets, environment profiles (`paper.json`, `live.json`), and macro calendars | JSON, Python validation suite | [Config Spec](https://github.com/PowerStreamCoder/tradingbot-config) |
| **`tradingbot-documentation`** | Central system documentation, formal RFCs, operator runbooks, baseline logs, and living findings register (F1–F20, D1–D36) | Markdown, Mermaid | [Docs Repo](https://github.com/PowerStreamCoder/tradingbot-documentation) |
| **`tradingbot-services`** | Systemd service units, market open/close automation timers, systemd failure alerting, and VM health scripts | Linux systemd, Bash | [Services Repo](https://github.com/PowerStreamCoder/tradingbot-services) |
| **`tradingbot-tools`** | High-fidelity live-engine backtesting harness, Bot Parameter Lab (`tune_bot_params.py`), offline Trade Log Auditor, and AST Knowledge Graph | Python 3.11, pytest, Firestore | [Tools Repo](https://github.com/PowerStreamCoder/tradingbot-tools) |
| **GCP Secret Manager** | Centralized, encrypted secrets vault holding API keys, TOTP 2FA seeds, and runtime credentials | GCP Secret Manager, IAM, KMS | Cloud Platform |

---

## 🔄 End-to-End System Interactions

```mermaid
sequenceDiagram
    autonumber
    participant Systemd as VM Systemd (services)
    participant Bots as VM Bot Runtime (bots)
    participant IBKR as Interactive Brokers Gateway
    participant FS as Google Firestore
    participant Dash as Cloud Run Dashboard
    participant Op as Human Operator / Quant

    Note over Systemd,Bots: 09:00 EST Pre-Market Initialization
    Systemd->>Bots: Start bot processes (e.g. tradingbot-nvda.service)
    Bots->>IBKR: Connect API socket (7497/4002)
    Bots->>FS: Write bot_status (status: RUNNING, timestamp)

    Note over Dash,FS: Continuous Real-Time Polling
    Dash->>FS: Poll bot_overview, bot_status, historical_bars
    Dash->>Op: Render live status & metrics (latency <2s)

    Note over Bots,IBKR: Intraday Market Session (09:30 - 16:00 EST)
    Bots->>IBKR: Submit bracket orders & covered calls
    IBKR-->>Bots: Order fill confirmations & executions
    Bots->>FS: Append fill to 'trades' collection & update 'bot_overview'
    Dash->>FS: Fetch latest fills & update candlestick overlays

    Note over Op,Dash: Operator Supervision & Governance
    Op->>Dash: Review governance proposals & performance
    Op->>Dash: Trigger profile switch or emergency flatten
    Dash->>Bots: POST /api/bot-control/* (proxied with X-API-Key)
    Bots->>IBKR: Flatten positions / gracefully demote to paper
    Bots->>FS: Update status to DEMOTED / FLATTENED
```

---

## 📦 Data Contracts & Interfaces

### 1. VM Runtime to Firestore Telemetry
The production runtime (`tradingbot-bots`) does **not** host a public web server. Instead, it pushes telemetry asynchronously to Firestore:
- **`bot_status`**: Heartbeat updated every ~30 seconds. If `last_heartbeat` is >2 minutes old, the dashboard marks the bot as `UNKNOWN`.
- **`bot_overview`**: Symbol summary, current active buckets (upward vs downward), unrealized/realized P&L, current market regime.
- **`historical_bars`**: Intraday 1-minute and 5-minute OHLCV candles with rolling SMA indicators.
- **`trades`**: Execution log capturing fill price, signal price, slippage, execution timestamps, and commission drag.

### 2. Dashboard to VM Runtime (Bot Control RPC)
When an operator issues a command on the dashboard (e.g. Pause, Restart, Reset, Switch Profile, Close Bucket):
- The dashboard validates the operator's session and market hours eligibility.
- The dashboard acts as a reverse-proxy, issuing an HTTP POST to `BOT_CONTROL_API_URL` (the internal VM REST endpoint) with the `X-API-Key: BOT_CONTROL_API_KEY` header.
- The VM runtime processes the command asynchronously and returns a `client_id` for status polling.

### 3. Offline Tools to Dashboard
- **`tradingbot-tools`** executes nightly parameter optimization and exit rule analysis.
- When an improvement candidate is found, it writes an `ExitDiff` proposal or learning candidate into Firestore.
- The dashboard surfaces these proposals on the `/governance-review` and `/learning-review` tabs for human operator or automated agent approval.

---
*Next: Learn how to access and navigate the dashboard in [[Operator-Quickstart]].*
