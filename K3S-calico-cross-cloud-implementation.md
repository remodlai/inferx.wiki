# K3S + Calico Cross-Cloud Implementation Guide

## Overview

This guide documents the complete setup for a K3S cluster spanning AWS and HyperStack clouds using Calico CNI with VXLAN encapsulation over Tailscale mesh networking.

**Architecture:**
- Control plane: AWS (Tailscale IP as node IP)
- Workers: AWS + HyperStack GPU nodes
- CNI: Calico with VXLANCrossSubnet encapsulation
- Cross-cloud connectivity: Tailscale mesh VPN
- Pod CIDR: 10.42.0.0/16
- Service CIDR: 10.43.0.0/16

## Prerequisites

- Tailscale account with auth key
- AWS instances with Tailscale installed
- HyperStack instances with Tailscale installed
- All nodes must be able to reach each other via Tailscale IPs (100.x.x.x)

## Critical Technical Details

### Why Calico with VXLAN (Not Flannel or IPIP)

| CNI/Mode | Cross-Cloud Support | Issue |
|----------|---------------------|-------|
| Flannel VXLAN | ❌ | Asymmetric interface binding (AWS: tailscale0, HyperStack: ens3) |
| Calico IPIP | ❌ | IPIP (protocol 4) not forwarded by Tailscale |
| Calico VXLAN | ✅ | UDP 4789 works over Tailscale |

### Key Configuration Requirements

1. **All nodes must use Tailscale IPs** for K3S node-ip
2. **Calico must use VXLANCrossSubnet** (not IPIP)
3. **Calico IP detection** must target Tailscale CIDR (100.64.0.0/10)
4. **HyperStack nodes** use internal IP as node-ip but Tailscale IP as external-ip

---

## Part 1: Control Plane Installation (AWS)

### 1.1 Install Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --auth-key=<YOUR_AUTH_KEY> --ssh
```

### 1.2 Get Tailscale IP

```bash
TAILSCALE_IP=$(tailscale ip -4)
echo "Tailscale IP: $TAILSCALE_IP"
```

### 1.3 Install K3S Server (Flannel Disabled)

```bash
curl -sfL https://get.k3s.io | sh -s - server \
  --flannel-backend=none \
  --disable-network-policy \
  --cluster-cidr=10.42.0.0/16 \
  --service-cidr=10.43.0.0/16 \
  --disable=traefik \
  --node-ip=$TAILSCALE_IP \
  --tls-san=$TAILSCALE_IP
```

### 1.4 Get Node Token

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Save this token for worker nodes.

### 1.5 Get Kubeconfig

```bash
sudo cat /etc/rancher/k3s/k3s.yaml
```

Replace `127.0.0.1` with the Tailscale IP for remote access.

---

## Part 2: Install Calico CNI

### 2.1 Install Tigera Operator

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.31.2/manifests/tigera-operator.yaml
```

Wait for operator to be ready:

```bash
kubectl get pods -n tigera-operator -w
```

### 2.2 Create Calico Installation

**CRITICAL: Use VXLANCrossSubnet, NOT IPIPCrossSubnet**

```bash
kubectl create -f - <<'EOF'
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    nodeAddressAutodetectionV4:
      cidrs:
        - "100.64.0.0/10"
    ipPools:
    - cidr: 10.42.0.0/16
      encapsulation: VXLANCrossSubnet
      natOutgoing: Enabled
      nodeSelector: all()
EOF
```

### 2.3 Verify Calico is Running

```bash
kubectl get pods -n calico-system -w
```

Wait for all pods to show `1/1 Running`.

### 2.4 Verify IPPool Configuration

```bash
kubectl get ippool default-ipv4-ippool -o yaml | grep -E "vxlanMode|ipipMode"
```

Expected output:
```
ipipMode: Never
vxlanMode: CrossSubnet
```

If ipipMode is not "Never", patch it:

```bash
kubectl patch ippool default-ipv4-ippool --type=merge -p '{"spec":{"ipipMode":"Never","vxlanMode":"CrossSubnet"}}'
```

---

## Part 3: Join AWS Worker Nodes

### 3.1 Install Tailscale (on each worker)

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --auth-key=<YOUR_AUTH_KEY> --ssh
```

### 3.2 Join Cluster

```bash
TAILSCALE_IP=$(tailscale ip -4)
K3S_TOKEN="<TOKEN_FROM_STEP_1.4>"
CONTROL_PLANE_IP="<CONTROL_PLANE_TAILSCALE_IP>"
NODE_NAME="<UNIQUE_NODE_NAME>"

