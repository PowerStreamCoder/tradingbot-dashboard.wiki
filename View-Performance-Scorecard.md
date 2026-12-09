# 📊 Institutional Performance Scorecard (`/performance`)

The **Trading Engine Performance Scorecard** (`/performance`) provides institutional-grade quantitative evaluation, execution benchmarking, and automated diagnostic ratings for the trading fleet.

---

## 🏛️ Core Design & Data Integrity Principles

The performance engine (`services/performance_engine.py`) operates under strict institutional standards:

> [!IMPORTANT]
> **Data Integrity Principles (v2.0):**
> 1. **Zero Fabrication**: Any metric that cannot be directly measured from logged fills is explicitly marked `None` / `UNMEASURED` rather than substituted with industry "typical" constants.
> 2. **Small-Sample Guard**: Letter grades are suppressed (`N/A`) and risk ratios are withheld from annualization until a statistically meaningful sample of closed trades and session days is recorded.
> 3. **Execution Grounding**: Slippage, effective spread, and price improvement are computed directly against recorded broker execution reports (`trades` collection). Since #499, slippage is benchmarked from the **arrival mid** and requires arrival quotes (both mids, realtime feed) — without them the metric is reported unmeasured (`None`/`UNMEASURED`), not zero-filled.
4. **Manual-trade exclusion**: manual dashboard entries and manual closures are excluded from every statistic by default (counted separately as `manual_trades_excluded` / `manual_trades_excluded_pnl`); pass `include_manual=true` to include them. Allocated capital is resolved from `bot_overview` + bot params (#181) so pillars don't silently use fallback capital.

---

## 🏆 Algorithmic Rating & Scorecard System

The scorecard computes a composite **0–100 numerical score** mapped to an institutional letter grade (**A+** through **D**):

```
┌────────────────────────────────────────────────────────────────────────┐
│  OVERALL FLEET RATING:  A- (88.4 / 100)        SAMPLE SIZE: 142 TRADES │
├────────────────────────────────────────────────────────────────────────┤
│  [■] Execution Quality:  94/100 (A+)   [■] Risk-Adjusted:   86/100 (B+)│
│  [■] Strategy Robustness: 88/100 (A-)  [■] Factor Neutral:  85/100 (B+)│
└────────────────────────────────────────────────────────────────────────┘
```

### The Four Pillars of Evaluation

| Pillar | Weight | Key Measured Metrics | What It Evaluates |
|:---|:---|:---|:---|
| **1. Execution Quality** | 25% | Fill confirmation rate, broker reconciliation rate, measured slippage / cost drag, execution latency | Order routing fidelity and broker execution efficiency. |
| **2. Risk-Adjusted Alpha** | 25% | Sharpe Ratio, Sortino Ratio, Calmar Ratio, Max Drawdown | Return generated per unit of downside volatility. |
| **3. Expectancy & Edge** | 25% | Profit Factor, Expectancy, Win Rate, Payoff Ratio | Reliability and statistical consistency across trades. |
| **4. Capital Preservation** | 25% | Max Drawdown vs buy-and-hold benchmark, drawdown reduction % | Downside protection relative to the selected benchmark. |

All four pillars carry **equal 25% weight** in both the per-bot table and the overall scorecard (`services/performance_engine.py`). A pillar whose inputs cannot be measured is excluded and the remaining weights are renormalized — it is never silently scored as zero. Public/SEC and CTA benchmark comparisons are shown alongside the pillars as reference context; they are not a separate weighted pillar.

---

## 📈 Quantitative Strategy Metrics

All ratios adhere to CFA Institute and institutional quant standards:

### 1. Sharpe Ratio
$$\text{Sharpe} = \frac{R_p - R_f}{\sigma_p} \times \sqrt{252}$$
- Measures excess return over the risk-free rate ($R_f$, default 4.5% Treasury baseline) per unit of total portfolio volatility ($\sigma_p$). Annualized using 252 trading days.

### 2. Sortino Ratio
$$\text{Sortino} = \frac{R_p - R_f}{\sigma_d} \times \sqrt{252}$$
- Downside deviation ratio. Replaces total standard deviation with $\sigma_d$ (volatility of negative returns only), ensuring strategies are not penalized for upside volatility.

### 3. Calmar Ratio
$$\text{Calmar} = \frac{\text{Annualized Return}}{|\text{Max Drawdown}|}$$
- Measures return recovery speed relative to the worst historical peak-to-trough equity decline.

### 4. Profit Factor & Mathematical Expectancy
$$\text{Profit Factor} = \frac{\sum \text{Gross Profits}}{\sum |\text{Gross Losses}|}$$
$$\text{Expectancy} = (\text{Win Rate} \times \text{Avg Win}) - (\text{Loss Rate} \times \text{Avg Loss})$$

---

## 🏛️ SEC Rule 605 / 606 Execution Quality Benchmarking

To ensure order routing achieves best execution under FINRA/SEC mandates:

| Metric | Calculation | Target Standard |
|:---|:---|:---|
| **Effective Spread** | $2 \times |P_{\text{fill}} - P_{\text{arrival mid}}|$ (arrival-mid benchmark, #499) | Narrower than quoted spread |
| **Price Improvement** | $\text{Rate of fills better than arrival mid}$ | $>25\%$ of orders |
| **Execution Latency** | Time elapsed from bot order submission to broker fill receipt | $<450\text{ ms}$ |
| **Fill Confirmation Rate** | $\frac{\text{Trades with Verified Broker Order ID}}{\text{Total Logged Trades}}$ | $100\%$ |
| **Reconciliation Rate** | % of bot trade P&L values matching broker Flex Query within $\pm\$0.02$ | $>99.5\%$ |

---

## 🔍 Individual Bot Attribution

The scorecard breaks down performance by symbol to pinpoint top contributors and strategy drag:

| Symbol | Grade | Trades | Net P&L | Sharpe | Max DD | Slippage | Status |
|:---|:---|:---|:---|:---|:---|:---|:---|
| **NVDA** | **A** (92) | 58 | +$4,120.00 | 2.45 | -3.2% | +$0.01 (Impr) | OPTIMAL |
| **IWM** | **B+** (87) | 42 | +$1,850.00 | 1.95 | -4.8% | -$0.02 (Drag) | STABLE |
| **MSFT** | **B** (82) | 26 | +$980.00 | 1.62 | -5.1% | -$0.01 (Drag) | STABLE |
| **CAT** | **N/A** | 16 | +$320.00 | -- | -2.4% | $0.00 | LOW SAMPLE |

---

## 🛠️ Prioritized Improvement Levers

The engine automatically diagnoses statistical bottlenecks and generates actionable remediation recommendations:
- *Example Finding*: `[HIGH] IWM fill slippage during 09:30–09:45 EST averages -0.08%. Recommendation: Shift entry trigger to 09:45 EST post-open stabilization.`
- *Example Finding*: `[MEDIUM] Covered call delta on NVDA exceeded 0.35 on recent rally. Recommendation: Tighten call delta target to 0.22 to avoid capping upside.`

---
*Next: Learn how automated adjustments are audited in [[View-Governance-Review]].*
