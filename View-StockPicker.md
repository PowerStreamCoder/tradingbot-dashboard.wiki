# 🎯 StockPicker Screener & Bot Provisioning (`/stockpicker`)

The **StockPicker** interface (`/stockpicker`) is an autonomous multi-symbol screening, sentiment analysis, and bot provisioning engine that identifies high-probability trading opportunities across the US equity universe.

> [!IMPORTANT]
> **Two different "sentinels" — don't confuse them.** (1) This page's old subtitle called StockPicker a "Regime Sentinel"; (2) the **In-Flight Thesis Sentinel** (#214) is a separate pre-market *risk monitor for open positions* whose admin endpoints happen to live under `/api/stock-picks/sentinel/*` (`status`, `audit`, `audit/internal`, `toggle`). It never generates trades. See [[View-Bot-Focus]] §6 and [[Trading-Engine-Whats-New]] §6.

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

## 🚀 Single-Click Bot Provisioning (🆕 zero-config, #592/#189)

When an operator or supervisor approves a pick:
1. Click **`[ PROVISION BOT ]`** on the candidate card (custom capital/ATR/CC overrides optional; operator `thesis` is captured for the opportunity dataset).
2. The dashboard calls `POST /api/stock-picks/provision-bot`, which builds the **complete `bot_params`** (template + expert-advisor advice from `GET /api/stock-picks/parameter-advice` + score/track context) and forwards the full payload to the VM `POST /provision-bot` with `X-API-Key`.
3. The VM persists params + registry entry into the **runtime dir** (`TRADINGBOT_RUNTIME_DIR`) — **no git-tracked `bots.json` edit, no fleet restart**. `bot_manager` discovers the bot at its next start; if the caller omits params/client_id, the VM falls back to the Firestore `bots` doc.
4. Provisioned bots merge into the dashboard registry from `stock_picks/current.already_accepted`, so they survive Cloud Run redeploys and appear on Fleet Overview immediately.

> [!NOTE]
> The earnings-date lookup behind candidate enrichment had an import bug fixed on 9 Dec (`get_yahoo_crumb_and_cookies` now imported locally in `fetch_earnings_date`) — stale earnings dates no longer silently blank out.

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
