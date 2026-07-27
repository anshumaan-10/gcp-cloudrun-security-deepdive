# 06 — Cloud Run IAM: Private Access, Service Accounts & IAP

> **Status:** ✅ LIVE
> - Ingress = `internal-and-cloud-load-balancing` — direct `*.run.app` URL blocked from internet
> - `allUsers` invoker granted — required for LB/NEG to forward traffic (see explanation below)
> - Compute SA + admin user also have `roles/run.invoker`
> - Security enforced by **ingress + Cloud Armor**, not IAM alone

---

## ⚠️ Critical Concept: The Two-Layer Security Model

This is the **most misunderstood part** of Cloud Run security. People assume removing `allUsers` from the invoker binding is what makes a service secure. It's not that simple.

Cloud Run has two completely independent access controls:

```
Layer 1: INGRESS (Network gate)
   Controls: Which network paths can reach the service?
   Set on  : The Cloud Run service itself
   Values  : all | internal | internal-and-cloud-load-balancing

Layer 2: IAM (Identity gate)
   Controls: Which identities can invoke the service?
   Set on  : IAM policy binding on the service
   Values  : allUsers | specific SA | specific user | group
```

### The correct IAM pattern depends on your use case:

| Use Case | Ingress setting | IAM `allUsers` | Why |
|---|---|---|---|
| **Public service via LB** (this setup) | `internal-and-cloud-load-balancing` | ✅ **Grant it** | LB/NEG forwards traffic unauthenticated. Ingress IS the security gate. |
| **Private API, machine-to-machine only** | `internal` | ❌ Remove it | Only specific SAs should call. No LB involved. |
| **Fully public service** | `all` | ✅ Grant it | Intentionally public, no auth. |
| **Internal service + IAP for humans** | `internal-and-cloud-load-balancing` | ❌ Remove it | IAP handles auth and adds signed JWT. |

### Why `allUsers` is correct for this LB-fronted setup:

When the load balancer's Serverless NEG calls Cloud Run, it does **not** attach an authentication token. It forwards the request as-is. If `allUsers` is not granted, the LB gets a `403 Forbidden` — which is what happened when we tried removing it.

The security in this architecture comes from:
1. **Ingress** — direct `*.run.app` URL returns 403 to the internet
2. **Cloud Armor** — WAF, rate limiting, DDoS protection at the LB edge
3. **TLS** — HTTPS only, HTTP redirects to HTTPS

Removing `allUsers` only makes sense when using **IAP** (which adds an auth token before forwarding) or when the service is purely internal (machine-to-machine with explicit SA bindings).

---

## Two Separate Access Control Layers

Cloud Run has **two independent layers** for access control. Both must be correct:

```
Layer 1: Ingress Control (NETWORK LEVEL)
   "Which network sources can reach the service?"
   → internal-and-cloud-load-balancing (set on the service)

Layer 2: IAM / Authentication (IDENTITY LEVEL)  
   "Does the caller have permission to invoke the service?"
   → roles/run.invoker (set via IAM policy binding)
```

A request must pass **both layers** to reach your service. Even if network ingress allows it, IAM can still reject it.

---

## Layer 1: Ingress Control Deep Dive

### The Three Ingress Modes

```bash
# Check current ingress mode
gcloud run services describe hello \
  --region=europe-west1 \
  --project=avian-voice-433417-d5 \
  --format="value(metadata.annotations['run.googleapis.com/ingress'])"
# Output: internal-and-cloud-load-balancing
```

**Mode comparison:**

| Mode | Who can call `*.run.app` directly | Who can call via LB |
|---|---|---|
| `all` | **Everyone on internet** | Everyone |
| `internal` | Only VPC-internal callers | No (LB is not VPC-internal) |
| `internal-and-cloud-load-balancing` | **Nobody from internet** | Yes, via GCP LB |

**`internal-and-cloud-load-balancing` in detail:**

The service's `*.run.app` URL returns `403` for any request that does NOT originate from:
1. Resources in the **same VPC** (VMs, GKE pods, Cloud Functions, other Cloud Run services in the same project)
2. Traffic from a **GCP load balancer** with a Serverless NEG pointing to this service

This means:
- Direct `curl https://hello-815278883793.europe-west1.run.app/` from your laptop → **403**
- A VM in the `default` VPC calling the URL → **200** (if IAM also allows)
- The `ext-cloudrun-lb` via Serverless NEG → **200** (if IAM also allows)

