# 🆕 Trading Engine — What Changed (19 Nov → 9 Dec 2026 · updated 25 Dec 2026)

> [!IMPORTANT]
> This page is the delta between the wiki as originally written (19–30 Nov 2026) and the
> trading engine as of **9 Dec 2026**. Every claim below was verified in code/config, not
> just in commit messages. The per-topic pages linked at the bottom describe the new
> behaviour in operator terms.

---

## 0c. Update — 25 Dec 2026 (bots #854/#873, promotion PR #874)

- **🔮 Market forecast investigated — no edge; shadow measurement started (bots #854/#873):** a pooled triple-barrier forecaster over 26k hourly rows failed **every** promotion gate across base/extended/relative/sibling/macro feature sets (AUC 0.481–0.488, PF < 1 net of costs; sibling/VIX history harvested for the re-run, same verdict — finding F21 in the docs register). `MarketForecastAgent` shipped wired into the Opportunity Engine but **default-off with unapproved artifacts**; the six OE-live paper bots now pin it in `shadow` mode (telemetry in `opportunity_candidates.features.market_forecast`) for a pre-registered live-data test — single analysis at N ≥ 400 resolved candidates and ≥ 8 weeks. It cannot affect orders in shadow.
- **🌐 CrossMarket siblings live (bots #854 Phase 2):** sibling quotes are now populated in production by a throttled IBKR fetcher (stale-while-revalidate, fail-open `NEUTRAL`) instead of constant `NEUTRAL`; alignment remains telemetry/context with no decision consumer yet.
- **🔧 SPY direct config loads fixed (bots PR #874):** symbol-only `load_trading_config`/`load_bot_config` now fall back to the `bots.json` manifest strategy (SPY → `daily_swing`) instead of defaulting to `sma_crossover` validation; explicit selections still fail loud. Shipped to the fleet with the next daily deploy after the 25 Dec promotion.

## 0b. Update — 21–23 Dec 2026 (bots PRs #819–#842, dashboard #246/#248, services #103/#105/#109, tools #275/#277/#279/#280)

- **🎯 Opportunity Engine Phase 3 is now LIVE on all 6 canaries (bots#528, PR #829):** `opportunity_mode=live` runs on **AFRM, CAT, INSW, IWM, MSFT, NVDA** (QQQ remains off) via `SmaOpportunityExecutionMixin` with calibration artifact `opp-cal-v1-37d05b94` (+0.008762 OOF Brier on 27 labels). All OE-specific live restrictions were removed (`opportunity_live_execution_enabled` deleted, paper-only profile guard, Firestore kill switch, and OE daily-budget gate removed) — OE complements legacy SMA, sharing the pending-entry/position lock and re-entry suppression.
- **🛡️ Broker server-stop reconciliation & empty-quote fallback (bots PR #842):** startup orphan cleanup preserves restored buckets' owned `STP`/`TRA` stop IDs and `ensure_server_stops()` converges each bucket per bar. Entry fills now rest **exactly one** broker stop (`STP` until trailing activates, then `TRA` only; **none** while a short call is live), and both `STP` and `TRA` are cancelled before CC sales and exits. `OptionBroker.get_option_quote()` now falls back to SMART snapshot + CBOE/AMEX retries on *any* empty primary quote (entitlement-code gate removed).
- **🎛️ Covered-call hardening & Level 1 overlay disablement (bots #820/#823/#825/#827/#832/#838):**
  - **Protective collars & PMCC disabled** in `iwm`/`msft`/`nvda`/`qqq` pending IBKR Level 2/3 options permission (linked account holds Level 1 only; paper mirrored it and 201-rejected collar/PMCC legs). Plain covered calls stay enabled.
  - **Stop-loss race guard (R1, #811):** `sell_covered_call()` revalidates bucket sale-validity pre-transmit and buys back immediately if the underlying vanished post-fill (`r1_post_fill_underlying_gone`).
  - **Narrowed pre-call deferral (R2, #811):** only `profit_target`, `profit_target_atr`, `partial_scale_out`, `scale_out_partial` defer inside the 600s pre-call window; profit-protection exits (`trailing_stop`, `peak_giveback_shield`, `sma_slope`, `max_hold`, `time_decay`, `gap_fade_shield`) fire immediately.
  - **Buyback off-loop, cache polling & anti-churn (#823/#827/#838):** `close_covered_call()` defers when called on the running event loop; `buy_to_close_call()` polls the refreshed portfolio cache (≤12 × 0.25s) before declaring a short absent; `ABSENT` reconciliation closes the leg (`reconciled_absent_buyback`, emits `option_buyback` `RECONCILED_ABSENT`) and blocks same-day re-sale churn; market fallback stamps honest `fallback_reason` (`NO_QUOTE` vs `LIMITS_FAILED`); `option_buyback` persists #493 B7 slippage telemetry and `option_mtm_stale` is now handled in `option_events`.
  - **Stale-mark latch & counter separation (#175/#659):** throttled/failed fetches inside the freshness window keep `BROKER_MID` and clear stale latches; persisted `option_buyback_attempts` is separate from auditor-owned `option_reconcile_retries`, which classifies `MATCH`/`ABSENT` before burning a retry.
- **⏱️ Clock-skew & restart guards (bots #821/#830/#840, #832 R5):** overnight guard defers when eval/tick quote age `< -5s` (no longer flattens on replayed bar clock skew); premarket/gap-fade shields ignore NaN/non-positive ticks and preserve the fetched premarket range date at rollover; `DailySwingTrader` persists shadow/live position state across nightly restarts; `MetricsRecorder._bump()` is locked (`_counter_lock`).
- **🔌 IBKRAdapter review hardening (bots#818, PR #819):** concrete transport gating (`is_concrete_transport()` fixing Python ≤3.11 `MagicMock` matches), `resync_holder_transport()`, `ReadOnlyMarketDataPort` facade, shared `AdapterMetrics` published as `ibkr_adapter_metrics` on `bot_status` heartbeat, endpoint-change socket teardown, `reqId`-scoped `ErrorCapture`, and `time.monotonic()` submit wait.
- **🔔 Alert fix-status vs live commit & auditor OPT reconciliation (bots #836, tools #277):** outgoing alerts compare against `config/known_fixes.json` and deployed commit markers (`pending_deploy` keeps priority; `applied_pre_deploy` downgrades to `[INFO]` and routes to Daily Digest spool; `possible_regression` keeps priority; `unknown` fails open). Trade Log Auditor reconciles `OPT` broker executions against fill-bearing `option_events` (`[OPT]` label on truly untracked fills) and forwards fix-status metadata (`queued_digest` handled in `AlertMemory`).
- **📊 E4 live 5-min execution bars (bots #834, tools #275):** `_persist_2min_bar()` now persists any sub-hourly execution bar (live fleet writes 5-min / `300s` bars into `bars_2min`, previously skipped by `== 120s`), and Q7 labels granularity dynamically (`'5min bars (E4)'`).
- **🖥️ Dashboard position tile/table fixes (dashboard #246/#248):** null-guarded option MTM/P&L (`!= null`, hash cached only after render), tile aggregates across all active buckets, stopped double-counting `coveredCallGain` on top of combined `unrealizedPnL`, and required `optionCurrentValue > 0`.
- **🐋 Live gateway persistence & smoke gate (services #62/#103/#105):** live gateway (`:4001`) settings bind-mount to `~/.ibgateway-live-settings` (`TWS_SETTINGS_PATH=/home/ibgateway/tws_settings`); 08:35 ET starter runs the **full** smoke gate (live `U...` + SPY quote ≤5s, 3 retries); wait loops use wall-clock `date +%s` deadlines. *(One-time VM `recreate-live` step pending operator window.)*
- **🧪 Parity pilot & golden-harvest timer (tools #279/#280, services #109):** added `parity_pilot.py` (continuous, `--state-dir` restore, `--hourly-dir` 90d warmup, `--ticks-dir`, `entry_source` stratification), `backfill_bars_from_ticks.py`, `harvest_golden_snapshots.py` (pre-open `<08:51 ET` labeled `post_close`), `fill_probe.py` (gate-2 slippage probe), and `golden-harvest.timer` (Mon–Fri 17:30 ET).

## 0a. Update — 21 Dec 2026 (bots#818 Phases 1–4D complete)

- **🔌 Unified IBKR transport seam completed across the engine (no strategy behavior change):** `trading/ibkr_adapter.py` (`MarketDataPort` / `OrderExecutionPort`, never cached or blindly retried on orders) now sits behind `bar_store.py`, `daily_swing_trader.py`, `pnl_sync.py`, `sma_hourly.py`, `sma_intraday_interrupt.py`, `sma_crossover_trader.py`, `options_broker.py`, `options_manager.py`, `execution_manager.py`, `exit_handler.py`, and `engine_host.py` operational paths (zero raw `.ib.` calls left in `options_broker`, `execution_manager`, or `exit_handler`; 5 snapshot blocks collapsed into `get_price_snapshot()`; watchdog uses lock-free `disconnect("both")`; port validation deduplicated via `validate_ibkr_ports()`). Merged to `develop`: `ec36071` (1), `2aa422c` (2), `0e90993` (3A), `def881f` (3B), `6bb53ef` (4A), `81c7676` (4B), `af3129c` (4C), `6400e3e` (4D).
- **Note for operators:** SPY benchmark hourly bars (`sma_crossover_trader._fetch_benchmark_trend_inputs`) now follow `market_data_ib` like other historical reads; if `:4001` is transiently down before `#629` fallback, benchmark inputs fail open for 5 minutes. No caching or pacing delays are enabled yet (observability first). See `tradingbot-documentation/architecture/ADR_IBKR_ADAPTER.md` and `bots#818`.

## 0. Update — 20 Dec 2026 (bots#814/#815, dashboard#242/#243, tools#268/#269, services#100)

- **🚪 Macro anticipation now tightens entries (bots#814):** ahead of scheduled data prints (FOMC/CPI/NFP/**PPI** — PPI joined the high-impact list), the Adaptive Entry Agent is forced into its **strict band** once the 48h anticipation ramp passes 0.5. The strict band also gained fleet-wide defaults (confidence 0.55 · RVOL floor 0.8 · ADX soft floor 20 · breakout 0.4×ATR; operator-set, calibration tracked — expect fewer marginal opportunity candidates into prints). Quarterly OPEX is anticipation-only and never freezes entries, and single-name bots now get a real SPY benchmark trend instead of a blanket NEUTRAL. The provider's unused risk-multiplier output was deleted — the allocator still solely owns sizing.
- **🛡️ Phantom trades can no longer be booked (bots#815):** after the 18 Dec IWM incident (100 sh booked at the signal price against a flat pool, no order submitted), the exit logger refuses to write a trade when no order/fill identity exists, caps P&L to the quantity that actually filled, and re-syncs sibling buckets after a capped exit. A genuinely external close whose fill can't be recovered now surfaces via the auditor instead of a fabricated round trip.
- **🎯 StockPicker sees the regime (dashboard#242/#243):** picks are conditioned on SPY's 50/200-day trend (bear markets demand explosiveness ≥8.5 and penalize non-defensive names; bull markets tilt confirmed uptrends), and a new **regime-discovery track** can surface candidates with no news catalyst at all (`candidate_source="regime_discovery"`). See [[View-StockPicker]].
- **🕵️ Auditor exit 5 (tools#269 + services#100):** a completed audit *with* critical/high findings now exits 5 — a successful job — instead of 1, so `trade-log-auditor.service` no longer shows failed and double-pages on findings nights. Exit 1 now means the audit itself crashed.
- **🧪 Shadow replays measure live again (tools#268):** same-session shadow replay re-anchors the restored daily-loss baseline, preserves the restored ATR, and takes `--opportunity-paper-entries` so live opportunity entries replay instead of dying as harness artifacts.

---

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart LR
    E["🚪 Entries<br/>MTF veto removed<br/>RVOL floor 0.60×<br/>OE Phase 3 live"] --> X["🛡️ Exits & fleet risk<br/>11-level cascade<br/>−5% brake · $250k cap<br/>single server stop"]
    X --> C["🎛️ Covered calls<br/>1-DTE runtime-derived<br/>collars/PMCC disabled (L1)"]
    C --> A["🧠 Adaptive + learning<br/>#582 provenance/CF<br/>fix-status alerts"]
    A --> AU["🕵️ Auditor<br/>27 checks · OPT recon<br/>5-min E4 Q7"]
    AU --> S["👁️ Sentinel + gateways<br/>08:30 thesis audit<br/>:4001 volume + smoke"]
    S --> D["📊 Dashboard & auth<br/>~90 routes · TOTP<br/>agent-efficiency/audit"]
    classDef engine fill:#2b2140,stroke:#bc8cff,color:#e6edf3,stroke-width:1.5px
    classDef store fill:#123332,stroke:#39c5cf,color:#e6edf3,stroke-width:1.5px
    classDef cloud fill:#17263f,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px
    classDef ok fill:#12291c,stroke:#3fb68b,color:#e6edf3,stroke-width:1.5px
    classDef warn fill:#2e2410,stroke:#d29922,color:#e6edf3,stroke-width:1.5px
    classDef danger fill:#33181c,stroke:#f85149,color:#e6edf3,stroke-width:1.5px
    class E engine
    class X danger
    class C warn
    class A engine
    class AU store
    class S cloud
    class D ok
```

| 🚪 Entries | 🛡️ Exits | 🎛️ Options | 🧠 Adaptive | 🕵️ Auditor | 👁️ Sentinel | 📊 Dashboard |
|:--|:--|:--|:--|:--|:--|:--|
| MTF veto ❌ removed | 11-level cascade | Runtime-derived | #582 rebuild | 27 checks | 08:30 ET audit | ~90 routes |
| OE Phase 3 ✅ live | −5% daily-loss brake | Collars/PMCC ⏸️ L2/3 | Fix-status alerts | OPT recon + 5m E4 | :4001 volume+smoke | TOTP fail-closed |

## 1. Entries: MTF veto is gone, RVOL floor is in (#528, #640)

- **Removed:** the `MultiTimeframeFilter` veto, the adaptive MTF-threshold subsystem,
  the (disabled) `MinEdgeFilter`, and every `mtf_*` / `use_min_edge_gate` / `enable_adaptive_entry`
  config knob. The loader now **rejects** those keys as stale (`REMOVED_CONFIG_KEYS` in
  `tradingbot-bots/trading/config_loader.py`). Do not re-add them to `bots.json`.
- **Live filter chain is now exactly two gates:** `RegimeFilter` → `RVOL_TOO_LOW`
  attribution via `RVolFloorFilter` (hard floor **0.60×**, computed from completed bars,
  **fail-open** when RVOL is unavailable). Dashboard agent-efficiency attributes blocks as
  `rvol_too_low`; legacy MTF/min-edge rows surface as `legacy_mtf_blocked`.
- **15-minute closes are context, not a gate:** they feed the opportunity feature
  `mtf_alignment` only.
- **Opportunity → Exposure engine (#528) — updated 22 Dec 2026 (Phase 3 live):**
  `opportunity_mode=live` is now active on all 6 canaries (**AFRM, CAT, INSW, IWM, MSFT, NVDA**;
  **QQQ stays off**) with pinned calibration artifact `opp-cal-v1-37d05b94` (+0.008762 OOF Brier
  on 27 clean-era labels). All OE-specific live restrictions (`opportunity_live_execution_enabled`,
  paper-only profile guard, Firestore kill switch, OE daily budget) were removed in PR #829 —
  OE complements legacy SMA and shares the pending-entry/position lock and re-entry suppression.
- `AdaptiveEntryAgent` no longer vetoes or sizes. It tunes only four opportunity
  thresholds: `min_confidence`, `rvol_floor`, `adx_soft_floor`, `breakout_atr_mult`
  (bands: relaxed/base/strict). `OpportunityAllocator` is the sole owner of sizing/risk caps.
- Model-promotion gate is still **HOLD** (labels do not yet pass the out-of-fold Brier
  improvement requirement) — shadow telemetry is measurement, not a live signal.
- Re-entry suppression: cooldown raised to **4 bars (20 min)** across all enabled bots,
  armed on all defensive exits (with a 0.2×ATR breakout early-clear).
- LONG/SHORT: simultaneous opposite-side entries are allowed; automated SHORTs are
  capped **one-at-a-time per side** (#282).

See [[View-Bot-Focus]] (opportunity panel) and [[View-Agent-Efficiency]] (labels & attribution).

## 2. Exits & fleet risk (#493, #582, #595, #602, #607)

- Cascade is **11 levels** (not 10):
  `overnight_gap → emergency → stop_loss → atr_stop → peak_giveback_shield → trailing_stop → regime_flip → sma_slope → profit_target → max_hold → hold`.
  `peak_giveback_shield` is a canonical cascade branch (it was pre-emptive before).
- **Fleet-wide daily-loss brake** is restart-proof (persisted shared `daily_loss_state.json`,
  one baseline per account/ET-day, halt sticky for the day, corrupt state fails closed)
  and trips at **`daily_loss_limit_pct = 5%`** by default (not set in profiles/`bots.json`,
  so 5% applies fleet-wide); the daily-loss email denominator is **peak deployed capital**,
  not allocated capital. (The profiles' `max_portfolio_drawdown_pct = 3.5%` belongs to the
  separate, default-off portfolio risk arbiter.)
- **Hard fleet gross-exposure cap (always-on, entry-only):** core default **$180,000**,
  further tightened by NetLiquidation and by `TRADINGBOT_FLEET_GROSS_CAP_USD` (env can
  only tighten). Profiles also carry `orchestrator.max_portfolio_gross_exposure_usd = 250000`
  for the opt-in arbiter.
- **Fleet cancel-all kill switch** (#493) — dashboard endpoints
  `POST /api/bot-control/fleet/cancel-all|flatten-all|clear`, `GET .../fleet/status`.
- The **Friday/weekend guard is retained** (last session before a closure: carry only if
  profit cushion ≥ **1.5R**, else flatten; an open short call defers, never dumps the
  stock), and a separate **overnight-hold gate (#607)** now applies *every* session:
  carry overnight only if the symbol's median absolute gap (≤10 sessions) is ≤ **0.75 ×
  effective stop width** on a fresh realtime quote; it also blocks new entries in the
  last 60 minutes.
- Exit policy is now **internalized from `cc_mode`** (`trading/exit_policy.py`):
  `use_sma_slope_exit`, `max_hold_hours` (INCOME cap 144h), `trend_capture_residence`,
  `exit_on_regime_flip_to_bear`, and the option-midpoint unwind knobs are derived keys —
  the validator rejects them in bot/profile config. The dashboard shows the derived
  policy **read-only**.
- Partial fills (#602): actual fills are booked, partial exits stay open, the escalation
  ladder only replaces an order once it is **closed**, every exit order id is kept, and
  quantities are clamped against `remaining_quantity` (#595). Trailing stop is clamped
  after a break-even lock. Losing scale-outs are prevented by an entry-price guard +
  `URGENT` urgency fix (9 Dec).
- Adopted broker fills / phantom-exit recovery are made event-loop safe and claim-aware;
  entry-leg order ids are recorded in Firestore `entries` on every entry (#642).

## 3. Covered calls / options (#503, #509, #532–#534, #282)

- CC posture is **runtime-derived and assignment-tolerant**: eligibility is decided from
  live indicators/position quality at runtime (no regime allow-list, no user CC knobs).
  Removed-and-rejected keys include the CC income-hold knobs
  (`cc_income_mode_min_hold_hours`, `cc_income_hold_all_buckets`, …).
- Retained CC controls are only `use_covered_calls`, `cc_mode`, `neutral_entry_mode`;
  the whole legacy CC knob family (delta filters, roll triggers, strike offsets,
  suitability screens, premium floors, horizon/income-hold knobs) is **rejected stale**.
  Defaults: hold to expiry, no defensive roll (roll seam returns `NO_ROLL`, dormant).
- New bounded features (collars/PMCC **disabled pending IBKR Level 2/3** since 21 Dec 2026, bots PR #820 — account holds Level 1 only): **premium-financed protective collars**
  (#532, put debit ≤50% of collected credit), **bounded IV surface posture**
  (#533, 7/30/60d sampling, fail-open to scalar posture), **PMCC spread path**
  (#534, LEAPS δ≥0.80), split-spread orders for price improvement (#537).
  The option buyback ladder is bounded: mid limit 5s → one re-quote ≤ mid×1.10 for 3s →
  market only after both fail.
- Option P&L now carries **mark provenance → confidence** (a mark from a stale/derived
  source is not presented as a firm P&L).
- Orphan-short exit/retry double-sell and BOT/SLD side-normalization bugs in exit
  recovery are fixed (#600, #635).
- Modes: `INCOME` = stock hold **capped at 144h (6 days)** (IWM, QQQ) — the old 7–14d hold *floor* is retired;
  `TOTAL_RETURN` = no fixed hold, winners run (NVDA, MSFT, CAT, AFRM, INSW).
  Regime determines *posture*; `cc_mode` determines the *objective*.
- **Update 12 Dec 2026 — 1-DTE/no-BTC tenor policy (fleet-wide, both modes):**
  every covered call is now written at **1 DTE** (superseding the former
  INCOME 14d / TOTAL_RETURN 7d tenors and the IV-surface 7–45d tenor overrides;
  surface *sampling* unchanged), with 1-DTE-rescaled offsets/premium floors/delta
  bands. Ordinary stock exits **defer to call expiry** instead of buying the call
  back — ITM expiry assigns at the strike, OTM expires worthless — while risk
  branches (emergency/stops/net-cost-basis/overnight gap) and a negative combined
  (stock + option) profit check are never deferred and still BTC + sell immediately.

## 4. Adaptive feedback, learning, notifications (#582, #612, #615, #628)

- Adaptive feedback (#582, 1 Dec series) was rebuilt for **provenance & auditability**:
  structured operator feedback contract, safety-governance controls + alerting,
  dedup/idempotency for action logs, counterfactual attribution with per-action
  `realized_r`, canonical all-legs net P&L, and isolation from exit bookkeeping.
  Dashboard governance now surfaces CF + audit provenance, governance alerts, and
  safety-health metrics.
- **Notifications:** cross-process rate limiting for HIGH/CRITICAL email with an
  overflow digest spool (config `service.rate_limits`); identical operational alerts
  throttled to **once per local day**; one **daily verification digest** (17:00 ET)
  merging open medium/low auditor findings *and* VM-ops issues instead of per-issue mail.
- Learning: review state is preserved across regenerations; **resolved auditor findings
  are kept out of the learning queue**; manual dashboard entries are excluded from
  learning, audits, and performance statistics (unless `include_manual=true`).

## 5. Auditor & ontology (tradingbot-tools)

- Trade Log Auditor now registers **27 checks** (see [[View-Audit-Review]]), including
  Dec additions: `losing_scale_out`, `slippage_induced_stop`, `giveback_shield_at_loss`,
  `entry_exit_qty_mismatch`, `stale_entry_timestamp`, `unconfirmed_fill_trade`, `excessive_slippage`,
  `rapid_churn_reentry` (plus `cascade_supersedes_inversion` from the ontology layer;
  `broker_missing_fill` and `naive_timestamp` predate this batch).
- `slippage_induced_stop` requires **arrival quotes** (both mids present, realtime
  `market_data_type==1`, coherent bid/ask) benchmarked from the arrival mid (#499) —
  no arrival quote, no verdict (not a zero). `excessive_slippage` still uses recorded
  slippage dollars and fires without arrival quotes.
- An **ontology layer** (authority edges, taxonomy, conflict rules, exit supersedes DAG)
  validates entry-funnel verdicts and exit-supersedes relations; auditor broker alerts
  are now actionable, and entry-leg records route to the `entries` collection.
- Covered-call 100-share floor is exempt from `extreme_trade_sizing`.

## 6. Sentinel, gateway, deployment (#214, #83, #618, #629, #644)

- **In-Flight Thesis Sentinel (#214):** a *risk monitor for open positions*, not a signal
  generator. It runs pre-market (08:30 ET, `sentinel-audit.timer`), re-scores holdings
  against thesis, and can tighten stops / block new premium / raise a Tier-2 advisory.
  The 08:30 dashboard score is **frozen as the entry baseline** (`initial_score`) only
  when the data-quality gate is FULL; incomplete data fails closed (no advisory).
  Automatic actions are limited to `HOLD` / `TIGHTEN_STOPS` (ATR-trail multiplier scaled
  0.1–1.0, stops ratchet) / `VOLATILITY_LOCKOUT` (blocks *new* covered calls); Tier-2
  advisories are human-only and never place an exit/buyback. Operator decisions go through
  `POST /api/bot-status/{symbol}/thesis-advisory/decision`.
- **Bot gateway (#563)** and dual IB gateways: paper `:4002`, live `:4001` (read-only
  quote feed for the paper profile, #348/#618 — paper now trades with live-grade data
  and live-matched stop paths). Live gateway gets **2FA-safe restarts** (restart at
  17:05, pre-open start 08:35 ET, `TWOFA_TIMEOUT_ACTION=restart`) and memory guards.
- **Deploy:** code+config ship as **one pinned pair** (daily scheduled deploy; manual
  dispatch is discouraged — it restarts the fleet and skips the up-to-date check).
  VM deploys take an atomic lock; the manager restart is **skipped off-hours when the
  live gateway (:4001) is down** (#644). `.trading_profile` is now systemd-compatible
  (no `export` prefix, #83). Gateway-quote outage no longer silent-crash-loops (#629):
  the manager exits non-zero and paper falls back to the execution gateway for quotes.
- Zero-config provisioning (#592): StockPicker `provision-bot` forwards the full
  `bot_params` to the VM `/provision-bot` endpoint — no hand-editing `bots.json`.

## 7. Dashboard & auth

- ~**90 routes** in `main.py` (wiki previously said ~42): agent-efficiency subsystem
  (`/agent-efficiency`, `/api/agent-efficiency/*`), audit review (`/audit-review`,
  `/api/audit/*`), sentinel decisions, entry decisions, exit-telemetry snapshots,
  fleet controls, opportunity quality surfacing.
- **Auth is TOTP, fail-closed in production:** the 6-digit code is a Google
  Authenticator TOTP derived from `DASHBOARD_ACCESS_SECRET` (±30s window). The legacy
  date code (`ddmmyy`) works **only** in unconfigured local dev/test; in production a
  missing secret raises/fails closed (#157, #175).
- Bot-control handlers use `fetchInitialData()` (the undefined `fetchData()` bug is fixed).

---
*Topic pages: [[View-Agent-Efficiency]] · [[View-Audit-Review]] · [[Market-Hours-and-Safeguards]] · [[Emergency-Procedures]] · [[REST-API-Reference]]*
