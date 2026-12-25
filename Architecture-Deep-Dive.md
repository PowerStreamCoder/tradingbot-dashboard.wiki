# 🏗️ Dashboard Architecture & Async Design

This document details the software architecture, concurrency model, and frontend design patterns of **`tradingbot-dashboard`**.

---

## 🏛️ Application Architecture Overview

The dashboard is engineered as a stateless, high-performance web service deployed on **Google Cloud Run**:

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
graph TD
    subgraph Browser["Operator Browser (Desktop)"]
        UI["Vanilla JS + Jinja2 Templates"]
        Poll1["Overview Poller (15s)"]
        Poll2["Chart Poller (60s)"]
        Poll3["Logs/Tables Poller (30s)"]
    end

    subgraph CloudRun["Cloud Run Container (FastAPI)"]
        Router["FastAPI Async App (main.py)"]
        P_Engine["Performance Engine (performance_engine.py)"]
        S_Engine["PnL Statement Engine (pnl_statement_engine.py)"]
        SP_Runner["StockPicker Runner (ThreadPoolExecutor)"]
    end

    subgraph Storage["Google Cloud Platform"]
        FS[("Cloud Firestore<br/>(Real-Time Document Store)")]
        SM["Secret Manager<br/>(API Keys & Secrets)"]
    end

    subgraph VM["Production Trading VM"]
        BotRPC["Bot Control REST API<br/>(X-API-Key Protected)"]
    end

    UI --> Router
    Poll1 --> Router
    Poll2 --> Router
    Poll3 --> Router
    Router --> FS
    Router --> SM
    Router -->|"Proxy Commands"| BotRPC
    Router --> P_Engine
    Router --> S_Engine
    Router --> SP_Runner
```

---

## ⚙️ Backend Engineering (`main.py`)

### 1. Asynchronous Concurrency Model
- Built on **FastAPI** and **Uvicorn** running Python 3.11.
- Handlers are `async def`, but most Firestore calls still run **synchronously inline** in the handler (the sync Firestore client is called directly) — treat handler latency accordingly.
- Only the StockPicker run is offloaded, to a dedicated single-worker pool (`_stockpicker_executor = ThreadPoolExecutor(max_workers=1, thread_name_prefix="stockpicker-run")`), so a scan never blocks polling loops.

### 2. Service Layer Modularization
All ~90 routes still live in the single `main.py` FastAPI app (no sub-routers); analytical logic is decoupled into specialized services:
- **`services/performance_engine.py`**: Computes Sharpe, Sortino, Calmar, SEC Rule 605 execution quality benchmarks, and algorithmic letter grades.
- **`services/pnl_statement_engine.py`**: Multi-timeframe portfolio statements, broker reconciliation calculations, and commission modeling.
- 🆕 **`services/agent_efficiency_service.py`** (+ `agent_efficiency_notifier.py`): measures agent outcomes — CF attribution, opportunity quality (`rvol_too_low`, legacy buckets), governance health alerts — from `adaptive_action_log`, `entry_decisions`, `opportunity_candidates`, and `trades`.
- **`stockpicker/core.py` & `runner.py`** (+ `sentinel.py`): Screener algorithms, sentiment aggregation, candidate scoring, and the In-Flight Thesis Sentinel scoring (FULL-quality gate, tiered advisories).
- **`access_code.py`**: TOTP (RFC 6238) login; **fail-closed in production** (legacy date code is dev-only). See [[Security-and-Auth]].
- 🆕 **`security_hardening.py`**: CORS allow-list, production OpenAPI disabling, input validators.
- **`market_hours.py`**: Canonical session and market holiday validation (vendored copy of the bots engine module).

---

## 💻 Frontend Engineering & Performance

### 1. The Vanilla JS Philosophy
Rather than relying on heavy client-side frameworks (React, Angular, Vue) with complex build pipelines, the dashboard is built with **Pure Vanilla JavaScript** and server-rendered **Jinja2 HTML templates**:
- **Zero Build Step**: No webpack, vite, or node_modules runtime overhead.
- **Ultra-Fast Cloud Run Cold Starts**: Container boots in $<1.5\text{ seconds}$.
- **Asset footprint**: ≈840 KB total on disk (≈187 KB CSS + ≈653 KB JS; `bot_focus.js` alone is ≈261 KB) — served as individual files, no bundler.

### 2. Frontend Module Structure

```
static/
├── css/            # agent_efficiency.css · bot_focus.css · dashboard.css
│                   # governance_review.css · learning_review.css
│                   # performance.css · pnl-reporting.css
└── js/             # config.js · utils.js · pnl-utils.js
                    # dashboard.js · bot_focus.js · pnl-reporting.js
                    # stock_picker.js · performance.js · governance_review.js
                    # learning_review.js · agent_efficiency.js · audit_review.js
                    # trade-charts.js
```

### 3. DOM Update Patterns (corrected)

There is **no single dedup helper** and **no `forceUpdate` flag** anywhere in the frontend:

- `static/js/utils.js` exports an `updateElement()` that compares `element.textContent !== value` before writing — cheap change detection for plain text fields.
- `bot_focus.js` has its **own** `updateElement()` that sets `textContent` **unconditionally** (no dedup), and uses `el.dataset.lastContent` ad-hoc only for whole containers (tbody/log panes) to skip re-rendering identical regions.

> [!TIP]
> **Developer Note on Stale UI:** if a number won't refresh, check the container-level `lastContent` guard in `bot_focus.js` for that pane (and the polling interval) — do not look for a `forceUpdate` parameter; it does not exist.

---

## 🤖 The Agents Behind the Telemetry

Dashboard pages above describe surfaces; the decisions behind them come from the engine's agent roster — **AgentOrchestrator**, **AdaptiveEntry/PnL/CoveredCall agents**, **MLExitArbitrator**, the **OpportunityEngine/Allocator** (live on 6 canaries since 22 Dec 2026), the shadow-telemetry **MarketForecastAgent** (#854/#873, no decision authority), **AdaptiveFeedbackEngine**, plus offline **LearningEngine** and **TradeLogAuditor**. Roles, contracts, intents, hard clamps, and per-agent observability: [[Agents-in-the-Engine]].

## ☁️ Serverless Cloud Run Optimization

- **Statelessness**: The container holds zero durable local disk state. The session cookie is an **opaque** id (`secrets.token_urlsafe(32)`) backed by Firestore `dashboard_sessions` (+ in-memory cache) — it is not a signed self-contained token; all trade and configuration state is persisted in Firestore.
- **Concurrency**: Each Cloud Run container instance is tuned to handle up to **80 concurrent requests**.
- **Auto-Scaling**: Configured with a minimum of 0 instances (cost saving during weekends) and autoscales instantly to handle market volatility.
- **Memory & CPU**: Sized at **1 vCPU / 512 MB RAM**, providing sub-second latency at negligible operational cost ($<\$5/\text{month}$).

---
*Next: Learn the exact database schemas in [[Firestore-Data-Dictionary]].*
