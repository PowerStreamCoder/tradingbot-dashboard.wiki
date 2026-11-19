# 🏠 TradingBot Dashboard — Mission Control

Welcome to the **TradingBot Dashboard Wiki**.

The **TradingBot Dashboard** is an institutional-grade, real-time monitoring, governance review, execution performance benchmarking, and bot control web application for the Interactive Brokers (IBKR) algorithmic trading ecosystem, deployed serverless on **Google Cloud Run**.

---

## 🌐 Live Production Environment

| Attribute | Value / Endpoint |
|:---|:---|
| **Production Web URL** | [https://trading-dashboard-w2n5czslna-uc.a.run.app](https://trading-dashboard-w2n5czslna-uc.a.run.app) |
| **GCP Project** | `project-dfe26779-9849-4c97-9b6` |
| **Compute Engine Region** | `us-central1` (Iowa) |
| **Primary Telemetry Store** | Google Cloud Firestore (Native Mode) |
| **Secret Management** | Google Cloud Secret Manager |
| **Production Trading VM** | GCP VM running `tradingbot-bots` under Linux `systemd` |
| **Broker Interface** | Interactive Brokers TWS / IB Gateway API |

---

## 🧭 Role-Based Navigation Cards

Choose your role or immediate operational goal to quickly jump to the relevant section:

| If You Are... | Primary Goal | Recommended Jump Links |
|:---|:---|:---|
| 👨‍💼 **Trader / Operator** | Daily monitoring, market open/close checks, emergency stops | • [[Daily-Checklist-and-Runbook]]<br/>• [[Emergency-Procedures]]<br/>• [[Operator-Quickstart]] |
| 📊 **Quant / Strategist** | Analyzing alpha, Sharpe/Sortino ratios, execution slippage, learning models | • [[View-Performance-Scorecard]]<br/>• [[View-Governance-Review]]<br/>• [[View-Learning-Review]]<br/>• [[View-StockPicker]] |
| 💻 **Full-Stack Engineer** | Extending FastAPI routes, JavaScript components, Jinja2 templates | • [[Architecture-Deep-Dive]]<br/>• [[REST-API-Reference]]<br/>• [[Local-Development]] |
| ☁️ **DevOps / SRE** | Cloud Run deployments, Secret Manager vault, incident recovery | • [[Cloud-Run-Deployment]]<br/>• [[Security-and-Auth]]<br/>• [[Incident-Diagnostics-and-FAQ]] |

---

## 🏛️ Ecosystem High-Level Architecture

The dashboard serves as the central observability and control plane connecting to all repositories in the algorithmic ecosystem:

```mermaid
graph TD
    subgraph Config["Configuration & Vault"]
        T_CONFIG["tradingbot-config<br/>(Registries, Profiles, Calendars)"]
        T_SECRETS["GCP Secret Manager<br/>(API Keys, Passwords)"]
    end

    subgraph VM["Production Trading Runtime (GCP VM)"]
        T_SERVICES["tradingbot-services<br/>(Systemd Timers & Alerting)"]
        T_BOTS["tradingbot-bots<br/>(Universal SMA Fleet, Adaptive Agents)"]
    end

    subgraph Cloud["Cloud Infrastructure (Cloud Run & Firestore)"]
        T_STORE[("Google Firestore<br/>(Real-Time Telemetry & Logs)")]
        T_DASH["tradingbot-dashboard<br/>(FastAPI, Jinja2, Charting, Controls)"]
    end

    subgraph Offline["Offline Tooling"]
        T_TOOLS["tradingbot-tools<br/>(Backtesting, Parameter Lab, AST Auditor)"]
    end

    T_CONFIG --> T_BOTS
    T_SECRETS -.-> T_BOTS
    T_SECRETS -.-> T_DASH
    T_SERVICES --> T_BOTS
    T_BOTS -->|"Heartbeat & Fills"| T_STORE
    T_STORE -->|"Live Polling (15-30s)"| T_DASH
    T_DASH -->|"Bot Control RPC (X-API-Key)"| T_BOTS
    T_TOOLS -->|"Governance Proposals"| T_DASH
```

---

## 🚀 Active Production Fleet Overview

The trading system currently manages multi-bucket trend-following and adaptive option overlay strategies across core liquid symbols:

- **NVDA** (Nvidia Corp): High-beta tech equity. Operates dual upward/downward buckets with adaptive trailing stop and covered call overlay.
- **IWM** (Russell 2000 ETF): Broad small-cap exposure. Multi-bucket trend following with neutral regime participation.
- **MSFT** (Microsoft Corp): Large-cap tech stability and systematic swing trading.
- **CAT** (Caterpillar Inc): Cyclical industrial equity.
- **QQQ** (Invesco QQQ Trust): Tech benchmark swing and volatility harvesting.

Each symbol operates with:
- **10-Level Exit Cascade**: Trailing stops, dynamic profit targets, stop-loss guards, and time-based exits.
- **Dual-Mode Covered Call Engine**: Automated call writing against accumulated stock buckets to capture volatility premium.
- **Closed-Loop Feedback**: Live parameter tuning bounded within strict safety limits ($\pm35\%$).

---

## 📚 Wiki Pillar Navigation

### 1. Getting Started
- [[Home]] — This page
- [[Ecosystem-Map]] — Multi-repository architecture & relationship graph
- [[Operator-Quickstart]] — Fast onboarding & accessing the web UI
- [[Daily-Checklist-and-Runbook]] — Pre-market, intraday, and post-market procedures
- [[Emergency-Procedures]] — Kill switches, emergency flattening, and demotions

### 2. Dashboard Views
- [[View-Fleet-Overview]] — Multi-bot aggregate portfolio (`/`)
- [[View-Bot-Focus]] — Symbol deep dive, candlestick charts, and buckets (`/bot-focus`)
- [[View-Performance-Scorecard]] — Institutional benchmarking & SEC 605/606 (`/performance`)
- [[View-Governance-Review]] — Adaptive action ledger and threshold adjustments (`/governance-review`)
- [[View-Learning-Review]] — Nightly ML candidate review & regime analysis (`/learning-review`)
- [[View-StockPicker]] — Scanner, sentiment analysis, and bot provisioning (`/stockpicker`)
- [[View-PnL-Reporting]] — Statements, commission drag, and broker reconciliation (`/pnl-reporting`)

### 3. Architecture & Data Plane
- [[Architecture-Deep-Dive]] — FastAPI backend & vanilla JS frontend internals
- [[Firestore-Data-Dictionary]] — Full collection and document schema reference
- [[REST-API-Reference]] — Catalog of all ~42 REST API endpoints

### 4. Safety & Control
- [[Bot-Control-Protocol]] — VM proxy gateway, start/stop/reset commands
- [[Market-Hours-and-Safeguards]] — Session rules, 409 conflict checks, capital gating
- [[Security-and-Auth]] — GCP Secret Manager, access codes, and permissions

### 5. SRE & Development
- [[Cloud-Run-Deployment]] — CI/CD pipelines, Docker containerization, rollbacks
- [[Local-Development]] — Running the dashboard locally with mock and live data
- [[Incident-Diagnostics-and-FAQ]] — Error fingerprints, UI traps, and institutional FAQ

---
*For issues or questions regarding dashboard code, open a ticket or PR in the [tradingbot-dashboard repository](https://github.com/PowerStreamCoder/tradingbot-dashboard).*
