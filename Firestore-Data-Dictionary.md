# 🗄️ Firestore Collections & Data Dictionary

Google Cloud Firestore (Native Mode) serves as the centralized, real-time persistence layer connecting the production trading VM runtime (`tradingbot-bots`) with the Cloud Run dashboard (`tradingbot-dashboard`).

---

## 📚 Collection Summary

| Collection Name | Write Frequency | Written By | Primary Read Path in Dashboard |
|:---|:---|:---|:---|
| **`bot_overview`** | Every 15–30s | VM Bot Runtime | `GET /api/bot-overview` (Fleet Overview & Top Cards) |
| **`bot_status`** | Every 30s | VM Base Bot | `GET /api/bot-status/{symbol}` (Heartbeat & Status Tiles) |
| **`historical_bars`** | Every 1m / 5m | Live Bar Engine | `GET /api/historical-bars/{symbol}` (Candlestick Charts) |
| **`trades`** | On every fill | Execution Engine | `GET /api/trade-history/all` (P&L Statements, Scorecard) |
| **`bot_logs`** | On log event | Python Logger | `GET /api/logs` (Live Terminal Console) |
| **`applied_changes`** | On adaptive shift | Feedback Agent | `GET /api/applied-changes` (Governance Review) |
| **`learning_candidates`**| Nightly | Learning Engine | `GET /api/learning-candidates` (Learning Review) |
| **`stock_picks`** | On scan run | StockPicker | `GET /api/stock-picks` (StockPicker Screener) |
| **`option_events`** | On option fill | Covered Call Eng | `GET /api/option-events/{id}` (Option Overlay Panel) |

---

## 📑 Detailed Collection Schemas

### 1. Collection: `bot_status`
- **Document ID**: Symbol identifier (e.g. `NVDA`, `IWM`, `MSFT`).
- **Purpose**: Real-time heartbeat used to verify bot process vitality.

```json
{
  "symbol": "NVDA",
  "status": "RUNNING",
  "last_heartbeat": "2026-11-19T10:24:00.120Z",
  "pid": 14820,
  "regime": "BULL",
  "mode": "LIVE_TRADING",
  "uptime_seconds": 5420,
  "active_buckets_count": 2,
  "version": "v5.2.0"
}
```

---

### 2. Collection: `bot_overview`
- **Document ID**: `portfolio_summary` or symbol-specific doc.
- **Purpose**: High-level position sizing and directional bucket breakdowns.

```json
{
  "symbol": "NVDA",
  "current_price": 146.50,
  "day_change_pct": 2.14,
  "total_shares": 25,
  "avg_cost": 144.92,
  "unrealized_pnl": 39.50,
  "realized_pnl": 450.00,
  "buckets": [
    {
      "bucket_group": "UPWARD",
      "bucket_id": 1,
      "size": 10,
      "avg_cost": 144.50,
      "stop_loss": 143.00,
      "profit_target": 152.00,
      "entry_time": "2026-11-19T09:35:12Z"
    },
    {
      "bucket_group": "UPWARD",
      "bucket_id": 2,
      "size": 15,
      "avg_cost": 145.20,
      "stop_loss": 144.10,
      "profit_target": 154.00,
      "entry_time": "2026-11-19T09:48:40Z"
    }
  ],
  "covered_call": {
    "contract": "NVDA 261127C00155000",
    "strike": 155.00,
    "delta": 0.24,
    "premium_received": 245.00,
    "open_option_pnl": 35.00
  }
}
```

---

### 3. Collection: `historical_bars`
- **Document ID**: Formatted as `{symbol}_{timeframe}_{timestamp}`.
- **Purpose**: Provides OHLCV candlestick data and calculated moving averages.

```json
{
  "symbol": "NVDA",
  "timeframe": "1m",
  "timestamp": "2026-11-19T10:24:00Z",
  "open": 146.40,
  "high": 146.55,
  "low": 146.38,
  "close": 146.50,
  "volume": 28450,
  "sma_fast": 146.20,
  "sma_medium": 145.40,
  "sma_trend": 142.10
}
```

---

### 4. Collection: `trades`
- **Document ID**: Unique trade execution ID (e.g. `TRD-20261119-0042`).
- **Purpose**: Complete execution audit trail for SEC Rule 605 benchmarking and P&L statements.

```json
{
  "trade_id": "TRD-20261119-0042",
  "bot_id": "NVDA-SMA5-200",
  "symbol": "NVDA",
  "side": "BUY",
  "qty": 10,
  "fill_price": 146.48,
  "signal_price": 146.45,
  "slippage": 0.03,
  "broker_order_id": "IB-9841285",
  "commission": 1.00,
  "timestamp": "2026-11-19T10:14:02.340Z",
  "bucket_group": "UPWARD",
  "bucket_id": 1,
  "execution_status": "CONFIRMED",
  "reconciled": true
}
```

---

### 5. Collection: `applied_changes`
- **Document ID**: Auto-generated document ID.
- **Purpose**: Living ledger of autonomous adaptive agent adjustments.

```json
{
  "timestamp": "2026-11-19T10:12:45Z",
  "symbol": "NVDA",
  "agent": "AdaptiveFeedbackAgent",
  "parameter": "trailing_stop_pct",
  "old_value": 0.025,
  "new_value": 0.021,
  "baseline_value": 0.025,
  "drift_pct": -16.0,
  "within_safety_bounds": true,
  "reason": "ATR increased by 22% over 1-hour window; tightening trailing stop to protect unrealized gains"
}
```

---

## 🗃️ Indexing & Performance Rules

To ensure query performance remains $<200\text{ ms}$:
1. **Composite Indexes**:
   - `trades`: Composite index on `(symbol ASC, timestamp DESC)`.
   - `bot_logs`: Composite index on `(botId ASC, timestamp DESC)`.
   - `applied_changes`: Composite index on `(symbol ASC, timestamp DESC)`.
2. **TTL (Time-To-Live) Policies**:
   - `bot_logs`: Documents older than **30 days** automatically expire via Firestore TTL policy to manage storage costs.
   - `historical_bars`: 1-minute intraday bars expire after **14 days** (macro daily bars persist indefinitely).

---
*Next: Review all backend endpoints in [[REST-API-Reference]].*
