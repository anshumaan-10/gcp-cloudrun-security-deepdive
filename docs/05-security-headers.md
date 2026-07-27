# 05 — Security Response Headers

> **Status:** ✅ LIVE — applied to `ext-cloudrun-backend` (global)  
> Applied via: `gcloud compute backend-services update ... --custom-response-header`

---

## What Are Security Response Headers?

HTTP response headers are key-value pairs the server sends back to the browser along with every response. Security headers are a class of headers that **instruct the browser on security policies** to enforce. They are your last line of defense against browser-based attacks.

The critical point: **these headers do nothing on the server side**. They are instructions to the **browser**. A malicious API client can ignore them. But for web applications accessed by real users in browsers, they provide critical protection.

In our setup, GCP injects these headers at the **load balancer backend service layer** — so your Cloud Run code doesn't need to set them at all.

---

## Current Headers Applied

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

---

## Header Deep Dive

### 1. Strict-Transport-Security (HSTS)

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

**What it does:**  
Tells the browser: "For the next 31,536,000 seconds (1 year), never connect to this domain over HTTP. Always upgrade to HTTPS automatically, without even making the HTTP request."

**Without HSTS:**
```
User types: http://cloudrun.devsecopswithanshu.com/
Browser:    GET http://cloudrun.devsecopswithanshu.com/   ← plaintext request (attackers can intercept THIS)
Server:     301 → https://cloudrun.devsecopswithanshu.com/
Browser:    GET https://cloudrun.devsecopswithanshu.com/  ← now encrypted
```

**With HSTS (after first visit):**
```
User types: http://cloudrun.devsecopswithanshu.com/
Browser:    (internally converts to HTTPS before sending any network request)
Browser:    GET https://cloudrun.devsecopswithanshu.com/  ← always encrypted, no HTTP ever sent
```

**Directive breakdown:**

| Directive | Value | Meaning |
|---|---|---|
| `max-age` | `31536000` | Remember for 1 year (seconds) |
| `includeSubDomains` | (flag) | Also applies to `*.devsecopswithanshu.com` |
| `preload` | (flag) | Eligible for HSTS preload list (browser hardcode) |

**HSTS Preload list:** At https://hstspreload.org/ you can submit your domain to be hardcoded into Chrome, Firefox, Safari, Edge. Once preloaded, browsers will never attempt HTTP to your domain — even on the very first visit, before seeing the header. This is the highest level of HTTPS enforcement.

**⚠ Warning:** Once you set `preload` and submit to the preload list, removing HTTPS support will **break your site for all users** until browsers update (months). Only enable `preload` if you are committed to HTTPS permanently.

---

### 2. X-Frame-Options

```
X-Frame-Options: DENY
```

**What it does:**  
Prevents your page from being embedded inside an `<iframe>` on another website.

**Attack it prevents — Clickjacking:**
```html
<!-- Attacker's site -->
<iframe src="https://cloudrun.devsecopswithanshu.com/delete-account" 
        style="opacity: 0; position: absolute; top: 0; left: 0;"></iframe>
<button style="position: absolute; top: 0; left: 0;">Win a Prize!</button>
```

The user thinks they're clicking "Win a Prize!" but actually clicks the invisible delete button on your site. With `X-Frame-Options: DENY`, the browser refuses to load your page inside any iframe.

**Options:**

| Value | Meaning |
|---|---|
| `DENY` | Never embed in iframe — **use this** |
| `SAMEORIGIN` | Only allow iframe from same domain |
| `ALLOW-FROM uri` | Deprecated — don't use |

> The modern replacement is `Content-Security-Policy: frame-ancestors 'none'` but `X-Frame-Options: DENY` has broader browser support.

---

### 3. X-Content-Type-Options

```
X-Content-Type-Options: nosniff
```

**What it does:**  
Prevents browsers from **MIME type sniffing** — guessing the content type of a response and overriding the `Content-Type` header.

**Attack it prevents — MIME confusion attack:**
1. Attacker uploads a file named `profile.jpg` to your site
2. The file is actually a JavaScript script disguised as an image
3. Browser receives it with `Content-Type: image/jpeg`
4. Without `nosniff`, browser might "sniff" the content, detect it looks like JavaScript, and **execute it**
5. With `nosniff`, browser respects the Content-Type header strictly — treats it as an image

Only one value exists: `nosniff`. There is no alternative configuration.

---

### 4. Referrer-Policy

```
Referrer-Policy: strict-origin-when-cross-origin
```

**What it does:**  
Controls how much information is included in the `Referer` header when users navigate away from your site.

