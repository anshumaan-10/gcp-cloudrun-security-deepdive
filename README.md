# Cloud Run Security — Deep Dive
### Project `avian-voice-433417-d5` · Region `europe-west1` · Service `hello`

> A complete, production-grade security hardening guide for a **private Cloud Run service** exposed through a **Global External Application Load Balancer** on Google Cloud Platform.  
> Every concept is explained, every command is justified, every UI step is shown.

---

## What This Repo Covers

```
Internet
   │
   ▼  [Step 3] HTTPS only — TLS 1.2/1.3, Google-managed cert, auto-renewed
Forwarding Rule  8.232.5.119:443
   │  [Step 4] HTTP :80 → 301 redirect to HTTPS
   ▼
Target HTTPS Proxy  (SSL termination, TLS offload)
   │
   ▼
URL Map  (path-based routing rules)
   │
   ▼
Backend Service  ext-cloudrun-backend
   │  [Step 2] Cloud Armor WAF — OWASP SQLi/XSS/LFI/RCE rules, rate limit, Adaptive Protection DDoS ✅ LIVE
   │  [Step 5] Security response headers — HSTS, X-Frame, nosniff, Referrer, Permissions-Policy ✅ LIVE
   │  [Step 6-optional] IAP — Google Identity gate (OAuth2)
   │
   ▼
Serverless NEG  (bridges LB to Cloud Run, no IP/port needed)
   │
   ▼
Cloud Run: hello  [Step 1] Private ingress — no direct internet access
   │  [Step 6] IAM — only compute SA + admin can invoke. allUsers REMOVED ✅ LIVE
   └─ Image: us-docker.pkg.dev/cloudrun/container/hello
```

---

## Security Layers — Status

| Layer | Component | Status | Doc |
|---|---|---|---|
| 1 | Cloud Run private ingress | ✅ Live | [docs/01-architecture.md](docs/01-architecture.md) |
| 2 | Cloud Armor WAF + DDoS + Rate Limit | ✅ Live | [docs/02-cloud-armor.md](docs/02-cloud-armor.md) |
| 3 | HTTPS / Google-managed SSL cert | ⏳ Needs domain | [docs/03-https-tls.md](docs/03-https-tls.md) |
| 4 | HTTP → HTTPS redirect | ⏳ After step 3 | [docs/04-https-redirect.md](docs/04-https-redirect.md) |
| 5 | Security response headers | ✅ Live | [docs/05-security-headers.md](docs/05-security-headers.md) |
| 6 | Cloud Run IAM lockdown | ✅ Live | [docs/06-cloud-run-iam.md](docs/06-cloud-run-iam.md) |
| 7 | VPC & network security | Reference | [docs/07-network-security.md](docs/07-network-security.md) |
| 8 | Monitoring, logging & alerting | Reference | [docs/08-monitoring-logging.md](docs/08-monitoring-logging.md) |

---

## Project Details

| Key | Value |
|---|---|
| GCP Project | `avian-voice-433417-d5` |
| Cloud Run Service | `hello` |
| Region | `europe-west1` |
| External LB IP | `8.232.5.119` |
| Cloud Run direct URL | `https://hello-815278883793.europe-west1.run.app` (private — needs auth token) |
| Cloud Armor policy | `cloudrun-armor-policy` |

---

## Quick Start — Run Everything

```bash
# Set project
gcloud config set project avian-voice-433417-d5

# Step 2 — Cloud Armor (already applied, shown for reference)
# See docs/02-cloud-armor.md

# Step 3 — HTTPS (replace with your real domain)
DOMAIN="cloudrun.devsecopswithanshu.com"
gcloud compute ssl-certificates create cloudrun-ssl-cert \
  --domains="${DOMAIN}" --global --project=avian-voice-433417-d5

gcloud compute target-https-proxies create ext-cloudrun-https-proxy \
  --url-map=ext-cloudrun-urlmap --ssl-certificates=cloudrun-ssl-cert \
  --global --project=avian-voice-433417-d5

gcloud compute forwarding-rules create ext-cloudrun-lb-https \
  --load-balancing-scheme=EXTERNAL_MANAGED --network-tier=PREMIUM \
  --address=ext-cloudrun-ip --ports=443 \
  --target-https-proxy=ext-cloudrun-https-proxy \
  --global --project=avian-voice-433417-d5

# Step 4 — HTTP redirect (after cert is ACTIVE)
# See docs/04-https-redirect.md
```

---

## Repository Structure

```
cloudrun-security-deepdive/
├── README.md                    ← You are here
└── docs/
    ├── 01-architecture.md       ← Full architecture + how Cloud Run private ingress works
    ├── 02-cloud-armor.md        ← WAF rules, DDoS, rate limiting — deep dive
    ├── 03-https-tls.md          ← HTTPS, Google-managed certs, TLS config
    ├── 04-https-redirect.md     ← Force HTTP → HTTPS, redirect URL map
    ├── 05-security-headers.md   ← HSTS, X-Frame, CSP, nosniff — explained
    ├── 06-cloud-run-iam.md      ← Private ingress, IAM, IAP, service accounts
    ├── 07-network-security.md   ← VPC, firewall rules, VPC Service Controls
    └── 08-monitoring-logging.md ← Cloud Armor logs, Cloud Run logs, alerting
```

---

## How to Push to GitHub

```bash
cd ~/cloudrun-security-deepdive

git init
git add .
git commit -m "feat: Cloud Run security deep dive — all layers documented"

# Create repo on GitHub first at https://github.com/new
# Repo name suggestion: cloudrun-security-deepdive

git remote add origin https://github.com/anshumaan-10/cloudrun-security-deepdive.git
git branch -M main
git push -u origin main
```
