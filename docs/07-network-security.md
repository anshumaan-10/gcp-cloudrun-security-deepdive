# 07 — VPC & Network Security

---

## Network Topology Overview

```
Project: avian-voice-433417-d5

Networks:
  default  (auto-subnets)
    └── europe-west1  10.132.0.0/20  (VMs, LB frontend subnet)
    └── [deleted] proxy-only-subnet-ew1  10.10.0.0/23  (was for internal LB)

  custom-vpc  (manual subnets, for other workloads)
```

Our Cloud Run + external LB uses the **default VPC**.

---

## Firewall Rules Explained

GCP firewall rules are **stateful** — you only define ingress or egress rules; return traffic is automatically allowed.

### Check Current Firewall Rules

```bash
gcloud compute firewall-rules list \
  --project=avian-voice-433417-d5 \
  --format="table(name,direction,priority,sourceRanges,allowed[].map().firewall_rule().list():label=ALLOW,targetTags)"
```

### Default VPC Implied Rules

Every VPC has two implied rules that **cannot be deleted**:

| Rule | Direction | Priority | Action |
|---|---|---|---|
| `default-allow-internal` | Ingress | 65534 | Allow all internal VPC traffic |
| `default-deny-all-ingress` | Ingress | 65535 | Deny everything else |
| `default-allow-all-egress` | Egress | 65535 | Allow all outbound |

For the **default** network, GCP also creates these explicit rules:

| Rule | Allows |
|---|---|
| `default-allow-icmp` | Ping from anywhere |
| `default-allow-ssh` | SSH :22 from anywhere ← **should be restricted** |
| `default-allow-rdp` | RDP :3389 from anywhere ← **should be restricted** |
| `default-allow-internal` | All traffic between VPC resources |

---

## Step 1 — Restrict SSH Access

`default-allow-ssh` allows SSH from any IP (`0.0.0.0/0`). Since `test-vm` is deleted, this matters less, but it's good practice.

### Option A — Delete the rule entirely (if no VMs need SSH)

```bash
gcloud compute firewall-rules delete default-allow-ssh \
  --project=avian-voice-433417-d5 \
  --quiet
```

### Option B — Restrict to your office IP + IAP range

**Identity-Aware Proxy (IAP) for TCP forwarding** lets you SSH to VMs without a public IP — traffic goes through GCP's IAP proxy. Restrict SSH to only the IAP source IP range:

```bash
# Allow SSH only from IAP tunnel (35.235.240.0/20) + your IP
gcloud compute firewall-rules update default-allow-ssh \
  --source-ranges="35.235.240.0/20,YOUR_OFFICE_IP/32" \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Go to **VPC network → Firewall** → [Console link](https://console.cloud.google.com/networking/firewalls/list?project=avian-voice-433417-d5)
2. Click `default-allow-ssh` → **Edit**
3. **Source IPv4 ranges**: change `0.0.0.0/0` to `35.235.240.0/20`
4. Click **Save**

---

## Step 2 — Allow GCP Health Check Ranges

GCP health checkers probe your backends from these fixed IP ranges. If you block them, your backends show as **UNHEALTHY** and traffic stops flowing.

```bash
# Create firewall rule allowing GCP health checks (required for LB)
gcloud compute firewall-rules create allow-gcp-health-checks \
  --network=default \
  --action=allow \
  --direction=ingress \
  --source-ranges="35.191.0.0/16,130.211.0.0/22" \
  --rules=tcp \
  --description="Allow GCP load balancer health checks" \
  --project=avian-voice-433417-d5
```

> **Note:** For Serverless NEGs (Cloud Run), GCP does NOT send traditional health check probes — Cloud Run reports its own health to GCP. This rule is more relevant if you add VM-based backends in the future.

---

## Step 3 — VPC Flow Logs (Network Visibility)

VPC Flow Logs capture metadata about TCP/UDP flows entering and leaving your subnets. They don't capture payload content — only source IP, destination IP, protocol, bytes, packets, timestamps.

```bash
# Enable flow logs on the europe-west1 default subnet
gcloud compute networks subnets update default \
  --region=europe-west1 \
  --enable-flow-logs \
  --logging-aggregation-interval=INTERVAL_5_SEC \
  --logging-flow-sampling=0.5 \
  --logging-metadata=INCLUDE_ALL_METADATA \
  --project=avian-voice-433417-d5
