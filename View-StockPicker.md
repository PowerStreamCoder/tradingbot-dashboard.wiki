# 🎯 StockPicker Screener & Bot Provisioning (`/bot-focus?show=stockpicker`)

The **StockPicker** tab (`/bot-focus?show=stockpicker` — a tab on Bot Focus, not a standalone page route) is an autonomous multi-symbol screening, sentiment analysis, and bot provisioning engine that identifies high-probability trading opportunities across the US equity universe.

> [!IMPORTANT]
> **Two different "sentinels" — don't confuse them.** (1) This page's old subtitle called StockPicker a "Regime Sentinel"; (2) the **In-Flight Thesis Sentinel** (#214) is a separate pre-market *risk monitor for open positions* whose admin endpoints happen to live under `/api/stock-picks/sentinel/*` (`status`, `audit`, `audit/internal`, `toggle`). It never generates trades. See [[View-Bot-Focus]] §6 and [[Trading-Engine-Whats-New]] §6.

---

## 🔍 Screening Pipeline & Mechanics

The StockPicker pipeline evaluates hundreds of liquid equities to surface the **Top-5 daily candidates**:

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart TD
    H["1️⃣ Hydrate<br/>bots · history · IC weights"] --> N["2️⃣ Fetch news (last 24h)<br/>NewsAPI · Finnhub · Alpha Vantage"]
    N --> R["3️⃣ Rank explosiveness<br/>Gemini/heuristic · threshold ≥ 7.5 (≥8.5 bear)"]
    R --> G["4️⃣ Growth track<br/>SPY-regime-tilted fundamentals + regime discovery"]
    G --> I["5️⃣ Income screener (top 15)"]
    I --> P["6️⃣ Partition & promote<br/>fresh candidates → top-5 actionable"]
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef ok fill:#12291c,stroke:#3fb68b,color:#e6edf3,stroke-width:1.5px
    class H,N cloud
    class R,G,I engine
    class P ok
```

---

## 🌐 Market Regime Conditioning & Discovery (🆕 20 Dec 2026, dashboard#242/#243)

Every run now opens by classifying the broad market from **SPY vs its 50/200-day averages** (BULL / BEAR / NEUTRAL; hourly cache, fail-open NEUTRAL) and conditions Track 1 on it:

- **BEAR market:** the news-explosiveness bar rises **7.5 → 8.5** — fewer, stronger catalysts qualify — and non-defensive names are penalized (composite ×0.85, ×0.765 if also in a downtrend; defensive ≈ low debt, current ratio ≥1.2, positive operating margin).
- **BULL market:** confirmed uptrends (price > 50DMA > 200DMA) get a ×1.10 composite tilt.
- **🆕 Regime-discovery track:** the run also scans the 36-ticker growth universe and can surface up to 5 **new candidates with no news story behind them** — BULL: relative-strength/growth leaders (uptrend, revenue YoY ≥15%, profitable); BEAR: defensive-quality growers; NEUTRAL: above-50MA growers. These are stamped `candidate_source="regime_discovery"` (ordinary picks: `"news"`) — so a pick with a regime thesis and no headline is expected behaviour, not a bug. Disable the track with env `STOCKPICKER_REGIME_DISCOVERY=0`.
- Every pick records its regime context (`market_regime`, `regime_adjustment`, `trend_persistence`) in the archive snapshot, so forward returns can be attributed per regime. The tilt constants are operator priors — **no A/B validation yet**.

---

## 🌐 External Data Provider Integrations (actual roles)

Secrets live in GCP Secret Manager (`ALPHAVANTAGE_API_KEY` — note the code's spelling). Roles below are the real `stockpicker/core.py` fetch functions, not the older wiki's guesses:

| Data Provider | Secret Manager Key | Actual role |
|:---|:---|:---|
| **Finnhub** | `FINNHUB_API_KEY` | News, insider activity, EPS surprise, earnings calendar |
| **NewsAPI** | `NEWSAPI_KEY` | Headline fetch for candidate ranking |
| **AlphaVantage** | `ALPHAVANTAGE_API_KEY` | News sentiment + earnings dates |
| **SEC EDGAR** | `SEC_USER_AGENT` | Ticker mapping, company facts, fundamentals fallback |

There is no S&P 500/Russell 2000 universe scan, no Vol>1.5M / ATR>$1.50 filter, and no RSI/1h-4h technical engine — candidates come from the news/explosiveness pipeline above.

---

## 📊 Ranked Picks Interface (actual columns)

| # | Track | Ticker | Score (0–100) | Status | Catalyst & Investment Thesis | Key Metrics & Evidence | Actions |
|:--:|:--|:--|--:|:--|:--|:--|:--|
| 1 | GROWTH | **AMD** | 94.2 | ACTIONABLE | 🟢 Earnings momentum + analyst revisions | Rev growth, insider buying | [PROVISION] |
| 2 | INCOME | **PLTR** | 89.5 | ACTIONABLE | 🟢 Quality compounder, covered-call friendly | IV/HV rich, liquid options | [PROVISION] |
| 3 | GROWTH | **UBER** | 83.1 | WATCH | 🟡 Trend intact, catalyst pending | — | [PROVISION] |
| 4 | INCOME | **KO** | 81.4 | ACTIONABLE | 🟢 Defensive premium harvest candidate | Dividend + call premium | [PROVISION] |
| 5 | GROWTH | **ARM** | 79.8 | WATCH | 🟡 High-beta momentum watch | — | [PROVISION] |

> Illustrative rows. There are no Sector/Price/Technical/Sentiment/Regime columns and no −1..+1 sentiment field on candidate rows; Score is the 0–100 composite from the pipeline above.

---

## 🚀 Single-Click Bot Provisioning (🆕 zero-config, #592/#189)

When an operator or supervisor approves a pick:
1. Click **`[ PROVISION BOT ]`** on the candidate card (custom capital/ATR/CC overrides optional; operator `thesis` is captured for the opportunity dataset).
2. The dashboard calls `POST /api/stock-picks/provision-bot`, which builds the **complete `bot_params`** (dashboard-local `nvda.json` template when present + expert-advisor advice from `GET /api/stock-picks/parameter-advice` + score/track context), writes its **local/container registry files** (`bots.json` + `bots/{symbol}.json`, rolled back on failure — ephemeral in Cloud Run) and Firestore (`bots/bot_{id}`, `already_accepted`), then forwards the full payload to the VM `POST /provision-bot` with `X-API-Key`.
3. The VM persists params + registry entry into the **runtime dir** (`TRADINGBOT_RUNTIME_DIR`) — **no git-tracked `bots.json` edit, no fleet restart**. `bot_manager` discovers the bot at its next start; if the caller omits params/client_id, the VM falls back to the Firestore `bots` doc.
4. Provisioned bots merge into the dashboard registry from `stock_picks/current.already_accepted`, so they survive Cloud Run redeploys and appear on Fleet Overview immediately.

> [!NOTE]
> Earnings-date enrichment note: `get_yahoo_crumb_and_cookies` is imported at module top in `income_screener.py`; `fetch_earnings_date` locally **rebinds** the Yahoo crumb/cookie globals before refreshing them (fixed 9 Dec) — stale earnings dates no longer silently blank out.

---

## 🛡️ Sentinel Circuit Breakers & Rate Limits

Because multi-symbol scanning involves intensive external API calls and CPU processing:
1. **Concurrency Lock (`_stockpicker_lock`)**:
   - Only **one** scan can execute at a time. If an operator triggers a scan while another is running, the API responds with `409 Conflict: Scan already in progress`.
2. **Hourly Rate Limiter**:
   - The system enforces a strict limit: maximum **10 runs per hour per session** (`429` when exceeded) to protect API quotas.
3. **Background Execution**:
   - Scans execute in a background thread pool (`ThreadPoolExecutor(max_workers=1)`) so the web dashboard remains fully responsive.

---
*Next: Explore financial reporting and audit tools in [[View-PnL-Reporting]].*
