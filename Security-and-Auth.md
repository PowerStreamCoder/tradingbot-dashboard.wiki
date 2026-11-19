# 🔒 Security, Secret Manager & Access Codes

This document details the security posture, authentication barriers, and credential management protocols of **`tradingbot-dashboard`**.

---

## 🏛️ Security Architecture Overview

The dashboard operates under a **defense-in-depth model**:

```mermaid
graph TD
    User["Operator / Browser"] --> Gate["1. Daily Access Passcode Gate<br/>(access_code.py)"]
    Gate --> Session["2. Signed Session Cookie<br/>(session_id / 24hr TTL)"]
    Session --> App["3. FastAPI Application<br/>(Cloud Run Container)"]
    App --> IAM["4. GCP Service Account IAM"]
    IAM --> Vault["5. GCP Secret Manager<br/>(Encrypted Key Vault)"]
    IAM --> FS[("6. Cloud Firestore<br/>(Native IAM Rules)")]
    App --> RPC["7. Bot Control RPC<br/>(X-API-Key Barrier)"]
```

---

## 🔐 Authentication Algorithms (`access_code.py`)

Access to the dashboard is protected by an interactive gate upon first visit:

### 1. Daily Rolling Passcode (Standard)
- Automatically generated using today's calendar date in UTC/Eastern:
  $$\text{Format: } \mathbf{ddmmyy}$$
- *Example*:
  - Date: November 19, 2026
  - Daily Passcode: `191126`
- Rotates automatically at 00:00 UTC.

### 2. Master Access Secret (Override)
- For automated testing, CI/CD health checks, and permanent workstations.
- Configured in GCP Secret Manager under `DASHBOARD_ACCESS_SECRET`.
- Validated via constant-time string comparison (`hmac.compare_digest`) to prevent timing side-channel attacks.

---

## 🗝️ Google Cloud Secret Manager Vault

All production credentials, tokens, and API keys are stored encrypted at rest in **Google Cloud Secret Manager** in project `project-dfe26779-9849-4c97-9b6`:

| Secret Name | Destination in Container | Purpose |
|:---|:---|:---|
| **`BOT_CONTROL_API_KEY`** | Environment variable | Pre-shared key for authenticating VM Bot Control API calls |
| **`DASHBOARD_ACCESS_SECRET`** | Environment variable | Master authentication passkey for web UI |
| **`NEWSAPI_KEY`** | Environment variable | API token for NewsAPI financial headline sentiment |
| **`FINNHUB_API_KEY`** | Environment variable | API token for Finnhub quotes and company sentiment |
| **`ALPHAVANTAGE_API_KEY`** | Environment variable | API token for AlphaVantage macro and sector indicators |
| **`SEC_USER_AGENT`** | Environment variable | Required user-agent declaration for SEC EDGAR queries |

---

## ⚠️ The Cloud Run Env Var Trap (Finding D25 / Issue #97)

> [!CAUTION]
> **CRITICAL OPERATIONAL RULE FOR DEVOPS / SRE:**  
> Cloud Run CLI commands handle environment variables differently depending on the flags used:
> 
> - **`--update-secrets`**: Mounts or updates secrets from Secret Manager without affecting plain environment variables.
> - **`--update-env-vars KEY=VAL`**: Merges plain environment variables into the container without overwriting other keys.
> - **`--set-env-vars KEY=VAL`**: **DESTRUCTIVE**. Replaces the ENTIRE environment dictionary, instantly wiping all other variables and secrets!
> 
> **NEVER execute `gcloud run deploy --set-env-vars` on production.** Always use `--update-env-vars` or `--update-secrets`.

### Correct Deployment Command Example:
```bash
# Correct way to update secrets
gcloud run services update trading-dashboard \
  --region=us-central1 \
  --project=project-dfe26779-9849-4c97-9b6 \
  --update-secrets=BOT_CONTROL_API_KEY=BOT_CONTROL_API_KEY:latest,DASHBOARD_ACCESS_SECRET=DASHBOARD_ACCESS_SECRET:latest

# Correct way to update plain variables
gcloud run services update trading-dashboard \
  --region=us-central1 \
  --project=project-dfe26779-9849-4c97-9b6 \
  --update-env-vars=BOT_CONTROL_API_URL=http://10.128.0.4:8000
```

---

## 🛡️ Least-Privilege IAM Configuration

The Cloud Run execution service account (`trading-dashboard-sa@project-dfe26779-9849-4c97-9b6.iam.gserviceaccount.com`) is granted only strictly necessary permissions:
- **`roles/secretmanager.secretAccessor`**: Read-only access to designated secrets.
- **`roles/datastore.user`**: Read/write access to Firestore collections.
- **`roles/logging.logWriter`**: Emits operational application logs to Cloud Logging.
- It has **zero** Compute Engine administrative or SSH privileges.

---
*Next: Learn how to build and deploy the dashboard in [[Cloud-Run-Deployment]].*
