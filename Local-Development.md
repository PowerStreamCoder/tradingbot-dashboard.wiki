# 💻 Local Development & Testing Environment

This guide instructs developers how to configure, run, and test **`tradingbot-dashboard`** on a local development workstation.

---

## 🛠️ Prerequisites

- **Python 3.11+** installed (`python3 --version`)
- **Git**
- Google Cloud SDK (`gcloud`) installed if connecting to live Firestore

---

## 🚀 Setup Steps

### 1. Clone Repository & Navigate
```bash
git clone https://github.com/PowerStreamCoder/tradingbot-dashboard.git
cd tradingbot-dashboard
```

### 2. Create Virtual Environment
```bash
python3.11 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## ⚙️ Environment Configuration (`.env`)

Copy the sample environment file and configure local parameters:

```bash
cp .env.example .env
```

### Key Local Settings in `.env`:
```ini
# Port binding
PORT=8080

# Firestore: resolved via ADC / GOOGLE_CLOUD_PROJECT — there is no FIRESTORE_PROJECT_ID variable
# GOOGLE_CLOUD_PROJECT=project-dfe26779-9849-4c97-9b6

# Bot Control Proxy URL (Points to VM or local mock service; VM API binds :8080)
BOT_CONTROL_API_URL=http://localhost:8080
BOT_CONTROL_API_KEY=local_dev_secret_key

# Master Access Secret for Web UI Bypass (root secret for the TOTP login)
DASHBOARD_ACCESS_SECRET=devpass123
# Optional: explicit Base32 TOTP secret — overrides derivation from the root secret
# DASHBOARD_TOTP_SECRET=
```

> [!NOTE]
> **Login locally:** production uses Google Authenticator TOTP derived from `DASHBOARD_ACCESS_SECRET`. Locally that still works — enrol the derived secret once (the dashboard exposes the otpauth URI helper in `access_code.py`, and `scripts/dashboard_access_code.py` prints the current code). With **no secret configured at all**, local dev falls back to the legacy `ddmmyy` date code; in production (`K_SERVICE` set) that fallback is disabled and every login fails closed. Never copy prod secrets into a dev `.env` casually — and never commit `.env`.

> [!NOTE]
> If you do not have active Google Cloud Application Default Credentials (ADC) configured locally, run:
> ```bash
> gcloud auth application-default login
> ```

---

## 🏃 Running the Local Server

Launch the development server with live reload:

```bash
python main.py
# Or directly via uvicorn
uvicorn main:app --reload --host 0.0.0.0 --port 8080
```

1. Open your browser to: **`http://localhost:8080`**
2. Enter the current **TOTP code** from your authenticator app (derived from `DASHBOARD_ACCESS_SECRET`). With no secret set, the legacy `ddmmyy` date code is accepted in dev only.
3. You will enter the live or mock dashboard. (Load order: sibling `tradingbot-bots/config/bots.json` first, then the bundled mirror `config/bots.json` — both currently list the same 8 bots.)

---

## 🧪 Running the Test Suite (`pytest`)

The dashboard features unit and integration tests covering routes, bot control proxies, position closing logic, and performance calculations:

```bash
# Run all tests with verbose output
pytest tests/ -v

# Run API endpoint tests only
pytest tests/test_api.py -v

# Run bot control and position-closure coverage
pytest tests/test_bot_control.py tests/test_coverage_98_dashboard.py -v

# Run with test coverage report
pytest --cov=. --cov-report=term-missing
```

---

## 🔀 Branching & PR Workflow

All 4 code repos (`tradingbot-bots`, `tradingbot-dashboard`, `tradingbot-services`, `tradingbot-tools`) use a promotion-based **`develop` → `main`** model:

1. **Regular work**: Branch `feat/*` or `fix/*` off **`develop`** and open a PR into **`develop`** (`pr-checks.yml` runs on both `develop` and `main`).
2. **Downtime-window promotion**: Once changes in `develop` are confirmed, open a PR from **`develop` → `main`** and merge with a **regular merge commit** (never squash). Direct pushes to `main` are blocked.
3. **Critical hotfixes**: Either branch `hotfix/*` off `main` (PR → `main`, then back-merge `main` into `develop`), or cherry-pick the specific commit from `develop` onto a `hotfix/*` branch off `main`.

> `tradingbot-documentation` uses a simpler `main`-only workflow (PR required by local hook), and this wiki stays on `master`.

---

## 🪲 Developer Debugging Tips

1. **Inspecting Route Endpoints**:
   - Access the automated OpenAPI documentation at: `http://localhost:8080/docs`
   - Access the alternative Redoc documentation at: `http://localhost:8080/redoc`
2. **DOM Caching**:
   - If UI elements do not update after modifying templates or JS, open browser DevTools, right-click the Refresh button, and select **"Empty Cache and Hard Reload"**.
3. **Chart Diagnostics**:
   - Candlestick and SMA calculations log diagnostics to the browser console. Open DevTools (F12) -> Console to inspect raw bar feeds.

---
*Next: Review common incidents and troubleshooting steps in [[Incident-Diagnostics-and-FAQ]].*
