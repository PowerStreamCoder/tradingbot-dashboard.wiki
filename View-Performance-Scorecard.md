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

The scorecard computes a composite **0–100 integer score** mapped to an institutional letter grade (**A+** through **D**; bands: ≥93 A+, ≥88 A, ≥83 A−, ≥78 B+, ≥73 B):

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart LR
    subgraph Score["🏆 Overall fleet rating — A− · 88 / 100 · 142 trades"]
        direction LR
        P1["⚡ Execution Quality<br/>94/100 · A+"]
        P2["📈 Risk-Adjusted Alpha<br/>86/100 · B+"]
        P3["🎯 Expectancy & Edge<br/>88/100 · A−"]
        P4["🛡️ Capital Preservation<br/>85/100 · B+"]
    end
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef ok fill:#12291c,stroke:#3fb68b,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    classDef neutral fill:#21262d,stroke:#8b949e,color:#e6edf3
    class P1 ok
    class P2,P3 cloud
    class P4 store
```
> [!WARNING]
> **Illustrative example only — not a measured grade.** The "A− · 88/100 · 142 trades" flowchart above and the per-symbol table below are worked examples showing layout and grade bands; they carry no provenance (no run, window, or data source) and must not be cited as measured performance. The live engine suppresses letter grades below its small-sample guards (≥10 trades / ≥10 days engine-wide, ≥5 trades per bot — `services/performance_engine.py`) and reports unmeasured metrics as `UNMEASURED`, never as scores.

> All four pillars carry **equal 25% weight**; a pillar that can't be measured is excluded and weights renormalize — never scored as zero.

### The Four Pillars of Evaluation

| Pillar | Weight | Key Measured Metrics | What It Evaluates |
|:---|:---|:---|:---|
| **1. Execution Quality** | 25% | Fill confirmation rate, broker reconciliation rate, measured cost drag (execution latency is a machinery report metric, **not** a scored pillar input) | Order routing fidelity and broker execution efficiency. |
| **2. Risk-Adjusted Alpha** | 25% | Sharpe Ratio, Sortino Ratio, Calmar Ratio, Max Drawdown | Return generated per unit of downside volatility. |
| **3. Expectancy & Edge** | 25% | Profit Factor, Expectancy, Win Rate, Payoff Ratio | Reliability and statistical consistency across trades. |
| **4. Capital Preservation** | 25% | Max Drawdown vs buy-and-hold benchmark, drawdown reduction % | Downside protection relative to the selected benchmark. |

All four pillars carry **equal 25% weight** in both the per-bot table and the overall scorecard (`services/performance_engine.py`). A pillar whose inputs cannot be measured is excluded and the remaining weights are renormalized — it is never silently scored as zero. Public/SEC and CTA benchmark comparisons are shown alongside the pillars as reference context; they are not a separate weighted pillar.

---

## 📈 Quantitative Strategy Metrics

All ratios adhere to CFA Institute and institutional quant standards:

### 1. Sharpe Ratio
$$\text{Sharpe} = \frac{R_p - R_f}{\sigma_p} \times \sqrt{252}$$
- Measures excess return over the risk-free rate ($R_f$, default 4.5% annual Treasury baseline) per unit of total portfolio volatility ($\sigma_p$). Annualized using 252 trading days. *As implemented:* computed on **daily** excess returns (4.5% converted geometrically to a daily rate) with daily σ, then ×√252 — not from raw annual inputs.

### 2. Sortino Ratio
$$\text{Sortino} = \frac{R_p - R_f}{\sigma_d} \times \sqrt{252}$$
- Downside deviation ratio. Replaces total standard deviation with $\sigma_d$ (volatility of negative returns only), ensuring strategies are not penalized for upside volatility.

### 3. Calmar Ratio
$$\text{Calmar} = \frac{\text{Annualized Return}}{|\text{Max Drawdown}|}$$
- Measures return recovery speed relative to the worst historical peak-to-trough equity decline.

### 4. Profit Factor & Mathematical Expectancy
$$\text{Profit Factor} = \frac{\sum \text{Gross Profits}}{\sum |\text{Gross Losses}|}$$
$$\text{Expectancy} = (\text{Win Rate} \times \text{Avg Win}) - (\text{Loss Rate} \times \text{Avg Loss magnitude}) - \text{Avg Commission per Trade}$$

---

## 🏛️ SEC Rule 605 / 606 Execution Quality Benchmarking

To ensure order routing achieves best execution under FINRA/SEC mandates:

| Metric (as implemented) | Calculation | Benchmark |
|:---|:---|:---|
| **Fill Confirmation Rate** | Trades with verified broker order ID ÷ total logged trades | >95% |
| **P&L Reconciliation Rate** | Share of trades whose gross P&L validates against the IBKR execution report (`validation.matches`, tolerance \$0.10) | >99.0% |
| **Effective-over-Quoted Spread** | `2 × abs(slippage)` vs quoted spread when a spread was captured | <100% |
| **Order Rejection Rate** | Rejected orders ÷ submitted orders | <0.10% |
| **Fill Rate** | Filled orders ÷ submitted orders | >98% |
| **Tick-to-Trade Latency** (machinery metric) | Order submission → fill receipt | <150 ms benchmark |

> [!NOTE]
> There is **no implemented "Price Improvement >25%" metric** in the dashboard engine (older wiki text invented it — treat any such cell as **UNMEASURED**). Slippage itself is benchmarked from the arrival mid (#499) where arrival quotes exist.

## 🔍 Individual Bot Attribution

The scorecard breaks down performance by symbol to pinpoint top contributors and strategy drag:

| Symbol | Grade | Trades | Net P&L | Sharpe | Max DD | Slippage | Status |
|:---|:---|:---|:---|:---|:---|:---|:---|
| **NVDA** | **A** (92) | 58 | +\$4,120.00 | 2.45 | -3.2% | +\$0.01 (Impr) | OPTIMAL |
| **IWM** | **A−** (87) | 42 | +\$1,850.00 | 1.95 | -4.8% | -\$0.02 (Drag) | HEALTHY |
| **MSFT** | **B+** (82) | 26 | +\$980.00 | 1.62 | -5.1% | -\$0.01 (Drag) | HEALTHY |
| **CAT** | **N/A** | 16 | +\$320.00 | N/A (<20 days) | -2.4% | N/A (unmeasured) | LOW_SAMPLE |

> Partial example — 4 of the 7 enabled bots (QQQ, AFRM, INSW omitted). Grades follow the engine bands (≥93 A+, ≥88 A, ≥83 A−, ≥78 B+, ≥73 B); statuses are `OPTIMAL / HEALTHY / NEEDS_TUNING / LOW_SAMPLE`. Per-bot sample gates: grade needs ≥5 trades in scope; annualized ratios need ≥20 daily observations (CAT's Sharpe is therefore `N/A`, and its slippage is unmeasured — never shown as $0.00).

## 🛠️ Prioritized Improvement Levers

The engine automatically diagnoses statistical bottlenecks and generates actionable remediation recommendations:
- *Example Finding*: `[WARNING] IWM measured slippage is concentrated in the opening minutes. Recommendation: review the opening entry filter (09:30–09:45 ET) in the auditor's slippage findings.`
- *Example Finding*: `[INFO] NVDA covered-call marks are MODEL-sourced on recent sessions. Recommendation: check quote-feed freshness before acting on option P&L.`

> Diagnostic severities emitted by the engine are `SUCCESS / INFO / WARNING / OPPORTUNITY` (no HIGH/MEDIUM). CC posture is runtime-derived with no operator delta knob — there is no "tighten delta to 0.22" lever.

---
*Next: Learn how automated adjustments are audited in [[View-Governance-Review]].*
