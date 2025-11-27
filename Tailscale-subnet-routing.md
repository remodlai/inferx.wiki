# Tailscale Subnet Routing for Cross-Cloud Pod Networking

**Last Updated:** 2025-11-26  
**Author:** Remodl AI Infrastructure Team  
**Purpose:** Enable pod-to-pod connectivity across AWS and HyperStack by routing pod traffic through Tailscale mesh network

---

## Overview

This guide configures Tailscale subnet routing to solve cross-cloud pod networking failures in hybrid Kubernetes clusters. When Flannel VXLAN cannot reliably route traffic between clouds due to asymmetric interface configurations, Tailscale provides an alternative path that bypasses the broken overlay network entirely.

**What You'll Build:**
- Tailscale Connector advertising Kubernetes pod and service CIDRs
- Cross-cloud pod-to-pod connectivity via Tailscale mesh
- Automatic routing for all current and future pods
- Cloud-init configuration for new nodes

**Problem This Solves:**
- PostgreSQL replicas stuck on "bootstrap from leader in progress"
- Cross-cloud `pg_basebackup` failures
- Any workload requiring direct pod-to-pod connectivity across clouds
- Flannel VXLAN routing failures due to mixed interface configurations

---

## Prerequisites

### Required Information

**Cluster Context:**
- kubectl context: `inferx-cluster` (adjust for your environment)
- Tailscale operator installed in `tailscale` namespace
- OAuth credentials configured for Tailscale operator

**Network CIDRs (K3S defaults):**
- Pod CIDR: `10.42.0.0/16`
- Service CIDR: `10.43.0.0/16`

**Tailscale Admin Access:**
- Access to https://login.tailscale.com/admin/machines
- Permission to approve subnet routes

**Verify Tailscale Operator is Running:**
```bash
kubectl --context inferx-cluster get pods -n tailscale

# Expected output:
# NAME                        READY   STATUS    RESTARTS   AGE
# operator-xxxxxxxxx-xxxxx    1/1     Running   0          1d
```

---

## Step 1: Identify Pod CIDRs

First, understand your cluster's pod CIDR allocation:

```bash
kubectl --context inferx-cluster get nodes \
  -o custom-columns='NAME:.metadata.name,POD_CIDR:.spec.podCIDR,CLOUD:.metadata.labels.cloud'
```

**Expected Output:**
```
NAME                            POD_CIDR        CLOUD
inferx-cpu-worker-1-e09de9af    10.42.0.0/24    aws
inferx-cpu-worker-2-a7b3c2d1    10.42.8.0/24    aws
gpu-workerx                     10.42.16.0/24   hyperstack
```

**Note:** K3S allocates /24 subnets from the 10.42.0.0/16 range. New nodes receive the next available /24 (10.42.24.0/24, 10.42.32.0/24, etc.). Advertising the entire /16 covers all current and future allocations.

---

## Step 2: Create Tailscale Connector

The Tailscale operator's `Connector` CRD creates a subnet router that advertises routes to the Tailscale network.

### 2.1: Apply Connector Resource

```bash
kubectl --context inferx-cluster apply -f - <<'EOF'
apiVersion: tailscale.com/v1alpha1
kind: Connector
metadata:
  name: k8s-pod-network
  namespace: tailscale
spec:
  hostname: inferx-pod-router
  subnetRouter:
    advertiseRoutes:
      - 10.42.0.0/16    # Pod CIDR - covers all node pod subnets
      - 10.43.0.0/16    # Service CIDR - enables service IP routing
EOF
```

**Expected Output:**
```
connector.tailscale.com/k8s-pod-network created
```

### 2.2: Verify Connector Pod Created

```bash
kubectl --context inferx-cluster get pods -n tailscale -l tailscale.com/parent-resource=k8s-pod-network
```

**Expected Output:**
```
NAME                              READY   STATUS    RESTARTS   AGE
k8s-pod-network-router-0          1/1     Running   0          30s
```

### 2.3: Check Connector Status

```bash
kubectl --context inferx-cluster get connector k8s-pod-network -n tailscale -o yaml
```

Look for `status.conditions` showing the connector is ready:
```yaml
status:
  conditions:
  - type: ConnectorReady
    status: "True"
```

---

## Step 3: Approve Routes in Tailscale Admin Console

