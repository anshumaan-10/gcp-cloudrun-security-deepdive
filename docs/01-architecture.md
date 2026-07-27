# 01 — Architecture: How Private Cloud Run + External LB Works

## The Problem This Solves

By default, a Cloud Run service gets a public HTTPS URL (`*.run.app`) that **anyone on the internet can hit directly**. Even if you add authentication, the service is exposed. For production workloads you want:

- **No direct internet access** to Cloud Run
- **All traffic funneled** through a controlled entry point (Load Balancer)
- **One place** to apply WAF rules, rate limiting, TLS policies, DDoS protection

This architecture achieves exactly that.

---

## Full Component Map

### 1. Cloud Run Service (`hello`)

```
Region        : europe-west1
Image         : us-docker.pkg.dev/cloudrun/container/hello
Port          : 8080
Ingress mode  : internal-and-cloud-load-balancing   ← KEY SETTING
Direct URL    : https://hello-815278883793.europe-west1.run.app (blocked from internet)
```

**Ingress mode explained:**

| Mode | What it means |
|---|---|
| `all` | Anyone on internet can call `*.run.app` directly — **dangerous** |
| `internal` | Only VPC-internal traffic allowed (no LB) |
| `internal-and-cloud-load-balancing` | VPC-internal + traffic from GCP Load Balancers — **this is what we use** |

Setting `internal-and-cloud-load-balancing` means the `*.run.app` URL returns `403 Forbidden` for any request NOT coming through a GCP load balancer. Even if someone discovers the URL, they cannot reach the service.

**How to verify:**
```bash
# This returns 403 — internet is blocked
curl -I https://hello-815278883793.europe-west1.run.app/

# Expected response:
# HTTP/2 403
# content-type: text/plain; charset=utf-8
# x-content-type-options: nosniff
```

**How to set it (gcloud):**
```bash
gcloud run services update hello \
  --ingress=internal-and-cloud-load-balancing \
  --region=europe-west1 \
  --project=avian-voice-433417-d5
```

**How to set it (GCP Console):**
1. Go to **Cloud Run** → click service `hello`
2. Click **Edit & Deploy new revision** (top right)
3. Scroll to **Networking** tab
4. Under **Ingress control** → select **Internal and Cloud Load Balancing**
5. Click **Deploy**

---

### 2. Serverless Network Endpoint Group (`ext-cloudrun-neg`)

```
Type   : SERVERLESS
Region : europe-west1
Target : Cloud Run service → hello
```

A Serverless NEG is the **bridge** between the load balancer and Cloud Run. It is NOT a VM or a static endpoint — it's a logical pointer that says *"route traffic to this Cloud Run service."*

Key properties:
- No IP address needed
- No port needed
- GCP automatically routes to the correct Cloud Run revision
- Traffic enters Cloud Run as if coming from an authorized GCP system (bypasses the `internal-and-cloud-load-balancing` ingress restriction)

**How to create it:**
```bash
gcloud compute network-endpoint-groups create ext-cloudrun-neg \
  --region=europe-west1 \
  --network-endpoint-type=serverless \
  --cloud-run-service=hello \
  --project=avian-voice-433417-d5
```

