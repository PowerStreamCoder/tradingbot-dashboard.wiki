# 🛡️ Market Hours Enforcement & Execution Safeguards

To prevent catastrophic execution errors, slippage in illiquid overnight markets, and accidental capital liquidation, the dashboard enforces **strict institutional execution safeguards**.

---

## ⏰ Market Hours Engine (`market_hours.py`)

The dashboard vendors an exact copy of `tradingbot-bots/trading/market_hours.py` to maintain 100% session fidelity between the frontend and the execution runtime.

### Session Classifications (US Equities / Eastern Time):

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart LR
    PRE["🌆 Pre-market<br/>04:00 – 09:30<br/>restricted orders"] --> RTH["☀️ Regular hours<br/>09:30 – 16:00<br/>full execution"] --> POST["🌇 Post-market<br/>16:00 – 20:00<br/>close-only"] --> CLOSED["🌙 Closed<br/>overnight + holidays<br/>all orders blocked"]
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef ok fill:#12291c,stroke:#3fb68b,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    class PRE warn
    class RTH ok
    class POST cloud
    class CLOSED danger
```

1. **Regular Trading Hours (RTH)**: `09:30 - 16:00 EST`. Standard algorithmic trading session. All entry, exit, and option overlay operations permitted.
2. **Pre-Market**: `04:00 - 09:30 EST`. Telemetry active; new orders restricted unless explicitly configured with `allow_extended_hours=true`.
3. **Post-Market**: `16:00 - 20:00 EST`. Close-only operations; positions cannot be opened.
4. **Market Closed / Holidays**: Overnight and official NYSE/NASDAQ holidays (New Year's Day, MLK Day, Washington's Birthday, Good Friday, Memorial Day, Juneteenth, Independence Day, Labor Day, Thanksgiving, Christmas).

---

## 🚫 The 409 Conflict Rule for Manual Orders (Issue #98)

A critical safety finding occurred when manual orders submitted during off-hours lingered in broker order books and executed into illiquid market openings with extreme slippage.

### Safeguard Implementation:
Whenever a manual order is submitted through the Cloud Run Dashboard via `POST /api/create-position` or `POST /api/close-position`:
1. The endpoint inspects the target symbol's resolved market schedule via `market_hours.py`.
2. If the current time is outside the allowed session, the dashboard server **immediately aborts the request** with `HTTP 409 Conflict` (D16):

```json
{
  "error": "MARKET_CLOSED_CONFLICT",
  "message": "Manual orders for NVDA are rejected outside Regular Trading Hours (RTH). Current session: CLOSED.",
  "status_code": 409,
  "market_status": "CLOSED",
  "next_open": "2026-11-20T09:30:00-05:00"
}
```

> **Note on Engine vs Dashboard Safeguards**: The HTTP 409 gate is enforced at the dashboard web application layer for operator UI actions. In the automated trading engine on the VM, order routing outside Regular Trading Hours is independently rejected by `ExecutionManager` enforcing `INV_RTH_ORDER_ROUTING`.

---

## 🎯 Bucket Disambiguation Safeguard (Issue #65)

The trading fleet operates a dual-bucket strategy:
- **Upward Buckets**: Trend-following long positions entered on bullish momentum.
- **Downward Buckets**: Short or inverse hedging positions entered on bearish momentum.

### The Conflict Problem:
In earlier versions, closing a position by specifying only the symbol (`NVDA`) created ambiguity: if both an upward bucket and a downward bucket were active, closing "10 shares" could liquidate the wrong directional tranche.

### The Mandatory Scoped Identifier Rule:
The API requires explicit **`(bucket_group, bucket_id)`** scoping:

```json
// Valid Request: Unambiguous Target
{
  "symbol": "NVDA",
  "bucket_group": "UPWARD",
  "bucket_id": 1
}
```

If `bucket_group` or `bucket_id` is missing, the endpoint rejects the request with `400` ("Missing required fields"); a mismatched scope is rejected downstream when the bot cannot resolve the `(bucket_group, bucket_id)` pair — the scoped pair is passed through raw (downward display ids 6–10 normalize to 1–5 engine-side) with no fixed bucket-id range assumption (#65/#282).

---

## 🚦 Fleet-Wide Risk Brakes (#493) — automatic, restart-proof

These live in the engine (not the dashboard) and apply even if an operator is watching a single bot:

| Brake | Trigger | Behaviour |
|:---|:---|:---|
| **Daily-loss brake** | Fleet loss ≥ **5%** (`daily_loss_limit_pct`, default) from the ET-day baseline, per account | New entries halted for the rest of the ET day. State persisted in shared `daily_loss_state.json` (OS-locked): survives restarts, corrupt state fails closed (halted, file preserved). Liquidation on trip is opt-in (`daily_loss_liquidate=False` default) and claimed once per symbol. |
| **Hard gross-exposure cap** | Would exceed **$180,000** fleet gross (further tightened by NetLiquidation ×1.0 and `TRADINGBOT_FLEET_GROSS_CAP_USD`; env can only tighten) | Entry reservations refused atomically (30s TTL reservations; live positions never expire from the ledger). Corrupt ledger fails closed. |
| **Fleet cancel-all** | Operator action (typed confirmation) | Sticky halt of all entries until explicit `clear`; see [[Bot-Control-Protocol]] §6. |
| **Friday/weekend guard** | Last session before a closure (Fri 15:30 ET cutoff; early-close 12:30 ET) | Carry overnight only with profit cushion ≥ **1.5R**; ≤0 flattens all. An open short call defers the exit — stock is never dumped under a written call. |
| **Overnight-hold gate (#607)** | Every session, at the `hold` cascade branch | Carry only if the symbol's median absolute overnight gap (≤10 sessions, min 5) ≤ **0.75 × effective stop width**, quote ≤120s old on a realtime feed — otherwise exit. Also blocks new entries in the last 60 minutes. |
| **Re-entry suppression** | After defensive exits (`_shield`, break-even, time-decay, stops) | 4-bar (20 min) cooldown before re-entry, early-cleared 0.2×ATR past the exit peak. |

> [!NOTE]
> The profiles' `orchestrator.max_portfolio_drawdown_pct = 3.5%` and `max_portfolio_gross_exposure_usd = 180000` feed the separate portfolio risk *arbiter*, which is **default-off** (`enable_portfolio_risk_arbitration=False`). Do not confuse the 3.5% arbiter setting with the always-on 5% daily-loss brake above.

---

## 💰 Capital-Gated Allocation Barriers

To protect against runaway position sizing:
- **Dashboard Pre-Order Validation**: Before `POST /api/create-position` dispatches a manual order to the VM, the dashboard verifies:
  $$\text{Existing Position Value} + \text{New Order Value} \le \text{Max Capital}$$
  If the manual order exceeds the configured cap, the order is blocked with a validation error.
- **Core Engine Sizing Safeguard**: In the core trading engine, position sizing is strictly bounded by `position_max_capital` (defined in bot profiles and JSON configs). During order preparation in `BasePaperTrader`, share sizing is automatically capped:
  $$\text{Quantity} = \min\left(\text{Target Quantity},\ \left\lfloor\frac{\text{position\_max\_capital}}{\text{Current Price}}\right\rfloor\right)$$
  Preventing unintended capital exposure without relying on phantom top-level schema fields.

---
*Next: Learn how secrets and credentials are managed in [[Security-and-Auth]].*