**How to update ingress mode:**
```bash
# Set to internal-and-cloud-load-balancing (production recommended)
gcloud run services update hello \
  --ingress=internal-and-cloud-load-balancing \
  --region=europe-west1 \
  --project=avian-voice-433417-d5

# Set to all (development only — makes service public)
gcloud run services update hello \
  --ingress=all \
  --region=europe-west1 \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Go to **Cloud Run** → click `hello` → **Edit & Deploy new revision**
2. Click **Networking** tab
3. **Ingress control** → select **Internal and Cloud Load Balancing**
4. Click **Deploy** (creates a new revision — existing traffic is unaffected until revision is ready)

---

## Layer 2: IAM Authentication Deep Dive

### Understanding `allUsers` — When to Grant, When to Remove

When you create a Cloud Run service with `--allow-unauthenticated`, GCP adds:

```yaml
bindings:
- members:
  - allUsers       # ← "everyone, no auth token required"
  role: roles/run.invoker
```

**For this setup (LB-fronted public service): keep `allUsers`.**

The Serverless NEG on the load balancer does not attach auth tokens. If you remove `allUsers`, the LB gets `403 Forbidden` and nothing reaches Cloud Run. The network security is enforced by `ingress=internal-and-cloud-load-balancing`, not by IAM.

**Current IAM policy on `hello`:**
```yaml
bindings:
- members:
  - allUsers                                               # LB can call through
  - serviceAccount:815278883793-compute@developer.gserviceaccount.com
  - user:admin@devsecopswithanshu.com
  role: roles/run.invoker
```

**When SHOULD you remove `allUsers`?**
- When using **IAP** — IAP adds authentication headers before forwarding, so explicit identities work
- When the service is **internal only** — only specific SAs should call it, no browser traffic
- When using **service-to-service auth** — callers always attach ID tokens

---

### How to Manage IAM Bindings

```bash
PROJECT="avian-voice-433417-d5"
REGION="europe-west1"
SERVICE="hello"

# View current IAM policy
gcloud run services get-iam-policy ${SERVICE} \
  --region=${REGION} \
  --project=${PROJECT}

# Grant allUsers (required for LB/NEG traffic — this setup)
gcloud run services add-iam-policy-binding ${SERVICE} \
  --region=${REGION} \
  --member="allUsers" \
  --role="roles/run.invoker" \
  --project=${PROJECT}

# Remove allUsers (only if using IAP or purely internal)
gcloud run services remove-iam-policy-binding ${SERVICE} \
  --region=${REGION} \
  --member="allUsers" \
  --role="roles/run.invoker" \
  --project=${PROJECT}

# Grant a specific service account (machine-to-machine)
gcloud run services add-iam-policy-binding ${SERVICE} \
  --region=${REGION} \
  --member="serviceAccount:my-sa@${PROJECT}.iam.gserviceaccount.com" \
  --role="roles/run.invoker" \
  --project=${PROJECT}

# Grant a specific user
gcloud run services add-iam-policy-binding ${SERVICE} \
  --region=${REGION} \
  --member="user:you@yourdomain.com" \
  --role="roles/run.invoker" \
  --project=${PROJECT}
```

**GCP Console:**
1. Go to **Cloud Run** → click `hello` → **Security** tab (or **Permissions** tab)
2. To allow unauthenticated: check **Allow unauthenticated invocations**
3. To add specific principals: **Permissions** tab → **Add principal** → enter email → role: `Cloud Run Invoker`
4. To remove: click the trash icon next to the binding

---

### Calling Cloud Run with Authentication (Machine-to-Machine)

When another service (a VM, Cloud Function, another Cloud Run service) needs to call `hello` directly (bypassing the LB):

```bash
# Method 1: Identity token (for Cloud Run)
TOKEN=$(gcloud auth print-identity-token)
curl -H "Authorization: Bearer ${TOKEN}" \
  https://hello-815278883793.europe-west1.run.app/

