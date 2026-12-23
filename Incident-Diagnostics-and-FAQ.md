# 🩺 Incident Diagnostics, Error Fingerprints & FAQ

This document serves as the first-stop playbook for diagnosing runtime anomalies, resolving common UI/API traps, and answering frequently asked questions.

---

## 🔍 Fast Incident Triage Workflow

When an error occurs on the dashboard or during trading operations:

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart TD
    Error["Anomaly Observed<br/>(UI Glitch, 500 API Error, UNKNOWN Bot)"] --> Step1["Step 1: Check Error Fingerprints<br/>(.agents/knowledge/error_fingerprints.json)"]
    Step1 --> Step2["Step 2: Run AST Diagnostic Tool<br/>(diagnose_incident.py -q '<error>')"]
    Step2 --> Step3["Step 3: Check Live VM Logs<br/>(Dashboard Console / bot_manager.log)"]
    Step3 --> Step4["Step 4: Remediate & Log to Bug Log<br/>(BUG_RESOLUTION_LOG.md)"]
```

### 1. Run Automated Incident Diagnostics
From the root workspace or `tradingbot-tools`:
```bash
# from the workspace root:
python3 tradingbot-tools/scripts/diagnose_incident.py -q "<error message or symptom>"
# from inside tradingbot-tools/:
python3 scripts/diagnose_incident.py -q "<error message or symptom>"
```
This queries the codebase knowledge graph and returns known historical fixes.

---

## ⚠️ Top 9 Common Traps & Fixes

### Trap 1: UI Elements Not Updating Despite Fresh Backend Data
- **Symptom**: Polling occurs, but numbers on screen remain stale.
- **Root Cause**: There is no global dedup helper. `utils.js` `updateElement()` skips writes when `textContent` is unchanged, while `bot_focus.js` has its own `updateElement()` that writes unconditionally and instead guards whole containers (tbody/log panes) with `el.dataset.lastContent`. A matching `lastContent` string therefore suppresses a whole-pane re-render even when sub-fields changed. There is **no `forceUpdate` flag** anywhere.
- **Remediation**: In `static/js/bot_focus.js`, clear the specific container's `delete el.dataset.lastContent` before rendering that pane (or force the container re-render); for plain fields, just set `textContent` directly.

### Trap 2: Technical Chart SMA Line Broken or Misplaced
- **Symptom**: Candlesticks render properly, but the SMA 5, SMA 20, or SMA 200 line disappears or offsets horizontally.
- **Root Cause**: In chart libraries, SMA datasets must match the exact array length of the price timestamps. If padding is added to one array without matching the other, indices drift.
- **Remediation**: Verify `smaArray.length === bars.length`. Pad initial bars with `null` or extrapolate the first available calculation.

### Trap 3: Button Click Handlers Dead After Refresh Cycle
- **Symptom**: Clicking "Close Bucket" or "Pause" does nothing after an auto-refresh tick.
- **Root Cause**: Event listeners added directly to innerHTML elements are destroyed when the parent container's `innerHTML` is overwritten.
- **Remediation**: Always attach event listeners through `attachEventListeners()` or use event delegation on persistent parent containers (`document.addEventListener('click', ...)`).

### Trap 4: Bot Tile Shows `OFFLINE` (Heartbeat Stale)
- **Symptom**: Dashboard tile shows yellow/red `OFFLINE` (or a bot looks frozen).
- **Root Cause**: The bot runtime writes to Firestore `bot_status` every **60 seconds** (`heartbeat_interval_seconds = 60`). If `last_heartbeat` is **>300 seconds** old the dashboard derives `offline`.
- **Remediation**:
  1. SSH into VM: `gcloud compute ssh trading-bot-vm`.
  2. Check the single fleet manager unit (there are no per-bot `tradingbot-nvda.service` units): `sudo systemctl status trading-bot-manager.service`.
  3. Inspect logs: `journalctl -u trading-bot-manager.service -n 50 --no-pager`.

### Trap 5: Manual Order Fails with HTTP `409 Conflict`
- **Symptom**: Operator clicks "Create Position" or "Close Bucket" and receives error code 409.
- **Root Cause**: **Market Hours Protection** (Issue #98). Orders are blocked outside the trading session (09:30–16:00 **ET**, 13:00 ET on early-close sessions, excluding weekends/holidays).
- **Remediation**: Verify the Market Status indicator in the top header. Manual intervention outside RTH is prohibited by design to prevent illiquid slippage.

### Trap 6: Alert Storms, Missing Alerts, and the Two Different Send Paths
- **Symptom A**: Your inbox is flooded (or suspiciously silent) after an incident.
- **Root Cause**: There are two send paths with different rules. (1) The in-bot `NotificationManager`/`BotManager` path is **cross-process rate-limited** for HIGH (1/h… max 4/h, 12/day) and CRITICAL (max 4/h, 10/day) mail with exponential backoff; overflow goes to a digest spool (`overflow_action="digest"`), throttled receipts return `status:"rate_limited"` + `rate_limit_reason`. Identical ops alerts are additionally throttled to once per local day. (2) The auditor's one-shot path (`force_immediate`) **bypasses** that limiter by design and instead uses a cross-host claim ledger + delivery-receipt check (`delivered` must be true before anything is marked sent).
- **Remediation**: Check the receipt status first (`sent|failed|queued|duplicate|disabled|rate_limited`). For medium/low items, expect the **17:00 ET daily verification digest** (auditor findings + VM-ops issues merged; it sends an explicit "0 open" confirmation — but raises on Firestore failure rather than faking zero). `force_immediate` bypass is intentional on the auditor path; don't "fix" it.

### Trap 7: Fleet Health Probe Always Reports 0 Bots
- **Symptom**: `ps … | grep "[l]auncher.py" | wc -l` returns `0` even mid-session.
- **Root Cause**: Stale generated docs (`CLAUDE.md` files) still say `launcher.py`. The live process is `UniversalSMABot.py` (fixed in dashboard #199 / services #81 / config #126 on 6 Dec; some generated copies remain stale).
- **Remediation**: Use the probe in [[Daily-Checklist-and-Runbook]] (resolve the VM IP first — it is not fixed; off-hours healthy = manager `active`, 0 bots).

### Trap 8: Quote-Gateway Outage Looks Like a Crash Loop (#629)
- **Symptom**: Paper bots restart-looping with quote errors when `:4001` (live read-only feed) is down; off-hours deploys appear to "restart nothing".
- **Root Cause**: Pre-fix, the manager swallowed the outage and looped silently. Now it exits non-zero, paper falls back to its execution gateway (`:4002`) for quotes, and the daily deploy **skips the manager restart off-hours when `:4001` is down** (the 08:35/08:51 timers pick new code up at open).
- **Remediation**: Check `:4001` first (`ss -ltn | grep 4001` on the VM), then the live-gateway container/2FA state. Deploys writing a `services-restart-skipped` marker are working as designed.

### Trap 9: Environment Variables Wiped on Cloud Run Deploy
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
**A:** Under institutional data integrity rules (`services/performance_engine.py`) three distinct gates apply: the **letter grade** needs ≥10 closed trades across ≥10 trading days engine-wide (per-bot grade: ≥5 trades in scope); **annualized Sharpe/Sortino/Calmar** additionally need ≥20 distinct daily observations. Until then grades/ratios show `N/A` — this prevents deceiving operators with statistically meaningless small-sample numbers.

### Q: What is the ±35% drift boundary?
**A:** A **clamp**, not a reject gate: learned thresholds persisted from a baseline are clamped to `[0.65, 1.35] × baseline`. The binding safety gates are elsewhere — absolute per-parameter clamps (e.g. break-even lock R ∈ [0.5, 2.0]), a per-write step limit, provenance/CF-coverage requirements, and the feedback kill-switch/shadow modes. There are no 20/30/35% dashboard badge bands. See [[View-Governance-Review]].

### Q: How do covered calls interact with long stock positions?
**A:** When a long bucket holds ≥100 shares, the runtime-derived CC policy (`covered_call_policy.py`) decides — from live indicators, regime×mode posture (**1-DTE tenor fleet-wide since 2026-12-12**, 1-DTE-rescaled offsets clamped 0.1–8%), suitability screens (ATR%, IV/HV), and the bounded IV surface — whether to write a call. Default posture is hold-to-expiry/assignment with **no buy-to-close on ordinary stock exits (exits defer to call expiry)** and no defensive roll; risk exits and a negative combined-profit check still BTC + sell immediately. The whole legacy CC knob family (delta filters, roll triggers, strike offsets…) is rejected stale config. Premium is tracked with mark provenance (`optionMtmBasis`/`optionPnlConfidence`); collars (#532) and PMCC (#534) are **disabled pending IBKR Level 2/3 options permission** (bots PR #820; account holds Level 1 only). Overlay detail: [[View-Bot-Focus]] §3.

### Q: December fingerprints worth knowing
**A:** `losing_scale_out` in the auditor now accounts for context (a scale-out *below entry* was a real bug — entry-price guard + `URGENT` urgency shipped 9 Dec; a flagged finding with a guard in place is often pre-fix history). `fetchData is not defined` in bot-control handlers was a dashboard bug fixed by using `fetchInitialData()` (#201) — if a button throws ReferenceError, check the handler name first. Phantom-exit duplicates are blocked by exec-id dedup (`phantom_exit_duplicate_blocked`); a double P&L entry means the dedup key, not the market, moved.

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
