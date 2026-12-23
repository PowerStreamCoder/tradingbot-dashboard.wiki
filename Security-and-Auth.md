# 🔒 Security, Secret Manager & Access Codes

Updated 23 Dec 2026 (security-audit tranche 1 promoted to `main`: bot-control transport moved to Direct VPC egress, dashboard live-state GETs now require auth, legacy reset-bot retired). The November edition described a daily date passcode as the primary login — that is **no longer true in production**.

---

## 🏛️ Security Architecture Overview

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
graph TD
    User["Operator / Browser"] --> Gate["1. TOTP Gate (Google Authenticator)<br/>(access_code.py, RFC 6238)"]
    Gate --> Session["2. dashboard_session cookie<br/>(HttpOnly, 24h, SameSite=lax)"]
    Session --> App["3. FastAPI App (Cloud Run)<br/>CORS allow-list, /docs off in prod"]
    App --> IAM["4. Service Account IAM"]
    IAM --> Vault["5. GCP Secret Manager"]
    IAM --> FS[("6. Firestore")]
    App -->|"X-API-Key (constant-time compared)"| RPC["7. VM Bot Control API (fail-closed)"]
    VMsvc["systemd sentinel-audit"] -->|"X-Sentinel-Token"| Sentinel["8. Sentinel internal endpoint"]