**The problem:**  
When a user on `https://cloudrun.devsecopswithanshu.com/admin/users?token=abc123` clicks a link to an external site, the browser sends:
```
Referer: https://cloudrun.devsecopswithanshu.com/admin/users?token=abc123
```

The external site now knows the full URL including the secret token.

**`strict-origin-when-cross-origin` behavior:**

| Navigation | Referrer sent |
|---|---|
| Same site (HTTPS→HTTPS) | Full URL `https://your-site.com/full/path?query` |
| Cross-site (HTTPS→HTTPS) | Origin only `https://your-site.com` |
| HTTPS → HTTP | **Nothing sent** (never downgrade) |

**All possible values:**

| Value | Behavior |
|---|---|
| `no-referrer` | Never send Referer |
| `no-referrer-when-downgrade` | Old default — send full URL unless HTTPS→HTTP |
| `origin` | Always send origin only |
| `origin-when-cross-origin` | Full URL same-site, origin cross-site |
| `strict-origin-when-cross-origin` | **Recommended** — full URL same-site HTTPS, origin cross-site, nothing on downgrade |
| `unsafe-url` | Always send full URL — **never use** |

---

### 5. Permissions-Policy

```
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

**What it does:**  
Disables specific browser APIs/features for your page. `()` means "nobody — not even this origin — can use this feature."

**Why it matters:**  
If an attacker injects JavaScript into your page (via XSS), they could try to:
- Request the user's GPS location
- Access the microphone (eavesdrop)
- Access the camera (watch the user)

With Permissions-Policy, even if they inject JS, those API calls will be **silently blocked by the browser**.

**More features you can restrict:**

```
Permissions-Policy: 
  geolocation=(),
  microphone=(),
  camera=(),
  payment=(),
  usb=(),
  fullscreen=(self),
  accelerometer=(),
  gyroscope=()
```

---

## Headers NOT Yet Applied (Recommended Next Steps)

### Content-Security-Policy (CSP)

The most powerful — and most complex — security header. Defines exactly which domains can serve scripts, styles, images, fonts, etc. for your page.

```
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'
```

**What it prevents:** XSS, data injection, unauthorized resource loading.

> CSP cannot be set via `--custom-response-header` because it contains semicolons, which conflict with the header format. It must be set in your Cloud Run application code:
> ```python
> # Python Flask example
> response.headers['Content-Security-Policy'] = "default-src 'self'; script-src 'self' 'nonce-{nonce}'"
> ```

### Cache-Control for sensitive pages

```
Cache-Control: no-store, no-cache, must-revalidate
```

Prevents browsers and proxies from caching pages with sensitive data.

---

## How to Add / Update Headers

```bash
# Update all custom headers (this REPLACES all existing custom headers)
gcloud compute backend-services update ext-cloudrun-backend \
  --global \
  --project=avian-voice-433417-d5 \
  --custom-response-header="Strict-Transport-Security: max-age=31536000; includeSubDomains; preload" \
  --custom-response-header="X-Frame-Options: DENY" \
  --custom-response-header="X-Content-Type-Options: nosniff" \
  --custom-response-header="Referrer-Policy: strict-origin-when-cross-origin" \
  --custom-response-header="Permissions-Policy: geolocation=(), microphone=(), camera=()"

# Remove ALL custom headers
gcloud compute backend-services update ext-cloudrun-backend \
  --global \
  --project=avian-voice-433417-d5 \
  --no-custom-response-headers
```

**GCP Console:**
1. Go to **Network Services → Load Balancing → Backend services** → `ext-cloudrun-backend`
2. Click **Edit**
3. Expand **Advanced configurations**
4. Find **Custom response headers**
5. Add/edit headers — each as `Header name` + `Header value`
6. Click **Save**

---

## Verify Headers Are Being Sent

```bash
# Check all response headers
curl -sI http://8.232.5.119/ | grep -E 'Strict|X-Frame|X-Content|Referrer|Permissions'

# After HTTPS is live:
curl -sI https://cloudrun.devsecopswithanshu.com/ | grep -E 'Strict|X-Frame|X-Content|Referrer|Permissions'
```

**Expected output:**
```
strict-transport-security: max-age=31536000; includeSubDomains; preload
x-frame-options: DENY
x-content-type-options: nosniff
referrer-policy: strict-origin-when-cross-origin
permissions-policy: geolocation=(), microphone=(), camera=()
```

---

## Security Headers Test

After HTTPS is live, test your site at **https://securityheaders.com/**  
Enter: `https://cloudrun.devsecopswithanshu.com`

Expected grade: **A** (with all current headers) → **A+** (after adding CSP)