The Connector advertises routes, but Tailscale requires explicit approval before other nodes accept them.

### 3.1: Open Tailscale Admin Console

Navigate to: https://login.tailscale.com/admin/machines

### 3.2: Find the Router Machine

Look for a machine named **inferx-pod-router** (the hostname specified in the Connector spec).

### 3.3: Edit Route Settings

1. Click the three-dot menu (⋮) next to inferx-pod-router
2. Select **"Edit route settings..."**
3. You'll see the advertised routes listed:
   - `10.42.0.0/16`
   - `10.43.0.0/16`

### 3.4: Enable Routes

Toggle **both routes to enabled** (green/on state).

**Screenshot Reference:**
```
┌─────────────────────────────────────────────────────┐
│ Edit route settings for inferx-pod-router           │
├─────────────────────────────────────────────────────┤
│ Subnet routes                                       │
│                                                     │
│ ☑ 10.42.0.0/16    [Enabled]                        │
│ ☑ 10.43.0.0/16    [Enabled]                        │
│                                                     │
│                              [Cancel] [Save]        │
└─────────────────────────────────────────────────────┘
```

Click **Save**.

### 3.5: Verify Routes Approved

The machine entry should now show "Routing 10.42.0.0/16, 10.43.0.0/16" or similar indication that routes are active.

---

## Step 4: Enable Route Acceptance on Existing Nodes

Each node must be configured to accept advertised routes from other Tailscale machines.

### 4.1: List All Cluster Nodes

```bash
kubectl --context inferx-cluster get nodes -o wide
```

### 4.2: Enable Accept-Routes on Each Node

**SSH to each node** and run:

```bash
sudo tailscale set --accept-routes=true
```

**Alternative** (if you need to re-authenticate or set multiple flags):
```bash
sudo tailscale up --accept-routes
```

**Verify on each node:**
```bash
tailscale status
```

Look for the subnet routes in the output:
```
# Subnet routes
10.42.0.0/16    inferx-pod-router    -
10.43.0.0/16    inferx-pod-router    -
```

### 4.3: Quick Script for Multiple Nodes

If you have SSH access configured, run from your workstation:

```bash
# List of node Tailscale IPs or hostnames
NODES=(
  "inferx-cpu-worker-1-e09de9af"
  "inferx-cpu-worker-2-a7b3c2d1"
  "gpu-workerx"
)

for node in "${NODES[@]}"; do
  echo "Enabling accept-routes on $node..."
  ssh ubuntu@$node "sudo tailscale set --accept-routes=true"
done
```

---

## Step 5: Verify Cross-Cloud Connectivity

### 5.1: Get Pod IPs from Both Clouds

```bash
# Get an AWS pod IP
AWS_POD_IP=$(kubectl --context inferx-cluster get pod auditdb-pg-aws-6cqz-0 \
  -o jsonpath='{.status.podIP}')
echo "AWS Pod IP: $AWS_POD_IP"

# Get a HyperStack pod IP  
HS_POD_IP=$(kubectl --context inferx-cluster get pod -l cloud=hyperstack \
  -o jsonpath='{.items[0].status.podIP}' 2>/dev/null || \
  kubectl --context inferx-cluster get pod auditdb-pg-hyperstack-xhmz-0 \
  -o jsonpath='{.status.podIP}')
echo "HyperStack Pod IP: $HS_POD_IP"
```

### 5.2: Test Connectivity from HyperStack Node to AWS Pod

```bash
# SSH to HyperStack node
ssh ubuntu@gpu-workerx

# Ping AWS pod IP (should work via Tailscale now)
ping -c 3 10.42.0.50  # Replace with actual AWS pod IP

# Expected output:
# PING 10.42.0.50 (10.42.0.50) 56(84) bytes of data.
# 64 bytes from 10.42.0.50: icmp_seq=1 ttl=64 time=45.2 ms
# 64 bytes from 10.42.0.50: icmp_seq=2 ttl=64 time=44.8 ms
# 64 bytes from 10.42.0.50: icmp_seq=3 ttl=64 time=45.1 ms
```

### 5.3: Test Connectivity from AWS Node to HyperStack Pod

