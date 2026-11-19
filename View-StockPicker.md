# 🎯 StockPicker Screener & Regime Sentinel (`/stockpicker`)

The **StockPicker** interface (`/stockpicker`) is an autonomous multi-symbol screening, sentiment analysis, and bot provisioning engine that identifies high-probability trading opportunities across the US equity universe.

---

## 🔍 Screening Pipeline & Mechanics

The StockPicker pipeline evaluates hundreds of liquid equities to surface the **Top-5 daily candidates**:

```mermaid
flowchart TD
    Universe["Equity Universe (S&P 500 / Russell 2000)"] --> Filter1["Liquidity & Volatility Filter<br/>(Vol > 1.5M shares, ATR > $1.50)"]
    Filter1 --> Filter2["Technical Momentum Engine<br/>(SMA Crossover, Trend Slope, RSI)"]
    Filter2 --> Filter3["Macro & Sentiment Fusion<br/>(NewsAPI, Finnhub, SEC EDGAR)"]
    Filter3 --> Scorecard["Composite Score Calculation (0-100)"]
    Scorecard --> Output["Top-5 Ranked Picks on Dashboard"]
```

---

## 🌐 External Data Provider Integrations

To enrich pure technical price data, StockPicker leverages specialized external financial APIs (secured via GCP Secret Manager):

| Data Provider | Secret Manager Key | Role in Screening |
|:---|:---|:---|
| **Finnhub** | `FINNHUB_API_KEY` | Real-time equity quote verification, company news sentiment, and insider sentiment metrics. |
| **NewsAPI** | `NEWSAPI_KEY` | Aggregated financial news headlines and NLP polarity analysis for breaking company events. |
| **AlphaVantage** | `ALPHAVANTAGE_API_KEY` | Sector rotation trends, macro treasury yields, and multi-timeframe moving averages. |
| **SEC EDGAR** | `SEC_USER_AGENT` | Monitoring 8-K material event filings and 10-Q earnings announcements. |

---

## 📊 Ranked Picks Interface

The dashboard displays candidates in order of composite score:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ 🎯 TOP STOCKPICKS — SESSION 2026-11-19                                  [ RUN SCAN ⟳ ] │
│ Symbol  Sector       Price    Score   Technical   Sentiment   Regime      Action       │
│ AMD     Semis        $138.40  94.2    BULLISH     +0.78       TRENDING    [PROVISION]  │
│ PLTR    Software     $62.10   89.5    BULLISH     +0.84       TRENDING    [PROVISION]  │
│ UBER    Mobility     $74.20   83.1    NEUTRAL     +0.42       RANGING     [PROVISION]  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### Candidate Metrics:
- **`Score`**: Composite suitability index ($0 - 100$) combining trend clarity, liquidity, and news sentiment.
- **`Technical Rating`**: Trend strength based on 1-hour and 4-hour moving average alignments.
- **`Sentiment Score`**: Polarity ranging from $-1.0$ (bearish) to $+1.0$ (bullish).
- **`Regime`**: Anticipated volatility regime for the candidate symbol.

---

## 🚀 Single-Click Bot Provisioning

When an operator or supervisor approves a pick:
1. Click the **`[ PROVISION BOT ]`** button on the candidate card.
2. The dashboard calls `POST /api/stock-picks/provision-bot`:
   - Queries `GET /api/stock-picks/parameter-advice` for optimal fast/medium/trend SMA parameters and bucket sizing.
   - Appends the symbol configuration entry to `bots.json`.
   - Provisions the bot under paper trading mode first to verify live feed stability.
   - Updates the Fleet Overview with the new bot tile.

---

## 🛡️ Sentinel Circuit Breakers & Rate Limits

Because multi-symbol scanning involves intensive external API calls and CPU processing:
1. **Concurrency Lock (`_stockpicker_lock`)**:
   - Only **one** scan can execute at a time. If an operator triggers a scan while another is running, the API responds with `409 Conflict: Scan already in progress`.
2. **Hourly Rate Limiter**:
   - The system enforces a strict limit: maximum **5 scans per hour** per session to protect API quotas.
3. **Background Execution**:
   - Scans execute in a background thread pool (`ThreadPoolExecutor(max_workers=1)`) so the web dashboard remains fully responsive.

---
*Next: Explore financial reporting and audit tools in [[View-PnL-Reporting]].*