curl -sfL https://get.k3s.io | K3S_URL=https://$CONTROL_PLANE_IP:6443 K3S_TOKEN="$K3S_TOKEN" sh -s - agent \
  --node-name=$NODE_NAME \
  --node-ip=$TAILSCALE_IP \
  --node-label=cloud=aws \
  --node-label=topology.kubernetes.io/zone=us-east-1a \
  --node-label=topology.kubernetes.io/region=us-east-1 \
  --node-label=node.kubernetes.io/instance-type=cpu
```

---

## Part 4: Join HyperStack Worker Nodes

### 4.1 Key Differences for HyperStack

HyperStack nodes have:
- **VPC IP** on ens3 (e.g., 10.0.1.35)
- **Tailscale IP** on tailscale0 (e.g., 100.64.82.105)

We use:
- `--node-ip=<VPC_IP>` (internal routing within HyperStack)
- `--node-external-ip=<TAILSCALE_IP>` (cross-cloud routing)

### 4.2 Install Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --auth-key=<YOUR_AUTH_KEY> --ssh
```

### 4.3 Join Cluster

```bash
VPC_IP=$(ip -4 addr show ens3 | grep -oP '(?<=inet\s)\d+(\.\d+){3}')
TAILSCALE_IP=$(tailscale ip -4)
K3S_TOKEN="<TOKEN_FROM_STEP_1.4>"
CONTROL_PLANE_IP="<CONTROL_PLANE_TAILSCALE_IP>"
NODE_NAME="<UNIQUE_NODE_NAME>"

curl -sfL https://get.k3s.io | K3S_URL=https://$CONTROL_PLANE_IP:6443 K3S_TOKEN="$K3S_TOKEN" sh -s - agent \
  --node-name=$NODE_NAME \
  --node-ip=$VPC_IP \
  --node-external-ip=$TAILSCALE_IP \
  --node-label=cloud=hyperstack \
  --node-label=topology.kubernetes.io/zone=hyperstack \
  --node-label=topology.kubernetes.io/region=hyperstack \
  --node-label=node.kubernetes.io/instance-type=gpu \
  --node-label=gpu.type=a100 \
  --node-label=gpu.count=1 \
  --node-label=nvlink=true \
  --node-taint=nvidia.com/gpu=true:NoSchedule
```

### 4.4 Set Calico IP Annotation (if needed)

If Calico detects the wrong IP (VPC instead of Tailscale), force it:

```bash
kubectl annotate node <NODE_NAME> projectcalico.org/IPv4Address=<TAILSCALE_IP>/32 --overwrite
kubectl delete pod -n calico-system -l k8s-app=calico-node --field-selector spec.nodeName=<NODE_NAME>
```

---

## Part 5: Verification

### 5.1 Check All Nodes Ready

```bash
kubectl get nodes -o wide
```

All nodes should show `Ready` status.

### 5.2 Check Calico Pods

```bash
kubectl get pods -n calico-system -o wide
```

All calico-node pods should be `1/1 Running`.

### 5.3 Verify VXLAN Interface on HyperStack

```bash
ssh ubuntu@<HYPERSTACK_TAILSCALE_IP> 'ip -d link show vxlan.calico'
```

Should show:
- `local <TAILSCALE_IP>` (NOT the VPC IP)
- `dev tailscale0`
- `dstport 4789`

### 5.4 Test Cross-Cloud Pod Connectivity

Get a pod IP on AWS:
```bash
kubectl get pods -n kube-system -o wide | grep coredns
```

Ping from HyperStack node:
```bash
ssh ubuntu@<HYPERSTACK_TAILSCALE_IP> 'ping -c 3 <AWS_POD_IP>'
```

Expected: 0% packet loss, ~15ms latency.

### 5.5 Test DNS Resolution

```bash
kubectl run -it --rm dns-test --image=busybox --restart=Never -- nslookup google.com
```

Should resolve successfully using 10.43.0.10 (kube-dns).

---

## Part 6: Troubleshooting

### Problem: Calico-node stuck at 0/1 Running

**Check logs:**
```bash
kubectl logs -n calico-system <CALICO_NODE_POD> | tail -50
```

**Common causes:**
1. **ipset incompatibility** - Upgrade to Calico 3.31+ for newer kernels
2. **Wrong IP detected** - Set `nodeAddressAutodetectionV4.cidrs` to Tailscale CIDR

### Problem: Cross-cloud ping fails

**Check VXLAN interface:**
```bash
ssh ubuntu@<HYPERSTACK_IP> 'ip -d link show vxlan.calico'
```

If `local` shows VPC IP instead of Tailscale IP:
1. Check IPPool is using `vxlanMode: CrossSubnet` (not IPIP)
2. Check Installation has `nodeAddressAutodetectionV4.cidrs: ["100.64.0.0/10"]`
3. Restart calico-node pod on that node

**Check routes:**
```bash
ssh ubuntu@<HYPERSTACK_IP> 'ip route | grep vxlan'
```

Should show routes via `vxlan.calico` with Tailscale IPs as next-hop.

