# ⚖️ Adaptive Governance & Exit Ledger (`/governance`)

The **Governance Review** interface (`/governance-review`) provides transparent auditability and oversight for all autonomous adjustments made by the multi-agent trading ecosystem.

---

## 🏛️ Autonomous Governance Overview

To adapt to changing market volatility without requiring manual code changes, the trading fleet employs autonomous feedback agents (PnL Agent, Entry Agent, Covered Call Agent, Feedback Orchestrator). 

However, autonomous adaptation introduces systemic risk if left unmonitored. The Governance Review tab enforces **closed-loop transparency** and **strict safety boundaries**:

```mermaid
flowchart LR
    A["Trading Bots<br/>(Live Telemetry)"] --> B["Adaptive Feedback Agent"]
    B --> C{"Drift Limit Check<br/>|Δ| ≤ 35%?"}
    C -- "Within Bounds" --> D["Apply Adjustment<br/>to Memory Cache"]
    C -- "Exceeds 35%" --> E["Reject & Alert<br/>Clamp to Boundary"]
    D --> F["Log to 'applied_changes'<br/>Firestore Collection"]
    F --> G["Governance Review Tab<br/>(Visual Audit Ledger)"]
```

---

## 🛡️ Safety Drift Limit Monitoring ($\pm 35\%$)

Every adaptive parameter in `bots.json` has a baseline configured value. Autonomous agents are strictly bounded by a **hard $\pm 35\%$ drift limit**:

$$\text{Drift } \% = \frac{\text{Current Value} - \text{Baseline Value}}{\text{Baseline Value}} \times 100$$

### Drift Threshold Visual Indicators

| Drift Range | Status Badge | System Behavior |
|:---|:---|:---|
| **$0\% \text{ to } \pm 20\%$** | `NORMAL` (Green) | Routine algorithmic parameter optimization. |
| **$\pm 20\% \text{ to } \pm 30\%$** | `ELEVATED` (Yellow) | Noticeable parameter drift; highlighted on dashboard. |
| **$\pm 30\% \text{ to } \pm 35\%$** | `WARNING` (Orange) | Parameter approaching hard boundary; alerts dispatched. |
| **$> \pm 35\%$** | `CLAMPED / BLOCKED` (Red) | Any attempted agent change beyond 35% is rejected automatically by the supervisor. |

---

## 📜 Closed-Loop Applied Changes Ledger

The table displays every live modification committed by adaptive agents:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ 📋 CLOSED-LOOP PARAMETER ADJUSTMENT LEDGER                                             │
│ Timestamp   Symbol   Parameter           Old Val   New Val   Drift %   Agent    Reason │
│ 10:12:45    NVDA     trailing_stop_pct   0.025     0.021     -16.0%    Feedbk   Vol-Up │
│ 09:45:10    IWM      profit_target_pct   0.040     0.045     +12.5%    PnLAgt   Momentm│
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### Ledger Fields:
- **`Timestamp`**: Exact UTC/EST timestamp of parameter alteration.
- **`Symbol`**: Ticker symbol affected.
- **`Parameter`**: Target parameter (e.g. `trailing_stop_pct`, `profit_target_pct`, `sma_fast_period`, `covered_call_delta_min`).
- **`Old Value` vs `New Value`**: The quantitative adjustment applied to the running bot instance.
- **`Drift %`**: Percentage change relative to the canonical baseline in `bots.json`.
- **`Agent`**: Autonomous agent responsible for the change (`FeedbackAgent`, `PnLAgent`, `CoveredCallAgent`).
- **`Reason`**: Machine-generated justification (e.g. `ATR increased by 22% over 1-hour window; tightening trailing stop to protect unrealized gains`).

---

## 🔍 Exit Diff Proposals (`ExitDiff`)

In addition to real-time micro-adjustments, the offline parameter laboratory (`tradingbot-tools`) periodically generates macro proposals (`ExitDiff`):
- **Purpose**: Evaluates historical backtest runs across 6 months of tick data to recommend structural parameter shifts.
- **Review Workflow**:
  1. Inspect proposed changes in the **Exit Proposals** panel.
  2. Review the backtested Sharpe ratio improvement vs drawdown impact.
  3. Click **`[ APPROVE & DEPLOY ]`** to merge changes into `tradingbot-config/bots.json` or **`[ REJECT ]`** to discard.

---

## ⏪ Rollback & Override Protocol

If an operator observes that an adaptive agent has degraded execution quality:
1. Click **`Reset Overrides`** in the Bot Control drawer.
2. The bot immediately discards all memory-cached adaptive adjustments and reverts to the canonical parameters defined in `bots.json`.
3. An audit record is written to the ledger logging the manual human override.

---
*Next: Learn how nightly machine learning patterns are reviewed in [[View-Learning-Review]].*
