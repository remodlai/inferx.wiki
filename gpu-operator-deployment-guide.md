# NVIDIA GPU Operator Deployment Guide for K3s Hybrid Cloud

**Last Updated:** 2025-12-03T19:50:47Z
**Tested Version:** GPU Operator v25.3.0
**Cluster:** K3s v1.33.6+k3s1 with WireGuard-native backend

---

## Overview

This guide documents the deployment of NVIDIA GPU Operator on a K3s hybrid cloud cluster (AWS + HyperStack). The GPU operator manages NVIDIA GPU resources on Kubernetes, exposing them as schedulable resources.

---

## Prerequisites

### GPU Node Requirements

- ✅ NVIDIA drivers pre-installed (tested: 570.172.08)
- ✅ nvidia-smi working: `nvidia-smi -L` shows GPUs
- ✅ Docker runtime configured with nvidia runtime in daemon.json
- ✅ Node labeled with appropriate selectors

**Verify GPU visibility:**
```bash
ssh ubuntu@<GPU_NODE>
nvidia-smi -L
# Expected: GPU 0: NVIDIA A100 80GB PCIe (UUID: ...)
```

### Cluster Prerequisites

- K3s cluster with WireGuard-native backend
- Helm 3.x installed
- NVIDIA Helm repository added

---

## Installation Steps

### Step 1: Add NVIDIA Helm Repository

```bash
helm repo add nvidia https://nvidia.github.io/gpu-operator
helm repo update nvidia
```

### Step 2: Install GPU Operator

**Critical Configuration:**

```bash
helm install gpu-operator nvidia/gpu-operator \
  -n gpu-operator \
  --create-namespace \
  --set operator.defaultRuntime=containerd \
  --set driver.enabled=false \
  --set toolkit.enabled=true \
  --version=v25.3.0 \
  --wait
```

**Configuration Explanation:**

| Setting | Value | Why |
|---------|-------|-----|
| `operator.defaultRuntime` | `containerd` | K3s uses containerd for RuntimeClass pods even with `--docker` flag |
| `driver.enabled` | `false` | Drivers pre-installed on host (570.172.08) |
| `toolkit.enabled` | `true` | Required for container GPU access |
| `version` | `v25.3.0` | Tested version, NOT latest (v25.10.0 has issues) |

**⚠️ Common Mistake:** Setting `operator.defaultRuntime=docker` causes GPU resources not to be exposed.

---

## Post-Installation Configuration

### Step 3: Label GPU Node for Detection

The GPU operator requires specific labels to detect and deploy to GPU nodes:

```bash
# Critical - triggers GPU detection
kubectl label node gpu-workerx2 nvidia.com/gpu.present=true --overwrite

# Enable component deployment
kubectl label node gpu-workerx2 \
  nvidia.com/gpu.deploy.device-plugin=true \
  nvidia.com/gpu.deploy.container-toolkit=true \
  nvidia.com/gpu.deploy.dcgm-exporter=true \
  nvidia.com/gpu.deploy.gpu-feature-discovery=true \
  nvidia.com/gpu.deploy.operator-validator=true \
  --overwrite

# PCI vendor detection
kubectl label node gpu-workerx2 feature.node.kubernetes.io/pci-10de.present=true --overwrite
```

**Why manual labels?** Node Feature Discovery (NFD) detects the GPU via PCI but doesn't automatically set `nvidia.com/gpu.present=true`. The operator waits for this specific label.

### Step 4: Apply GPU Node Taint

```bash
kubectl taint node gpu-workerx2 nvidia.com/gpu=1:NoSchedule
```

**Value:** Must be numeric (`1`), not `Exists` or `present`

**Purpose:** Prevents non-GPU workloads from scheduling on expensive GPU nodes. Pods must have matching toleration:

```yaml
tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
```

---

## Verification

### Step 5: Verify GPU Operator Pods

```bash
kubectl get pods -n gpu-operator -o wide | grep gpu-workerx2
```

