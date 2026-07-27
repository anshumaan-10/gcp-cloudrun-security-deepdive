# 02 — Cloud Armor: WAF, DDoS Protection & Rate Limiting

> **Status:** ✅ LIVE on `avian-voice-433417-d5`  
> Policy name: `cloudrun-armor-policy`  
> Attached to: `ext-cloudrun-backend` (global)

---

## What is Cloud Armor?

Cloud Armor is Google's **distributed denial-of-service (DDoS) protection and Web Application Firewall (WAF)** service. It sits at GCP's global edge network — rules are evaluated **before traffic ever reaches your Cloud Run service or even your load balancer backend**.

Key facts:
- Rules run on Google's edge infrastructure, not on your VMs or Cloud Run
- Evaluated at wire speed — no latency impact for allowed traffic
- Supports **preconfigured WAF rules** (ModSecurity-based, OWASP CRS)
- Supports **custom CEL expressions** for fine-grained control
- Provides **Adaptive Protection** — ML model that detects novel DDoS patterns

---

## How Cloud Armor Integrates

```
Internet request
      │
      ▼
Google edge PoP (global)
      │
      ▼  ← Cloud Armor evaluates rules HERE, at the edge
   Rule match?
   ├── YES → deny-403 / deny-429 / redirect / custom response
   └── NO  → allow → forward to Backend Service → Cloud Run
```

The policy is attached to `ext-cloudrun-backend`. Every request that would go to that backend is evaluated against the rules in priority order (lowest number = highest priority).

---

## Current Policy: `cloudrun-armor-policy`

### Rule Priority Table

| Priority | Rule | Expression | Action |
|---|---|---|---|
| 1000 | OWASP SQLi | `evaluatePreconfiguredExpr('sqli-v33-stable')` | `deny-403` |
| 1001 | OWASP XSS | `evaluatePreconfiguredExpr('xss-v33-stable')` | `deny-403` |
| 1002 | OWASP LFI | `evaluatePreconfiguredExpr('lfi-v33-stable')` | `deny-403` |
| 1003 | OWASP RCE | `evaluatePreconfiguredExpr('rce-v33-stable')` | `deny-403` |
| 9000 | Rate limit | `true` (all traffic) | rate-based-ban |
| 2147483647 | Default | `*` (implicit) | `allow` |

**Adaptive Protection:** Enabled (ML-based DDoS layer)

---

## Step-by-Step Setup

### Step 1 — Create the Security Policy

This creates an empty policy. No rules yet, just the container.

```bash
gcloud compute security-policies create cloudrun-armor-policy \
  --description="WAF + rate limiting for Cloud Run external LB" \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Go to **Network Security → Cloud Armor policies** → [Console link](https://console.cloud.google.com/net-security/securitypolicies/list?project=avian-voice-433417-d5)
2. Click **Create policy**
3. Name: `cloudrun-armor-policy`
4. Policy type: **Backend security policy**
5. Default rule action: **Allow**
6. Click **Next step**

---

### Step 2 — Enable Adaptive Protection (ML DDoS)

Adaptive Protection continuously monitors traffic to your backend, builds a baseline of normal traffic, and automatically generates suggested rules when it detects anomalous patterns (DDoS spikes, scraping, etc.).

```bash
gcloud compute security-policies update cloudrun-armor-policy \
  --enable-layer7-ddos-defense \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Open the policy `cloudrun-armor-policy`
2. Click the **Adaptive Protection** tab
3. Toggle **Enable Adaptive Protection** → ON
4. Click **Save**

> **What Adaptive Protection does:** It watches your traffic volume and pattern continuously. If it sees a sudden spike (e.g., 10,000 req/sec from unexpected IPs), it will generate a proposed rule in the GCP Console under "Suggested rules." You can review and apply them with one click.

---

### Step 3 — Add OWASP SQLi Rule (Priority 1000)

**What SQLi is:** SQL Injection — an attacker sends SQL code in a request parameter hoping your app will execute it against the database. Example: `GET /?id=1' OR '1'='1`

The `sqli-v33-stable` preconfigured rule checks all request components (URI, headers, body, cookies) against ModSecurity Core Rule Set v3.3 SQL injection signatures.

