# Tailscale MTU Troubleshooting Guide
## Cross-Cloud K3S Clusters (AWS + HyperStack)

**Last Updated:** December 2025  
**Critical Finding:** Tailscale default MTU causes TLS handshake failures across clouds

---

## Table of Contents

1. [Problem Summary](#problem-summary)
2. [Symptoms](#symptoms)
3. [Root Cause](#root-cause)
4. [Diagnosis Steps](#diagnosis-steps)
5. [Solution](#solution)
6. [Permanent Fix](#permanent-fix)
7. [Verification](#verification)
8. [Adding to New Nodes](#adding-to-new-nodes)

---

## Problem Summary

When running a K3S cluster across multiple cloud providers connected via Tailscale, the default Tailscale MTU (typically 1280-1500 depending on path) can cause **intermittent TLS handshake timeouts** between the Kubernetes API server and kubelets on remote nodes.

This manifests as:
- `kubectl logs` timing out for pods on cross-cloud nodes
- `kubectl exec` failing intermittently
- Liveness/readiness probes failing
- General API server ↔ kubelet communication issues

**The fix is simple:** Set Tailscale interface MTU to 1280 on all nodes.

---

## Symptoms

### Symptom 1: kubectl logs timeout

```bash
$ kubectl logs -n prometheus prometheus-kube-state-metrics-xyz --tail=10
Error from server: Get "https://100.106.125.92:10250/containerLogs/prometheus/...": net/http: TLS handshake timeout
```

### Symptom 2: Pods in CrashLoopBackOff

Pods appear to crash, but you can't retrieve logs to diagnose:

```
NAME                                    READY   STATUS             RESTARTS   AGE
prometheus-kube-state-metrics-xyz       0/1     CrashLoopBackOff   5          10m
```

### Symptom 3: Direct curl works, but kubectl doesn't

```bash
# This works (simple TLS):
$ curl -k https://100.106.125.92:10250/healthz
Unauthorized

# But this times out (mTLS with client certs - larger packets):
$ kubectl logs pod/xyz
Error from server: net/http: TLS handshake timeout
```

### Symptom 4: Intermittent failures

The issue may be intermittent because:
- Small requests succeed
- Large TLS handshakes (with client certificates) fail
- Packet fragmentation causes random drops

---

## Root Cause

### Why TLS Handshakes Fail

TLS handshakes, especially mutual TLS (mTLS) with client certificates, involve large packets:

1. **Server Certificate Chain:** 2-4 KB
2. **Client Certificate:** 1-2 KB  
3. **Key Exchange:** 256-512 bytes
4. **Combined Handshake:** Can exceed 5 KB across multiple packets

When packets exceed the path MTU, they get fragmented. If any fragment is lost, the entire handshake fails.

### Tailscale MTU Issues

Tailscale creates a virtual network interface (`tailscale0`) with an MTU that may not account for all encapsulation overhead in complex network paths:

```
Your Packet (1400 bytes)
    └─► Tailscale WireGuard Encapsulation (+80 bytes)
        └─► Cloud Provider Encapsulation (varies)
            └─► Internet Path (may have lower MTU segments)
```

The default Tailscale MTU negotiation sometimes results in an MTU that's too high for reliable large packet delivery.

### Cross-Cloud Specifics

| Path | Typical Issues |
|------|----------------|
| AWS → HyperStack | Different cloud network stacks, multiple encapsulation layers |
| AWS → AWS (same VPC) | Usually fine - direct VPC routing |
| HyperStack → HyperStack | Usually fine - direct VPC routing |

---

## Diagnosis Steps

### Step 1: Identify the Problem

```bash
# Try to get logs from a pod on a remote node
kubectl logs -n <namespace> <pod-on-remote-node> --tail=10
```

If you see `TLS handshake timeout`, proceed.

### Step 2: Verify Direct Connectivity

```bash
# SSH to control plane, test direct curl to remote kubelet
ssh ubuntu@<control-plane> 'curl -k --connect-timeout 5 https://<remote-tailscale-ip>:10250/healthz'
```

If this returns `Unauthorized`, basic connectivity works. The issue is packet size.

### Step 3: Find Working MTU with Ping

```bash
# SSH to control plane, test various packet sizes
ssh ubuntu@<control-plane> 'ping -c 2 -s 1400 <remote-tailscale-ip>'  # Likely fails
ssh ubuntu@<control-plane> 'ping -c 2 -s 1300 <remote-tailscale-ip>'  # Likely works
ssh ubuntu@<control-plane> 'ping -c 2 -s 1350 <remote-tailscale-ip>'  # Narrow it down
```

The `-s` flag sets payload size. Add 28 bytes for ICMP+IP headers to get total packet size.

**Example diagnostic session:**

```bash
$ ping -c 2 -s 1400 100.106.125.92
PING 100.106.125.92 (100.106.125.92) 1400(1428) bytes of data.
--- 100.106.125.92 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss  # FAILS

$ ping -c 2 -s 1300 100.106.125.92
PING 100.106.125.92 (100.106.125.92) 1300(1328) bytes of data.
1308 bytes from 100.106.125.92: icmp_seq=1 ttl=64 time=16.1 ms
2 packets transmitted, 2 received, 0% packet loss    # WORKS

# Conclusion: MTU is somewhere between 1300 and 1400
```

### Step 4: Check Current Tailscale MTU

```bash
ssh ubuntu@<node> 'ip link show tailscale0'
```

Output:
```
4: tailscale0: <POINTOPOINT,MULTICAST,NOARP,UP,LOWER_UP> mtu 1280 qdisc fq_codel state UNKNOWN mode DEFAULT group default qlen 500
```

---

## Solution

### Immediate Fix (Temporary)

Set MTU to 1280 on all nodes involved in cross-cloud communication:

```bash
# On control plane
ssh ubuntu@<control-plane-ip> 'sudo ip link set tailscale0 mtu 1280'

# On each worker node (especially cross-cloud ones)
ssh ubuntu@<worker-ip> 'sudo ip link set tailscale0 mtu 1280'
```

### Test the Fix

```bash
kubectl logs -n <namespace> <pod-on-remote-node> --tail=10
```

Should now work immediately.

---

## Permanent Fix

The temporary fix doesn't survive reboots. Create a systemd service to set MTU after Tailscale starts.

### Create systemd Service (All Nodes)

Run this on **every node** in the cluster:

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
sudo systemctl enable tailscale-mtu.service
sudo systemctl start tailscale-mtu.service
```

### Verify Service Status

```bash
sudo systemctl status tailscale-mtu.service
```

Expected output:
```
● tailscale-mtu.service - Set Tailscale MTU for cross-cloud K3S
     Loaded: loaded (/etc/systemd/system/tailscale-mtu.service; enabled; vendor preset: enabled)
     Active: active (exited) since ...
```

### Verify MTU

```bash
ip link show tailscale0 | grep mtu
```

Should show `mtu 1280`.

---

## Verification

After applying the fix, verify everything works:

### Test 1: kubectl logs

```bash
# Pick a pod on each cross-cloud node
kubectl get pods -A -o wide | grep <remote-node-name>

# Try to get logs
kubectl logs -n <namespace> <pod-name> --tail=10
```

### Test 2: kubectl exec

```bash
kubectl exec -n <namespace> <pod-name> -- echo "test"
```

### Test 3: Large Packet Ping

```bash
ssh ubuntu@<control-plane> 'ping -c 5 -s 1200 <remote-tailscale-ip>'
```

Should show 0% packet loss.

### Test 4: API Server to Kubelet Health

```bash
# Check node conditions
kubectl get nodes -o wide

# All nodes should be Ready with no conditions
kubectl describe node <remote-node> | grep -A5 Conditions
```

---

## Adding to New Nodes

When adding new nodes to the cluster, include the MTU fix in your setup process:

### Node Setup Checklist Addition

Add to your node setup process after Tailscale installation:

```bash
# 1. Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --authkey=<key> --ssh

# 2. Configure Tailscale settings
sudo tailscale set --accept-routes=true --ssh=true

# 3. Create MTU fix service (CRITICAL for cross-cloud)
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

# 4. Verify MTU
ip link show tailscale0 | grep mtu  # Should show 1280

# 5. Continue with K3S installation...
```

---

## Quick Reference

### Commands to Remember

| Task | Command |
|------|---------|
| Check Tailscale MTU | `ip link show tailscale0 \| grep mtu` |
| Set Tailscale MTU (temp) | `sudo ip link set tailscale0 mtu 1280` |
| Test packet size | `ping -c 2 -s <size> <tailscale-ip>` |
| Check MTU service | `sudo systemctl status tailscale-mtu.service` |
| Restart MTU service | `sudo systemctl restart tailscale-mtu.service` |

### MTU Values

| MTU | Use Case |
|-----|----------|
| 1500 | Standard Ethernet |
| 1420 | WireGuard default |
| 1280 | **Recommended for Tailscale cross-cloud** (IPv6 minimum, safe for all paths) |

### Why 1280?

- 1280 is the minimum MTU for IPv6, guaranteed to work on any path
- Provides headroom for all encapsulation layers
- Slightly lower throughput but 100% reliability
- The performance impact is negligible for control plane traffic

---

## Troubleshooting the Fix

### Issue: MTU Reverts After Reboot

**Check:** Is the systemd service enabled?
```bash
sudo systemctl is-enabled tailscale-mtu.service
```

**Fix:** Enable and start it:
```bash
sudo systemctl enable --now tailscale-mtu.service
```

### Issue: MTU Service Fails

**Check:** Service logs:
```bash
sudo journalctl -u tailscale-mtu.service
```

**Common cause:** Tailscale not fully started when service runs. The 5-second sleep should handle this, but you can increase it:

```bash
# Edit the service
sudo systemctl edit tailscale-mtu.service

# Add override:
[Service]
ExecStart=
ExecStart=/bin/sh -c "sleep 10 && /sbin/ip link set tailscale0 mtu 1280"
```

### Issue: Still Getting Timeouts

**Check:** MTU on ALL nodes, not just the ones you think are involved:
```bash
for node in <control-plane> <worker1> <worker2> <gpu-node>; do
  echo "=== $node ==="
  ssh ubuntu@$node 'ip link show tailscale0 | grep mtu'
done
```

**Check:** Is the API server using the right IP to reach nodes?
```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.addresses}{"\n"}{end}'
```

---

## Related Issues

### CNI MTU Mismatch

If you see MTU mismatches on `cni0` between nodes:

```bash
# Check cni0 MTU on each node
ssh ubuntu@<node> 'cat /sys/class/net/cni0/mtu'
```

This is usually auto-configured by flannel, but if inconsistent, add to K3S config:

```yaml
# /etc/rancher/k3s/config.yaml
flannel-mtu: 1400
```

### WireGuard Native MTU

If using `flannel-backend: wireguard-native`, the flannel-wg interface also has MTU considerations:

```bash
ip link show flannel-wg | grep mtu
```

This is separate from Tailscale and is managed by K3S/flannel.

---

## Summary

**The Problem:** Tailscale default MTU can cause TLS handshake failures for Kubernetes API server ↔ kubelet communication across clouds.

**The Symptom:** `kubectl logs` and `kubectl exec` timeout with "TLS handshake timeout" for pods on cross-cloud nodes.

**The Fix:** Set `tailscale0` MTU to 1280 on all nodes using a systemd service.

**Critical for:** Any K3S cluster spanning multiple cloud providers connected via Tailscale.