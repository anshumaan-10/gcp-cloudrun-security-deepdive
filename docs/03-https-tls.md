# 03 — HTTPS & TLS: Google-Managed SSL Certificate

> **Status:** ✅ Live — `cloudrun-ssl-cert` created for `cloudrun.devsecopswithanshu.com`  
> DNS A record required: `cloudrun.devsecopswithanshu.com → 8.232.5.119`  
> Cert status: `PROVISIONING` → flips to `ACTIVE` within 15 min after DNS propagates.

---

## Why HTTPS is Non-Negotiable

Currently, `ext-cloudrun-lb` accepts traffic only on **port 80 (HTTP)**. This means:

- All data between the user's browser and GCP edge travels **in plaintext**
- Passwords, tokens, API keys, session cookies are **visible to any network observer**
- Browsers display "Not secure" warning
- Modern browsers block features (geolocation, camera, service workers) on HTTP
- Google Search downgrades HTTP sites in rankings
- HSTS, CSP, and other security headers are **ineffective without HTTPS**

---

## How TLS Works in This Architecture

```
User Browser
     │ HTTPS (TLS 1.3)
     │ Encrypted — only GCP edge can decrypt
     ▼
GCP Edge PoP  ← Forwarding rule ext-cloudrun-lb-https (:443)
     │ GCP's internal encrypted network
     ▼
Target HTTPS Proxy  ← TLS TERMINATION POINT
     │ Decrypted — URL map & Cloud Armor can inspect request
     ▼
URL Map → Backend Service → Serverless NEG
     │ GCP internal network (encrypted automatically)
     ▼
Cloud Run (always serves HTTPS internally — its own TLS)
```

**TLS termination** at the HTTPS proxy means:
- The SSL certificate and private key live on GCP infrastructure — not in your code
- GCP handles all TLS handshakes, cipher negotiation, certificate renewal
- Your Cloud Run service receives decrypted HTTP requests internally
- The private key is never exposed to you or any GCP customer

---

## Google-Managed vs Self-Managed Certificates

| Type | Setup | Renewal | Cost | Use case |
|---|---|---|---|---|
| **Google-managed** | Just give a domain name | **Automatic** (before expiry) | Free | Production — recommended |
| Self-managed | Upload your own cert + key | Manual | Free (cert from CA) | Custom CA, wildcard, existing certs |

**Google-managed certificates:**
- Provisioned via **Let's Encrypt** or Google Trust Services
- Automatically renewed 30 days before expiry — zero downtime
- Support multiple domains on one certificate (SAN)
- Require the domain to resolve to the LB IP before provisioning

---

## Prerequisites

Before running any command:

1. **Own a domain** — e.g., `cloudrun.devsecopswithanshu.com`
2. **Create a DNS A record:**

   ```
   Type  : A
   Name  : cloudrun   (or @ for apex)
   Value : 8.232.5.119
   TTL   : 300
   ```

3. **Wait for DNS propagation** (usually 5–15 minutes)
4. **Verify DNS:**
   ```bash
   dig cloudrun.devsecopswithanshu.com A +short
   # Expected: 8.232.5.119
   ```

---

## Step-by-Step: Add HTTPS to the External LB

### Step 1 — Create the Google-Managed SSL Certificate

```bash
gcloud compute ssl-certificates create cloudrun-ssl-cert \
  --domains="cloudrun.devsecopswithanshu.com" \
  --global \
  --project=avian-voice-433417-d5
```

**What happens:**
- GCP creates a certificate object in PROVISIONING state
- GCP contacts Let's Encrypt / Google Trust Services
- Let's Encrypt sends an HTTP challenge to `http://cloudrun.devsecopswithanshu.com/.well-known/acme-challenge/...`
- The load balancer responds to the challenge automatically
- Certificate transitions to ACTIVE state (~15 min after DNS resolves to the LB IP)

**Check provisioning status:**
```bash
gcloud compute ssl-certificates describe cloudrun-ssl-cert \
  --global --project=avian-voice-433417-d5 \
  --format="table(name,managed.status,managed.domainStatus)"

# Output during provisioning:
# NAME               STATUS        DOMAIN_STATUS
# cloudrun-ssl-cert  PROVISIONING  cloudrun.devsecopswithanshu.com=PROVISIONING

# Output when ready:
# NAME               STATUS  DOMAIN_STATUS
# cloudrun-ssl-cert  ACTIVE  cloudrun.devsecopswithanshu.com=ACTIVE
```