```

**Parameters:**

| Parameter | Value | Meaning |
|---|---|---|
| `--logging-aggregation-interval` | `INTERVAL_5_SEC` | Aggregate flows every 5 seconds |
| `--logging-flow-sampling` | `0.5` | Sample 50% of flows (cost control) |
| `--logging-metadata` | `INCLUDE_ALL_METADATA` | Include GCE VM metadata in logs |

**GCP Console:**
1. Go to **VPC network → Subnets** → [Console link](https://console.cloud.google.com/networking/subnetworks/list?project=avian-voice-433417-d5)
2. Click the `default` subnet in `europe-west1`
3. Click **Edit**
4. **Flow logs** → toggle ON
5. Set sampling rate to `0.5` (50%)
6. Click **Save**

**Query flow logs:**
```bash
gcloud logging read \
  'resource.type="gce_subnetwork" AND resource.labels.subnetwork_name="default"' \
  --project=avian-voice-433417-d5 \
  --freshness=1h \
  --format="table(timestamp, jsonPayload.src_ip, jsonPayload.dest_ip, jsonPayload.bytes_sent)"
```

---

## Step 4 — Private Google Access

**Private Google Access** allows VMs that have NO external IP address to reach Google APIs and services (Cloud Storage, Pub/Sub, Secret Manager, etc.) over Google's internal network — without going through a NAT gateway or internet.

```bash
# Enable Private Google Access on the subnet
gcloud compute networks subnets update default \
  --region=europe-west1 \
  --enable-private-ip-google-access \
  --project=avian-voice-433417-d5
```

**Why it matters:**  
Without Private Google Access, a VM with no external IP (`--no-address`) cannot reach `storage.googleapis.com`, `secretmanager.googleapis.com`, etc. You'd need Cloud NAT. With Private Google Access enabled, the traffic routes internally via `199.36.153.4/30` (private.googleapis.com).

**GCP Console:**
1. Go to **VPC network → Subnets** → click `default` in `europe-west1`
2. Click **Edit**
3. Toggle **Private Google access** → ON
4. Click **Save**

---

## Step 5 — Cloud NAT (Outbound Internet for Private VMs)

If your Cloud Run service or VMs need to make **outbound internet requests** (calling external APIs, pulling packages) without having an external IP:

```bash
# Create a Cloud Router (required for Cloud NAT)
gcloud compute routers create europe-west1-router \
  --region=europe-west1 \
  --network=default \
  --project=avian-voice-433417-d5

# Create Cloud NAT on the router
gcloud compute routers nats create europe-west1-nat \
  --router=europe-west1-router \
  --region=europe-west1 \
  --auto-allocate-nat-external-ips \
  --nat-all-subnet-ip-ranges \
  --enable-logging \
  --project=avian-voice-433417-d5
```

> **Cloud Run already has outbound internet access built-in** — it doesn't need Cloud NAT unless you're on a custom VPC with restricted egress.

---

## Step 6 — VPC Service Controls (Advanced)

VPC Service Controls create a **security perimeter** around GCP APIs. Resources inside the perimeter can only access APIs that are also inside — preventing data exfiltration even if credentials are stolen.

Example risk without VPC-SC:
- Attacker steals a service account key
- Uses it from outside GCP to exfiltrate data from Cloud Storage

With VPC-SC:
- Access to Cloud Storage API is only allowed from inside the perimeter
- External key use → denied

```bash
# VPC-SC requires Organization-level Access Context Manager
# List existing perimeters
gcloud access-context-manager perimeters list \
  --policy=POLICY_NAME \
  --project=avian-voice-433417-d5

# This is an advanced feature — see:
# https://cloud.google.com/vpc-service-controls/docs/create-service-perimeters
```

---

## Step 7 — Secret Manager for Credentials

Never store secrets in environment variables, config files, or code. Use Secret Manager:

```bash
# Store a secret
echo -n "my-api-key-value" | gcloud secrets create my-api-key \
  --data-file=- \
  --project=avian-voice-433417-d5

# Grant Cloud Run SA access to the secret
gcloud secrets add-iam-policy-binding my-api-key \
  --member="serviceAccount:815278883793-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor" \
  --project=avian-voice-433417-d5

# Mount as environment variable in Cloud Run
gcloud run services update hello \
  --set-secrets="MY_API_KEY=my-api-key:latest" \
  --region=europe-west1 \
  --project=avian-voice-433417-d5
```

**GCP Console:**
1. Go to **Security → Secret Manager** → [Console link](https://console.cloud.google.com/security/secret-manager?project=avian-voice-433417-d5)
2. Click **Create secret**
3. Name: `my-api-key`, Value: paste your secret
4. Click **Create secret**
5. Go to **IAM** tab on the secret → **Add principal** → SA email → `Secret Manager Secret Accessor`
6. In **Cloud Run** → Edit service → **Variables & Secrets** tab → **Add secret reference**

---

## Network Security Checklist

```
[ ] SSH/RDP restricted to IAP range (35.235.240.0/20) or your IP only
[ ] No VMs with unnecessary public IPs
[ ] VPC Flow Logs enabled on production subnets
[ ] Private Google Access enabled (VMs can reach GCP APIs without NAT)
[ ] All secrets stored in Secret Manager (no plaintext in env vars or code)
[ ] Cloud Armor policy attached to external LB backend
[ ] Cloud Run ingress = internal-and-cloud-load-balancing (not "all")
```
