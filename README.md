# 🔐 Cloud Run Security — Complete Deep Dive

<p align="center">
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cloud_Run-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cloud_Armor_WAF-EA4335?style=for-the-badge&logo=google-cloud&logoColor=white"/>
  <img src="https://img.shields.io/badge/TLS_1.3_HTTPS-34A853?style=for-the-badge&logo=letsencrypt&logoColor=white"/>
  <img src="https://img.shields.io/badge/IAP_Zero_Trust-FBBC04?style=for-the-badge&logo=google&logoColor=black"/>
  <img src="https://img.shields.io/badge/DevSecOps-FF6D00?style=for-the-badge&logo=security&logoColor=white"/>
  <img src="https://img.shields.io/badge/Binary_Authorization-0F9D58?style=for-the-badge&logo=google-cloud&logoColor=white"/>
</p>

<p align="center">
  <strong>Project:</strong> <code>avian-voice-433417-d5</code> &nbsp;|&nbsp;
  <strong>Region:</strong> <code>europe-west1</code> &nbsp;|&nbsp;
  <strong>Live URL:</strong> <a href="https://cloudrun.devsecopswithanshu.com">cloudrun.devsecopswithanshu.com</a>
</p>

<p align="center">
  A production-grade, end-to-end security hardening reference for <strong>Google Cloud Run</strong>.<br/>
  Every layer documented: Ingress · IAM · IAP · Cloud Armor · HTTPS/TLS · Binary Authorization · CMEK · VPC · Secret Manager · Container hardening · Audit logging<br/>
  <em>With exact <code>gcloud</code> commands, Console UI steps, and the why behind every decision.</em>
</p>

---