```bash
# SSH to AWS node
ssh ubuntu@inferx-cpu-worker-1-e09de9af

# Ping HyperStack pod IP
ping -c 3 10.42.16.50  # Replace with actual HyperStack pod IP

# Expected: Similar successful ping responses
```

### 5.4: Verify Route Path

Check that traffic routes through Tailscale:

```bash
# On any node
ip route get 10.42.16.50  # HyperStack pod IP from AWS node

# Expected output should show tailscale0 interface:
# 10.42.16.50 via 100.x.x.x dev tailscale0 src 100.x.x.x
```

---

## Step 6: Restart Stuck Pods

With routing fixed, restart the pods that were stuck on bootstrap:

```bash
kubectl --context inferx-cluster delete pod \
  auditdb-pg-hyperstack-xhmz-0 \
  secretdb-pg-hyperstack-sfrt-0 \
  keycloak-pg-aws-vn64-0
```

### 6.1: Monitor Bootstrap Progress

```bash
# Watch pod status
kubectl --context inferx-cluster get pods -w | grep pg-

# Check logs for successful bootstrap
kubectl --context inferx-cluster logs auditdb-pg-hyperstack-xhmz-0 -c database --tail=20
```

**Expected Successful Output:**
```
INFO: trying to bootstrap from leader 'auditdb-pg-aws-6cqz-0'
INFO: bootstrap from leader 'auditdb-pg-aws-6cqz-0' in progress
INFO: replica has been created using pg_basebackup
INFO: bootstrapped from leader 'auditdb-pg-aws-6cqz-0'
INFO: establishing a new patroni connection to the postgres cluster
INFO: no action. I am (auditdb-pg-hyperstack-xhmz-0), a secondary, and following a leader
```

### 6.2: Verify All Pods Ready

```bash
kubectl --context inferx-cluster get pods | grep pg-
```

**Expected Output (all 4/4):**
```
auditdb-pg-aws-6cqz-0             4/4     Running   0   1h
auditdb-pg-hyperstack-xhmz-0      4/4     Running   0   5m
keycloak-pg-aws-vn64-0            4/4     Running   0   5m
keycloak-pg-hyperstack-rwjf-0     4/4     Running   0   1h
secretdb-pg-aws-95hw-0            4/4     Running   0   1h
secretdb-pg-hyperstack-sfrt-0     4/4     Running   0   5m
```

---

## Step 7: Update Cloud-Init for New Nodes

To ensure new nodes automatically accept routes, update your cloud-init templates.

### 7.1: AWS Node Cloud-Init Addition

Add to your AWS node cloud-init script:

```bash
# Tailscale setup with route acceptance
curl -fsSL https://tailscale.com/install.sh | sh

tailscale up \
  --authkey=${TAILSCALE_AUTHKEY} \
  --accept-routes \
  --advertise-tags=tag:k8s-aws
```

### 7.2: HyperStack Node Cloud-Init Addition

Add to your HyperStack node cloud-init script:

```bash
# Tailscale setup with route acceptance
curl -fsSL https://tailscale.com/install.sh | sh

tailscale up \
  --authkey=${TAILSCALE_AUTHKEY} \
  --accept-routes \
  --advertise-tags=tag:k8s-hyperstack
```

### 7.3: Complete Cloud-Init Example (K3S Agent)

```yaml
#cloud-config
write_files:
  - path: /etc/rancher/k3s/config.yaml
    content: |
      node-name: ${NODE_NAME}
      server: https://${K3S_SERVER}:6443
      token: ${K3S_TOKEN}
      node-label:
        - "cloud=hyperstack"
      flannel-iface: ens3

runcmd:
  # Install Tailscale
  - curl -fsSL https://tailscale.com/install.sh | sh
  
  # Join Tailscale with route acceptance
  - tailscale up --authkey=${TAILSCALE_AUTHKEY} --accept-routes --advertise-tags=tag:k8s-hyperstack
  
  # Install K3S agent
  - curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="agent" sh -
```

---

## Troubleshooting

### Issue: Connector Pod Not Starting

**Error:**
```
kubectl get pods -n tailscale
# k8s-pod-network-router-0    0/1     CrashLoopBackOff
```

**Cause:** OAuth credentials missing or invalid.

