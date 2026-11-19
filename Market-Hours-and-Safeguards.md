# 🛡️ Market Hours Enforcement & Execution Safeguards

To prevent catastrophic execution errors, slippage in illiquid overnight markets, and accidental capital liquidation, the dashboard enforces **strict institutional execution safeguards**.

---

## ⏰ Market Hours Engine (`market_hours.py`)

The dashboard vendors an exact copy of `tradingbot-bots/trading/market_hours.py` to maintain 100% session fidelity between the frontend and the execution runtime.

### Session Classifications (US Equities / Eastern Time):

```
04:00                09:30                            16:00               20:00
  │   PRE-MARKET       │    REGULAR TRADING HOURS (RTH) │   POST-MARKET      │   CLOSED
  ├────────────────────┼────────────────────────────────┼────────────────────┤
  │ Restricted Orders  │ Full Algorithmic Execution     │ Close-Only Mode    │ All Orders Blocked
```

1. **Regular Trading Hours (RTH)**: `09:30 - 16:00 EST`. Standard algorithmic trading session. All entry, exit, and option overlay operations permitted.
2. **Pre-Market**: `04:00 - 09:30 EST`. Telemetry active; new orders restricted unless explicitly configured with `allow_extended_hours=true`.
3. **Post-Market**: `16:00 - 20:00 EST`. Close-only operations; positions cannot be opened.
4. **Market Closed / Holidays**: Overnight and official NYSE/NASDAQ holidays (New Year's Day, MLK Day, Washington's Birthday, Good Friday, Memorial Day, Juneteenth, Independence Day, Labor Day, Thanksgiving, Christmas).

---

## 🚫 The 409 Conflict Rule for Manual Orders (Issue #98)

A critical safety finding occurred when manual orders submitted during off-hours lingered in broker order books and executed into illiquid market openings with extreme slippage.

### Safeguard Implementation:
Whenever a manual order is submitted via `POST /api/create-position` or `POST /api/close-position`:
1. The endpoint inspects the target symbol's resolved market schedule via `market_hours.py`.
2. If the current time is outside the allowed session, the server **immediately aborts the request** with `HTTP 409 Conflict`:

```json
{
  "error": "MARKET_CLOSED_CONFLICT",
  "message": "Manual orders for NVDA are rejected outside Regular Trading Hours (RTH). Current session: CLOSED.",
  "status_code": 409,
  "market_status": "CLOSED",
  "next_open": "2026-11-20T09:30:00-05:00"
}
```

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

If `bucket_group` or `bucket_id` is missing or mismatched against live Firestore records, the endpoint rejects the request with `422 Unprocessable Entity`.

---

## 💰 Capital-Gated Allocation Barriers

To protect against runaway position sizing:
- **Max Capital Cap**: Each bot is configured with a strict `max_capital` limit in `bots.json`.
- **Pre-Order Validation**: Before `POST /api/create-position` dispatches an order to the VM, the dashboard verifies:
  $$\text{Existing Position Value} + \text{New Order Value} \le \text{Max Capital}$$
- If the new order exceeds the cap, the order is blocked with a validation error.

---
*Next: Learn how secrets and credentials are managed in [[Security-and-Auth]].*
