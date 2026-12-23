# 🏠 TradingBot Dashboard — Mission Control

![Ecosystem](https://img.shields.io/badge/Ecosystem-v6.0-39c5cf?style=flat-square) ![Updated](https://img.shields.io/badge/Updated-23%20Dec%202026-bc8cff?style=flat-square) ![Platform](https://img.shields.io/badge/Cloud%20Run-us--central1-58a6ff?style=flat-square) ![Broker](https://img.shields.io/badge/Broker-IBKR-3fb68b?style=flat-square) ![Fleet](https://img.shields.io/badge/Fleet-8%20bots%20paper-d29922?style=flat-square)



Welcome to the **TradingBot Dashboard Wiki** (updated **23 Dec 2026** — see [[Trading-Engine-Whats-New]] for everything that changed since the November edition).

The **TradingBot Dashboard** is an institutional-grade, real-time monitoring, governance review, execution performance benchmarking, and bot control web application for the Interactive Brokers (IBKR) algorithmic trading ecosystem, deployed serverless on **Google Cloud Run**.

> [!IMPORTANT]
> **Headline engine changes (as of 23 Dec 2026):** the MTF entry veto is **removed** (live gates are Regime + 0.60× RVOL floor); the Opportunity → Exposure engine is **Phase 3 live** on all six canaries (unrestricted, no OE-only flags; QQQ off); exits use an **11-level cascade** with fleet-wide daily-loss (5%) and $250k gross-exposure brakes, single-stop broker reconciliation (`STP` → `TRA` → none while short call is live), and a fleet cancel-all kill switch; collars/PMCC are **disabled pending IBKR Level 2/3**; a pre-market **thesis sentinel** re-scores open positions; dashboard auth is **TOTP and fail-closed in production**; live gateway `:4001` persists settings on a host volume with a full post-launch smoke gate.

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
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
graph TD
    subgraph Config["Configuration & Vault"]
        T_CONFIG["tradingbot-bots/config<br/>(Registries, Profiles, Calendars)"]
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

Eight bots are enabled in `tradingbot-bots/config/bots.json` (canonical in-repo registry since #594; the former `tradingbot-config` repo is deleted) — seven SMA-crossover bots plus the `spy_swing` daily-swing **shadow** bot — all on the **paper profile** (paper execution on the live read-only quote feed). `cc_mode` sets the objective — neither mode has a fixed holding period (the former 7–14 day INCOME hold floor was retired in bots#502; measured INCOME median hold ~21–22h, core-capped at 144h):

| Symbol | `cc_mode` | Covered calls | Opportunity Engine |
|:---|:---|:---|:---|
| **NVDA** | TOTAL_RETURN | On | **Live** (Phase 3 canary, `opp-cal-v1-37d05b94`) |
| **IWM** | INCOME | On | **Live** (Phase 3 canary, `opp-cal-v1-37d05b94`) |
| **MSFT** | TOTAL_RETURN | On | **Live** (Phase 3 canary, `opp-cal-v1-37d05b94`) |
| **CAT** | TOTAL_RETURN | Off (long + short capable) | **Live** (Phase 3 canary, `opp-cal-v1-37d05b94`) |
| **QQQ** | INCOME | On | **Off** |
| **AFRM** | TOTAL_RETURN | Off | **Live** (Phase 3 canary, `opp-cal-v1-37d05b94`) |
| **INSW** | TOTAL_RETURN (`strategy_track`: GROWTH) | Off | **Live** (Phase 3 canary, `opp-cal-v1-37d05b94`) |
| **SPY** (`spy_swing`) | daily Donchian/SMA200 plugin (#730 Phase C) | Off | **Shadow only** — records signals, places no orders (state persists across nightly restarts, PR #830) |

> [!NOTE]
> Canonical registry is `tradingbot-bots/config/bots.json` (8 bots incl. SPY shadow). Dashboard load order: sibling `tradingbot-bots/config/bots.json` → bundled mirror `config/bots.json` (currently identical, 8 bots) → Firestore-provisioned entries.

Each symbol operates with:
- **11-Level Exit Cascade**: `overnight_gap → emergency → stop_loss → atr_stop → peak_giveback_shield → trailing_stop → regime_flip → sma_slope → profit_target → max_hold → hold`, plus the Friday/weekend guard (carry only with ≥1.5R cushion) and the nightly overnight-hold gate (median gap ≤ 0.75× stop width, #607).
- **Runtime-derived covered calls** (assignment-tolerant; **1-DTE tenor fleet-wide since 2026-12-12 — ordinary stock exits defer to call expiry, ITM expiry assigns at the strike, no buy-to-close except risk exits / negative combined-profit check**; no operator CC knobs). Protective collars and PMCC are **disabled pending IBKR Level 2/3 options permission** (bots PR #820; account holds Level 1 only).
- **Fleet risk brakes**: restart-proof daily-loss halt at **−5%**, hard **$250k** fleet gross-exposure cap, fleet cancel-all kill switch.
- **Closed-loop feedback** bounded within strict safety limits ($\pm35\%$), now with provenance/CF measurement on [[View-Agent-Efficiency]].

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
- [[View-Bot-Focus]] — Symbol deep dive, 1h price chart, and positions (`/bot-focus`)
- [[View-Performance-Scorecard]] — Institutional benchmarking & SEC 605/606 (`/performance`)
- [[View-Agent-Efficiency]] — Agent scorecards, CF attribution, opportunity quality (`/agent-efficiency`) 🆕
- [[View-Audit-Review]] — Trade Log Auditor runs & findings (`/audit-review`) 🆕
- [[View-Governance-Review]] — Adaptive action ledger and threshold adjustments (`/governance-review`)
- [[View-Learning-Review]] — Nightly ML candidate review & regime analysis (`/learning-review`)
- [[View-StockPicker]] — Scanner, sentiment analysis, and bot provisioning (`/bot-focus?show=stockpicker`)
- [[View-PnL-Reporting]] — Statements, commission drag, and broker reconciliation (`/pnl-reporting`)

### 3. Architecture & Data Plane
- [[Architecture-Deep-Dive]] — FastAPI backend & vanilla JS frontend internals
- [[Agents-in-the-Engine]] — 🤖 Orchestrator, adaptive agents, feedback/learning/auditor roster, intents & contracts 🆕
- [[Firestore-Data-Dictionary]] — Full collection and document schema reference
- [[REST-API-Reference]] — Catalog of all ~90 REST API endpoints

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