### Problem: IPIP mode still active

**Verify and fix:**
```bash
# Check current mode
kubectl get ippool default-ipv4-ippool -o jsonpath='{.spec.ipipMode}'

# Force VXLAN mode
kubectl patch ippool default-ipv4-ippool --type=merge -p '{"spec":{"ipipMode":"Never","vxlanMode":"CrossSubnet"}}'

# Restart all calico-node pods
kubectl delete pods -n calico-system -l k8s-app=calico-node
```

### Problem: Packets leave but don't arrive

**Capture on source:**
```bash
ssh ubuntu@<SOURCE_NODE> 'sudo tcpdump -i tailscale0 udp port 4789 -n -c 5'
```

**Capture on destination:**
```bash
ssh ubuntu@<DEST_NODE> 'sudo tcpdump -i tailscale0 udp port 4789 -n -c 5'
```

If packets leave but don't arrive, check Tailscale connectivity:
```bash
tailscale ping <OTHER_NODE_TAILSCALE_IP>
```

---

## Part 7: Rancher Integration

### 7.1 Import Cluster to Rancher

1. Log into Rancher UI
2. Go to Cluster Management → Import Existing
3. Name the cluster (e.g., "inferx-production")
4. Copy the kubectl apply command
5. Run it against your cluster:

```bash
kubectl apply -f https://rancher.example.com/v3/import/<CLUSTER_ID>.yaml
```

### 7.2 Verify Connection

```bash
kubectl get pods -n cattle-system
```

Wait for `cattle-cluster-agent` to become Running.

---

## Part 8: Reference Configuration

### Current Cluster Nodes

| Node Name | Cloud | Tailscale IP | Role |
|-----------|-------|--------------|------|
| inferx-control | AWS | 100.65.227.120 | Control Plane |
| inferx-cpu-worker-1 | AWS | 100.65.53.16 | Worker |
| inferx-cpu-worker-2 | AWS | 100.108.75.47 | Worker |
| inferx-aws-postgres | AWS | 100.94.228.96 | Worker (Postgres) |
| gpu-workerx | HyperStack | 100.64.82.105 | GPU Worker |

### K3S Server Token

```
K1008c4a47dd45f27a74b5139eb98f1023e18618e99aaba18f1f19fd72e9dfc4fe9::server:af598bfea113ba60e91910788b1b33ec
```

### Calico Version

- Tigera Operator: v1.36.x (from v3.31.2 release)
- Calico: v3.31.2

### Network CIDRs

- Pod CIDR: 10.42.0.0/16
- Service CIDR: 10.43.0.0/16
- Tailscale CIDR: 100.64.0.0/10

---

## Appendix A: Complete HyperStack Cloud-Init

See separate document: `hyperstack-cloud-init-calico.yaml`

---

## Appendix B: Why Not Flannel?

Flannel VXLAN binds to a single interface per node. In our setup:
- AWS nodes: `flannel-iface=tailscale0` (only has Tailscale IP)
- HyperStack nodes: `flannel-iface=ens3` (VPC speed) OR `tailscale0` (cross-cloud)

This creates an asymmetry where:
1. HyperStack uses ens3, binds VXLAN to VPC IP (10.0.1.35)
2. AWS nodes can't route to 10.0.1.35 (not routable)
3. Even with MASQUERADE fix, return traffic fails

Calico solves this with:
- BGP for route distribution
- Per-destination encapsulation decisions (CrossSubnet)
- Proper Tailscale IP detection via CIDR matching

---

## Appendix C: Emergency Recovery

### If Calico Breaks

1. **Delete and reinstall:**
```bash
kubectl delete installation default
kubectl delete -f https://raw.githubusercontent.com/projectcalico/calico/v3.31.2/manifests/tigera-operator.yaml
# Wait 30 seconds
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.31.2/manifests/tigera-operator.yaml
# Wait for operator
kubectl create -f <installation-yaml>
```

2. **If stuck finalizers:**
```bash
kubectl patch installation default -p '{"metadata":{"finalizers":null}}' --type=merge
kubectl get namespace calico-system -o json | jq '.spec.finalizers = []' | kubectl replace --raw "/api/v1/namespaces/calico-system/finalize" -f -
```

### If Node Won't Join

1. **Uninstall K3S agent:**
```bash
sudo /usr/local/bin/k3s-agent-uninstall.sh
```

2. **Verify Tailscale:**
```bash
tailscale status
ping <CONTROL_PLANE_TAILSCALE_IP>
```

3. **Rejoin with verbose logging:**
```bash
curl -sfL https://get.k3s.io | K3S_URL=... K3S_TOKEN=... INSTALL_K3S_EXEC="agent --debug" sh -s -
```

---

*Document Version: 1.0*
*Last Updated: November 26, 2025*
*Authors: Remodl AI Engineering*