**Solution:**
```bash
# Check operator logs
kubectl --context inferx-cluster logs -n tailscale deployment/operator

# Verify OAuth secret exists
kubectl --context inferx-cluster get secret -n tailscale operator-oauth

# Re-create if needed
kubectl --context inferx-cluster delete secret -n tailscale operator-oauth
kubectl --context inferx-cluster create secret generic operator-oauth \
  -n tailscale \
  --from-literal=client_id=$TAILSCALE_CLIENT_ID \
  --from-literal=client_secret=$TAILSCALE_CLIENT_SECRET
```

---

### Issue: Routes Not Appearing in Tailscale Admin

**Symptom:** inferx-pod-router machine exists but shows no routes to approve.

**Cause:** Connector spec may have syntax errors or operator didn't process it.

**Solution:**
```bash
# Check Connector status
kubectl --context inferx-cluster describe connector k8s-pod-network -n tailscale

# Look for events indicating errors
kubectl --context inferx-cluster get events -n tailscale --sort-by='.lastTimestamp'

# Delete and recreate if needed
kubectl --context inferx-cluster delete connector k8s-pod-network -n tailscale
# Then re-apply from Step 2
```

---

### Issue: Ping Works but Application Traffic Fails

**Symptom:** `ping` to cross-cloud pod succeeds, but TCP connections (PostgreSQL 5432) fail.

**Cause:** Firewall rules blocking application ports.

**Solution:**
```bash
# Test specific port connectivity
nc -zv 10.42.0.50 5432

# If blocked, check:
# 1. AWS Security Group - allow TCP 5432 from 100.64.0.0/10 (Tailscale range)
# 2. HyperStack firewall - allow TCP 5432 from 100.64.0.0/10
# 3. Node iptables - ensure FORWARD chain allows traffic
```

---

### Issue: Routes Accepted But Traffic Still Fails

**Symptom:** `tailscale status` shows routes, but `ip route get` shows wrong interface.

**Cause:** Local routes taking precedence over Tailscale routes.

**Solution:**
```bash
# Check route priority
ip route show | grep 10.42

# If flannel route exists with lower metric, traffic bypasses Tailscale
# You may see:
# 10.42.0.0/16 dev flannel.1 proto kernel scope link src 10.42.16.0

# Verify Tailscale route is being used for cross-cloud traffic
ip route get 10.42.0.50 from 10.42.16.1

# Traffic should route via tailscale0 for cross-cloud destinations
```

For intra-cloud traffic (HyperStack pod to HyperStack pod), the local flannel route is correct and provides better performance. Tailscale routes should only be used for cross-cloud traffic.

---

### Issue: New Node Not Accepting Routes

**Symptom:** New node can't reach pods on other cloud.

**Cause:** Cloud-init missing `--accept-routes` flag.

**Solution:**
```bash
# SSH to new node
ssh ubuntu@new-node

# Enable route acceptance
sudo tailscale set --accept-routes=true

# Verify routes appear
tailscale status | grep -A5 "Subnet routes"

# Update cloud-init template to prevent recurrence (Step 7)
```

---

## How It Works

### Traffic Flow Comparison

**Before (Broken Flannel VXLAN):**
```
HyperStack Pod                                    AWS Pod
    │                                                │
    ▼                                                ▼
flannel.1 (VXLAN)                           flannel.1 (VXLAN)
    │                                                │
    ▼                                                ▼
ens3 (VPC: 10.0.1.35)  ──── ✗ No Route ────  tailscale0 (100.x.x.x)
```

**After (Tailscale Subnet Routing):**
```
HyperStack Pod                                    AWS Pod
    │                                                │
    ▼                                                ▼
  kernel routing table                        kernel routing table
    │ (10.42.0.0/16 via tailscale)                  │
    ▼                                                ▼
tailscale0  ◄───── Tailscale Mesh (encrypted) ─────► tailscale0
   (100.x)                                          (100.x)
```

### Why This Works

1. **Tailscale Connector** creates a subnet router pod that advertises routes
2. **Route approval** in Tailscale admin enables the routes network-wide
3. **Accept-routes** on each node installs routes pointing to Tailscale interface
4. **Kernel routing** directs pod CIDR traffic through Tailscale instead of Flannel
5. **Tailscale mesh** handles encryption, NAT traversal, and reliable delivery

### Performance Characteristics