# Method 2: From inside a VM with a service account
# The VM's SA must have roles/run.invoker on the Cloud Run service
TOKEN=$(curl -s -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/identity?audience=https://hello-815278883793.europe-west1.run.app")
curl -H "Authorization: Bearer ${TOKEN}" \
  https://hello-815278883793.europe-west1.run.app/

# Method 3: From another Cloud Run service
import google.auth.transport.requests
import google.oauth2.id_token

def call_private_service(url: str) -> str:
    auth_req = google.auth.transport.requests.Request()
    id_token = google.oauth2.id_token.fetch_id_token(auth_req, url)
    import requests
    response = requests.get(url, headers={"Authorization": f"Bearer {id_token}"})
    return response.text
```

---

## Identity-Aware Proxy (IAP) — Adding a Human Auth Layer

IAP adds **OAuth2 authentication** in front of your Cloud Run service via the load balancer. Users must sign in with a Google account (or Workspace account) before they can access the service.

### What IAP Does

```
User browser
      │
      ▼
Forwarding Rule (8.232.5.119:443)
      │
      ▼
Target HTTPS Proxy
      │
      ▼
Backend Service ext-cloudrun-backend
      │
      ▼  ← IAP intercepts HERE (before reaching Cloud Run)
   Is user authenticated?
   ├── NO  → redirect to Google login page
   └── YES → does user have roles/iap.httpsResourceAccessor?
             ├── NO  → 403 Access Denied
             └── YES → forward request to Cloud Run
```

### Step 1 — Create OAuth2 Client Credentials

IAP requires an OAuth2 client to perform the login flow.

**GCP Console:**
1. Go to **APIs & Services → Credentials** → [Console link](https://console.cloud.google.com/apis/credentials?project=avian-voice-433417-d5)
2. Click **Create credentials → OAuth client ID**
3. Application type: **Web application**
4. Name: `cloudrun-iap-client`
5. Authorized redirect URIs → click **Add URI**:
   ```
   https://iap.googleapis.com/v1/oauth/clientIds/CLIENT_ID:handleRedirect
   ```
   (You'll add the real CLIENT_ID after creation — edit the entry once you have it)
6. Click **Create**
7. Note the **Client ID** and **Client Secret**

### Step 2 — Enable IAP on the Backend

```bash
gcloud compute backend-services update ext-cloudrun-backend \
  --global \
  --iap=enabled,oauth2-client-id=YOUR_CLIENT_ID,oauth2-client-secret=YOUR_CLIENT_SECRET \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Go to **Security → Identity-Aware Proxy** → [Console link](https://console.cloud.google.com/security/iap?project=avian-voice-433417-d5)
2. Toggle `ext-cloudrun-backend` → ON
3. Select OAuth client created above
4. Click **Enable**

### Step 3 — Grant Access to Users

```bash
# Grant a specific user
gcloud projects add-iam-policy-binding avian-voice-433417-d5 \
  --member="user:admin@devsecopswithanshu.com" \
  --role="roles/iap.httpsResourceAccessor"

# Grant an entire Google group
gcloud projects add-iam-policy-binding avian-voice-433417-d5 \
  --member="group:engineering@devsecopswithanshu.com" \
  --role="roles/iap.httpsResourceAccessor"

# Grant all users in a Workspace domain
gcloud projects add-iam-policy-binding avian-voice-433417-d5 \
  --member="domain:devsecopswithanshu.com" \
  --role="roles/iap.httpsResourceAccessor"
```

### Step 4 — Verify IAP Headers in Cloud Run

Once IAP is enabled, it forwards **signed JWT assertions** in the `X-Goog-IAP-JWT-Assertion` header. Your Cloud Run app can extract the user's identity:

```python
# Python — validate IAP JWT in Cloud Run
import flask
from google.auth.transport import requests as google_requests
from google.oauth2 import id_token

app = flask.Flask(__name__)

@app.route('/')
def index():
    iap_jwt = flask.request.headers.get('X-Goog-IAP-JWT-Assertion')
    if iap_jwt:
        try:
            decoded = id_token.verify_token(
                iap_jwt,
                google_requests.Request(),
                audience=f"/projects/PROJECT_NUMBER/global/backendServices/BACKEND_ID"
            )
            user_email = decoded.get('email', 'unknown')
            return f"Hello, {user_email}!"
        except Exception as e:
            return f"Invalid IAP token: {e}", 401
    return "No IAP header", 401
```

---

## Principle of Least Privilege — Service Account Best Practices

The Cloud Run service currently runs as the **default compute service account** (`815278883793-compute@developer.gserviceaccount.com`). This account has the `Editor` role on the project by default — far too permissive.

**Recommended: create a dedicated SA with minimal permissions:**

```bash
# Create dedicated service account for Cloud Run
gcloud iam service-accounts create cloudrun-hello-sa \
  --display-name="Cloud Run hello service SA" \
  --project=avian-voice-433417-d5

# Grant only what the service actually needs (example: read from Cloud Storage)
gcloud projects add-iam-policy-binding avian-voice-433417-d5 \
  --member="serviceAccount:cloudrun-hello-sa@avian-voice-433417-d5.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"

# Update Cloud Run to use the dedicated SA
gcloud run services update hello \
  --service-account=cloudrun-hello-sa@avian-voice-433417-d5.iam.gserviceaccount.com \
  --region=europe-west1 \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Go to **Cloud Run** → click `hello` → **Edit & Deploy new revision**
2. Click **Security** tab
3. **Service account** → select `cloudrun-hello-sa`
4. Click **Deploy**

---

## View All IAM Bindings on the Cloud Run Service

```bash
gcloud run services get-iam-policy hello \
  --region=europe-west1 \
  --project=avian-voice-433417-d5

# Expected output (current state):
# bindings:
# - members:
#   - serviceAccount:815278883793-compute@developer.gserviceaccount.com
#   - user:admin@devsecopswithanshu.com
#   role: roles/run.invoker
```