```

---

## 🔐 Authentication — TOTP, fail-closed (#157, #175)

`tradingbot-dashboard/access_code.py` implements RFC 6238 TOTP with the Python standard library only:

- **Secret:** `DASHBOARD_ACCESS_SECRET` (or explicit Base32 `DASHBOARD_TOTP_SECRET`). The root secret is SHA-256-hashed, truncated to 20 bytes, Base32-encoded → the key enrolled in Google Authenticator.
- **Code:** 6 digits, 30-second step, accepted within ±1 step (±30s) via constant-time comparison.
- **Production detection:** `is_production()` = Cloud Run (`K_SERVICE` set) **or** `ENVIRONMENT ∈ {production, prod}` **or** `DASHBOARD_STRICT_AUTH ∈ {1, true}`.
- **Fail-closed (#497):** in production, a missing secret makes `access_code()` raise and `code_matches()` return `False` for everything. The legacy `ddmmyy` date code is a **dev/test-only fallback** for unconfigured local runs — it is publicly derivable and must never be reachable in prod.
- **Session:** `POST /authenticate` (10/min) → `secrets.token_urlsafe(32)`, 24h expiry, `dashboard_session` cookie (HttpOnly, Secure on https/`K_SERVICE`, SameSite=lax), mirrored to Firestore `dashboard_sessions`.

### What `X-API-Key` can and cannot do
- Middleware accepts `X-API-Key` matching `BOT_CONTROL_API_KEY` (constant-time) for API access, and forwards it to the VM.
- **Exception:** Tier-2 sentinel decisions (`POST .../thesis-advisory/decision`) require a **browser session** — an API key alone is deliberately insufficient, because they can trigger position exits.
- Machine-writer endpoints (`bot-overview/update`, `trade-history/add`, …) are **no longer exempt**: session or `X-API-Key` required — **except** `POST /api/logs/update`, which remains deliberately exempt (`MACHINE_WRITE_PATHS`) because the bot's log client holds no session.
- **Live-state GETs are no longer exempt either (23 Dec 2026):** `/api/bot-configs`, `/api/bot-params*`, `/api/historical-bars/`, `/api/logs`, `/api/option-events/`, `/api/bot-control/current-profile` and both `verify-flatness` routes require a session or the machine key — unauthenticated callers previously got live positions and could trigger IB Gateway queries through the deputy. All dashboard UI callers are post-auth, so nothing user-visible changed.
- VM Bot Control API: fail-closed `401` when `BOT_CONTROL_API_KEY` is unset in prod; accepts `X-API-Key` or `Authorization: Bearer`. (Test bypass exists only under pytest/Flask TESTING.) Since 23 Dec 2026 it is reachable **only over the VPC internal IP** (Direct VPC egress, `private-ranges-only`); the public `tcp:8080` firewall rule was deleted and the shared key rotated. Legacy `POST /reset-bot/<bot>` is **retired (410)** — use `reset-override`/`enable`/`disable`; provisioning is paper-only (live requires the `/promote` gates).

### Hardening (#175, `security_hardening.py`)
Explicit CORS origin allow-list (wildcard rejected; credentials enabled only for listed origins), OpenAPI/Swagger/ReDoc **disabled in production**, ticker/document/month validators and text cleaning (control-char strip, 2000-char bound) at handlers. Firebase Auth was explicitly scoped out (#174).

---

## 🗝️ Sentinel token (separate secret)

The pre-market sentinel audit is triggered by systemd, not a human:

- File: `/home/i030983/.sentinel_audit` on the VM (`root:root`, `chmod 600`, provisioned out-of-band from Secret Manager — never in git).
- Format is a systemd `EnvironmentFile`: the **single line must be** `SENTINEL_AUDIT_TOKEN=<token>`. A bare token line is unread → the endpoint returns `401`. Handler returns `503` when the server-side token is unset, `401` on mismatch (constant-time).
- The services deploy workflow only arms `sentinel-audit.timer` when that exact line pattern is present.

---

## 🗝️ Google Cloud Secret Manager Vault

Project `project-dfe26779-9849-4c97-9b6`:

| Secret Name | Purpose |
|:---|:---|
| **`BOT_CONTROL_API_KEY`** | Pre-shared key for dashboard→VM bot control (both directions fail-closed). |
| **`DASHBOARD_ACCESS_SECRET`** | Root secret for the TOTP login. Missing in prod = nobody can log in (by design). |
| **`DASHBOARD_TOTP_SECRET`** | Optional explicit Base32 TOTP key (overrides derivation). |
| **`NEWSAPI_KEY` / `FINNHUB_API_KEY` / `ALPHAVANTAGE_API_KEY` / `SEC_USER_AGENT`** | StockPicker external data. |
| *(sentinel token)* | VM-local `/home/i030983/.sentinel_audit` + dashboard env; see above. |

---

## ⚠️ The Cloud Run Env Var Trap (Finding D25 / Issue #97)

> [!CAUTION]
> - `--update-secrets`: mounts secrets without touching plain env vars. ✅
> - `--update-env-vars KEY=VAL`: merges plain vars. ✅
> - `--set-env-vars KEY=VAL`: **DESTRUCTIVE** — replaces the entire env dictionary. 🚫 **Never use on production.**

```bash
gcloud run services update trading-dashboard \
  --region=us-central1 --project=project-dfe26779-9849-4c97-9b6 \
  --update-secrets=BOT_CONTROL_API_KEY=BOT_CONTROL_API_KEY:latest,DASHBOARD_ACCESS_SECRET=DASHBOARD_ACCESS_SECRET:latest

gcloud run services update trading-dashboard \
  --region=us-central1 --project=project-dfe26779-9849-4c97-9b6 \
  --update-env-vars=BOT_CONTROL_API_URL=http://<vm-internal-ip>:8080
```

`BOT_CONTROL_API_URL` is the VM's **internal** IP (currently `10.128.0.4` — DHCP-assigned; update this env var if the VM is recreated). The dashboard rejects cleartext `http` to public addresses, and the deploy workflow pins `--network default --subnet default --vpc-egress private-ranges-only` so deploys cannot silently drop the VPC attachment.

---

## 🛡️ Least-Privilege IAM (unchanged)

`trading-dashboard-sa@...`: `secretmanager.secretAccessor`, `datastore.user`, `logging.logWriter`. No Compute Engine admin/SSH.

---
*Next: [[Cloud-Run-Deployment]] and [[Incident-Diagnostics-and-FAQ]].*
