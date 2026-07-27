# 08 — Monitoring, Logging & Alerting

---

## Why Monitoring Matters for Security

Security events you can't see are security events you can't respond to. Every layer in this architecture generates logs and metrics:

| Source | What it logs | Where |
|---|---|---|
| Cloud Armor | Blocked/allowed requests, rule matches | Cloud Logging → `http_load_balancer` |
| Load Balancer | All HTTP requests (method, URL, status, latency, IP) | Cloud Logging → `http_load_balancer` |
| Cloud Run | Application logs + container lifecycle | Cloud Logging → `cloud_run_revision` |
| VPC Flow Logs | Network flows (src/dst IP, bytes, protocol) | Cloud Logging → `gce_subnetwork` |
| IAM | Admin actions, policy changes | Cloud Audit Logs → `activity` |

---

## Step 1 — View Cloud Armor Blocked Requests

Every request that Cloud Armor **denies** is logged. This is how you see who is attacking you.

```bash
# All Cloud Armor denies in the last hour
gcloud logging read \
  'resource.type="http_load_balancer"
   AND jsonPayload.enforcedSecurityPolicy.outcome="DENY"
   AND jsonPayload.enforcedSecurityPolicy.name="cloudrun-armor-policy"' \
  --project=avian-voice-433417-d5 \
  --freshness=1h \
  --format="table(timestamp, jsonPayload.enforcedSecurityPolicy.configuredAction, httpRequest.remoteIp, httpRequest.requestUrl, jsonPayload.enforcedSecurityPolicy.name)"
```

```bash
# Count denies by rule name and attacker IP
gcloud logging read \
  'resource.type="http_load_balancer"
   AND jsonPayload.enforcedSecurityPolicy.outcome="DENY"' \
  --project=avian-voice-433417-d5 \
  --freshness=24h \
  --format="value(httpRequest.remoteIp, jsonPayload.enforcedSecurityPolicy.configuredAction)" \
  | sort | uniq -c | sort -rn | head -20
```

