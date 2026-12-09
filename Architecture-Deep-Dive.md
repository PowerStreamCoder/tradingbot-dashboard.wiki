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
- All Firestore and network proxy routes utilize non-blocking `async def` endpoints.
- Heavy computational tasks (such as historical backtest analysis in StockPicker or complex covariance matrix calculations) are offloaded to dedicated worker pools (`ThreadPoolExecutor(max_workers=1, thread_name_prefix="stockpicker-run")`).
- Prevents long-running analytical calculations from blocking real-time polling loops.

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
- **Minimal Asset Footprint**: Static CSS and JS bundle is under 150 KB total.

### 2. Frontend Module Structure

```
static/
├── css/
│   ├── styles.css        # Core typography, dark glassmorphism, grid tokens
│   ├── header.css        # Unified header UX, status pills, dropdowns
│   └── performance.css   # Scorecard layout, grades, benchmark cards
└── js/
    ├── config.js         # API endpoint constants and polling interval timers
    ├── utils.js          # Number formatters, date parsers, DOM helpers
    ├── pnl-utils.js      # Financial math and currency display utilities
    ├── dashboard.js      # Fleet overview logic and multi-bot cards
    ├── bot_focus.js      # Candlestick charting, bucket matrix, log terminal
    └── pnl-reporting.js  # Statement generation and export handlers
```

### 3. DOM Update Deduplication (`dataset.lastContent`)
To prevent visual flickering and excessive CPU repainting during 15-second polling cycles, `bot_focus.js` and `dashboard.js` utilize DOM diffing:

```javascript
// Example from static/js/bot_focus.js
function updateElement(id, value, className) {
    const el = document.getElementById(id);
    if (!el) return;
    if (el.dataset.lastContent === String(value)) {
        return; // Skip repaint if content is identical
    }
    el.textContent = value;
    el.dataset.lastContent = String(value);
    if (className) el.className = className;
}
```

> [!TIP]
> **Developer Note on Hidden Cache Traps:**  
> If an operator triggers an action and the UI does not immediately reflect a subtle state change, ensure `el.dataset.lastContent` is cleared or pass a `forceUpdate=true` flag.

---

## ☁️ Serverless Cloud Run Optimization

- **Statelessness**: The container holds zero local disk state. All session information is stored in signed browser cookies; all trade and configuration state is persisted in Firestore.
- **Concurrency**: Each Cloud Run container instance is tuned to handle up to **80 concurrent requests**.
- **Auto-Scaling**: Configured with a minimum of 0 instances (cost saving during weekends) and autoscales instantly to handle market volatility.
- **Memory & CPU**: Sized at **1 vCPU / 512 MB RAM**, providing sub-second latency at negligible operational cost ($<\$5/\text{month}$).

---
*Next: Learn the exact database schemas in [[Firestore-Data-Dictionary]].*
