# 04 — HTTP → HTTPS Redirect

> **Status:** ✅ Live — `ext-cloudrun-http-redirect` URL map active. Port 80 → 301 → HTTPS.

---

## Why You Need This

Once HTTPS is live, you still have port 80 open and serving HTTP. If users visit `http://cloudrun.devsecopswithanshu.com/`, they get the **unencrypted** page. Browsers don't automatically upgrade HTTP to HTTPS unless you tell them to.

The redirect achieves:
- All HTTP traffic is **permanently redirected (301)** to HTTPS
- `http://` URL in browser instantly becomes `https://`
- Combined with HSTS (see `05-security-headers.md`), browsers will **never** attempt HTTP again after first visit
- Port 80 stays open (so bots/scanners don't learn your HTTPS port from a connection refused)

---

## How It Works

Currently, the port-80 forwarding rule (`ext-cloudrun-lb`) points to `ext-cloudrun-http-proxy`, which uses `ext-cloudrun-urlmap` and forwards to your backend.

After this step:

```
Before:  port :80 → http-proxy → url-map → backend → Cloud Run
After:   port :80 → http-redirect-proxy → redirect-url-map → HTTP 301 → https://your-domain.com
```

The redirect URL map doesn't touch any backend — it just returns a 301 response immediately at the proxy level, with no backend involved.

---

## Step-by-Step

### Step 1 — Create the Redirect URL Map

This is a special URL map that has **no backend services**. Its only job is to redirect.

```bash
gcloud compute url-maps import ext-cloudrun-http-redirect \
  --global \
  --project=avian-voice-433417-d5 \
  --source /dev/stdin << 'EOF'
name: ext-cloudrun-http-redirect
defaultUrlRedirect:
  redirectResponseCode: MOVED_PERMANENTLY_DEFAULT
  httpsRedirect: true
EOF
```

**What `httpsRedirect: true` does:**  
Replaces `http://` with `https://` in the Location header, keeps the path and query string intact.

Example:
```
Request:   GET http://cloudrun.devsecopswithanshu.com/api/users?page=2
Response:  HTTP/1.1 301 Moved Permanently
           Location: https://cloudrun.devsecopswithanshu.com/api/users?page=2
```

**`MOVED_PERMANENTLY_DEFAULT`** = HTTP 301. Browsers cache this — once a user visits, they go directly to HTTPS on subsequent visits even without the HSTS header.

**GCP Console:**
1. Go to **Network Services → Load Balancing → URL maps** → [Console link](https://console.cloud.google.com/net-services/loadbalancing/advanced/urlMaps/list?project=avian-voice-433417-d5)
2. Click **Create URL map**
3. Name: `ext-cloudrun-http-redirect`
4. Load balancer type: **External Application Load Balancer**
5. Default action: **Redirect** → HTTPS redirect → Redirect response code: **301 Moved Permanently**
6. Click **Create**

---

### Step 2 — Create HTTP Proxy Pointing to Redirect Map

```bash
gcloud compute target-http-proxies create ext-cloudrun-redirect-proxy \
  --url-map=ext-cloudrun-http-redirect \
  --global \
  --project=avian-voice-433417-d5
```

---

### Step 3 — Swap the Port-80 Forwarding Rule Target

This is the live cutover. The existing port-80 forwarding rule is updated to point to the redirect proxy instead of the original HTTP proxy.

```bash
gcloud compute forwarding-rules set-target ext-cloudrun-lb \
  --target-http-proxy=ext-cloudrun-redirect-proxy \
  --global \
  --project=avian-voice-433417-d5
```

> **No downtime.** The `set-target` operation is atomic — GCP updates the rule without dropping existing connections.

**GCP Console:**
1. Go to **Network Services → Load Balancing** → click `ext-cloudrun-lb`
2. Click **Edit**
3. **Frontend configuration** → find the HTTP :80 row
4. Click the pencil/edit icon on that row
5. Change the URL map from `ext-cloudrun-urlmap` to `ext-cloudrun-http-redirect`
6. Click **Done** → **Update**

---

### Step 4 — Verify the Redirect

```bash
# Should return 301 with Location: https://...
curl -I http://8.232.5.119/
# Expected:
# HTTP/1.1 301 Moved Permanently
# location: https://cloudrun.devsecopswithanshu.com/
# content-length: 0

# Follow the redirect to confirm full chain works
curl -L http://cloudrun.devsecopswithanshu.com/
# Should return 200 from Cloud Run
```

---

## HSTS: Making Redirect Permanent in Browsers

The HTTP 301 redirect tells browsers "this time, use HTTPS." The **HSTS header** (`Strict-Transport-Security`) tells browsers "**always** use HTTPS for this domain — never try HTTP, even on first request."

After a browser sees the HSTS header once, it internally marks the domain as HTTPS-only and will refuse to make HTTP connections to it — not even following the 301 redirect.

This is configured in [docs/05-security-headers.md](05-security-headers.md).

Combined effect:
1. First visit: browser goes HTTP → gets 301 → goes HTTPS → gets HSTS header
2. Every visit after: browser goes directly to HTTPS, never attempts HTTP