**How to create it (GCP Console):**
1. Go to **Compute Engine → Network endpoint groups** → [Console link](https://console.cloud.google.com/compute/networkendpointgroups/list?project=avian-voice-433417-d5)
2. Click **Create network endpoint group**
3. Name: `ext-cloudrun-neg`
4. Network endpoint group type: **Serverless network endpoint group**
5. Region: `europe-west1`
6. Serverless: **Cloud Run** → Select service: `hello`
7. Click **Create**

---

### 3. Backend Service (`ext-cloudrun-backend`)

```
Scheme   : EXTERNAL_MANAGED
Protocol : HTTP   (LB → NEG, but NEG→Cloud Run is always HTTPS internally)
Region   : global
```

The backend service is the **policy attachment point** — this is where you attach:
- Cloud Armor security policy
- Custom response headers
- CDN config
- Connection draining settings

The protocol `HTTP` here means the load balancer communicates with the NEG over HTTP, but **GCP internally upgrades the connection to HTTPS** when it reaches Cloud Run. You never have plaintext leaving GCP's internal network.

**How to create it:**
```bash
# Create backend service
gcloud compute backend-services create ext-cloudrun-backend \
  --load-balancing-scheme=EXTERNAL_MANAGED \
  --protocol=HTTP \
  --global \
  --project=avian-voice-433417-d5

# Attach the NEG
gcloud compute backend-services add-backend ext-cloudrun-backend \
  --network-endpoint-group=ext-cloudrun-neg \
  --network-endpoint-group-region=europe-west1 \
  --global \
  --project=avian-voice-433417-d5
```

**How to create it (GCP Console):**
1. Go to **Network Services → Load Balancing → Backend services** → [Console link](https://console.cloud.google.com/net-services/loadbalancing/backends/list?project=avian-voice-433417-d5)
2. Click **Create backend service**
3. Name: `ext-cloudrun-backend`
4. Backend type: **Serverless network endpoint group**
5. Protocol: **HTTP**
6. Load balancing scheme: **External managed**
7. Click **Add backend** → select `ext-cloudrun-neg`
8. Click **Create**

---

### 4. URL Map (`ext-cloudrun-urlmap`)

The URL map is the **routing brain** of the load balancer. It decides:
- Which backend service handles which path
- How to redirect specific paths
- Path-based routing rules (e.g., `/api/*` → backend A, `/static/*` → bucket B)

In our setup, all traffic goes to one backend, so the URL map is simple:

```
/* → ext-cloudrun-backend (default)
```

**More advanced example** (not currently configured, for reference):
```bash
# Route /api/* to Cloud Run, /static/* to Cloud Storage bucket
gcloud compute url-maps import ext-cloudrun-urlmap \
  --global --project=avian-voice-433417-d5 \
  --source /dev/stdin << 'EOF'
name: ext-cloudrun-urlmap
defaultService: https://www.googleapis.com/.../backendServices/ext-cloudrun-backend
hostRules:
- hosts: ["*"]
  pathMatcher: allpaths
pathMatchers:
- name: allpaths
  defaultService: https://www.googleapis.com/.../backendServices/ext-cloudrun-backend
  pathRules:
  - paths: ["/api/*"]
    service: https://www.googleapis.com/.../backendServices/ext-cloudrun-backend
EOF
```

---

### 5. Target HTTP/HTTPS Proxy

The proxy sits between the forwarding rule and the URL map:
- **Target HTTP Proxy** — handles port 80 requests
- **Target HTTPS Proxy** — handles port 443, performs **TLS termination** (decrypts HTTPS)

TLS termination at the proxy means:
- Traffic from the internet to GCP edge is encrypted (HTTPS)
- Traffic from the GCP edge to Cloud Run is re-encrypted internally
- Your Cloud Run code never handles TLS certificates

---

### 6. Forwarding Rule (`ext-cloudrun-lb`)

```
External IP : 8.232.5.119
Port        : 80  (currently — step 3 adds :443)
Scheme      : EXTERNAL_MANAGED
```

The forwarding rule is the **entry point** — it's the public IP and port that receives internet traffic and hands it to the proxy chain.

---

## Traffic Flow — Step by Step

```
1. User browser: GET http://8.232.5.119/hello
                 ↓
2. GCP edge (Forwarding Rule ext-cloudrun-lb :80)
   Receives the TCP connection, passes to Target HTTP Proxy
                 ↓
3. Target HTTP Proxy ext-cloudrun-http-proxy
   [After step 4] Returns HTTP 301 → https://your-domain.com/hello
   [Before step 4] Passes to URL map
                 ↓
4. URL Map ext-cloudrun-urlmap
   Path "/" matches default → forward to ext-cloudrun-backend
                 ↓
5. Backend Service ext-cloudrun-backend
   ✅ Cloud Armor policy evaluated (WAF rules, rate limit)
   ✅ Custom response headers queued (HSTS, X-Frame, etc.)
   Routes to Serverless NEG
                 ↓
6. Serverless NEG ext-cloudrun-neg
   GCP internal routing to Cloud Run service "hello"
   (bypasses ingress restriction — this is authorized GCP LB traffic)
                 ↓
7. Cloud Run service: hello
   ✅ IAM check: is this an authorized caller?
   (Serverless NEG calls are implicitly authorized)
   Executes request, returns response
                 ↓
8. Response travels back up the chain
   Backend Service attaches security headers
   Proxy re-encrypts to HTTPS (after step 3)
   User receives: 200 OK with security headers
```

---

## Why `EXTERNAL_MANAGED` vs `EXTERNAL` ?

| Scheme | Proxy type | Features |
|---|---|---|
| `EXTERNAL` (classic) | Envoy-based (older) | Basic LB, no Cloud Armor on serverless NEG |
| `EXTERNAL_MANAGED` (modern) | Advanced traffic management | Cloud Armor, URL rewrites, header manipulation, gRPC, HTTP/2 |

**Always use `EXTERNAL_MANAGED`** for new Cloud Run setups. Classic LB does NOT support Cloud Armor with serverless NEGs.

---

## Reserved IP Address

```bash
# The IP 8.232.5.119 is reserved as ext-cloudrun-ip
gcloud compute addresses describe ext-cloudrun-ip \
  --global --project=avian-voice-433417-d5

# If you need to create a new reserved IP:
gcloud compute addresses create ext-cloudrun-ip \
  --network-tier=PREMIUM \
  --ip-version=IPV4 \
  --global \
  --project=avian-voice-433417-d5
```

Reserving the IP ensures it doesn't change if you recreate the load balancer. Your DNS A record (`YOUR_DOMAIN → 8.232.5.119`) stays stable.
