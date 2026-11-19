# 🩺 Incident Diagnostics, Error Fingerprints & FAQ

This document serves as the first-stop playbook for diagnosing runtime anomalies, resolving common UI/API traps, and answering frequently asked questions.

---

## 🔍 Fast Incident Triage Workflow

When an error occurs on the dashboard or during trading operations:

```mermaid
flowchart TD
    Error["Anomaly Observed<br/>(UI Glitch, 500 API Error, UNKNOWN Bot)"] --> Step1["Step 1: Check Error Fingerprints<br/>(.agents/knowledge/error_fingerprints.json)"]
    Step1 --> Step2["Step 2: Run AST Diagnostic Tool<br/>(diagnose_incident.py -q '<error>')"]
    Step2 --> Step3["Step 3: Check Live VM Logs<br/>(Dashboard Console / bot_manager.log)"]
    Step3 --> Step4["Step 4: Remediate & Log to Bug Log<br/>(BUG_RESOLUTION_LOG.md)"]
```

### 1. Run Automated Incident Diagnostics
From the root workspace or `tradingbot-tools`:
```bash
python3 ../tradingbot-tools/scripts/diagnose_incident.py -q "<error message or symptom>"
```
This queries the codebase knowledge graph and returns known historical fixes.

---

## ⚠️ Top 6 Common Traps & Fixes

### Trap 1: UI Elements Not Updating Despite Fresh Backend Data
- **Symptom**: Polling occurs, but numbers on screen remain stale.
- **Root Cause**: The DOM diffing helper `updateElement()` compares incoming values against `el.dataset.lastContent`. If types or string representations match improperly, repainting is suppressed.
- **Remediation**: In `static/js/bot_focus.js`, clear `delete el.dataset.lastContent` before rendering or add a `forceUpdate=true` parameter.

### Trap 2: Technical Chart SMA Line Broken or Misplaced
- **Symptom**: Candlesticks render properly, but the SMA 5, SMA 20, or SMA 200 line disappears or offsets horizontally.
- **Root Cause**: In chart libraries, SMA datasets must match the exact array length of the candlestick timestamps. If padding is added to one array without matching the other, indices drift.
- **Remediation**: Verify `smaArray.length === bars.length`. Pad initial bars with `null` or extrapolate the first available calculation.

### Trap 3: Button Click Handlers Dead After Refresh Cycle
- **Symptom**: Clicking "Close Bucket" or "Pause" does nothing after an auto-refresh tick.
- **Root Cause**: Event listeners added directly to innerHTML elements are destroyed when the parent container's `innerHTML` is overwritten.
- **Remediation**: Always attach event listeners through `attachEventListeners()` or use event delegation on persistent parent containers (`document.addEventListener('click', ...)`).

### Trap 4: Bot Tile Shows `UNKNOWN` (Heartbeat Stale)
- **Symptom**: Dashboard tile shows yellow or red `UNKNOWN`.
- **Root Cause**: The bot runtime writes to Firestore collection `bot_status` every 30 seconds. If `last_heartbeat` is $>120\text{ seconds}$ old, the bot is flagged as disconnected.
- **Remediation**:
  1. SSH into VM: `gcloud compute ssh tradingbot-vm`.
  2. Check systemd unit: `sudo systemctl status tradingbot-nvda.service`.
  3. Inspect logs: `journalctl -u tradingbot-nvda.service -n 50 --no-pager`.

### Trap 5: Manual Order Fails with HTTP `409 Conflict`
- **Symptom**: Operator clicks "Create Position" or "Close Bucket" and receives error code 409.
- **Root Cause**: **Market Hours Protection** (Issue #98). Orders are strictly blocked outside Regular Trading Hours (09:30 - 16:00 EST).
- **Remediation**: Verify the Market Status indicator in the top header. Manual intervention outside RTH is prohibited by design to prevent illiquid slippage.

### Trap 6: Environment Variables Wiped on Cloud Run Deploy
- **Symptom**: Deploying a container causes all secrets and environment variables to vanish.
- **Root Cause**: DevOps engineer ran `gcloud run deploy --set-env-vars` instead of `--update-env-vars` (Finding D25).
- **Remediation**: Re-mount secrets immediately using `--update-secrets` as documented in [[Security-and-Auth]].

---

## ❓ Frequently Asked Questions (FAQ)

### Q: What is an "Upward" vs "Downward" bucket?
**A:** The trading system uses a multi-bucket architecture. Instead of holding one monolithic position, it allocates capital into sequential tranches:
- **Upward Buckets**: Opened when fast SMA crosses above medium/trend SMA in a bullish trend.
- **Downward Buckets**: Opened when momentum breaks downward as an inverse position or hedge.
Each bucket has its own independent entry price, trailing stop-loss, and profit target.

### Q: Why does the Performance Scorecard show "N/A" for letter grades?
**A:** Under institutional data integrity rules (`services/performance_engine.py`), letter grades and annualized Sharpe/Sortino ratios are suppressed until a minimum statistical sample of closed trades (minimum 20 trades across 5 trading days) is accumulated. This prevents deceiving operators with statistically meaningless small-sample numbers.

### Q: What is the $\pm 35\%$ Drift Safety Boundary?
**A:** Adaptive agents (like the Feedback Agent) have the autonomy to adjust parameters like trailing stops or profit targets in response to changing volatility. To prevent runaway algorithmic drift, a hard mathematical clamp limits any adaptive parameter to within $\pm 35\%$ of its baseline setting declared in `bots.json`.

### Q: How do covered calls interact with long stock positions?
**A:** When an equity bot holds 100 or more shares across its buckets, the **Dual-Mode Covered Call Engine** evaluates whether to write an out-of-the-money call option ($\Delta \approx 0.20 - 0.30$). The premium received is immediately tracked as realized option income. If the stock rallies past the strike, the position rolls or closes as defined in `COVERED_CALL_STRATEGY_GUIDE.md`.

---

## 📝 Bug Resolution Protocol

Whenever a bug is fixed in the dashboard:
1. Write a regression unit test in `tests/`.
2. Commit the fix with a descriptive Git message.
3. Automatically append an incident record to:
   ```
   ../tradingbot-documentation/bug-resolution/BUG_RESOLUTION_LOG.md
   ```
   Include the bug summary, affected files, root cause, and remediation steps.

---
*Back to the beginning: [[Home]]*