**GCP Console:**
1. Go to **Network Services → Load Balancing → Certificates** → [Console link](https://console.cloud.google.com/net-services/loadbalancing/advanced/sslCertificates/list?project=avian-voice-433417-d5)
2. Click **Create SSL certificate**
3. Name: `cloudrun-ssl-cert`
4. Create mode: **Create Google-managed certificate**
5. Domains: `cloudrun.devsecopswithanshu.com`
6. Click **Create**
7. Monitor status — it starts as `PROVISIONING` and becomes `ACTIVE`

---

### Step 2 — Create HTTPS Target Proxy

The target HTTPS proxy binds the SSL certificate to the URL map.

```bash
gcloud compute target-https-proxies create ext-cloudrun-https-proxy \
  --url-map=ext-cloudrun-urlmap \
  --ssl-certificates=cloudrun-ssl-cert \
  --global \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Go to **Network Services → Load Balancing** → click `ext-cloudrun-lb` → **Edit**
2. **Frontend configuration** → click **Add Frontend IP and port**
3. Protocol: **HTTPS (includes HTTP/2)**
4. Network service tier: **Premium**
5. IP version: **IPv4**
6. IP address: `ext-cloudrun-ip` (`8.232.5.119`)
7. Port: `443`
8. Certificate: select `cloudrun-ssl-cert`
9. Click **Done**

---

### Step 3 — Create HTTPS Forwarding Rule (Port 443)

```bash
gcloud compute forwarding-rules create ext-cloudrun-lb-https \
  --load-balancing-scheme=EXTERNAL_MANAGED \
  --network-tier=PREMIUM \
  --address=ext-cloudrun-ip \
  --ports=443 \
  --target-https-proxy=ext-cloudrun-https-proxy \
  --global \
  --project=avian-voice-433417-d5
```

**Verify:**
```bash
# List all forwarding rules — should see both :80 and :443
gcloud compute forwarding-rules list --project=avian-voice-433417-d5 \
  --format="table(name,IPAddress,portRange,target)"
```

---

### Step 4 — Test HTTPS

Once the certificate is `ACTIVE`:

```bash
# Test HTTPS directly
curl -v https://cloudrun.devsecopswithanshu.com/

# Check TLS details
curl -vI https://cloudrun.devsecopswithanshu.com/ 2>&1 | grep -E 'SSL|TLS|subject|issuer|expire'

# Verify certificate chain
openssl s_client -connect cloudrun.devsecopswithanshu.com:443 -servername cloudrun.devsecopswithanshu.com < /dev/null 2>&1 | grep -E 'subject|issuer|Verify'
```

---

## TLS Policy (Minimum TLS Version)

By default, GCP allows TLS 1.0 and above. You should enforce **TLS 1.2 minimum** to reject old, insecure clients.

```bash
# Create a TLS policy requiring minimum TLS 1.2
gcloud compute ssl-policies create cloudrun-tls-policy \
  --profile=MODERN \
  --min-tls-version=TLS_1_2 \
  --global \
  --project=avian-voice-433417-d5

# Apply TLS policy to the HTTPS proxy
gcloud compute target-https-proxies update ext-cloudrun-https-proxy \
  --ssl-policy=cloudrun-tls-policy \
  --global \
  --project=avian-voice-433417-d5
```

**Profiles explained:**

| Profile | TLS versions | Ciphers | Use case |
|---|---|---|---|
| `COMPATIBLE` | TLS 1.0–1.3 | Wide, including weak | Legacy client support |
| `MODERN` | TLS 1.0–1.3 | Modern only, no RC4/3DES | **Recommended** |
| `RESTRICTED` | TLS 1.2–1.3 | Strict, FIPS-compatible | High compliance |
| `CUSTOM` | You choose | You choose | Advanced control |

**GCP Console:**
1. Go to **Network Services → Load Balancing → SSL policies** → [Console link](https://console.cloud.google.com/net-services/loadbalancing/advanced/sslPolicies/list?project=avian-voice-433417-d5)
2. Click **Create SSL policy**
3. Name: `cloudrun-tls-policy`
4. Minimum TLS version: **TLS 1.2**
5. Profile: **Modern**
6. Click **Create**
7. Then attach it to `ext-cloudrun-https-proxy` → **Edit** → SSL policy: `cloudrun-tls-policy`

---

## Multiple Domains on One Certificate

Google-managed certificates support up to 100 domains (SAN — Subject Alternative Names):

```bash
gcloud compute ssl-certificates create cloudrun-ssl-cert-multi \
  --domains="cloudrun.devsecopswithanshu.com,api.devsecopswithanshu.com,www.devsecopswithanshu.com" \
  --global \
  --project=avian-voice-433417-d5
```

All listed domains must have A records pointing to `8.232.5.119`.

---

## Self-Managed Certificate (Alternative)

If you have an existing certificate from your own CA:

```bash
# Create self-managed cert from PEM files
gcloud compute ssl-certificates create cloudrun-self-cert \
  --certificate=/path/to/fullchain.pem \
  --private-key=/path/to/privkey.pem \
  --global \
  --project=avian-voice-433417-d5
```

> **Never commit private key files to git.** Use Secret Manager for storage:
> ```bash
> gcloud secrets create cloudrun-tls-key --data-file=/path/to/privkey.pem --project=avian-voice-433417-d5
> ```