> **New to GCP?** Start with [docs/00-prerequisites.md](docs/00-prerequisites.md) — gcloud install, auth, APIs, and project setup before running any command.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Cloud Run Core Security — The 10 Layers](#2-cloud-run-core-security--the-10-layers)
   - [2.1 Ingress Control](#21-ingress-control)
   - [2.2 IAM & Authentication](#22-iam--authentication)
   - [2.3 Identity-Aware Proxy (IAP)](#23-identity-aware-proxy-iap)
   - [2.4 Binary Authorization](#24-binary-authorization)
   - [2.5 Service Account & Workload Identity](#25-service-account--workload-identity)
   - [2.6 Secret Manager — No Env Var Secrets](#26-secret-manager--no-env-var-secrets)
   - [2.7 CMEK — Customer-Managed Encryption Keys](#27-cmek--customer-managed-encryption-keys)
   - [2.8 VPC Connectivity & Egress Control](#28-vpc-connectivity--egress-control)
   - [2.9 Container Security — Runtime Hardening](#29-container-security--runtime-hardening)
   - [2.10 Audit Logging & SIEM Integration](#210-audit-logging--siem-integration)
3. [Load Balancer Security Layers](#3-load-balancer-security-layers)
4. [Security Status Dashboard](#4-security-status-dashboard)
5. [Docs Index](#5-docs-index)

---

## 1. Architecture Overview

```
Internet
   │
   ▼  HTTP :80 ──────────────────────────────── 301 → HTTPS
   ▼  HTTPS :443  [TLS 1.2/1.3, Google-managed cert, auto-renewed]
Forwarding Rule: 8.232.5.119
   │
   ▼
Target HTTPS Proxy  ←── SSL termination (TLS offload here, never at Cloud Run)
   │
   ▼
URL Map  ←── path/host-based routing rules
   │
   ▼
Backend Service: ext-cloudrun-backend
   ├── ✅ Cloud Armor WAF attached  ←── OWASP SQLi/XSS/LFI/RCE + rate limit + DDoS
   ├── ✅ Security headers injected ←── HSTS, X-Frame-Options, nosniff, Referrer
   └── [optional] IAP gate         ←── Google Identity OAuth2 before reaching app
   │
   ▼
Serverless NEG  ←── no IP/port needed, routes by Cloud Run service name
   │
   ▼
Cloud Run: hello  ←── PRIVATE. ingress = internal-and-cloud-load-balancing
   ├── ✅ allUsers invoker REMOVED  ←── direct *.run.app calls → 403
   ├── ✅ Only compute SA + admin can invoke
   ├── [harden] Dedicated minimal-privilege service account
   ├── [harden] Secrets via Secret Manager (not env vars)
   ├── [harden] Binary Authorization — only signed images deploy
   └── [harden] CMEK — customer-managed encryption key
```

---

## 2. Cloud Run Core Security — The 10 Layers

---

### 2.1 Ingress Control

Ingress is the **most critical** Cloud Run setting. It controls which network paths can reach your service.

| Ingress value | Who can call the service | Use when |
|---|---|---|
| `all` | Anyone on the internet (direct URL) | Public website, public API |
| `internal` | Only same-project VPC, Shared VPC | Internal microservices only |
| `internal-and-cloud-load-balancing` | VPC + GCP load balancers | **This setup** — private behind ALB |

**This project uses `internal-and-cloud-load-balancing`.**  
The service URL `https://hello-815278883793.europe-west1.run.app` returns `403` from the open internet — it only accepts traffic routed through the load balancer.

#### gcloud

```bash
# Set ingress to private (only accessible via LB)
gcloud run services update hello \
  --ingress=internal-and-cloud-load-balancing \
  --region=europe-west1 \
  --project=avian-voice-433417-d5

# Verify
gcloud run services describe hello \
  --region=europe-west1 \
  --project=avian-voice-433417-d5 \
  --format="value(metadata.annotations['run.googleapis.com/ingress'])"
# Expected output: internal-and-cloud-load-balancing
```

#### Console UI
1. **Cloud Run** → click `hello` → **Edit & Deploy New Revision**
2. **Security** tab → **Ingress** → select `Internal and Cloud Load Balancing`
3. Click **Deploy**

---

### 2.2 IAM & Authentication

Cloud Run uses **two independent auth controls**:
- **Ingress** (above) — *network-level*, which networks can reach the service
- **IAM invoker** — *identity-level*, which identities can call the service (regardless of network)

Both must be correct. Ingress set to `internal` but `allUsers` granted invoker = any VPC machine can call without auth.

#### Remove allUsers (disable unauthenticated access)

```bash
# Remove public invoker (if it was ever granted)
gcloud run services remove-iam-policy-binding hello \
  --region=europe-west1 \
  --member="allUsers" \
  --role="roles/run.invoker" \
  --project=avian-voice-433417-d5

# Grant ONLY specific identities (principle of least privilege)
# Option 1: specific service account (for machine-to-machine)
gcloud run services add-iam-policy-binding hello \
  --region=europe-west1 \
  --member="serviceAccount:my-caller-sa@avian-voice-433417-d5.iam.gserviceaccount.com" \
  --role="roles/run.invoker" \
  --project=avian-voice-433417-d5

# Option 2: specific user (for human access via IAP)
gcloud run services add-iam-policy-binding hello \
  --region=europe-west1 \
  --member="user:admin@devsecopswithanshu.com" \
  --role="roles/run.invoker" \
  --project=avian-voice-433417-d5

# Option 3: Google Group (team access)
gcloud run services add-iam-policy-binding hello \
  --region=europe-west1 \
  --member="group:devs@devsecopswithanshu.com" \
  --role="roles/run.invoker" \
  --project=avian-voice-433417-d5

# View current IAM policy
gcloud run services get-iam-policy hello \
  --region=europe-west1 \
  --project=avian-voice-433417-d5
```

#### How a service account calls Cloud Run (machine-to-machine)

```bash
# The caller must attach a signed ID token in the Authorization header
# The audience must be the Cloud Run service URL

TOKEN=$(gcloud auth print-identity-token \
  --audiences="https://hello-815278883793.europe-west1.run.app")

curl -H "Authorization: Bearer ${TOKEN}" \
  https://hello-815278883793.europe-west1.run.app/
```

#### Why ID token, not access token?

| Token type | Used for | Cloud Run accepts? |
|---|---|---|
| Access token | GCP API calls (storage, compute...) | ❌ No |
| ID token | Identity assertion (who you are) | ✅ Yes |

Cloud Run validates the ID token signature against Google's public keys, checks the `audience` claim matches the service URL, and verifies the caller has `roles/run.invoker`.

#### Console UI
1. **Cloud Run** → `hello` → **Permissions** tab
2. Click **Add principal** → enter service account or user email
3. Role: `Cloud Run Invoker`
4. To remove: click the `×` next to `allUsers` under `Cloud Run Invoker`

---

### 2.3 Identity-Aware Proxy (IAP)

IAP adds a **Google Identity authentication gate** in front of the load balancer backend. Users must sign in with a Google account that you explicitly authorize — before any request reaches Cloud Run. Zero-trust for humans.

```
Browser → HTTPS request
   │
   ▼
Load Balancer Backend (ext-cloudrun-backend)
   │
   ▼  [IAP intercepts here]
   │  → Not signed in? → Redirect to Google OAuth2 login
   │  → Signed in but not authorized? → 403
   │  → Signed in and authorized? → forward to Cloud Run ✓
   ▼
Cloud Run
```

#### Prerequisites
1. Create an OAuth 2.0 client in **APIs & Services → Credentials**
   - Application type: `Web application`
   - Authorized redirect URI: `https://iap.googleapis.com/v1/oauth/clientIds/<CLIENT_ID>:handleRedirect`

#### gcloud

```bash
CLIENT_ID="your-oauth2-client-id.apps.googleusercontent.com"
CLIENT_SECRET="your-client-secret"
PROJECT="avian-voice-433417-d5"

# Enable IAP on the backend service
gcloud compute backend-services update ext-cloudrun-backend \
  --global \
  --iap=enabled,oauth2-client-id=${CLIENT_ID},oauth2-client-secret=${CLIENT_SECRET} \
  --project=${PROJECT}

# Grant a user access through IAP (separate from Cloud Run IAM)
gcloud projects add-iam-policy-binding ${PROJECT} \
  --member="user:admin@devsecopswithanshu.com" \
  --role="roles/iap.httpsResourceAccessor"

# Grant a Google Group
gcloud projects add-iam-policy-binding ${PROJECT} \
  --member="group:team@devsecopswithanshu.com" \
  --role="roles/iap.httpsResourceAccessor"
```

#### Console UI
1. **Security → Identity-Aware Proxy** (enable API if prompted)
2. Find `ext-cloudrun-backend` in the list → toggle **IAP** to ON
3. Confirm the OAuth client setup
4. Click **Add principal** on the right panel → enter user/group email
5. Role: `IAP-secured Web App User`

#### How IAP works with Cloud Run (important nuance)

When IAP is enabled on the LB backend, all requests that pass IAP will carry a special header `X-Goog-IAP-JWT-Assertion` containing a signed JWT with the user's identity. Your Cloud Run app can read this to know *who* the user is without implementing its own auth:

```python
# In your Cloud Run app (Python example):
import jwt  # pip install pyjwt[crypto]

iap_jwt = request.headers.get("X-Goog-IAP-JWT-Assertion")
# Verify and decode to get user email and sub
decoded = jwt.decode(iap_jwt, options={"verify_signature": False})  # verify in prod!
user_email = decoded.get("email")
```

---

### 2.4 Binary Authorization

Binary Authorization enforces that **only container images you have explicitly approved (attested)** can be deployed to Cloud Run. Even if an attacker gains Cloud Run deploy permissions, they cannot run an unsigned/unverified image.

```
CI/CD Pipeline
   │
   ▼  Build image → push to Artifact Registry
   │
   ▼  Vulnerability scan (Artifact Analysis) — CRITICAL/HIGH → block
   │
   ▼  Attestor signs image with Cloud KMS key (cryptographic proof)
   │
   ▼  gcloud run deploy hello --image=...
   │
   ▼  Binary Authorization policy CHECK
   │  → Image has valid attestation? → Deploy allowed ✓
   └  → No attestation or policy violation? → Deploy BLOCKED ✗
```

#### Step-by-step setup

```bash
PROJECT="avian-voice-433417-d5"
REGION="europe-west1"

# 1. Enable Binary Authorization API
gcloud services enable binaryauthorization.googleapis.com \
  --project=${PROJECT}

# 2. Create a Cloud KMS keyring and asymmetric signing key
gcloud kms keyrings create binauthz-keyring \
  --location=global \
  --project=${PROJECT}

gcloud kms keys create binauthz-signing-key \
  --keyring=binauthz-keyring \
  --location=global \
  --purpose=asymmetric-signing \
  --default-algorithm=ec-sign-p256-sha256 \
  --project=${PROJECT}

# 3. Create an attestor
gcloud container binauthz attestors create cloudrun-attestor \
  --attestation-authority-note=cloudrun-note \
  --attestation-authority-note-project=${PROJECT} \
  --project=${PROJECT}

# 4. Add the KMS key to the attestor
gcloud container binauthz attestors public-keys add \
  --attestor=cloudrun-attestor \
  --keyversion-project=${PROJECT} \
  --keyversion-location=global \
  --keyversion-keyring=binauthz-keyring \
  --keyversion-key=binauthz-signing-key \
  --keyversion=1 \
  --project=${PROJECT}

# 5. Create a Binary Authorization policy (require attestation)
cat > /tmp/binauthz-policy.yaml << 'EOF'
admissionWhitelistPatterns:
- namePattern: gcr.io/google_containers/*
- namePattern: gcr.io/google-containers/*
- namePattern: us-docker.pkg.dev/cloudrun/container/*  # allow GCP sample images
defaultAdmissionRule:
  evaluationMode: REQUIRE_ATTESTATION
  enforcementMode: ENFORCED_BLOCK_AND_AUDIT_LOG
  requireAttestationsBy:
  - projects/avian-voice-433417-d5/attestors/cloudrun-attestor
EOF

gcloud container binauthz policy import /tmp/binauthz-policy.yaml \
  --project=${PROJECT}

# 6. Enable Binary Authorization on Cloud Run service
gcloud run services update hello \
  --region=${REGION} \
  --binary-authorization=default \
  --project=${PROJECT}

# 7. Attest an image (do this in CI/CD after build + scan)
IMAGE_DIGEST="us-docker.pkg.dev/cloudrun/container/hello@sha256:<digest>"

gcloud container binauthz attestations sign-and-create \
  --artifact-url="${IMAGE_DIGEST}" \
  --attestor=cloudrun-attestor \
  --attestor-project=${PROJECT} \
  --keyversion-project=${PROJECT} \
  --keyversion-location=global \
  --keyversion-keyring=binauthz-keyring \
  --keyversion-key=binauthz-signing-key \
  --keyversion=1 \
  --project=${PROJECT}
```

#### Console UI
1. **Security → Binary Authorization** → Enable API
2. **Policy** tab → Edit policy → Default rule: `Require attestations`
3. Add attestor: `cloudrun-attestor`
4. Enforcement mode: `Enforced — block and audit log`
5. **Cloud Run** → `hello` → **Edit & Deploy** → **Security** tab → Enable Binary Authorization

#### Dry-run mode (recommended before enforcing)

```bash
# Test policy without blocking — logs violations to Cloud Audit Logs only
gcloud run services update hello \
  --region=${REGION} \
  --binary-authorization=default \
  --binary-authorization-breakglass-justification="testing policy" \
  --project=${PROJECT}
```

---

### 2.5 Service Account & Workload Identity

Cloud Run services run as a **service account**. By default this is the Compute Engine default SA (`PROJECT_NUMBER-compute@developer.gserviceaccount.com`) which has `Editor` role on the whole project — **a massive security risk**.

#### Best practice: dedicated minimal-privilege SA

```bash
PROJECT="avian-voice-433417-d5"

# 1. Create a dedicated service account for the Cloud Run service
gcloud iam service-accounts create cloudrun-hello-sa \
  --display-name="Cloud Run hello service account" \
  --project=${PROJECT}

# 2. Grant ONLY the permissions this service needs
# Example: read from a specific GCS bucket
gcloud storage buckets add-iam-policy-binding gs://my-bucket \
  --member="serviceAccount:cloudrun-hello-sa@${PROJECT}.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"

# Example: access Secret Manager secrets
gcloud secrets add-iam-policy-binding my-secret \
  --member="serviceAccount:cloudrun-hello-sa@${PROJECT}.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor" \
  --project=${PROJECT}

# 3. Deploy Cloud Run using the dedicated SA (not the default compute SA)
gcloud run deploy hello \
  --image=us-docker.pkg.dev/cloudrun/container/hello \
  --service-account=cloudrun-hello-sa@${PROJECT}.iam.gserviceaccount.com \
  --region=europe-west1 \
  --project=${PROJECT}

# 4. Verify which SA the service runs as
gcloud run services describe hello \
  --region=europe-west1 \
  --project=${PROJECT} \
  --format="value(spec.template.spec.serviceAccountName)"
```

#### What NOT to do

```bash
# ❌ BAD: using default compute SA — has Editor on entire project
# serviceAccountName: 815278883793-compute@developer.gserviceaccount.com

# ❌ BAD: granting Owner/Editor to the SA
# roles/owner, roles/editor

# ✅ GOOD: dedicated SA with only the roles it actually needs
# serviceAccountName: cloudrun-hello-sa@avian-voice-433417-d5.iam.gserviceaccount.com
# Only: roles/secretmanager.secretAccessor, roles/storage.objectViewer (if needed)
```

#### Console UI
1. **IAM & Admin → Service Accounts** → **Create Service Account**
2. Name: `cloudrun-hello-sa` → assign granular roles
3. **Cloud Run** → `hello` → **Edit & Deploy** → **Security** tab → **Service account** → select `cloudrun-hello-sa`

---

### 2.6 Secret Manager — No Env Var Secrets

**Never put secrets in environment variables.** They appear in Cloud Run revision configs, deployment logs, `gcloud` describe output, and are visible to anyone with `run.services.get` permission.

#### Secret Manager integration

```bash
PROJECT="avian-voice-433417-d5"
SA="cloudrun-hello-sa@${PROJECT}.iam.gserviceaccount.com"

# 1. Create a secret
echo -n "my-super-secret-db-password" | \
  gcloud secrets create db-password \
    --data-file=- \
    --project=${PROJECT}

# 2. Grant Cloud Run SA access to the secret
gcloud secrets add-iam-policy-binding db-password \
  --member="serviceAccount:${SA}" \
  --role="roles/secretmanager.secretAccessor" \
  --project=${PROJECT}

# 3a. Mount secret as an environment variable (value fetched at startup)
gcloud run services update hello \
  --region=europe-west1 \
  --set-secrets="DB_PASSWORD=db-password:latest" \
  --project=${PROJECT}

# 3b. Mount secret as a file (preferred — app reads /secrets/db-password)
gcloud run services update hello \
  --region=europe-west1 \
  --set-secrets="/secrets/db-password=db-password:latest" \
  --project=${PROJECT}

# Pin to a specific version (not latest) for production stability
gcloud run services update hello \
  --region=europe-west1 \
  --set-secrets="DB_PASSWORD=db-password:3" \
  --project=${PROJECT}

# Rotate a secret (add new version)
echo -n "new-password-v2" | \
  gcloud secrets versions add db-password \
    --data-file=- \
    --project=${PROJECT}
```

#### Why file mount over env var mount?

| Method | Risk |
|---|---|
| Plain env var (`--set-env-vars`) | Visible in all `describe` output, logs, `printenv` |
| Secret as env var (`--set-secrets=KEY=secret:ver`) | Value NOT in config, but accessible via `printenv` at runtime |
| Secret as file mount (`--set-secrets=/path=secret:ver`) | Not in env, not in `printenv`, harder to accidentally log |

#### Console UI
1. **Security → Secret Manager** → **Create secret** → paste value → Create
2. **IAM** tab on the secret → Add the Cloud Run SA with `Secret Manager Secret Accessor`
3. **Cloud Run** → `hello` → **Edit & Deploy** → **Variables & Secrets** tab
4. **Reference a secret** → choose secret, version, and mount as env var or volume

---

### 2.7 CMEK — Customer-Managed Encryption Keys

By default GCP encrypts Cloud Run data (container images, build artifacts) with Google-managed keys. With CMEK you control the key — you can revoke access instantly, which immediately breaks the service.

```bash
PROJECT="avian-voice-433417-d5"
REGION="europe-west1"
PROJECT_NUMBER=$(gcloud projects describe ${PROJECT} --format="value(projectNumber)")

# 1. Create a Cloud KMS keyring + key in the same region
gcloud kms keyrings create cloudrun-keyring \
  --location=${REGION} \
  --project=${PROJECT}

gcloud kms keys create cloudrun-cmek-key \
  --keyring=cloudrun-keyring \
  --location=${REGION} \
  --purpose=encryption \
  --project=${PROJECT}

# 2. Grant Cloud Run service agent permission to use the key
gcloud kms keys add-iam-policy-binding cloudrun-cmek-key \
  --keyring=cloudrun-keyring \
  --location=${REGION} \
  --member="serviceAccount:service-${PROJECT_NUMBER}@serverless-robot-prod.iam.gserviceaccount.com" \
  --role="roles/cloudkms.cryptoKeyEncrypterDecrypter" \
  --project=${PROJECT}

# 3. Deploy Cloud Run with CMEK
KEY_RESOURCE="projects/${PROJECT}/locations/${REGION}/keyRings/cloudrun-keyring/cryptoKeys/cloudrun-cmek-key"

gcloud run deploy hello \
  --image=us-docker.pkg.dev/cloudrun/container/hello \
  --region=${REGION} \
  --encryption-key=${KEY_RESOURCE} \
  --project=${PROJECT}
```

#### Revoke access (emergency kill switch)

```bash
# Disabling the key immediately prevents Cloud Run from decrypting its image
# The service will fail to start new instances
gcloud kms keys versions disable 1 \
  --key=cloudrun-cmek-key \
  --keyring=cloudrun-keyring \
  --location=${REGION} \
  --project=${PROJECT}

# Re-enable to restore
gcloud kms keys versions enable 1 \
  --key=cloudrun-cmek-key \
  --keyring=cloudrun-keyring \
  --location=${REGION} \
  --project=${PROJECT}
```

---

### 2.8 VPC Connectivity & Egress Control

By default Cloud Run has no outbound VPC access — it can only reach the internet. Use **Direct VPC Egress** (newer, lower latency) or **VPC connector** to reach private GCP resources.

#### Direct VPC Egress (recommended, 2023+)

```bash
PROJECT="avian-voice-433417-d5"
REGION="europe-west1"
NETWORK="default"
SUBNET="default"

# Deploy with Direct VPC egress — Cloud Run gets a private IP in your subnet
gcloud run deploy hello \
  --image=us-docker.pkg.dev/cloudrun/container/hello \
  --region=${REGION} \
  --network=${NETWORK} \
  --subnet=${SUBNET} \
  --vpc-egress=private-ranges-only \
  --project=${PROJECT}
  # private-ranges-only: only RFC1918 traffic goes through VPC, rest to internet
  # all-traffic: ALL egress through VPC (more secure, needs Cloud NAT for internet)
```

#### Egress settings

| `--vpc-egress` value | Behaviour | Use when |
|---|---|---|
| `private-ranges-only` | RFC1918 → VPC, public → internet directly | Reaching Cloud SQL, Memorystore, etc. |
| `all-traffic` | Everything through VPC → Cloud NAT for internet | Maximum control, compliance requirements |

#### Lock down egress with firewall rules

```bash
# Allow Cloud Run SA egress only to Cloud SQL (port 5432)
gcloud compute firewall-rules create allow-cloudrun-to-sql \
  --network=${NETWORK} \
  --direction=EGRESS \
  --action=ALLOW \
  --destination-ranges=10.x.x.x/32 \
  --rules=tcp:5432 \
  --target-service-accounts=cloudrun-hello-sa@${PROJECT}.iam.gserviceaccount.com \
  --project=${PROJECT}

# Deny all other egress from Cloud Run
gcloud compute firewall-rules create deny-cloudrun-egress-all \
  --network=${NETWORK} \
  --direction=EGRESS \
  --action=DENY \
  --destination-ranges=0.0.0.0/0 \
  --priority=65534 \
  --target-service-accounts=cloudrun-hello-sa@${PROJECT}.iam.gserviceaccount.com \
  --project=${PROJECT}
```

---

### 2.9 Container Security — Runtime Hardening

Cloud Run is serverless but the container runtime matters. These settings reduce the blast radius if your app is compromised.

#### Dockerfile best practices

```dockerfile
# ✅ Use a minimal base image — no shell, no package manager, no attack surface
FROM gcr.io/distroless/base-debian12

# ✅ Run as non-root user
USER nonroot:nonroot

# ✅ Copy only built artifacts (multi-stage build)
FROM golang:1.22 AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go build -o server .

FROM gcr.io/distroless/static-debian12
COPY --from=builder /app/server /server
USER nonroot:nonroot
ENTRYPOINT ["/server"]
```

#### gcloud hardening flags

```bash
PROJECT="avian-voice-433417-d5"
REGION="europe-west1"

# Set startup/liveness probes (fail fast, don't expose half-started instances)
gcloud run services update hello \
  --region=${REGION} \
  --project=${PROJECT} \
  --min-instances=0 \
  --max-instances=10 \
  --concurrency=80 \
  --timeout=60 \
  --cpu-throttling  # CPU throttled when not handling requests (default, saves cost)

# Set CPU and memory limits (prevent resource exhaustion attacks)
gcloud run services update hello \
  --region=${REGION} \
  --project=${PROJECT} \
  --cpu=1 \
  --memory=512Mi

# Disable default credentials exposure — only allow access via explicit SA
# (already handled by dedicated SA in 2.5)
```

#### Artifact Registry vulnerability scanning

```bash
PROJECT="avian-voice-433417-d5"

# Enable Container Analysis / Artifact Analysis API
gcloud services enable containeranalysis.googleapis.com \
  --project=${PROJECT}

# Enable continuous vulnerability scanning on a repository
gcloud artifacts repositories update my-repo \
  --project=${PROJECT} \
  --location=europe-west1 \
  --format=docker \
  --enable-vulnerability-scanning

# List vulnerabilities for an image
gcloud artifacts docker images list-vulnerabilities \
  us-docker.pkg.dev/cloudrun/container/hello \
  --project=${PROJECT} \
  --format="table(vulnerability.packageIssue[0].affectedPackage,vulnerability.severity,vulnerability.cvssScore)"

# In CI/CD: fail pipeline if CRITICAL vulns exist
CRITICAL=$(gcloud artifacts docker images list-vulnerabilities \
  us-docker.pkg.dev/cloudrun/container/hello \
  --project=${PROJECT} \
  --format="value(vulnerability.severity)" | grep -c "CRITICAL" || true)

if [[ "${CRITICAL}" -gt 0 ]]; then
  echo "BLOCKED: ${CRITICAL} CRITICAL vulnerabilities found"
  exit 1
fi
```

#### Console UI
1. **Artifact Registry** → click your repository → click an image → **Vulnerabilities** tab
2. Filter by severity: CRITICAL, HIGH
3. See CVE IDs, affected packages, fix versions

---

### 2.10 Audit Logging & SIEM Integration

Every Cloud Run action generates audit logs. Configure them to catch unauthorized deploys, IAM changes, and runtime anomalies.

#### Enable Data Access audit logs (not on by default)

```bash
PROJECT="avian-voice-433417-d5"

# Enable audit logs for Cloud Run data access events
gcloud projects get-iam-policy ${PROJECT} --format=json > /tmp/policy.json

# Add audit log config to the policy JSON, then:
cat >> /tmp/audit-config.yaml << 'EOF'
auditConfigs:
- auditLogConfigs:
  - logType: ADMIN_READ
  - logType: DATA_READ
  - logType: DATA_WRITE
  service: run.googleapis.com
EOF

gcloud projects set-iam-policy ${PROJECT} /tmp/policy.json
```

#### Key log queries (Cloud Logging)

```bash
# All Cloud Run service deployments (who deployed what, when)
gcloud logging read \
  'resource.type="cloud_run_revision" protoPayload.methodName="google.cloud.run.v1.Services.ReplaceService"' \
  --project=${PROJECT} \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.resourceName)"

# Failed unauthorized access attempts
gcloud logging read \
  'resource.type="cloud_run_revision" httpRequest.status=403' \
  --project=${PROJECT} \
  --limit=50

# Cloud Armor blocked requests
gcloud logging read \
  'resource.type="http_load_balancer" jsonPayload.enforcedSecurityPolicy.outcome="DENY"' \
  --project=${PROJECT} \
  --format="table(timestamp,jsonPayload.enforcedSecurityPolicy.name,httpRequest.remoteIp,httpRequest.requestUrl)"

# IAM policy changes on Cloud Run
gcloud logging read \
  'protoPayload.serviceName="run.googleapis.com" protoPayload.methodName:"SetIamPolicy"' \
  --project=${PROJECT}
```

#### Set up alerting for unauthorized deploy attempts

```bash
# Create alert: notify if anyone other than approved SA deploys Cloud Run
gcloud alpha monitoring policies create \
  --notification-channels="" \
  --display-name="Cloud Run Unauthorized Deploy" \
  --condition-display-name="Unauthorized deploy detected" \
  --condition-filter='resource.type="cloud_run_revision" AND protoPayload.authenticationInfo.principalEmail!="cloudrun-cicd-sa@avian-voice-433417-d5.iam.gserviceaccount.com"' \
  --project=${PROJECT}
```

---

## 3. Load Balancer Security Layers

```
Forwarding Rule (8.232.5.119)
   │
   ├── HTTPS :443  ← Google-managed TLS cert (auto-renewed, TLS 1.2/1.3 only)
   │                  [docs/03-https-tls.md]
   │
   ├── HTTP  :80   ← 301 redirect to HTTPS
   │                  [docs/04-https-redirect.md]
   │
   ▼
Backend Service: ext-cloudrun-backend
   │
   ├── ✅ Cloud Armor policy: cloudrun-armor-policy
   │     ├── OWASP SQLi   → deny-403 (priority 1000)
   │     ├── OWASP XSS    → deny-403 (priority 1001)
   │     ├── OWASP LFI    → deny-403 (priority 1002)
   │     ├── OWASP RCE    → deny-403 (priority 1003)
   │     ├── Rate limit   → deny-429 @ 100 req/min/IP (priority 9000)
   │     └── Adaptive Protection (ML DDoS) → ON
   │     [docs/02-cloud-armor.md]
   │
   └── ✅ Security response headers
         ├── Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
         ├── X-Frame-Options: DENY
         ├── X-Content-Type-Options: nosniff
         ├── Referrer-Policy: strict-origin-when-cross-origin
         └── Permissions-Policy: geolocation=(), microphone=(), camera=()
         [docs/05-security-headers.md]
```

| Layer | Resource | Status |
|---|---|---|
| Cloud Armor WAF | `cloudrun-armor-policy` → `ext-cloudrun-backend` | ✅ Live |
| TLS / HTTPS | `cloudrun-ssl-cert` → `cloudrun.devsecopswithanshu.com` | ⏳ PROVISIONING — add DNS A record → 8.232.5.119 |
| HTTP redirect | `ext-cloudrun-http-redirect` URL map, port 80 → 301 | ✅ Live |
| Security headers | `ext-cloudrun-backend` custom response headers | ✅ Live |
| IAP | OAuth2 identity gate | Configure if needed — `docs/06-cloud-run-iam.md` |

---

## 4. Security Status Dashboard

### Cloud Run `hello` — avian-voice-433417-d5

| Security Control | Status | Notes |
|---|---|---|
| Ingress = `internal-and-cloud-load-balancing` | ✅ Live | Direct `*.run.app` URL → 403 from internet |
| `allUsers` invoker | ✅ Correct | Required for LB/NEG forwarding — security via ingress, not IAM alone |
| Cloud Armor WAF | ✅ Live | OWASP SQLi/XSS/LFI/RCE rules + rate limit active |
| HTTPS / TLS | ✅ Live | `cloudrun-ssl-cert` ACTIVE, `cloudrun.devsecopswithanshu.com` |
| HTTP → HTTPS redirect | ✅ Live | Port 80 → 301 → HTTPS |
| Security response headers | ✅ Live | HSTS, X-Frame-Options, nosniff, Referrer, Permissions-Policy |
| Dedicated service account | ⚠️ Next step | Still on default compute SA — migrate before prod |
| Secrets via Secret Manager | ⚠️ Next step | Add before handling any sensitive data |
| Binary Authorization | ⚠️ Next step | Set up before prod — `docs/06-cloud-run-iam.md` |
| CMEK encryption key | ⚠️ Next step | Google-managed key is fine for dev |
| VPC egress control | ⚠️ Next step | Add Direct VPC Egress if service needs private resources |
| Container vuln scanning | ⚠️ Next step | Enable on Artifact Registry |
| Audit logging (Data Access) | ⚠️ Next step | Enable DATA_READ/DATA_WRITE logs |
| IAP | Optional | Add for human user access with Google identity |

---

## 5. Docs Index

| File | Covers |
|---|---|
| [docs/00-prerequisites.md](docs/00-prerequisites.md) | **Start here** — gcloud install, auth, APIs, project variables, common errors |
| [docs/01-architecture.md](docs/01-architecture.md) | Full component architecture, network flows, GCP resource map |
| [docs/02-cloud-armor.md](docs/02-cloud-armor.md) | Cloud Armor WAF deep dive — all rule types, Adaptive Protection, rate limiting |
| [docs/03-https-tls.md](docs/03-https-tls.md) | HTTPS setup, Google-managed cert, TLS 1.3, SSL policy |
| [docs/04-https-redirect.md](docs/04-https-redirect.md) | HTTP → HTTPS redirect URL map (301) |
| [docs/05-security-headers.md](docs/05-security-headers.md) | Browser security headers — HSTS, CSP, X-Frame, nosniff |
| [docs/06-cloud-run-iam.md](docs/06-cloud-run-iam.md) | IAM, IAP, service accounts, ingress — full reference |
| [docs/07-network-security.md](docs/07-network-security.md) | Firewall rules, VPC flow logs, Secret Manager, VPC Service Controls |
| [docs/08-monitoring-logging.md](docs/08-monitoring-logging.md) | Cloud Armor logs, Cloud Run logs, alerting policies, SCC |

---

## Project Details

| Key | Value |
|---|---|
| GCP Project | `avian-voice-433417-d5` |
| Cloud Run Service | `hello` |
| Region | `europe-west1` |
| External LB IP | `8.232.5.119` |
| Cloud Run URL (private) | `https://hello-815278883793.europe-west1.run.app` |
| Cloud Armor Policy | `cloudrun-armor-policy` |
| Backend Service | `ext-cloudrun-backend` |

