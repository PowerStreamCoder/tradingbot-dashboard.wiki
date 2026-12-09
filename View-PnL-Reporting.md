# 💰 P&L Reporting & Reconciliation (`/pnl-reporting`)

The **P&L Reporting** interface (`/pnl-reporting`) generates institutional financial statements, commission drag accounting, multi-timeframe equity metrics, and automated broker reconciliation reports.

---

## 📈 Multi-Timeframe Statement Engine

Powered by `services/pnl_statement_engine.py`, the reporting engine calculates performance across rolling periods:

| 💰 Gross realized P&L | 🧾 Option premium | 📉 Commissions | 🏁 **Net realized P&L** |
|:--:|:--:|:--:|:--:|
| \+\$8,450.00 | \+\$1,820.00 | −\$148.20 | ****\+\$10,121.80**** |

| 🌐 Unrealized P&L | 🎯 Win rate | ⚖️ Profit factor | 📉 Max drawdown | ⚡ Sharpe |
|:--:|:--:|:--:|:--:|:--:|
| \+\$1,240.50 | 68.1% (64W / 30L) | 2.34 | −3.8% | 2.18 |

> [!TIP]
> Export any statement with **[ Export CSV ]** / **[ Export JSON ]** (see § Data Export below).

> [!NOTE]
> **Manual-trade & mark-provenance rules (Dec 2026):** P&L *statements* include all trades, but the performance scorecard and agent-efficiency statistics exclude manual dashboard entries/closures by default (`include_manual=true` overrides; see [[View-Performance-Scorecard]]). Option P&L is displayed with its mark provenance (`LIVE/STALE/MODEL/UNMARKED`) — treat `MODEL` marks as estimates in statements.


### Supported Timeframes (actual tabs)

The statement page tabs are **1D · 1W · 1M · QTD · YTD · 1Y · ALL** with code-defined starts (`pnl_statement_engine.py`): 1D = today (UTC midnight), 1W = now−7d, 1M = now−30d, QTD = calendar quarter start, YTD = Jan 1, 1Y = now−365d, ALL = 2020-01-01. There is **no** Monday-based WTD, month-start MTD, or custom-range picker (older wiki text claimed all three).

> Example figures on this page are an independent illustrative snapshot — they do not reconcile to the Fleet Overview examples.

## 💸 Transaction Cost & Commission Drag Accounting (as implemented)

The statement engine's commission estimate is deliberately simple: **logged commission when present, otherwise $0.005/share with a $1.00 minimum per side (round trip ×2)**. That is the whole model — SEC Section 31 fees, FINRA TAF, per-contract option commissions, and exchange rebates are **real IBKR tariffs but are not separately modelled** in this engine; do not present the estimate as an itemised tariff breakdown.

---

## 🤝 Interactive Brokers Reconciliation (as implemented)

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart LR
    A["Bot trade telemetry<br/>(trades collection)"] --> C{"Validation<br/>tolerance: $0.10 gross P&L"}
    B["IBKR execution reports<br/>(reqExecutions realizedPNL)"] --> C
    C -- "matches" --> D["✅ validation.matches = true"]
    C -- "differs" --> E["⚠️ mismatch → auditor pnl_mismatch finding"]
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef ok fill:#12291c,stroke:#3fb68b,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    class A,B cloud
    class D ok
    class E warn
```

- **Source**: per-trade IBKR execution reports (`realizedPNL` via `reqExecutions`) — there is **no Daily Flex Query / Broker Statement API** ingestion in current code.
- **Criterion**: bot gross P&L vs execution-report realized P&L within **$0.10** (`pnl_sync.py`; auditor `pnl_mismatch` tolerance 0.1). Results land as per-trade `validation.validated/matches` and surface via [[View-Audit-Review]] / the scorecard — there is no RECONCILED/MISMATCH statement status and **no automatic bug-log entry**.

---

## 📥 Data Export & Downstream Integration

- **[ Export CSV ]** (page button): exports the *current statement attribution* client-side (`pnl-reporting.js`). There is **no Export JSON** button.
- **Legacy trade-history endpoint**: `GET /api/trade-history/export?start_month=YYYY-MM&end_month=YYYY-MM` returns an **.xlsx** workbook (month params are required). The wiki's old `?format=csv&start_date=` form does not exist.
- **JSON access**: use `GET /api/trade-history/all` / `GET /api/pnl-statement` for machine-readable data.

---
*Next: Explore the system architecture in [[Architecture-Deep-Dive]].*
