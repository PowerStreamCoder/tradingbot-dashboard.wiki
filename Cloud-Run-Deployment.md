# ☁️ Cloud Run Deployment & CI/CD Pipelines

This document covers the continuous deployment pipeline, container build specifications, and manual release procedures for **`tradingbot-dashboard`**.

---

## 🚀 Continuous Deployment (GitHub Actions)

Production deployments are automated via **GitHub Actions** when a PR is merged into the protected `main` branch (direct pushes to `main` are blocked by GitHub branch protection and the local `pre-push` hook):

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart LR
    Dev["feat/* or fix/*<br/>PR -> develop"] --> Promote["Downtime Window<br/>PR develop -> main (merge commit)"]
    Hotfix["Critical Hotfix<br/>hotfix/* off main<br/>(or cherry-pick)"] --> Promote
    Promote --> Lint["Lint & Test Suite<br/>(pytest tests/ -v)"]
    Lint --> Build["Cloud Build Container<br/>(Dockerfile)"]
    Build --> Deploy["Deploy to Cloud Run<br/>(us-central1)"]
    Deploy --> Verify["Smoke Test Healthcheck<br/>(GET /api/health)"]
```

- **Branching & Promotion (`develop` → `main`)**:
  - **Regular work**: Branch `feat/*` or `fix/*` off **`develop`** and merge via PR into **`develop`** (`pr-checks.yml` runs on PRs targeting both `develop` and `main`).
  - **Downtime-window promotion**: Once changes in `develop` are confirmed, merge **`develop` → `main`** via PR using a **regular merge commit** (never squash) during a downtime window. Any merge to `main` immediately triggers Cloud Run deployment.
  - **Critical hotfixes (two options)**: Branch `hotfix/*` off `main` (PR → `main`, then back-merge `main` into `develop`), **or** cherry-pick a specific commit from `develop` onto a `hotfix/*` branch off `main`.
  - **Protection**: GitHub branch protection on `main` requires a PR (0 approvals so the owner can self-merge), blocks force pushes and deletions, and allows emergency admin bypass (`enforce_admins: false`). `required_status_checks` is left unset so docs-only PRs skipping `pr-checks.yml` via `paths-ignore` are not blocked.
  - **Scope**: Applies to all 4 code repos (`tradingbot-bots`, `tradingbot-dashboard`, `tradingbot-services`, `tradingbot-tools`). `tradingbot-documentation` stays simple (`main`-only, PR required by local hook), and this wiki remains on `master`.
- **Deployment Duration**: $\approx 2.5 - 3 \text{ minutes}$.
- **Workload Identity**: Authenticates securely to Google Cloud without storing long-lived service account keys in GitHub Secrets.
- **Service Name**: `trading-dashboard`
- **Region**: `us-central1` (Iowa)

---

## 🐳 Dockerfile Specifications

The dashboard container uses a minimal, hardened `python:3.11-slim` base image:

```dockerfile
# Use Python 3.11 slim image
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Copy requirements first for better caching
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application files
COPY main.py .
# The daily access code's derivation - the server's and the operator's helper
# script must use the same one, so it ships as its own module.
COPY access_code.py .
# Vendored session calendar (tradingbot-bots/trading/market_hours.py) used by
# the order-endpoint market-hours gate (#98). Keep in sync with that repo.
COPY market_hours.py .
# Input/CORS/OpenAPI hardening helpers imported by main.py at startup.
COPY security_hardening.py .
COPY config ./config
COPY static ./static
COPY templates ./templates
COPY stockpicker ./stockpicker
COPY services ./services


# Expose port
EXPOSE 8080

# Set environment variables
ENV PORT=8080
ENV PYTHONUNBUFFERED=1

# Run the application
CMD ["python", "main.py"]
```

> The image selectively copies only the runtime modules (enforced by `tests/test_dockerfile.py`), installs no system packages, runs as the default user, and starts via `python main.py` (which runs uvicorn itself on `$PORT`).

---

## 🛠️ Manual CLI Deployment (`gcloud`)

If GitHub Actions is unavailable, deploy directly using the Google Cloud CLI:

### Step 1: Pre-requisites & Authentication
```bash
gcloud auth login
gcloud config set project project-dfe26779-9849-4c97-9b6
```

### Step 2: Deploy Container from Source
```bash
cd tradingbot-dashboard

gcloud run deploy trading-dashboard \
  --source . \
  --region us-central1 \
  --project project-dfe26779-9849-4c97-9b6 \
  --platform managed --allow-unauthenticated \
  --memory 512Mi --cpu 1 --min-instances 0 --max-instances 10 --timeout 300 \
  --network default --subnet default --vpc-egress private-ranges-only \
  --service-account trading-dashboard-sa@project-dfe26779-9849-4c97-9b6.iam.gserviceaccount.com \
  --update-secrets=BOT_CONTROL_API_KEY=BOT_CONTROL_API_KEY:latest,DASHBOARD_ACCESS_SECRET=DASHBOARD_ACCESS_SECRET:latest \
  --update-env-vars=BOT_CONTROL_API_URL=http://<vm-internal-ip>:8080,NEWSAPI_KEY=...,FINNHUB_API_KEY=...
```

> [!NOTE]
> There is no `FIRESTORE_PROJECT_ID` variable — no dashboard code reads it. Firestore resolves via ADC / `GOOGLE_CLOUD_PROJECT`. The CI workflow mounts the market-data secrets and **fails the deploy if any required env var is missing**.

> [!CAUTION]
> Remember: **Never** use `--set-env-vars` as it wipes all other configured variables (Finding D25).

---

## 🔍 Resolving the Production URL

Cloud Run URLs may change if services are recreated. Query the live production endpoint with:

```bash
gcloud run services describe trading-dashboard \
  --region=us-central1 \
  --project=project-dfe26779-9849-4c97-9b6 \
  --format='value(status.url)'
```

---

## ⏪ Zero-Downtime Rollback Protocol

If a newly deployed revision introduces an error or UI bug, instantly shift $100\%$ of traffic back to the prior known-good revision:

### Step 1: List Recent Revisions
```bash
gcloud run revisions list \
  --service trading-dashboard \
  --region us-central1 \
  --limit 5
```

### Step 2: Shift 100% Traffic to Prior Revision
```bash
gcloud run services update-traffic trading-dashboard \
  --region us-central1 \
  --to-revisions=trading-dashboard-00042-xyz=100
```
Traffic shifts within $<5\text{ seconds}$ with zero connection drops.

> [!NOTE]
> **Dashboard deploy ≠ trading-fleet deploy.** This pipeline ships only the Cloud Run UI. The VM trading fleet deploys separately as a **pinned code+config pair** (daily scheduled deploy, atomic VM lock, manifest = pinned SHAs, restart skipped off-hours when the live gateway `:4001` is down) — never hand-dispatch it for a status check. See [[Ecosystem-Map]] §4 and [[Trading-Engine-Whats-New]] §6. Dashboard-side, Firestore-fetched bot params are cached in the OS tempdir outside the repo (#192), and provisioned bots merge from Firestore so they survive redeploys.

---
*Next: Learn how to set up local development in [[Local-Development]].*
