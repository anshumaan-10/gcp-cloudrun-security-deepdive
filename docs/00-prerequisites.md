# 00 — Prerequisites & Getting Started

> **Start here if you're new.** This doc covers everything you need installed and configured before running any command in this repo.

---

## What You Need

| Tool | Version | Purpose |
|---|---|---|
| `gcloud` CLI | any recent | All GCP resource commands |
| `curl` | any | Testing endpoints |
| `dig` | any | DNS verification |
| A GCP project | billing enabled | Where everything deploys |
| A domain name | optional | Required only for HTTPS (Step 3) |

---

## Step 1 — Install gcloud CLI

### macOS (Homebrew)
```bash
brew install --cask google-cloud-sdk
```

### macOS / Linux (manual)
```bash
curl https://sdk.cloud.google.com | bash
exec -l $SHELL   # restart shell to pick up gcloud
```

### Windows
Download and run the installer from:
https://cloud.google.com/sdk/docs/install#windows

### Verify
```bash
gcloud version
# Should print: Google Cloud SDK 4xx.x.x
```

---

## Step 2 — Authenticate

```bash
# Login with your Google account
gcloud auth login

# This opens a browser window. Sign in with the Google account
# that has access to your GCP project.

# Set your application default credentials (needed by some SDKs)
gcloud auth application-default login
```

---

## Step 3 — Set Your Project

```bash
# Replace with your actual project ID
gcloud config set project YOUR_PROJECT_ID

# Verify it's set
gcloud config get-value project
```

> **Where to find your project ID:**
> GCP Console → top-left dropdown → your project → copy the **Project ID** (not the name)
> It looks like: `my-project-123456` or `avian-voice-433417-d5`

---

## Step 4 — Enable Required APIs

Run this once per project. Some APIs may already be enabled.

```bash
gcloud services enable \
  run.googleapis.com \
  compute.googleapis.com \
  iap.googleapis.com \
  secretmanager.googleapis.com \
  binaryauthorization.googleapis.com \
  containeranalysis.googleapis.com \
  cloudkms.googleapis.com \
  --project=$(gcloud config get-value project)
```

This takes about 1-2 minutes. You'll see `Operation finished successfully` when done.

**GCP Console equivalent:**
1. Go to **APIs & Services → Library**
2. Search and enable each: Cloud Run, Compute Engine, IAP, Secret Manager, Binary Authorization, Container Analysis, Cloud KMS

---

## Step 5 — Verify You Have Permissions

You need either `Owner` or `Editor` role on the project, plus a few specific roles. Check what you have:

```bash
gcloud projects get-iam-policy $(gcloud config get-value project) \
  --flatten="bindings[].members" \
  --filter="bindings.members:$(gcloud config get-value account)" \
  --format="table(bindings.role)"
```

**Minimum roles needed for this entire guide:**
- `roles/run.admin` — manage Cloud Run
- `roles/compute.admin` — manage LB, NEGs, firewall
- `roles/iam.securityAdmin` — manage IAM bindings
- `roles/secretmanager.admin` — manage secrets
- `roles/cloudkms.admin` — manage KMS keys

If you have `roles/owner` or `roles/editor`, you're covered.

---

## Step 6 — Set Default Region

```bash
gcloud config set run/region europe-west1
gcloud config set compute/region europe-west1

# Verify
gcloud config list
```

Saves you from typing `--region=europe-west1` in every command.

---

## Understanding the Architecture (Read Before Proceeding)

```
Your Browser / API Client
        │
        │ HTTPS :443 (TLS terminated here)
        ▼
┌─────────────────────────────────────────────────┐
│         GOOGLE CLOUD EXTERNAL ALB               │
│                                                  │
│  Forwarding Rule: 8.232.5.119:443               │
│  Forwarding Rule: 8.232.5.119:80 → 301 redirect │
│                                                  │
│  Target HTTPS Proxy (SSL cert attached)          │
│           │                                      │
│           ▼                                      │
│  URL Map (routes requests to backend)            │
│           │                                      │
│           ▼                                      │
│  Backend Service: ext-cloudrun-backend           │
│  ├── Cloud Armor policy (WAF + rate limit)       │
│  └── Security response headers                   │
│           │                                      │
│           ▼                                      │
│  Serverless NEG (bridges LB → Cloud Run)         │
└────────────────────────┬────────────────────────┘
                         │
                         │ Internal GCP network
                         ▼
              ┌──────────────────────┐
              │   Cloud Run: hello   │
              │   Ingress: internal  │
              │   + cloud-lb only    │
              │   allUsers: invoker  │
              └──────────────────────┘
```

**Key principle:** The load balancer is the only entry point. Cloud Run's ingress setting blocks all direct internet access to the `*.run.app` URL. Cloud Armor protects the LB.

---

## Reading Order

Work through the docs in this order:

| Step | File | What you'll set up |
|---|---|---|
| 0 | `00-prerequisites.md` | This file — tools and auth |
| 1 | `01-architecture.md` | Understand the full component map |
| 2 | `02-cloud-armor.md` | WAF rules, rate limiting, DDoS |
| 3 | `03-https-tls.md` | SSL cert, HTTPS on port 443 |
| 4 | `04-https-redirect.md` | HTTP → HTTPS redirect |
| 5 | `05-security-headers.md` | Browser security headers |
| 6 | `06-cloud-run-iam.md` | IAM, ingress, allUsers explained |
| 7 | `07-network-security.md` | VPC, firewall, Secret Manager |
| 8 | `08-monitoring-logging.md` | Logs, alerts, audit trail |

Each doc is self-contained. You can do them independently, but the order above is logical.

---

## Project Variables Used Throughout This Repo

Every command uses these variables. Replace with yours when adapting:

```bash
# Copy-paste this block at the start of every terminal session
export PROJECT="avian-voice-433417-d5"      # your GCP project ID
export REGION="europe-west1"                 # your preferred region
export SERVICE="hello"                       # your Cloud Run service name
export DOMAIN="cloudrun.devsecopswithanshu.com"  # your domain
export LB_IP="8.232.5.119"                  # your LB external IP

# Confirm they're set
echo "Project: ${PROJECT} | Region: ${REGION} | Service: ${SERVICE}"
```

---

## Common Issues

### `ERROR: (gcloud.run.services.update) PERMISSION_DENIED`
You don't have `roles/run.admin`. Ask your project admin to grant it, or use a project where you have Owner/Editor.

### `ERROR: API [run.googleapis.com] not enabled`
Run Step 4 above to enable APIs.

### `The connection was reset` when testing HTTPS
Wait 2-5 minutes after creating the forwarding rule. GCP takes time to propagate LB config globally.

### SSL cert stuck on `PROVISIONING`
- Verify DNS: `dig YOUR_DOMAIN A +short` — must return the LB IP
- Wait up to 30 min after DNS propagates
- Check: `gcloud compute ssl-certificates describe cloudrun-ssl-cert --global --format="value(managed.domainStatus)"`

### `403 Forbidden` from Cloud Run URL after setting up LB
This is expected. The direct `*.run.app` URL is blocked by ingress. Always access via your domain or LB IP. See `06-cloud-run-iam.md` for the full explanation.