**Expected pods on GPU node:**
- `nvidia-device-plugin-daemonset-*` (1/1 Running)
- `nvidia-container-toolkit-daemonset-*` (1/1 Running)
- `gpu-feature-discovery-*` (1/1 Running)
- `nvidia-dcgm-exporter-*` (1/1 Running)
- `nvidia-operator-validator-*` (0/1 Completed after validation)

### Step 6: Verify GPU Resources

```bash
kubectl get node gpu-workerx2 -o jsonpath='{.status.allocatable.nvidia\.com/gpu}' && echo
```

**Expected output:** `1`

**Full allocatable resources:**
```bash
kubectl get node gpu-workerx2 -o jsonpath='{.status.allocatable}' | jq
```

Should include:
```json
{
  "nvidia.com/gpu": "1",
  "cpu": "28",
  "memory": "123741416Ki"
}
```

### Step 7: Test GPU Access

Deploy a test pod:

```bash
kubectl run cuda-test --image=nvidia/cuda:12.1.0-base-ubuntu22.04 \
  --restart=Never \
  --overrides='{"spec":{"nodeSelector":{"inferx-gpu-worker":"true"},"tolerations":[{"key":"nvidia.com/gpu","operator":"Exists","effect":"NoSchedule"}],"containers":[{"name":"cuda-test","image":"nvidia/cuda:12.1.0-base-ubuntu22.04","command":["nvidia-smi"],"resources":{"limits":{"nvidia.com/gpu":1}}}]}}'

# Check logs
kubectl logs cuda-test

# Cleanup
kubectl delete pod cuda-test
```

**Expected:** nvidia-smi output showing A100 GPU.

---

## Troubleshooting

### Issue: "No GPU node found, watching for new nodes"

**Symptom:** GPU operator logs show:
```
"No GPU node found, watching for new nodes to join the cluster." hasNFDLabels=true
```

**Cause:** Missing `nvidia.com/gpu.present=true` label on GPU node.

**Fix:**
```bash
kubectl label node gpu-workerx2 nvidia.com/gpu.present=true --overwrite
```

**Verify NFD detected GPU:**
```bash
kubectl get nodefeature -n gpu-operator gpu-workerx2 -o yaml | grep -A 10 '"0302"'
```

Should show:
```yaml
- attributes:
    class: "0302"    # 3D controller
    vendor: 10de     # NVIDIA
    device: 20b5     # A100
```

### Issue: nvidia.com/gpu resource not appearing

**Check:**
1. NFD detected GPU (see above)
2. Labels applied (Step 3)
3. Device plugin pod is Running
4. No errors in device plugin logs:
   ```bash
   kubectl logs -n gpu-operator -l app=nvidia-device-plugin-daemonset
   ```

### Issue: Pods can't schedule - "Insufficient nvidia.com/gpu"

**Causes:**
1. GPU already allocated to another pod
2. Device plugin not running
3. Taint without matching toleration

**Check GPU allocation:**
```bash
kubectl describe node gpu-workerx2 | grep -A 10 "Allocated resources"
```

### Issue: Container can't access CUDA libraries

**Error:** `error while loading shared libraries: libcuda.so.1`

**Causes:**
1. Pod doesn't request `nvidia.com/gpu` resource
2. Container toolkit not deployed
3. Wrong runtime (docker vs containerd)

**Fix:** Ensure pod spec includes:
```yaml
resources:
  limits:
    nvidia.com/gpu: 1
```

---

## Integration with InferX

### InferX Pod Requirements

InferX GPU workloads (ixproxy, nodeagent) require:

**Node Selector:**
```yaml
nodeSelector:
  inferx-gpu-worker: "true"
```

**Toleration:**
```yaml
tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
```

**GPU Resource Request:**
```yaml
resources:
  limits:
    nvidia.com/gpu: 1  # For nodeagent/GPU workloads
    # ixproxy does NOT request GPU (nodeagent handles it)
```

