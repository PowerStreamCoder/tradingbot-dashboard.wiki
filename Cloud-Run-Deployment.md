# ☁️ Cloud Run Deployment & CI/CD Pipelines

This document covers the continuous deployment pipeline, container build specifications, and manual release procedures for **`tradingbot-dashboard`**.

---

## 🚀 Continuous Deployment (GitHub Actions)

Production deployments are automated via **GitHub Actions** upon merging or pushing to the `main` branch:

```mermaid
%%{init: {'theme':'dark','themeVariables':{'background':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#30363d','lineColor':'#58a6ff','fontSize':'14px'}}}%%
flowchart LR
    Push["git push origin main"] --> Lint["Lint & Test Suite<br/>(pytest tests/ -v)"]
    Lint --> Build["Cloud Build Container<br/>(Dockerfile)"]
    Build --> Deploy["Deploy to Cloud Run<br/>(us-central1)"]
    Deploy --> Verify["Smoke Test Healthcheck<br/>(GET /api/health)"]
```

- **Deployment Duration**: $\approx 2.5 - 3 \text{ minutes}$.
- **Workload Identity**: Authenticates securely to Google Cloud without storing long-lived service account keys in GitHub Secrets.
- **Service Name**: `trading-dashboard`
- **Region**: `us-central1` (Iowa)

---

## 🐳 Dockerfile Specifications

The dashboard container uses a minimal, hardened `python:3.11-slim` base image:

```dockerfile
FROM python:3.11-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PORT=8080

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application source
COPY . .

# Expose port and run as non-root user
EXPOSE 8080
USER nobody

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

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
  --allow-unauthenticated \
  --service-account trading-dashboard-sa@project-dfe26779-9849-4c97-9b6.iam.gserviceaccount.com \
  --update-secrets=BOT_CONTROL_API_KEY=BOT_CONTROL_API_KEY:latest,DASHBOARD_ACCESS_SECRET=DASHBOARD_ACCESS_SECRET:latest \
  --update-env-vars=FIRESTORE_PROJECT_ID=project-dfe26779-9849-4c97-9b6
```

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
