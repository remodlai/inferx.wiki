# K3S Hybrid Cloud Setup Guide
## AWS + HyperStack with WireGuard Native Backend

**Last Updated:** December 2025  
**Tested Version:** K3S v1.33.6+k3s1

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Prerequisites](#prerequisites)
3. [Network Design](#network-design)
4. [Tailscale Configuration](#tailscale-configuration)
5. [Control Plane Setup](#control-plane-setup)
6. [AWS Worker Setup](#aws-worker-setup)
7. [HyperStack GPU Worker Setup](#hyperstack-gpu-worker-setup)
8. [Post-Installation Configuration](#post-installation-configuration)
9. [Verification Steps](#verification-steps)
10. [Velero Backup Setup](#velero-backup-setup)
11. [Rancher Integration](#rancher-integration)
12. [Troubleshooting](#troubleshooting)
13. [What NOT To Do](#what-not-to-do)

---

## Architecture Overview

### Why This Architecture?

This setup solves a specific problem: running a Kubernetes cluster across two cloud providers (AWS and HyperStack) where:

- **HyperStack** provides bare-metal GPU VMs with fast internal VPC networking (8-15 GB/s)
- **AWS** provides control plane and CPU workers
- Cross-cloud traffic must traverse the internet (via Tailscale at ~1.5 GB/s)

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **WireGuard Native Backend** | K3S manages its own WireGuard mesh for CNI traffic using public IP tunnels. |
| **Tailscale for SSH Access Only** | Provides stable SSH access to nodes. **NOT used for K8s networking** - causes HTTP/2 connection drops. |
| **Docker Runtime** | Required for specific workloads. Can use containerd if not needed. |
| **Dual IP Configuration** | `node-ip` = VPC IP (fast local), `node-external-ip` = **Public IP** (cross-cloud WireGuard tunnels) |

### Traffic Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              AWS VPC                                     │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐      │
│  │ Control Plane   │    │ CPU Worker 1    │    │ CPU Worker 2    │      │
│  │ 172.31.4.125    │◄──►│ 172.31.3.85     │◄──►│ 172.31.80.204   │      │
│  │ (VPC - FAST)    │    │ (VPC - FAST)    │    │ (VPC - FAST)    │      │
│  └────────┬────────┘    └────────┬────────┘    └────────┬────────┘      │
│           │                      │                      │                │
│           │ 100.115.80.116       │ 100.115.6.104        │ 100.108.75.47  │
│           │ (Tailscale)          │ (Tailscale)          │ (Tailscale)    │
└───────────┼──────────────────────┼──────────────────────┼────────────────┘
            │                      │                      │
            │         WireGuard over Tailscale IPs        │
            │              (Cross-Cloud CNI)              │
            │                      │                      │
┌───────────┼──────────────────────────────────────────────────────────────┐
│           │              HyperStack VPC                                   │
│           │                      │                                        │
│           │ 100.106.125.92       │                                        │
│           │ (Tailscale)          │                                        │
│  ┌────────▼────────┐    ┌─────────────────┐                              │
│  │ GPU Worker 1    │◄──►│ GPU Worker 2    │   Future GPU nodes           │
│  │ 10.0.1.231      │    │ 10.0.1.x        │   use VPC for GPU-to-GPU     │
│  │ (VPC - FAST)    │    │ (VPC - FAST)    │   traffic (8-15 GB/s)        │
│  └─────────────────┘    └─────────────────┘                              │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Prerequisites

### Required Accounts & Access

- [ ] AWS account with EC2, SSM access
- [ ] HyperStack account with GPU VM access
- [ ] Tailscale account (admin access for ACLs)
- [ ] Domain with DNS control (for ingress)

### Required Tools (Local Machine)

```bash
# macOS
brew install kubectl velero awscli

# Verify
kubectl version --client
velero version --client-only
aws --version
```

### Node Requirements

| Node Type | OS | Min RAM | Min CPU | Notes |
|-----------|-----|---------|---------|-------|
| Control Plane | Ubuntu 22.04/24.04 | 4GB | 2 cores | AWS t3.medium or larger |
| CPU Worker | Ubuntu 22.04/24.04 | 8GB | 4 cores | AWS t3.large or larger |
| GPU Worker | Ubuntu 22.04 | 32GB+ | 8+ cores | HyperStack with NVIDIA GPUs |

### Required Ports

| Port | Protocol | Purpose | Direction |
|------|----------|---------|-----------|
| 6443 | TCP | Kubernetes API | Inbound to control plane |
| 10250 | TCP | Kubelet | All nodes |
| 51820 | UDP | WireGuard CNI | All nodes |
| 41641 | UDP | Tailscale | All nodes |
| 8472 | UDP | Flannel VXLAN (fallback) | All nodes |

---

## Network Design

### IP Allocation

```yaml
Pod CIDR:     10.42.0.0/16   # Managed by Flannel
Service CIDR: 10.43.0.0/16   # Managed by K3S
AWS VPC:      172.31.0.0/16  # AWS default VPC
HyperStack:   10.0.1.0/24    # HyperStack VPC
Tailscale:    100.64.0.0/10  # Tailscale CGNAT range
```

### Node IP Assignment Strategy

| Cloud | node-ip (Internal) | node-external-ip | Why |
|-------|-------------------|------------------|-----|
| AWS | VPC IP (172.31.x.x) | **Public IP** (e.g., 3.239.x.x) | AWS nodes in same VPC use fast local routing. WireGuard tunnels use public IPs. |
| HyperStack | VPC IP (10.0.1.x) | **Public IP** (e.g., 185.216.x.x) | GPU nodes in same VPC use fast local routing. WireGuard tunnels use public IPs. |

**Critical:** The `node-ip` determines how pods on the same node communicate. The `node-external-ip` **MUST be the actual public IP** - WireGuard establishes encrypted tunnels between these IPs for cross-cloud traffic. Using Tailscale IPs here causes HTTP/2 connection drops and kubelet instability.

---

## Tailscale Configuration

### Step 1: Generate Auth Key

1. Go to https://login.tailscale.com/admin/settings/keys
2. Generate auth key:
   - **Reusable:** Yes
   - **Expiration:** 90 days (or as needed)
   - **Tags:** Optional, for ACL management

Save the key: `tskey-auth-XXXXX-YYYYY`

### Step 2: Configure ACLs

Go to https://login.tailscale.com/admin/acls and add:

```json
{
  "autoApprovers": {
    "routes": {
      "10.42.0.0/16": ["your-email@domain.com"],
      "10.43.0.0/16": ["your-email@domain.com"]
    }
  },
  "acls": [
    {
      "action": "accept",
      "src": ["*"],
      "dst": ["*:*"]
    }
  ],
  "ssh": [
    {
      "action": "accept",
      "src": ["autogroup:member"],
      "dst": ["autogroup:self"],
      "users": ["autogroup:nonroot", "root", "ubuntu"]
    }
  ]
}
```

**Why autoApprovers?** K3S advertises pod subnets via Tailscale. Without auto-approval, you'd manually approve each node's routes.

### Step 3: Install Tailscale on Each Node

Run on **every** node before K3S installation:

```bash
# Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

# Authenticate with SSH enabled
sudo tailscale up --authkey=tskey-auth-XXXXX-YYYYY --ssh

# Verify
tailscale ip -4  # Should return 100.x.x.x
tailscale status # Should show other nodes
```

### Step 4: Enable Route Acceptance

On **every** node:

```bash
sudo tailscale set --accept-routes=true
```

**Why?** Nodes need to accept advertised routes from other nodes for pod networking to work.

### Step 5: Set MTU for Cross-Cloud Reliability (CRITICAL)

The default Tailscale MTU can cause TLS handshake failures between the API server and kubelets on cross-cloud nodes. This manifests as `kubectl logs` timeouts and pod communication issues.

**Create a systemd service on EVERY node:**

```bash
cat << 'EOF' | sudo tee /etc/systemd/system/tailscale-mtu.service
[Unit]
Description=Set Tailscale MTU for cross-cloud K3S
After=tailscaled.service
Wants=tailscaled.service

[Service]
Type=oneshot
ExecStart=/bin/sh -c "sleep 5 && /sbin/ip link set tailscale0 mtu 1280"
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now tailscale-mtu.service
```

**Verify:**
```bash
ip link show tailscale0 | grep mtu  # Should show 1280
```

**Why 1280?** This is the IPv6 minimum MTU, guaranteed to work across any network path. Larger packets can get fragmented and dropped when traversing multiple encapsulation layers (Tailscale WireGuard + cloud networking).

See `tailscale-mtu-troubleshooting-guide.md` for detailed diagnosis and troubleshooting.

---

## Control Plane Setup

### Step 1: Gather IP Information

```bash
# SSH to control plane node
ssh ubuntu@<PUBLIC_IP>

# Get Public IP (from AWS console or command)
curl -s http://169.254.169.254/latest/meta-data/public-ipv4
# Example output: 3.239.226.198

# Get VPC IP (internal) - AWS uses ens5, HyperStack uses ens3
ip -4 addr show ens5 | grep -oP '(?<=inet\s)\d+(\.\d+){3}'
# Example output: 172.31.4.125
```

### Step 2: Create K3S Configuration

```bash
sudo mkdir -p /etc/rancher/k3s

cat << 'EOF' | sudo tee /etc/rancher/k3s/config.yaml
# K3S Control Plane Configuration
# ================================

# Cluster token - all nodes must use the same token
token: YOUR_SECURE_TOKEN

# Network configuration
node-ip: 172.31.4.125           # VPC IP - for local traffic
node-external-ip: 3.239.226.198 # **PUBLIC IP** - for WireGuard tunnels

# CNI Backend - WireGuard for encrypted cross-cloud communication
flannel-backend: wireguard-native
flannel-external-ip: true

# Container runtime
docker: true

# Optional: Disable default ingress if using custom
# disable:
#   - traefik
EOF
```

### Step 3: Install K3S Server

```bash
curl -sfL https://get.k3s.io | sh -s - server
```

### Step 4: Verify Installation

```bash
# Check service status
sudo systemctl status k3s

# Check node status
sudo kubectl get nodes -o wide

# Expected output:
# NAME             STATUS   ROLES                  INTERNAL-IP     EXTERNAL-IP
# inferx-control   Ready    control-plane,master   172.31.4.125    3.239.226.198
```

### Step 5: Re-enable Tailscale SSH (if needed)

K3S installation may reset Tailscale settings:

```bash
sudo tailscale set --ssh=true
```

To make this persistent, create a systemd drop-in:

```bash
sudo mkdir -p /etc/systemd/system/k3s.service.d

cat << 'EOF' | sudo tee /etc/systemd/system/k3s.service.d/tailscale-ssh.conf
[Service]
ExecStartPost=/usr/bin/tailscale set --ssh=true
EOF

sudo systemctl daemon-reload
```

---

## AWS Worker Setup

Repeat for each AWS worker node.

### Step 1: Gather IP Information

```bash
ssh ubuntu@<PUBLIC_IP>

# Get this worker's public IP
curl -s http://169.254.169.254/latest/meta-data/public-ipv4
# Example: 3.216.23.173

# Get VPC IP
ip -4 addr show ens5 | grep -oP '(?<=inet\s)\d+(\.\d+){3}'
# Example: 172.31.3.85
```

### Step 2: Create K3S Configuration

```bash
sudo mkdir -p /etc/rancher/k3s

cat << 'EOF' | sudo tee /etc/rancher/k3s/config.yaml
# K3S Worker Configuration - AWS
# ==============================

# Must match control plane token
token: YOUR_SECURE_TOKEN

# Control plane connection - use VPC IP (same cloud = fast)
server: https://172.31.4.125:6443

# Network configuration
node-ip: 172.31.3.85             # VPC IP - for local traffic
node-external-ip: 3.216.23.173   # **PUBLIC IP** - for WireGuard tunnels

# Container runtime
docker: true
EOF
```

### Step 3: Install K3S Agent

```bash
curl -sfL https://get.k3s.io | sh -s - agent
```

### Step 4: Verify on Control Plane

```bash
sudo kubectl get nodes -o wide
```

---

## HyperStack GPU Worker Setup

### Important Differences from AWS

- Network interface is `ens3` (not `ens5`)
- VPC subnet is `10.0.1.0/24` (not `172.31.0.0/16`)
- Docker version may differ

### Step 1: Gather IP Information

```bash
ssh ubuntu@<PUBLIC_IP>

# Get this worker's public IP (from HyperStack dashboard or API)
# Example: 185.216.21.197

# Get VPC IP - note: ens3 for HyperStack
ip -4 addr show ens3 | grep -oP '(?<=inet\s)\d+(\.\d+){3}'
# Example: 10.0.1.231
```

### Step 2: Create K3S Configuration

```bash
sudo mkdir -p /etc/rancher/k3s

cat << 'EOF' | sudo tee /etc/rancher/k3s/config.yaml
# K3S Worker Configuration - HyperStack GPU
# ==========================================

# Must match control plane token
token: YOUR_SECURE_TOKEN

# Control plane connection - use control plane PUBLIC IP (cross-cloud)
server: https://3.239.226.198:6443

# Network configuration - CRITICAL for GPU performance
node-ip: 10.0.1.231              # HyperStack VPC IP - GPU-to-GPU uses this (FAST)
node-external-ip: 185.216.21.197 # **PUBLIC IP** - for WireGuard tunnels

# Container runtime
docker: true

# Optional: GPU-specific labels
# kubelet-arg:
#   - "node-labels=gpu.type=a6000"
#   - "node-labels=gpu.count=4"
EOF
```

### Step 3: Install K3S Agent

```bash
curl -sfL https://get.k3s.io | sh -s - agent
```

### Step 4: Verify GPU Detection (if applicable)

```bash
# Check NVIDIA runtime is available
nvidia-smi

# After K3S install, verify docker can see GPUs
docker run --rm --gpus all nvidia/cuda:11.0-base nvidia-smi
```

---

## Post-Installation Configuration

### CoreDNS External DNS Fix

By default, CoreDNS forwards to `/etc/resolv.conf` which may not work in all environments.

```bash
# On control plane
sudo kubectl patch configmap coredns -n kube-system --type merge -p '{
  "data": {
    "Corefile": ".:53 {\n    errors\n    health\n    ready\n    kubernetes cluster.local in-addr.arpa ip6.arpa {\n      pods insecure\n      fallthrough in-addr.arpa ip6.arpa\n    }\n    hosts /etc/coredns/NodeHosts {\n      ttl 60\n      reload 15s\n      fallthrough\n    }\n    prometheus :9153\n    cache 30\n    loop\n    reload\n    loadbalance\n    import /etc/coredns/custom/*.override\n    forward . 8.8.8.8 1.1.1.1\n}\nimport /etc/coredns/custom/*.server\n"
  }
}'

# Restart CoreDNS
sudo kubectl rollout restart deployment coredns -n kube-system
```

### Extract Kubeconfig

For local kubectl access:

```bash
# On control plane - use control plane's PUBLIC IP
sudo cat /etc/rancher/k3s/k3s.yaml | sed 's/127.0.0.1/3.239.226.198/'
```

Save output to `~/.kube/config` on your local machine.

---

## Verification Steps

Run these tests to verify the cluster is working correctly.

### Test 1: Node Status

```bash
kubectl get nodes -o wide
```

**Expected:** All nodes Ready, correct Internal/External IPs.

### Test 2: DNS Resolution

```bash
kubectl run dns-test --image=busybox --rm -it --restart=Never -- nslookup google.com
```

**Expected:** Successful DNS resolution via 10.43.0.10.

### Test 3: Service Routing

```bash
kubectl run svc-test --image=busybox --rm -it --restart=Never -- wget -qO- --timeout=5 https://kubernetes.default.svc:443
```

**Expected:** 401 Unauthorized (connection works, just not authenticated).

### Test 4: Cross-Cloud Pod Connectivity

```bash
# Create test pods on different clouds
kubectl run test-aws --image=busybox --restart=Never \
  --overrides='{"spec":{"nodeSelector":{"kubernetes.io/hostname":"inferx-cpu-worker-1"}}}' \
  -- sleep 3600

kubectl run test-gpu --image=busybox --restart=Never \
  --overrides='{"spec":{"nodeSelector":{"kubernetes.io/hostname":"gpu-workerx2"}}}' \
  -- sleep 3600

# Wait for pods
kubectl wait --for=condition=Ready pod/test-aws pod/test-gpu --timeout=60s

# Get pod IPs
kubectl get pods -o wide

# Test connectivity (replace IPs with actual pod IPs)
kubectl exec test-aws -- ping -c 3 <GPU_POD_IP>
kubectl exec test-gpu -- ping -c 3 <AWS_POD_IP>

# Cleanup
kubectl delete pod test-aws test-gpu
```

**Expected:** ~15-20ms latency between AWS and HyperStack pods.

---

## Velero Backup Setup

### Create Credentials File

```bash
cat > /tmp/velero-credentials << 'EOF'
[default]
aws_access_key_id=YOUR_ACCESS_KEY
aws_secret_access_key=YOUR_SECRET_KEY
EOF
```

### Install Velero

```bash
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.11.0 \
  --bucket YOUR_BUCKET_NAME \
  --backup-location-config region=us-east-1 \
  --snapshot-location-config region=us-east-1 \
  --secret-file /tmp/velero-credentials

# Clean up credentials
rm /tmp/velero-credentials
```

### Verify Velero

```bash
# Check pod status
kubectl get pods -n velero

# Check backup location
velero backup-location get

# List existing backups
velero backup get
```

### Create Initial Backup

```bash
velero backup create clean-cluster-$(date +%Y%m%d-%H%M%S) --wait
```

---

## Rancher Integration

### Import Cluster into Rancher

1. Access Rancher UI (e.g., https://infra-hub-307.remodl.ai)
2. Navigate to **Cluster Management** → **Import Existing**
3. Select **Generic**
4. Enter cluster name (e.g., `inferx-production`)
5. Copy the provided kubectl command
6. Run on control plane:

```bash
sudo kubectl apply -f https://rancher.example.com/v3/import/XXXXX.yaml
```

### Verify in Rancher

- Cluster should show as **Active**
- All nodes visible with correct IPs
- Machine Pools tab shows nodes with External/Internal IPs

---

## Troubleshooting

### Problem: Nodes show Tailscale IP for both Internal and External

**Cause:** Using `--vpn-auth` flag which overrides `node-ip`.

**Solution:** Use `wireguard-native` backend with config file and **PUBLIC IPs**:

```yaml
# /etc/rancher/k3s/config.yaml
flannel-backend: wireguard-native
flannel-external-ip: true
node-ip: <VPC_IP>
node-external-ip: <PUBLIC_IP>  # **NOT Tailscale IP!**
```

### Problem: Kubelet errors "Failed to update lease" / "HTTP/2 connection lost"

**Symptom:**
```
E1203 16:11:31 controller.go:195 "Failed to update lease" err="context deadline exceeded"
I1203 16:12:56 reflector.go:556 "Warning: watch ended with error" err="http2: client connection lost"
```

**Cause:** Using Tailscale IPs for `node-external-ip` instead of actual public IPs. Tailscale cannot maintain stable HTTP/2 connections needed for K8s API communication.

**Solution:** Reconfigure all nodes to use public IPs:
```bash
# On each node, update /etc/rancher/k3s/config.yaml
node-external-ip: <ACTUAL_PUBLIC_IP>  # NOT 100.x.x.x Tailscale IP

# Then restart k3s
sudo systemctl restart k3s        # Control plane
sudo systemctl restart k3s-agent  # Workers
```

### Problem: Pods can't reach services (10.43.0.1)

**Cause:** Usually stale routes from previous CNI (e.g., Calico).

**Solution:**
```bash
# Check for throw routes
ip route show table 52 | grep throw

# Remove them
sudo ip route del throw 10.42.0.0/16 table 52
sudo ip route del throw 10.43.0.0/16 table 52

# Or reboot the node to clear all stale routes
sudo reboot
```

### Problem: CoreDNS can't reach Kubernetes API

**Check:** 
```bash
kubectl logs -n kube-system -l k8s-app=kube-dns
```

**If you see "waiting for Kubernetes API":**
- Check service routing (Test 3 above)
- Check for stale routes (see above)
- Restart CoreDNS: `kubectl rollout restart deployment coredns -n kube-system`

### Problem: Cross-cloud pods can't communicate

**Check:**
```bash
# On each node, verify WireGuard interface exists
ip link | grep flannel-wg

# Check Tailscale connectivity between nodes
tailscale ping <OTHER_NODE_TAILSCALE_IP>

# Check flannel is using external IPs
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.addresses}{"\n"}{end}'
```

### Problem: kubectl logs/exec timeout with "TLS handshake timeout"

**Symptom:**
```
Error from server: Get "https://100.x.x.x:10250/containerLogs/...": net/http: TLS handshake timeout
```

**Cause:** Tailscale MTU too high for cross-cloud path. Large TLS handshake packets get fragmented and dropped.

**Diagnose:**
```bash
# From control plane, test large packets to remote node
ssh ubuntu@<control-plane> 'ping -c 2 -s 1400 <remote-tailscale-ip>'  # Likely fails
ssh ubuntu@<control-plane> 'ping -c 2 -s 1200 <remote-tailscale-ip>'  # Likely works
```

**Fix (immediate):**
```bash
# On ALL nodes
sudo ip link set tailscale0 mtu 1280
```

**Fix (permanent):** See Step 5 in Tailscale Configuration section above, or `tailscale-mtu-troubleshooting-guide.md` for full details.

### Problem: Tailscale SSH not working after K3S install

**Solution:**
```bash
sudo tailscale set --ssh=true
```

### Problem: Velero can't reach S3

**Check:**
```bash
kubectl logs -n velero -l app.kubernetes.io/name=velero | tail -20
```

**If DNS timeout:** Apply CoreDNS fix above.

**If auth error:** Verify credentials in velero secret:
```bash
kubectl get secret -n velero cloud-credentials -o jsonpath='{.data.cloud}' | base64 -d
```

---

## What NOT To Do

### ❌ CRITICAL: Don't Use Tailscale IPs for node-external-ip

```bash
# DON'T DO THIS - CAUSES KUBELET INSTABILITY
node-external-ip: 100.115.80.116  # ❌ Tailscale IP

# DO THIS - USE ACTUAL PUBLIC IP
node-external-ip: 3.239.226.198   # ✅ Public IP
```

**Why:** Tailscale cannot maintain stable HTTP/2 connections needed for K8s API communication. This causes:
- `Failed to update lease` errors
- `HTTP/2 client connection lost` errors
- CSI driver probe timeouts and restarts
- Kubelet instability

**Tailscale is ONLY for SSH access**, not for K8s networking. WireGuard-native backend establishes its own encrypted tunnels using public IPs.

### ❌ Don't Use `--vpn-auth` with Tailscale

```bash
# DON'T DO THIS
curl -sfL https://get.k3s.io | sh -s - server \
  --vpn-auth="name=tailscale,joinKey=..." \
  --node-ip=172.31.4.125
```

**Why:** The `--vpn-auth` flag overrides `node-ip` settings and forces use of Tailscale IPs, causing the issues above.

### ❌ Don't Use Calico with Tailscale

Calico and Tailscale have fundamental conflicts:
- Netfilter mark conflicts (0x40000 and 0x80000)
- Routing table conflicts (table 52)
- Encapsulation overhead issues

**Use Flannel with WireGuard instead.**

### ❌ Don't Forget to Set `--accept-routes`

```bash
# ALWAYS run this on every node
sudo tailscale set --accept-routes=true
```

Without this, nodes won't accept pod subnet routes from other nodes.

### ❌ Don't Join Rancher Nodes to Workload Clusters

If you have a separate Rancher management cluster, don't accidentally join those nodes to your workload cluster. This will break Rancher.

### ❌ Don't Use the Same Token with Special Characters

```bash
# DON'T DO THIS - the ! causes bash escaping issues
--token 'Password123!'

# DO THIS
--token Password123
```

### ❌ Don't Skip the CoreDNS Patch

Default CoreDNS forwards to `/etc/resolv.conf` which may point to:
- Cloud metadata services
- Tailscale DNS (which may not be configured)
- Broken resolvers

Always patch to use reliable upstream DNS (8.8.8.8, 1.1.1.1).

### ❌ Don't Skip the Tailscale MTU Fix

Default Tailscale MTU causes TLS handshake failures across clouds. Always set MTU to 1280:

```bash
sudo ip link set tailscale0 mtu 1280
```

And make it permanent with a systemd service (see Tailscale Configuration, Step 5).

**Symptoms if skipped:**
- `kubectl logs` returns "TLS handshake timeout"
- `kubectl exec` fails intermittently
- Pods appear unhealthy but you can't retrieve logs

---

## Quick Reference

### Node Setup Checklist

- [ ] Tailscale installed and authenticated
- [ ] `sudo tailscale set --accept-routes=true --ssh=true`
- [ ] Docker installed (if using `docker: true`)
- [ ] `/etc/rancher/k3s/config.yaml` created with correct IPs
- [ ] K3S installed (`server` for control plane, `agent` for workers)

### Config File Template

```yaml
# /etc/rancher/k3s/config.yaml

# Cluster auth
token: YOUR_SECURE_TOKEN

# For workers only:
# AWS workers use VPC IP (same cloud as control plane):
# server: https://172.31.4.125:6443
#
# HyperStack workers use PUBLIC IP (cross-cloud):
# server: https://3.239.226.198:6443

# Network - ADJUST THESE PER NODE
node-ip: <VPC_IP>                 # Internal VPC IP for local traffic
node-external-ip: <PUBLIC_IP>     # **PUBLIC IP** for WireGuard tunnels

# For control plane only:
# flannel-backend: wireguard-native
# flannel-external-ip: true

# Runtime
docker: true
```

### Important IPs to Document

| Node | Role | VPC IP (node-ip) | Public IP (node-external-ip) | Tailscale IP (SSH only) |
|------|------|------------------|------------------------------|------------------------|
| inferx-control | Control Plane | 172.31.4.125 | 3.239.226.198 | 100.115.80.116 |
| inferx-cpu-worker-1 | Worker | 172.31.3.85 | 3.216.23.173 | 100.115.6.104 |
| gpu-workerx2 | GPU Worker | 10.0.1.231 | 185.216.21.197 | 100.106.125.92 |

**Note:** Tailscale IPs are for SSH access only, NOT for K8s networking.

---

## Support

- K3S Docs: https://docs.k3s.io
- Tailscale Docs: https://tailscale.com/kb
- Rancher Docs: https://ranchermanager.docs.rancher.com

For cluster-specific issues, check:
1. `/var/log/syslog` or `journalctl -u k3s`
2. `kubectl logs -n kube-system <pod>`
3. `tailscale status` and `tailscale ping`