```bash
gcloud compute security-policies rules create 1000 \
  --security-policy=cloudrun-armor-policy \
  --expression="evaluatePreconfiguredExpr('sqli-v33-stable')" \
  --action=deny-403 \
  --description="OWASP SQLi — block SQL injection attempts" \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Inside policy `cloudrun-armor-policy` → click **Add rule**
2. Mode: **Advanced mode** (to use `evaluatePreconfiguredExpr`)
3. Expression: `evaluatePreconfiguredExpr('sqli-v33-stable')`
4. Priority: `1000`
5. Action: **Deny** → Status: **403**
6. Description: `OWASP SQLi`
7. Click **Done**

---

### Step 4 — Add OWASP XSS Rule (Priority 1001)

**What XSS is:** Cross-Site Scripting — attacker injects malicious JavaScript into a response that other users' browsers execute. Example: `GET /search?q=<script>steal_cookies()</script>`

```bash
gcloud compute security-policies rules create 1001 \
  --security-policy=cloudrun-armor-policy \
  --expression="evaluatePreconfiguredExpr('xss-v33-stable')" \
  --action=deny-403 \
  --description="OWASP XSS — block cross-site scripting" \
  --project=avian-voice-433417-d5
```

**GCP Console:** Same as SQLi rule above — expression: `evaluatePreconfiguredExpr('xss-v33-stable')`, priority `1001`.

---

### Step 5 — Add OWASP LFI Rule (Priority 1002)

**What LFI is:** Local File Inclusion — attacker tries to read files from your server's filesystem. Example: `GET /page?file=../../../../etc/passwd`

```bash
gcloud compute security-policies rules create 1002 \
  --security-policy=cloudrun-armor-policy \
  --expression="evaluatePreconfiguredExpr('lfi-v33-stable')" \
  --action=deny-403 \
  --description="OWASP LFI — block local file inclusion" \
  --project=avian-voice-433417-d5
```

---

### Step 6 — Add OWASP RCE Rule (Priority 1003)

**What RCE is:** Remote Code Execution — attacker sends payload that triggers shell command execution on your server. Example: payloads targeting Log4Shell, ShellShock, etc.

```bash
gcloud compute security-policies rules create 1003 \
  --security-policy=cloudrun-armor-policy \
  --expression="evaluatePreconfiguredExpr('rce-v33-stable')" \
  --action=deny-403 \
  --description="OWASP RCE — block remote code execution" \
  --project=avian-voice-433417-d5
```

---

### Step 7 — Add Rate Limiting Rule (Priority 9000)

Rate limiting prevents:
- **Brute force attacks** — login attempts, API key guessing
- **Scraping** — bulk data harvesting
- **DDoS** — volumetric flood from a single IP

**Our configuration:**
- Threshold: **100 requests per 60 seconds** per source IP
- If exceeded: return **HTTP 429 Too Many Requests**
- Ban duration: **300 seconds** (5 minutes)

```bash
gcloud compute security-policies rules create 9000 \
  --security-policy=cloudrun-armor-policy \
  --expression="true" \
  --action=rate-based-ban \
  --rate-limit-threshold-count=100 \
  --rate-limit-threshold-interval-sec=60 \
  --ban-duration-sec=300 \
  --conform-action=allow \
  --exceed-action=deny-429 \
  --enforce-on-key=IP \
  --description="Rate limit: 100 req/min per IP, ban 5 min" \
  --project=avian-voice-433417-d5
```

**What each flag means:**

| Flag | Value | Meaning |
|---|---|---|
| `--expression` | `true` | Apply to ALL requests |
| `--action` | `rate-based-ban` | Track request rate per key |
| `--rate-limit-threshold-count` | `100` | Max 100 requests... |
| `--rate-limit-threshold-interval-sec` | `60` | ...per 60 seconds |
| `--ban-duration-sec` | `300` | Once banned, stay banned 5 min |
| `--conform-action` | `allow` | Under threshold → allow |
| `--exceed-action` | `deny-429` | Over threshold → HTTP 429 |
| `--enforce-on-key` | `IP` | Track per source IP address |

**GCP Console:**
1. Add rule → Priority: `9000`
2. Mode: **Advanced mode**
3. Expression: `true`
4. Action: **Throttle**
5. Conform action: **Allow**
6. Exceed action: **Deny** → 429
7. Rate limit: Count `100`, Interval `60s`
8. Ban: Duration `300s`
9. Enforce on key: **IP**
10. Click **Done**

---

### Step 8 — Attach Policy to Backend Service

Without this step, the rules exist but are not enforced.

```bash
gcloud compute backend-services update ext-cloudrun-backend \
  --security-policy=cloudrun-armor-policy \
  --global \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Go to **Network Services → Load Balancing → Backend services** → `ext-cloudrun-backend`