| Path | Latency | Bandwidth | Use Case |
|------|---------|-----------|----------|
| Intra-HyperStack (flannel) | <1ms | 15 Gbps | GPU pod to GPU pod |
| Intra-AWS (flannel) | <1ms | 10 Gbps | CPU pod to CPU pod |
| Cross-cloud (Tailscale) | 50-200ms | 1-2 Gbps | PostgreSQL replication |

Cross-cloud traffic has higher latency but sufficient bandwidth for replication and control plane operations.

---

## Automation: Verify All Nodes Script

Save this script to verify and fix route acceptance across all nodes:

```bash
#!/bin/bash
# verify-tailscale-routes.sh

CONTEXT="inferx-cluster"

echo "=== Checking Tailscale Connector ==="
kubectl --context $CONTEXT get connector -n tailscale

echo ""
echo "=== Checking Router Pod ==="
kubectl --context $CONTEXT get pods -n tailscale -l tailscale.com/parent-resource=k8s-pod-network

echo ""
echo "=== Node Pod CIDRs ==="
kubectl --context $CONTEXT get nodes -o custom-columns='NAME:.metadata.name,POD_CIDR:.spec.podCIDR,CLOUD:.metadata.labels.cloud'

echo ""
echo "=== Testing Cross-Cloud Connectivity ==="

# Get sample pod IPs
AWS_POD=$(kubectl --context $CONTEXT get pods -l cloud=aws -o jsonpath='{.items[0].metadata.name}' 2>/dev/null)
HS_POD=$(kubectl --context $CONTEXT get pods -l cloud=hyperstack -o jsonpath='{.items[0].metadata.name}' 2>/dev/null)

if [ -n "$AWS_POD" ] && [ -n "$HS_POD" ]; then
  AWS_IP=$(kubectl --context $CONTEXT get pod $AWS_POD -o jsonpath='{.status.podIP}')
  HS_IP=$(kubectl --context $CONTEXT get pod $HS_POD -o jsonpath='{.status.podIP}')
  
  echo "AWS Pod: $AWS_POD ($AWS_IP)"
  echo "HyperStack Pod: $HS_POD ($HS_IP)"
  
  echo ""
  echo "Test: HyperStack → AWS (from $HS_POD to $AWS_IP)"
  kubectl --context $CONTEXT exec $HS_POD -- ping -c 1 -W 5 $AWS_IP 2>/dev/null && echo "✅ SUCCESS" || echo "❌ FAILED"
  
  echo ""
  echo "Test: AWS → HyperStack (from $AWS_POD to $HS_IP)"
  kubectl --context $CONTEXT exec $AWS_POD -- ping -c 1 -W 5 $HS_IP 2>/dev/null && echo "✅ SUCCESS" || echo "❌ FAILED"
else
  echo "Could not find pods with cloud labels for testing"
fi
```

---

## Important Notes

### Security Considerations

1. **Route approval is a trust decision** - Only approve routes from Connectors you control
2. **Pod network exposure** - Approving 10.42.0.0/16 makes all pods reachable from the tailnet
3. **Service exposure** - Approving 10.43.0.0/16 makes ClusterIP services reachable
4. **ACLs recommended** - Use Tailscale ACLs to restrict which machines can access pod/service CIDRs

### Maintenance Checklist

- [ ] Connector deployed and running in `tailscale` namespace
- [ ] Routes approved in Tailscale admin console
- [ ] All existing nodes have `--accept-routes` enabled
- [ ] Cloud-init templates updated with `--accept-routes`
- [ ] Cross-cloud connectivity verified with ping test
- [ ] Application-level connectivity verified (PostgreSQL replication working)

### What This Doesn't Change

- **Intra-cloud traffic** still uses Flannel (faster, lower latency)
- **Service DNS** still handled by CoreDNS
- **Pod scheduling** unaffected - pods still schedule based on node selectors/affinities
- **CNI** remains Flannel - Tailscale supplements, doesn't replace

---

## References

- Tailscale Kubernetes Operator: https://tailscale.com/kb/1236/kubernetes-operator
- Tailscale Subnet Routers: https://tailscale.com/kb/1019/subnets
- Tailscale Connector CRD: https://tailscale.com/kb/1236/kubernetes-operator#connector
- K3S Networking: https://docs.k3s.io/networking

---

**End of Guide**