**GCP Console:**
1. Go to **Logging → Log Explorer** → [Console link](https://console.cloud.google.com/logs/query?project=avian-voice-433417-d5)
2. Paste this query:
   ```
   resource.type="http_load_balancer"
   jsonPayload.enforcedSecurityPolicy.outcome="DENY"
   jsonPayload.enforcedSecurityPolicy.name="cloudrun-armor-policy"
   ```
3. Click **Run query**
4. To see in Cloud Armor dashboard: **Network Security → Cloud Armor** → click `cloudrun-armor-policy` → **Monitoring** tab

---

## Step 2 — View Load Balancer Access Logs

All HTTP requests through the LB are logged, including status codes, latency, and client IPs.

```bash
# All LB requests in the last 30 minutes
gcloud logging read \
  'resource.type="http_load_balancer"
   AND resource.labels.forwarding_rule_name="ext-cloudrun-lb"' \
  --project=avian-voice-433417-d5 \
  --freshness=30m \
  --format="table(timestamp, httpRequest.status, httpRequest.remoteIp, httpRequest.requestUrl, httpRequest.latency)"

# Only errors (4xx and 5xx)
gcloud logging read \
  'resource.type="http_load_balancer"
   AND httpRequest.status >= 400' \
  --project=avian-voice-433417-d5 \
  --freshness=1h \
  --format="table(timestamp, httpRequest.status, httpRequest.remoteIp, httpRequest.requestUrl)"
```

---

## Step 3 — View Cloud Run Logs

```bash
# All Cloud Run logs for the hello service
gcloud logging read \
  'resource.type="cloud_run_revision"
   AND resource.labels.service_name="hello"
   AND resource.labels.location="europe-west1"' \
  --project=avian-voice-433417-d5 \
  --freshness=1h \
  --format="table(timestamp, severity, textPayload)"

# Only errors and warnings
gcloud logging read \
  'resource.type="cloud_run_revision"
   AND resource.labels.service_name="hello"
   AND severity>=WARNING' \
  --project=avian-voice-433417-d5 \
  --freshness=1h
```

**Structured logging in Cloud Run (Python):**
```python
import json
import sys

def log(severity: str, message: str, **kwargs):
    """Emit a structured log entry Cloud Run/Cloud Logging understands."""
    entry = {"severity": severity, "message": message, **kwargs}
    print(json.dumps(entry), file=sys.stderr)

# Usage
log("INFO", "Request processed", user_id="u123", duration_ms=42)
log("WARNING", "Rate limit approaching", client_ip="1.2.3.4")
log("ERROR", "Database connection failed", error_code="CONN_TIMEOUT")
```

---

## Step 4 — Cloud Armor Adaptive Protection Alerts

Adaptive Protection generates alerts when it detects unusual traffic patterns. Set up notifications:

```bash
# Create a log-based metric for Cloud Armor DDoS events
gcloud logging metrics create cloud-armor-ddos-events \
  --description="Cloud Armor Adaptive Protection DDoS alerts" \
  --log-filter='resource.type="http_load_balancer" AND jsonPayload.adaptiveProtection.alertId!=""' \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Go to **Network Security → Cloud Armor** → click `cloudrun-armor-policy`
2. Click **Adaptive Protection** tab
3. Any detected attacks appear here with suggested rules
4. Click **Preview rule** to test, then **Add rule** to enforce

---

## Step 5 — Create Alerting Policies

### Alert: High 4xx error rate (potential attack)

```bash
# Create alert: if 403 rate > 100/min for 5 minutes, notify
gcloud alpha monitoring policies create \
  --notification-channels="" \
  --display-name="Cloud Armor: High block rate" \
  --condition-display-name="403 rate > 100/min" \
  --condition-filter='resource.type="http_load_balancer" AND metric.type="loadbalancing.googleapis.com/https/request_count" AND metric.labels.response_code="403"' \
  --condition-threshold-value=100 \
  --condition-threshold-comparison=COMPARISON_GT \
  --condition-threshold-duration=300s \
  --project=avian-voice-433417-d5
```

**GCP Console (recommended for alerting setup):**
1. Go to **Monitoring → Alerting** → [Console link](https://console.cloud.google.com/monitoring/alerting?project=avian-voice-433417-d5)
2. Click **Create policy**
3. **Select a metric** → search `request_count` under `Cloud HTTP Load Balancer`
4. **Filter** → `response_code = 403`
5. **Configure alert trigger** → Threshold: `100`, Window: `5 min`
6. **Notifications** → Add email/Slack/PagerDuty channel
7. **Name**: `High Cloud Armor Block Rate`
8. Click **Create**

### Alert: Cloud Run error rate

```bash
# Alert if Cloud Run 5xx errors > 10 in 5 minutes
# Done via GCP Console — go to Monitoring → Alerting → Create policy
# Metric: cloud_run_revision/request_count, filter: response_code_class=5xx
# Threshold: > 10 in 5 min rolling window
```

---

## Step 6 — Cloud Audit Logs

Cloud Audit Logs record **who did what** — admin actions, data access, policy changes.

```bash
# View recent admin activity (IAM changes, resource creation/deletion)
gcloud logging read \
  'logName="projects/avian-voice-433417-d5/logs/cloudaudit.googleapis.com%2Factivity"' \
  --project=avian-voice-433417-d5 \
  --freshness=24h \
  --format="table(timestamp, protoPayload.authenticationInfo.principalEmail, protoPayload.methodName, protoPayload.resourceName)"

# Find who changed IAM policies
gcloud logging read \
  'logName="projects/avian-voice-433417-d5/logs/cloudaudit.googleapis.com%2Factivity"
   AND protoPayload.methodName:"setIamPolicy"' \
  --project=avian-voice-433417-d5 \
  --freshness=7d \
  --format="table(timestamp, protoPayload.authenticationInfo.principalEmail, protoPayload.resourceName)"
```

**Enable Data Access Audit Logs** (tracks who reads/writes data):
```bash
# Enable data access logging for Cloud Run
gcloud projects get-iam-policy avian-voice-433417-d5 --format=json > /tmp/policy.json
# Edit /tmp/policy.json to add auditConfigs for run.googleapis.com
# Then: gcloud projects set-iam-policy avian-voice-433417-d5 /tmp/policy.json
```

**GCP Console:**
1. Go to **IAM & Admin → Audit logs** → [Console link](https://console.cloud.google.com/iam-admin/audit?project=avian-voice-433417-d5)
2. Find `Cloud Run API` → check **Data Read**, **Data Write**, **Admin Read**
3. Click **Save**

---

## Step 7 — Security Command Center (SCC)

SCC is GCP's centralized security findings dashboard. It automatically scans your project for:
- Open firewall rules (SSH/RDP from 0.0.0.0/0)
- Public Cloud Storage buckets
- Overly permissive service accounts
- Cryptomining in Cloud Run/GKE (Threat Detection)

```bash
# List active Security Command Center findings
gcloud scc findings list \
  --source="-" \
  --filter="state=ACTIVE" \
  --project=avian-voice-433417-d5 2>&1 | head -50
```

**GCP Console:**
1. Go to **Security → Security Command Center** → [Console link](https://console.cloud.google.com/security/command-center/findings?project=avian-voice-433417-d5)
2. Review findings under **Vulnerabilities** and **Threats**
3. Each finding has a **Remediation steps** section

---

## Step 8 — Log-Based Metrics Dashboard

Create a custom monitoring dashboard for Cloud Run security:

**GCP Console:**
1. Go to **Monitoring → Dashboards** → [Console link](https://console.cloud.google.com/monitoring/dashboards?project=avian-voice-433417-d5)
2. Click **Create dashboard** → name: `Cloud Run Security`
3. Add charts:
   - **Cloud Armor blocks over time** → metric: `request_count`, filter: `response_code=403`
   - **Rate-limited requests** → metric: `request_count`, filter: `response_code=429`
   - **Cloud Run request latency** → metric: `cloud_run_revision/request_latencies`
   - **Cloud Run error rate** → metric: `cloud_run_revision/request_count`, filter: `response_code_class=5xx`
   - **LB backend latency** → metric: `https/backend_latencies`

---

## Useful Monitoring URLs

| Dashboard | URL |
|---|---|
| Cloud Armor policy | https://console.cloud.google.com/net-security/securitypolicies/details/cloudrun-armor-policy?project=avian-voice-433417-d5 |
| LB monitoring | https://console.cloud.google.com/net-services/loadbalancing/details/global/ext-cloudrun-lb?project=avian-voice-433417-d5 |
| Cloud Run metrics | https://console.cloud.google.com/run/detail/europe-west1/hello/metrics?project=avian-voice-433417-d5 |
| Log Explorer | https://console.cloud.google.com/logs/query?project=avian-voice-433417-d5 |
| Security Command Center | https://console.cloud.google.com/security/command-center/findings?project=avian-voice-433417-d5 |
| Monitoring alerts | https://console.cloud.google.com/monitoring/alerting?project=avian-voice-433417-d5 |