**Privileged Access:**
```yaml
securityContext:
  privileged: true
  capabilities:
    add: ["SYS_ADMIN", "IPC_LOCK", "SYS_RAWIO"]
```

### Volume Mounts for InferX

```yaml
volumeMounts:
  - mountPath: /opt/inferx/cache
    name: opt-inferx-cache     # Longhorn RWX: inferx-cache (100Gi)
  - mountPath: /opt/inferx/snapshot
    name: opt-inferx-snapshot  # Longhorn RWX: inferx-snapshot (50Gi)
  - mountPath: /opt/inferx/log
    name: opt-inferx-log       # Host path or Longhorn RWX
```

---

## Monitoring

GPU operator integrates with Prometheus for metrics collection.

**GPU Metrics Endpoint:**
```
http://nvidia-dcgm-exporter:9400/metrics
```

**Key Metrics:**
- DCGM_FI_DEV_GPU_UTIL - GPU utilization %
- DCGM_FI_DEV_MEM_COPY_UTIL - Memory bandwidth utilization
- DCGM_FI_DEV_FB_USED - GPU memory used (bytes)
- DCGM_FI_DEV_POWER_USAGE - Power consumption (watts)
- DCGM_FI_DEV_GPU_TEMP - GPU temperature (°C)

**ServiceMonitor:** (if using Prometheus Operator)
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: nvidia-dcgm-exporter
  namespace: cattle-monitoring-system
spec:
  selector:
    matchLabels:
      app: nvidia-dcgm-exporter
  namespaceSelector:
    matchNames:
      - gpu-operator
  endpoints:
    - port: metrics
      interval: 15s
```

---

## Upgrade Process

To upgrade GPU operator version:

```bash
helm upgrade gpu-operator nvidia/gpu-operator \
  -n gpu-operator \
  --set operator.defaultRuntime=containerd \
  --set driver.enabled=false \
  --set toolkit.enabled=true \
  --version=<NEW_VERSION> \
  --wait
```

**⚠️ Warning:** Test new versions in dev environment first. GPU operator upgrades can cause node reboots if driver updates are enabled.

---

## Uninstall

```bash
# Uninstall operator
helm uninstall gpu-operator -n gpu-operator

# Remove labels
kubectl label node gpu-workerx2 \
  nvidia.com/gpu.present- \
  nvidia.com/gpu.deploy.device-plugin- \
  nvidia.com/gpu.deploy.container-toolkit- \
  nvidia.com/gpu.deploy.dcgm-exporter- \
  nvidia.com/gpu.deploy.gpu-feature-discovery- \
  nvidia.com/gpu.deploy.operator-validator- \
  feature.node.kubernetes.io/pci-10de.present-

# Remove taint
kubectl taint node gpu-workerx2 nvidia.com/gpu:NoSchedule-

# Delete namespace
kubectl delete namespace gpu-operator
```

---

## Related Documentation

- K3s Hybrid Cloud Setup: `K3S-hybrid-cloud-setup-guide.md`
- Crunchy PostgreSQL: `crunchy-postgresql-deployment-guide.md`
- InferX Architecture: `hybrid-cloud-architecture.md`
- NVIDIA GPU Operator: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/

---

## Quick Reference

**Check GPU status:**
```bash
kubectl get node gpu-workerx2 -o json | jq '.status.allocatable."nvidia.com/gpu"'
```

**Check GPU operator health:**
```bash
kubectl get pods -n gpu-operator
kubectl get clusterpolicy -n gpu-operator
```

**View GPU metrics:**
```bash
kubectl port-forward -n gpu-operator svc/nvidia-dcgm-exporter 9400:9400
curl localhost:9400/metrics | grep DCGM_FI_DEV_GPU_UTIL
```

**GPU node labels required:**
```
nvidia.com/gpu.present=true
nvidia.com/gpu.deploy.device-plugin=true
nvidia.com/gpu.deploy.container-toolkit=true
inferx-gpu-worker=true
```

**GPU node taint:**
```
nvidia.com/gpu=1:NoSchedule
```