2. Click **Edit**
3. Scroll to **Cloud Armor policy**
4. Select `cloudrun-armor-policy`
5. Click **Save**

---

## Additional Rules You Can Add

### Block specific countries

```bash
# Block requests from a specific country (e.g., block all from CN)
gcloud compute security-policies rules create 500 \
  --security-policy=cloudrun-armor-policy \
  --expression="origin.region_code == 'CN'" \
  --action=deny-403 \
  --description="Block CN" \
  --project=avian-voice-433417-d5
```

### Allow only your IP (emergency lockdown)

```bash
# Allow only your office IP, deny everything else
gcloud compute security-policies rules create 100 \
  --security-policy=cloudrun-armor-policy \
  --src-ip-ranges="YOUR_OFFICE_IP/32" \
  --action=allow \
  --description="Allow office IP only" \
  --project=avian-voice-433417-d5

# Change default rule to deny
gcloud compute security-policies rules update 2147483647 \
  --security-policy=cloudrun-armor-policy \
  --action=deny-403 \
  --project=avian-voice-433417-d5
```

### Block bad bots / scanners

```bash
# Block requests where User-Agent contains common scanner strings
gcloud compute security-policies rules create 800 \
  --security-policy=cloudrun-armor-policy \
  --expression="request.headers['user-agent'].lower().contains('sqlmap') || request.headers['user-agent'].lower().contains('nikto') || request.headers['user-agent'].lower().contains('nmap')" \
  --action=deny-403 \
  --description="Block known scanners" \
  --project=avian-voice-433417-d5
```

---

## Verify the Policy is Working

```bash
# Check policy summary
gcloud compute security-policies describe cloudrun-armor-policy \
  --project=avian-voice-433417-d5

# List all rules
gcloud compute security-policies rules list \
  --security-policy=cloudrun-armor-policy \
  --project=avian-voice-433417-d5

# Confirm policy is attached to backend
gcloud compute backend-services describe ext-cloudrun-backend \
  --global --project=avian-voice-433417-d5 \
  --format="value(securityPolicy)"
# Expected: .../securityPolicies/cloudrun-armor-policy

# Test SQLi blocking (should return 403)
curl -I "http://8.232.5.119/?id=1'%20OR%20'1'='1"
# Expected: HTTP/1.1 403 Forbidden
```

---

## Cloud Armor Logs

Cloud Armor logs every evaluated request to Cloud Logging (when requests are denied or when preview mode is on).

```bash
# View Cloud Armor logs in the last 1 hour
gcloud logging read \
  'resource.type="http_load_balancer" AND jsonPayload.enforcedSecurityPolicy.name="cloudrun-armor-policy"' \
  --project=avian-voice-433417-d5 \
  --freshness=1h \
  --format="table(timestamp, jsonPayload.enforcedSecurityPolicy.outcome, httpRequest.remoteIp, httpRequest.requestUrl)"
```

**GCP Console:**
1. Go to **Logging → Log Explorer** → [Console link](https://console.cloud.google.com/logs/query?project=avian-voice-433417-d5)
2. Query:
   ```
   resource.type="http_load_balancer"
   jsonPayload.enforcedSecurityPolicy.name="cloudrun-armor-policy"
   ```
3. Click **Run query**

---

## Cost Considerations

Cloud Armor pricing (as of 2026):
- **Security policy**: ~$5/month per policy
- **Rule evaluation**: ~$0.75 per million requests evaluated
- **Adaptive Protection**: ~$30/month per protected backend (when enabled)

For low-traffic projects, Cloud Armor is cost-effective. For high-traffic, the rule evaluation cost scales with request volume.
