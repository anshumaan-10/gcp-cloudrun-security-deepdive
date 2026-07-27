# 06 — Cloud Run IAM: Private Access, Service Accounts & IAP

> **Status:** ✅ LIVE  
> - `allUsers` invoker removed  
> - Compute SA `815278883793-compute@developer.gserviceaccount.com` has `roles/run.invoker`  
> - Admin `admin@devsecopswithanshu.com` has `roles/run.invoker`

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

### The `allUsers` Problem

When you create a Cloud Run service with `--allow-unauthenticated`, GCP adds this IAM binding:

```yaml
bindings:
- members:
  - allUsers       # ← This means "everyone, authenticated or not"
  role: roles/run.invoker
```

This allows **any** caller — no auth token required. Even with ingress control, you want this removed.

**Current IAM policy on `hello`:**
```yaml
bindings:
- members:
  - serviceAccount:815278883793-compute@developer.gserviceaccount.com
  - user:admin@devsecopswithanshu.com
  role: roles/run.invoker
```

`allUsers` is NOT present — the service requires authentication.

---

### How to Remove `allUsers` (Already Done)

```bash
gcloud run services remove-iam-policy-binding hello \
  --region=europe-west1 \
  --member="allUsers" \
  --role="roles/run.invoker" \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Go to **Cloud Run** → click `hello` → **Security** tab
2. Under **Authentication** → uncheck **Allow unauthenticated invocations**
3. OR: Go to **Permissions** tab → find `allUsers` → click delete (trash icon)

---

### How Authentication Works for Serverless NEGs

When the load balancer's Serverless NEG calls Cloud Run, it uses **Google's internal service identity**. This is a system-managed service account that GCP automatically grants `roles/run.invoker` to when you create a Serverless NEG.

You do NOT need to manually manage this. The LB→Cloud Run call is always authenticated by GCP internally, regardless of your IAM policy.

**However**, you should explicitly grant the Compute default SA to be safe:

```bash
gcloud run services add-iam-policy-binding hello \
  --region=europe-west1 \
  --member="serviceAccount:815278883793-compute@developer.gserviceaccount.com" \
  --role="roles/run.invoker" \
  --project=avian-voice-433417-d5
```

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
