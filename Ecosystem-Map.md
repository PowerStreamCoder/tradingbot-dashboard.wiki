# 🗺️ Multi-Repository Ecosystem Map

The **TradingBots** ecosystem is an institutional multi-repository algorithmic trading platform engineered for Interactive Brokers (IBKR). The system decouples runtime execution, configuration, cloud observability, infrastructure, and offline analytics into focused repositories.

---

## 🏛️ Repository Catalog

| Repository | Role | Primary Tech Stack | Readme / Spec |
|:---|:---|:---|:---|
| **`tradingbot-dashboard`** *(This Wiki)* | Real-time monitoring, execution performance scorecard (Sharpe, latency, markout, SEC Rule 605/606), governance review, and authenticated bot controls | FastAPI, Jinja2, Vanilla JS/CSS, Cloud Run | [Repo Link](https://github.com/PowerStreamCoder/tradingbot-dashboard) |
| **`tradingbot-bots`** | Production trading bot runtime, 11-level exit cascade, adaptive multi-agent ecosystem (PnL, Entry, Covered Call, Feedback, Orchestrator), and execution engine | Python 3.11, `ib-insync`, `asyncio`, pandas | [Bots Spec](https://github.com/PowerStreamCoder/tradingbot-bots) |
| **`tradingbot-bots/config/`** | Bot registries (`bots.json`), per-symbol params, volatility presets, environment profiles (`paper.json`, `live.json`), and macro calendars — canonical in-repo since #594 (the former `tradingbot-config` repo is **deleted**) | JSON, Python validation suite | [Bots Repo](https://github.com/PowerStreamCoder/tradingbot-bots/tree/main/config) |
| **`tradingbot-documentation`** | Central system documentation, formal RFCs, operator runbooks, baseline logs, and living findings register (F1–F20, D1–D36) | Markdown, Mermaid | [Docs Repo](https://github.com/PowerStreamCoder/tradingbot-documentation) |
| **`tradingbot-services`** | Systemd units/timers (fleet start/stop, sentinel audit, auditor, learning, watchdog), dual IB-gateway containers (paper `:4002`, live `:4001` with 2FA-safe restarts), deploy lock | Linux systemd, Bash, Docker | [Services Repo](https://github.com/PowerStreamCoder/tradingbot-services) |
| **`tradingbot-tools`** | High-fidelity live-engine backtesting harness, `#279` parity pilot & `fill_probe`, Bot Parameter Lab (`tune_bot_params.py`), offline Trade Log Auditor (27 checks), knowledge-graph/ontology layer | Python 3.11, pytest, Firestore | [Tools Repo](https://github.com/PowerStreamCoder/tradingbot-tools) |
| **GCP Secret Manager** | Centralized, encrypted secrets vault holding API keys, TOTP 2FA seeds, and runtime credentials | GCP Secret Manager, IAM, KMS | Cloud Platform |

---

## 🔄 End-to-End System Interactions

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
sequenceDiagram
    autonumber
    participant Systemd as VM Systemd (services)
    participant Bots as VM Bot Runtime (bots)
    participant IBKR as Interactive Brokers Gateway
    participant FS as Google Firestore
    participant Dash as Cloud Run Dashboard
    participant Op as Human Operator / Quant

    Note over Systemd,Bots: 08:30 ET Sentinel audit (thesis re-score, FULL-quality gate)
    Systemd->>Dash: POST /api/stock-picks/sentinel/audit/internal (X-Sentinel-Token)
    Note over Systemd,Bots: 08:35 ET Live gateway pre-open start (:4001, 2FA-safe)
    Note over Systemd,Bots: 08:51 ET Fleet start (trading-bot-manager)
    Systemd->>Bots: Start bot processes under trading-bot-manager.service
    Bots->>IBKR: Orders :4002 paper / :4001 live, paper quotes read-only :4001
    Bots->>FS: Write bot_status heartbeat (last_heartbeat, market_status, is_trading)

    Note over Dash,FS: Continuous Real-Time Polling
    Dash->>FS: Poll bot_overview, bot_status, historical_bars
    Dash->>Op: Render live status & metrics (latency <2s)

    Note over Bots,IBKR: Intraday Market Session (09:30 - 16:00 EST)
    Bots->>IBKR: Submit bracket orders & covered calls
    IBKR-->>Bots: Order fill confirmations & executions
    Bots->>FS: Append fill to 'trades' collection & update 'bot_overview'
    Dash->>FS: Fetch latest fills & update price-chart overlays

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
The production runtime (`tradingbot-bots`) does **not** host a public web server (the Flask Bot Control API is a separate systemd service). Instead, it pushes telemetry asynchronously to Firestore — full list in [[Firestore-Data-Dictionary]]:
- **`bot_status`**: Heartbeat updated every ~60 seconds. If `last_heartbeat` is >5 minutes old (300s), the dashboard marks the bot `offline`. Also carries the sentinel `thesis_advisory` posture.
- **`bot_overview`**: Symbol summary, current active buckets (upward vs downward), unrealized/realized P&L, current market regime.
- **`historical_bars`**: Hourly OHLCV candles (last 250 bars) with SMA5/SMA20/SMA200 indicators.
- **`trades` / `entries` / `entry_decisions`**: fills, entry-leg records (every entry order id, incl. broker adoptions), and per-gate ALLOWED/BLOCKED verdicts.
- **`opportunity_candidates` / `opportunity_allocations`**: Opportunity Engine telemetry (Phase 3 live on 6 canaries since 22 Dec 2026; QQQ off).
- **`bars_2min`**: sub-hourly execution bars (`bar_size_seconds`: live fleet writes `300` / 5-min bars) for E4 Q7 path review.
- **`option_events`**: covered-call lifecycle with mark provenance (`optionMtmBasis`/`optionPnlConfidence`).

### 2. Dashboard to VM Runtime (Bot Control RPC)
When an operator issues a command on the dashboard (e.g. Pause, Restart, Reset, Switch Profile, Close Bucket):
- The dashboard validates the operator's session and market hours eligibility.
- The dashboard acts as a reverse-proxy, issuing an HTTP POST to `BOT_CONTROL_API_URL` (the internal VM REST endpoint) with the `X-API-Key: BOT_CONTROL_API_KEY` header.
- VM bot-control endpoints answer synchronously with `200` (fleet commands: `{status: "accepted", command_id, generation}`); create/close-position results are polled via Firestore `bot_command_status` (`GET /api/bot-command-status/{client_id}` reads `bots/bot_{id}`, not the VM).

### 3. Offline Tools to Dashboard
- **`tradingbot-tools`** executes nightly parameter optimization, the 16:45 ET Trade Log Auditor (27 checks + OPT reconciliation via `option_events` → `audit_runs`/`audit_findings`), the `#279` parity pilot / `fill_probe`, and exit-rule analysis.
- **`tradingbot-services`** also runs `golden-harvest.timer` (17:30 ET weekdays, PR #109) copying `trader_state_*.json` into `data/golden/<date>/` for parity-pilot restore runs.
- The **Nightly Learning Engine** (23:00 ET) writes `learning_candidates`; resolved auditor findings are routed *out* of that queue.
- The dashboard surfaces proposals on `/governance-review`, `/learning-review`, and `/audit-review`; measured agent outcomes land on `/agent-efficiency`.

### 4. Deployment Contract (pinned pair)
Code and config deploy as **one pinned pair**: the daily scheduled deploy resolves config `main` once, validates both halves before touching the VM, syncs them in one window under an atomic deploy lock, asserts the manifest matches the pinned SHAs, regenerates timers, and restarts once (skipping the restart off-hours when the live gateway `:4001` is down). Manual workflow dispatch is discouraged — see [[Cloud-Run-Deployment]].

**Branching & promotion:** The 4 code repos (`tradingbot-bots`, `tradingbot-dashboard`, `tradingbot-services`, `tradingbot-tools`) accumulate regular changes on **`develop`** and promote **`develop` → `main`** via PR (regular merge commit, never squash) during downtime windows. Critical fixes use `hotfix/*` off `main` (back-merged to `develop`) or a cherry-pick from `develop`. `tradingbot-documentation` stays `main`-only and this wiki stays on `master`.

---
*Next: Learn how to access and navigate the dashboard in [[Operator-Quickstart]].*
