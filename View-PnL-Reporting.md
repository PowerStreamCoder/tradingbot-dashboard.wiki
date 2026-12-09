# 💰 P&L Reporting & Reconciliation (`/pnl-reporting`)

The **P&L Reporting** interface (`/pnl-reporting`) generates institutional financial statements, commission drag accounting, multi-timeframe equity metrics, and automated broker reconciliation reports.

---

## 📈 Multi-Timeframe Statement Engine

Powered by `services/pnl_statement_engine.py`, the reporting engine calculates performance across rolling periods:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ 📊 INSTITUTIONAL PORTFOLIO STATEMENT                                  [ EXPORT CSV ]   │
│ Period: [ Month-to-Date (MTD) ▾ ]       Dates: 2026-11-01 to 2026-11-19                │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ Gross Realized P&L:      +$8,450.00    Winning Trades:             64 (68.1%)          │
│ Option Premium Captured: +$1,820.00    Losing Trades:              30 (31.9%)          │
│ Unrealized P&L:          +$1,240.50    Profit Factor:                    2.34          │
│ Commission & Fees:         -$148.20    Max Drawdown:                    -3.8%          │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ NET REALIZED P&L:       +$10,121.80    SHARPE RATIO:                     2.18          │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

> [!NOTE]
> **Manual-trade & mark-provenance rules (Dec 2026):** P&L *statements* include all trades, but the performance scorecard and agent-efficiency statistics exclude manual dashboard entries/closures by default (`include_manual=true` overrides; see [[View-Performance-Scorecard]]). Option P&L is displayed with its mark provenance (`LIVE/STALE/MODEL/UNMARKED`) — treat `MODEL` marks as estimates in statements.

### Supported Timeframes:
- **`Intraday (Today)`**: Real-time snapshot from 09:30 EST to present.
- **`Week-to-Date (WTD)`**: Monday market open through current session.
- **`Month-to-Date (MTD)`**: 1st calendar day of current month.
- **`Year-to-Date (YTD)`**: Annual cumulative performance.
- **`Custom Range`**: Arbitrary date picker querying historical trade records.

---

## 💸 Transaction Cost & Commission Drag Accounting

Institutional alpha requires precise transaction cost analysis (TCA). The dashboard models exact broker fee structures:

### Fee Components Deducted from Gross Returns:
1. **IBKR Tiered Brokerage Commissions**:
   - Estimated at $\approx \$0.005$ per share (minimum $\$1.00$ per order).
   - Option contracts: $\approx \$0.65$ per contract.
2. **SEC Section 31 Transaction Fees**:
   - Applied to all equity and option sales ($\approx \$0.0000278 \times \text{Principal}$).
3. **FINRA Trading Activity Fee (TAF)**:
   - Applied per share sold ($\approx \$0.000166$ per share, capped at $\$8.30$ per trade).
4. **Exchange Liquidity Fees & Rebates**:
   - Accounts for maker rebates vs taker fee deductions based on order routing.

---

## 🤝 Interactive Brokers Reconciliation Protocol

One of the most critical responsibilities of the reporting engine is detecting desynchronizations between internal bot records and actual Interactive Brokers balances:

```mermaid
flowchart LR
    A["Bot Trade Telemetry<br/>('trades' collection)"] --> C{"Reconciliation Engine<br/>Tolerance: ±$0.02"}
    B["IBKR Daily Flex Query<br/>(Broker Statement API)"] --> C
    C -- "Match" --> D["Status: RECONCILED (Green)"]
    C -- "Discrepancy" --> E["Status: MISMATCH (Red Alert)<br/>Generate Audit Report"]
```

### Reconciliation Criteria:
- **Quantity Match**: Net shares bought/sold must match exactly.
- **Fill Price Tolerance**: Realized trade execution price must match within broker rounding ($\pm \$0.001$).
- **Net Cash P&L**: Dollar differential must remain below $\pm \$0.02$.
- Any trade failing reconciliation triggers a visual warning pill and an automated entry in `tradingbot-documentation/bug-resolution/BUG_RESOLUTION_LOG.md`.

---

## 📥 Data Export & Downstream Integration

- **`[ Export CSV ]`**: Generates a standard comma-separated ledger file containing all individual fills, timestamps, order IDs, gross P&L, commissions, and net P&L. Compatible with Excel, Google Sheets, and tax software.
- **`[ Export JSON ]`**: Serialized JSON payload formatted for external quant backtesting harnesses or custom portfolio management systems.
- **API Endpoint**: `GET /api/trade-history/export?format=csv&start_date=2026-11-01`

---
*Next: Explore the system architecture in [[Architecture-Deep-Dive]].*
