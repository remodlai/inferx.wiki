# InferX GPU Cluster Setup on K3s - Complete Implementation Guide

## Document Version
- **Version**: 1.0
- **Date**: November 19, 2025
- **InferX Version**: v0.1.5.beta15
- **GPU Operator Version**: v25.3.0
- **Tested On**: Ubuntu 22.04 with K3s v1.33.5+k3s1

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Prerequisites](#prerequisites)
3. [Understanding the GPU Access Stack](#understanding-the-gpu-access-stack)
4. [Fresh Node Setup - Control Plane](#fresh-node-setup---control-plane)
5. [Fresh GPU Node Setup - Step by Step](#fresh-gpu-node-setup---step-by-step)
6. [GPU Operator Installation](#gpu-operator-installation)
7. [Verification and Testing](#verification-and-testing)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Clean Reinstall Procedures](#clean-reinstall-procedures)
10. [What We Learned](#what-we-learned)

---

## Architecture Overview

### The Two-Layer GPU Access Model

InferX on K3s requires **two separate GPU access mechanisms**:

#### Layer 1: K3s/Kubernetes GPU Access
```
K8s Pod with nvidia.com/gpu resource
    ↓
K3s API Server
    ↓
containerd (via RuntimeClass "nvidia")
    ↓
nvidia-container-runtime
    ↓
GPU Device Mounted into Container
```

**Purpose**: Allows Kubernetes pods to schedule and access GPUs

#### Layer 2: InferX Snapshot/Restore System
```
InferX Container (nodeagent/ixproxy)
    ↓
Docker Engine
    ↓
inferx runtime (/opt/inferx/bin/inferx)
    ↓
GPU State Snapshot/Restore (KVM-based)
```

**Purpose**: InferX's proprietary snapshot/restore for <2 second cold starts

### Why Both Are Needed

- **K3s uses containerd** for pod orchestration (even with `--docker` flag)
- **InferX uses Docker directly** for its snapshot/restore magic
- **Both need GPU access** but through different paths
- **Different runtimes**: containerd needs `nvidia` runtime, Docker needs `inferx` runtime

---

## Prerequisites

### Hardware Requirements (Per GPU Node)
- **GPU**: NVIDIA Ampere or newer (tested on L40)
- **CPU**: x86-64 with virtualization enabled in BIOS
- **Memory**: ≥64GB RAM
- **Storage**: ≥500GB SSD
- **Network**: 10Gbps recommended

### Software Requirements (Per Node)
- **OS**: Ubuntu 22.04 LTS (kernel ≥5.8.0)
- **NVIDIA Driver**: ≥535.x (tested with 570.172.08)
- **CUDA**: ≥12.5 (tested with 12.8)
- **Docker**: ≥23.x
- **K3s**: Compatible version (tested with v1.33.5+k3s1)

### Network Architecture
- All nodes must be on the same network
- Control plane node must be accessible from all worker nodes
- Tailscale or similar mesh VPN recommended for multi-cloud deployments

---

## Understanding the GPU Access Stack

### The K3s + Docker Hybrid Model

When K3s is installed with `--docker` flag:

```
┌─────────────────────────────────────────────────┐
│           K3s Control Plane (API Server)        │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│  K3s uses Docker for Container Management       │
│  BUT: RuntimeClass bypasses Docker!             │
└─────────────────────────────────────────────────┘
                      ↓
        ┌─────────────┴─────────────┐
        ↓                           ↓
┌───────────────┐          ┌────────────────┐
│  Docker Daemon│          │  containerd    │
│  (for InferX) │          │  (for K8s pods)│
└───────────────┘          └────────────────┘
        ↓                           ↓
  inferx runtime            nvidia runtime
        ↓                           ↓
    ┌───────────────────────────────────┐
    │         GPU Hardware              │
    └───────────────────────────────────┘
```

### Critical Insight: RuntimeClass Behavior

When a pod specifies `runtimeClassName: nvidia`:
1. K3s **bypasses Docker completely**
2. K3s talks **directly to containerd**
3. containerd must have the nvidia runtime configured **separately** from Docker

This is why configuring only Docker is insufficient.

---

## Fresh Node Setup - Control Plane

### Step 1: System Preparation

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y curl wget git jq

# Ensure time sync is working
sudo timedatectl set-ntp true
timedatectl status
```

### Step 2: Install Docker

```bash
# Add Docker's official GPG key
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verify Docker installation
docker --version
sudo systemctl status docker

# Add your user to docker group (optional)
sudo usermod -aG docker $USER
```

### Step 3: Install K3s Control Plane

```bash
# Install K3s server with Docker runtime
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--docker" sh -

# Wait for K3s to be ready
sleep 10

# Set kubeconfig permissions
sudo chmod 644 /etc/rancher/k3s/k3s.yaml

# Verify installation
sudo kubectl get nodes

# Get node token for worker nodes (save this!)
sudo cat /var/lib/rancher/k3s/server/node-token

# Get control plane IP (save this!)
hostname -I
```

**Save these values:**
- `K3S_TOKEN`: Output from `cat /var/lib/rancher/k3s/server/node-token`
- `K3S_URL`: `https://<CONTROL_PLANE_IP>:6443`

### Step 4: Install Helm

```bash
# Install Helm
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash

# Verify
helm version
```

---

## Fresh GPU Node Setup - Step by Step

### Step 1: System Preparation

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y curl wget git jq build-essential

# Enable virtualization (verify in BIOS first)
# Check if KVM is available
sudo apt install -y cpu-checker
sudo kvm-ok
# Should output: "KVM acceleration can be used"
```

### Step 2: Install NVIDIA Drivers

**CRITICAL**: Match driver version across all GPU nodes.

```bash
# Check if drivers are already installed
nvidia-smi

# If not installed, install NVIDIA drivers
# Option 1: Using Ubuntu's driver packages (recommended)
sudo apt install -y ubuntu-drivers-common
sudo ubuntu-drivers devices
sudo ubuntu-drivers autoinstall

# Option 2: Using NVIDIA's repository (for specific version)
# Visit: https://developer.nvidia.com/cuda-downloads
# Follow instructions for your Ubuntu version and CUDA version

# Reboot after driver installation
sudo reboot

# After reboot, verify
nvidia-smi
# Should show your GPU and driver version
```

**Example Expected Output:**
```
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 570.172.08             Driver Version: 570.172.08     CUDA Version: 12.8     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
|   0  NVIDIA L40                     On  |   00000000:00:07.0 Off |                    0 |
+-----------------------------------------------------------------------------------------+
```

**IMPORTANT**: Record your driver version - all GPU nodes must use the same version.

### Step 3: Install Docker

```bash
# Same as control plane - install Docker
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verify
docker --version
sudo systemctl status docker
```

### Step 4: Install InferX Runtime

**CRITICAL**: This must be done BEFORE installing GPU operator.

```bash
# Create InferX directories
sudo mkdir -p /opt/inferx/{bin,config,data,log,cache,snapshot,work,run,dind,sockets,sockets_host}

```

### Step 5: Configure Docker daemon.json

**CRITICAL**: Do NOT set nvidia as default runtime. Keep runc as default.

```bash
# Create initial daemon.json
sudo tee /etc/docker/daemon.json > /dev/null <<'EOF'
{
    "default-runtime": "runc",
    "features": {
        "cdi": true
    },
    "runtimes": {
        "inferx": {
            "path": "/opt/inferx/bin/inferx"
        }
    }
}
EOF

# Verify the file
cat /etc/docker/daemon.json

# Restart Docker
sudo systemctl restart docker

# Verify Docker is running
sudo systemctl status docker
```

**Why runc as default?**
- K3s expects runc as default for normal pods
- GPU operator will add nvidia runtime later
- inferx runtime is available when InferX needs it

### Step 6: Join K3s Cluster

Use the K3S_TOKEN and K3S_URL you saved from the control plane.

```bash
# Replace with your actual values
export K3S_URL="https://100.65.227.120:6443"
export K3S_TOKEN="K10f34afe5ee273ea04d1d3ad746e1b19ae135b1cf27b10d396ad9f0436a81819c8::server:a0386b56edc4a846e2a085b7920b6d89"

# Join the cluster
curl -sfL https://get.k3s.io | K3S_URL=$K3S_URL \
  K3S_TOKEN=$K3S_TOKEN \
  INSTALL_K3S_EXEC="--docker --with-node-id" sh -

# Wait for node to join
sleep 20

# Verify (from control plane)
# kubectl get nodes
```

### Step 7: Configure containerd for K3s

**CRITICAL**: This is the missing step in InferX documentation.

K3s uses containerd directly for RuntimeClass pods. We must configure containerd separately.

```bash
# Create containerd config directory
sudo mkdir -p /etc/containerd/config.d

# Create nvidia runtime config
# NOTE: The path must match where GPU operator installs the toolkit
sudo tee /etc/containerd/config.d/99-nvidia.toml > /dev/null <<'EOF'
[plugins]
  [plugins."io.containerd.grpc.v1.cri"]
    [plugins."io.containerd.grpc.v1.cri".containerd]
      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes]
        [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia]
          privileged_without_host_devices = false
          runtime_engine = ""
          runtime_root = ""
          runtime_type = "io.containerd.runc.v2"
          [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia.options]
            BinaryName = "/usr/local/nvidia/toolkit/nvidia-container-runtime"
EOF

# Verify the file
cat /etc/containerd/config.d/99-nvidia.toml

# Restart containerd and K3s
sudo systemctl restart containerd
sleep 5
sudo systemctl restart k3s-agent
sleep 20

# Verify node is ready (from control plane)
# kubectl get nodes
```

**Critical Path Notes:**
- K3s's containerd imports from `/etc/containerd/config.d/*.toml`
- GPU operator creates files in `/etc/containerd/conf.d/` (wrong directory!)
- We create the config in the correct directory BEFORE GPU operator
- The BinaryName path `/usr/local/nvidia/toolkit/nvidia-container-runtime` is where GPU operator installs it

### Step 8: Label the GPU Node

From the **control plane**:

```bash
# Replace <GPU_NODE_NAME> with your actual node name
export GPU_NODE="gpu-node-l40-1-8e185776"

# Label for InferX storage
kubectl label node $GPU_NODE inferx_storage=data --overwrite

# Label for InferX file operations
kubectl label node $GPU_NODE inferx_nodeType=inferx_file --overwrite

# Verify labels
kubectl get nodes --show-labels | grep $GPU_NODE
```

**Repeat Steps 1-8 for each GPU node.**

---

## GPU Operator Installation

### Why GPU Operator?

The GPU operator provides:
1. **Device Plugin**: Advertises GPUs to Kubernetes (`nvidia.com/gpu` resource)
2. **DCGM Exporter**: GPU metrics for monitoring
3. **GPU Feature Discovery**: Labels nodes with GPU capabilities
4. **Container Toolkit**: Configures runtime for GPU access

For InferX, we:
- ✅ Install GPU operator
- ❌ Disable driver installation (we pre-installed drivers)
- ✅ Enable toolkit (but configure it for K3s)

### Installation from Control Plane

```bash
# Add NVIDIA Helm repository
helm repo add nvidia https://nvidia.github.io/gpu-operator
helm repo update

# Install GPU Operator v25.3.0
# CRITICAL SETTINGS:
# - operator.defaultRuntime=containerd (NOT docker)
# - driver.enabled=false (we pre-installed drivers)
# - toolkit.enabled=true (needed for container runtime)

helm install --wait gpu-operator \
  nvidia/gpu-operator \
  -n gpu-operator --create-namespace \
  --set operator.defaultRuntime=containerd \
  --set driver.enabled=false \
  --set toolkit.enabled=true \
  --version=v25.3.0

# This will take 2-5 minutes
# Watch progress
kubectl get pods -n gpu-operator -w
```

### Expected Pod States

After installation completes, you should see:

```
NAME                                                        READY   STATUS
gpu-feature-discovery-xxxxx                                 1/1     Running
gpu-operator-xxxxxx                                         1/1     Running
gpu-operator-node-feature-discovery-gc-xxxxx                1/1     Running
gpu-operator-node-feature-discovery-master-xxxxx            1/1     Running
gpu-operator-node-feature-discovery-worker-xxxxx            1/1     Running (per node)
nvidia-container-toolkit-daemonset-xxxxx                    1/1     Running (per GPU node)
nvidia-cuda-validator-xxxxx                                 0/1     Completed (per GPU node)
nvidia-dcgm-exporter-xxxxx                                  1/1     Running (per GPU node)
nvidia-device-plugin-daemonset-xxxxx                        1/1     Running (per GPU node)
nvidia-operator-validator-xxxxx                             1/1     Running (per GPU node)
```

**Key Indicators of Success:**
- ✅ `nvidia-cuda-validator-xxxxx`: Should show `Completed` (not CrashLoopBackOff)
- ✅ `nvidia-device-plugin-daemonset-xxxxx`: Should show `1/1 Running`
- ✅ No pods stuck in `Init:0/1` state
- ✅ No "RuntimeHandler nvidia not supported" errors

### Post-Installation Configuration

After GPU operator is running, verify Docker daemon.json was updated:

```bash
# On each GPU node
ssh <gpu-node>

# Check daemon.json
cat /etc/docker/daemon.json

# Should now include nvidia runtimes:
# {
#     "default-runtime": "runc",
#     "features": { "cdi": true },
#     "runtimes": {
#         "inferx": { "path": "/opt/inferx/bin/inferx" },
#         "nvidia": { "path": "/usr/local/nvidia/toolkit/nvidia-container-runtime" },
#         "nvidia-cdi": { "path": "/usr/local/nvidia/toolkit/nvidia-container-runtime.cdi" },
#         "nvidia-legacy": { "path": "/usr/local/nvidia/toolkit/nvidia-container-runtime.legacy" }
#     }
# }

exit
```

If daemon.json doesn't include nvidia runtimes, the toolkit daemonset may not have configured it. Check toolkit logs:

```bash
kubectl logs -n gpu-operator nvidia-container-toolkit-daemonset-xxxxx
```

---

## Verification and Testing

### Step 1: Verify GPU Resources in Kubernetes

```bash
# Check that nodes show GPU capacity
kubectl get nodes -o json | jq '.items[] | select(.metadata.name | contains("gpu-node")) | {name: .metadata.name, gpus: .status.capacity."nvidia.com/gpu"}'

# Expected output (per GPU node):
# {
#   "name": "gpu-node-l40-1-8e185776",
#   "gpus": "1"
# }
```

If GPUs don't appear:
- Check device plugin logs: `kubectl logs -n gpu-operator nvidia-device-plugin-daemonset-xxxxx`
- Verify nvidia-smi works on the node
- Check node labels: `kubectl describe node <gpu-node-name>`

### Step 2: Test GPU Access from Kubernetes Pod

Create a test pod:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: gpu-test
spec:
  restartPolicy: Never
  containers:
  - name: gpu-test
    image: nvidia/cuda:12.8.0-base-ubuntu22.04
    command: ["nvidia-smi"]
    resources:
      limits:
        nvidia.com/gpu: 1
EOF

# Wait for pod to complete
kubectl get pod gpu-test -w

# Check logs (should show nvidia-smi output)
kubectl logs gpu-test

# Clean up
kubectl delete pod gpu-test
```

**Expected Output:**
```
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 570.172.08             Driver Version: 570.172.08     CUDA Version: 12.8     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
|   0  NVIDIA L40                     On  |   00000000:00:07.0 Off |                    0 |
+-----------------------------------------------------------------------------------------+
```

### Step 3: Test Docker GPU Access Directly

SSH to a GPU node:

```bash
ssh <gpu-node>

# Test with nvidia runtime
docker run --rm --runtime=nvidia \
  -e NVIDIA_VISIBLE_DEVICES=all \
  nvidia/cuda:12.8.0-base-ubuntu22.04 nvidia-smi

# Should show GPU information

exit
```

### Step 4: Verify RuntimeClass

```bash
# Check RuntimeClass exists
kubectl get runtimeclass

# Should show:
# NAME     HANDLER   AGE
# nvidia   nvidia    <time>

# Verify RuntimeClass configuration
kubectl get runtimeclass nvidia -o yaml

# Should show:
# apiVersion: node.k8s.io/v1
# handler: nvidia
# kind: RuntimeClass
```

### Step 5: Verify containerd Configuration

SSH to a GPU node:

```bash
ssh <gpu-node>

# Check containerd config
cat /etc/containerd/config.d/99-nvidia.toml

# Should show nvidia runtime configuration with correct BinaryName

# Check K3s containerd imports
cat /var/lib/rancher/k3s/agent/etc/containerd/config.toml

# Should show: imports = ["/etc/containerd/config.d/*.toml"]

exit
```

---

## Troubleshooting Guide

### Issue 1: Pods Stuck with "RuntimeHandler nvidia not supported"

**Symptoms:**
```
Failed to create pod sandbox: rpc error: code = Unknown desc = RuntimeHandler "nvidia" not supported
```

**Root Cause:**
containerd doesn't have the nvidia runtime configured, or the configuration is pointing to the wrong path.

**Solution:**

```bash
# On the affected GPU node
ssh <gpu-node>

# Check if config exists
cat /etc/containerd/config.d/99-nvidia.toml

# If missing or wrong, recreate it
sudo tee /etc/containerd/config.d/99-nvidia.toml > /dev/null <<'EOF'
[plugins]
  [plugins."io.containerd.grpc.v1.cri"]
    [plugins."io.containerd.grpc.v1.cri".containerd]
      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes]
        [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia]
          privileged_without_host_devices = false
          runtime_engine = ""
          runtime_root = ""
          runtime_type = "io.containerd.runc.v2"
          [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia.options]
            BinaryName = "/usr/local/nvidia/toolkit/nvidia-container-runtime"
EOF

# Restart containerd and K3s
sudo systemctl restart containerd
sleep 5
sudo systemctl restart k3s-agent
sleep 20

exit

# From control plane, delete stuck pods
kubectl delete pods -n gpu-operator --all
kubectl get pods -n gpu-operator -w
```

### Issue 2: GPU Operator Pods in CrashLoopBackOff

**Symptoms:**
Device plugin or DCGM exporter pods keep restarting.

**Check Logs:**

```bash
# Get pod name
kubectl get pods -n gpu-operator | grep CrashLoop

# Check logs
kubectl logs -n gpu-operator <pod-name>

# Check events
kubectl describe pod -n gpu-operator <pod-name>
```

**Common Causes:**
1. NVIDIA drivers not installed on node
2. Driver version mismatch between nodes
3. Toolkit not configured properly

**Verify Drivers:**

```bash
ssh <gpu-node>
nvidia-smi
# Should show GPU and driver version
exit
```

### Issue 3: nvidia.com/gpu Resource Not Appearing

**Symptoms:**
`kubectl describe node <gpu-node>` doesn't show `nvidia.com/gpu` in Capacity.

**Check Device Plugin:**

```bash
# Check device plugin is running
kubectl get pods -n gpu-operator | grep device-plugin

# Check logs
kubectl logs -n gpu-operator nvidia-device-plugin-daemonset-xxxxx
```

**Verify Node Labels:**

```bash
# Device plugin looks for specific labels
kubectl get nodes --show-labels | grep gpu-node

# Should include: feature.node.kubernetes.io/pci-10de.present=true
```

**Manual Label (if missing):**

```bash
kubectl label node <gpu-node> feature.node.kubernetes.io/pci-10de.present=true
```

### Issue 4: Docker daemon.json Keeps Reverting

**Symptoms:**
After configuring daemon.json, it keeps getting overwritten.

**Cause:**
The GPU operator's toolkit daemonset or a script is modifying it.

**Solution:**

Don't fight the toolkit - let it manage daemon.json. Just ensure it includes the inferx runtime:

```bash
# On GPU node
ssh <gpu-node>

# Check current daemon.json
cat /etc/docker/daemon.json

# If inferx runtime is missing, you may need to:
# 1. Stop the toolkit daemonset temporarily
# 2. Add inferx runtime
# 3. Make immutable (not recommended)
# OR: Let toolkit manage it and configure InferX differently

exit
```

### Issue 5: "could not select device driver with capabilities [[gpu]]"

**Symptoms:**
`docker run --gpus all` fails on the node.

**Solution:**

```bash
ssh <gpu-node>

# Check nvidia-container-cli
/usr/local/nvidia/toolkit/nvidia-container-cli info

# Should show GPU info

# Check toolkit config
cat /usr/local/nvidia/toolkit/.config/nvidia-container-runtime/config.toml

# Should have:
# [nvidia-container-cli]
# root = "/"

# If config is wrong, recreate it
sudo tee /usr/local/nvidia/toolkit/.config/nvidia-container-runtime/config.toml > /dev/null <<'EOF'
[nvidia-container-cli]
root = "/"
path = "/usr/local/nvidia/toolkit/nvidia-container-cli"
ldconfig = "@/sbin/ldconfig"

[nvidia-container-runtime]
mode = "legacy"
EOF

# Restart Docker
sudo systemctl restart docker

exit
```

---

## Clean Reinstall Procedures

### Scenario 1: Reinstall GPU Operator Only

```bash
# From control plane

# Uninstall GPU operator
helm uninstall gpu-operator -n gpu-operator

# Delete CRDs (Helm doesn't remove these)
kubectl get crds -o name | grep nvidia.com | xargs kubectl delete
kubectl get crds -o name | grep nfd.k8s-sigs.io | xargs kubectl delete

# Wait for cleanup
kubectl get pods -n gpu-operator
# Should show no pods

# Reinstall
helm install --wait gpu-operator \
  nvidia/gpu-operator \
  -n gpu-operator --create-namespace \
  --set operator.defaultRuntime=containerd \
  --set driver.enabled=false \
  --set toolkit.enabled=true \
  --version=v25.3.0
```

### Scenario 2: Clean GPU Node (Remove Everything)

**Use this when a node is completely broken and needs fresh setup.**

```bash
# SSH to the GPU node
ssh <gpu-node>

# Stop services
sudo systemctl stop k3s-agent
sudo systemctl stop docker

# Clean K3s
if command -v k3s-agent-uninstall.sh &> /dev/null; then
  sudo /usr/local/bin/k3s-agent-uninstall.sh
fi

# Clean directories
sudo rm -rf /etc/rancher/k3s
sudo rm -rf /var/lib/rancher/k3s
sudo rm -rf /var/lib/kubelet
sudo rm -rf /etc/systemd/system/k3s*

# Clean Docker
sudo systemctl stop docker
sudo rm -rf /var/lib/docker
sudo rm /etc/docker/daemon.json

# Clean containerd config
sudo rm -rf /etc/containerd/config.d
sudo rm -rf /var/lib/containerd

# Clean InferX directories (optional - saves re-download)
# sudo rm -rf /opt/inferx

# Reboot
sudo reboot
```

After reboot, start from [Fresh GPU Node Setup - Step 1](#fresh-gpu-node-setup---step-by-step).

### Scenario 3: Reinstall Entire Cluster

**Nuclear option - use when everything is broken.**

#### On Control Plane:

```bash
# Stop K3s
sudo systemctl stop k3s

# Uninstall
if command -v k3s-uninstall.sh &> /dev/null; then
  sudo /usr/local/bin/k3s-uninstall.sh
fi

# Clean directories
sudo rm -rf /etc/rancher/k3s
sudo rm -rf /var/lib/rancher/k3s
sudo rm -rf /var/lib/kubelet
sudo rm -rf /etc/systemd/system/k3s*

# Reinstall from scratch
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--docker" sh -
```

#### On Each Worker Node:

Follow [Scenario 2](#scenario-2-clean-gpu-node-remove-everything) procedure, then rejoin cluster.

---

## What We Learned

### Critical Insights from Implementation

#### 1. K3s with --docker is a Hybrid Model

**What InferX Docs Don't Tell You:**
- K3s with `--docker` flag still uses **containerd** for pod orchestration
- When pods use `runtimeClassName: nvidia`, K3s bypasses Docker entirely
- You need **both** Docker and containerd configured for GPU access

**Why This Matters:**
- InferX needs Docker for snapshot/restore
- Kubernetes needs containerd for RuntimeClass
- Configuring only Docker is insufficient

#### 2. The containerd Import Path Confusion

**The Problem:**
- GPU operator creates configs in `/etc/containerd/conf.d/`
- K3s imports from `/etc/containerd/config.d/`
- Notice the difference: `conf.d` vs `config.d`

**The Solution:**
Create the nvidia runtime config in the correct directory **before** installing GPU operator:
```bash
sudo mkdir -p /etc/containerd/config.d
sudo tee /etc/containerd/config.d/99-nvidia.toml
```

#### 3. Default Runtime Must Be runc, Not nvidia

**What We Initially Did Wrong:**
Set Docker's default-runtime to nvidia in daemon.json.

**Why It's Wrong:**
- K3s expects runc as default for normal pods
- Only GPU pods should use nvidia runtime
- Setting nvidia as default breaks non-GPU workloads

**Correct Configuration:**
```json
{
    "default-runtime": "runc",
    "runtimes": {
        "inferx": {...},
        "nvidia": {...}
    }
}
```

#### 4. operator.defaultRuntime=containerd, Not docker

**Critical Helm Setting:**
```bash
--set operator.defaultRuntime=containerd  # CORRECT
--set operator.defaultRuntime=docker      # WRONG for K3s
```

**Why:**
Even though K3s uses `--docker` flag, the GPU operator needs to configure containerd because that's what K3s uses for RuntimeClass.

#### 5. GPU Operator Version Matters

**What Worked:**
- v25.3.0: ✅ Stable, works well with K3s

**What Didn't Work:**
- v25.10.0: ❌ Various validation issues on K3s

**Recommendation:**
Use v25.3.0 until InferX officially tests with newer versions.

#### 6. InferX Runtime Must Be Pre-installed

**Order Matters:**
1. Install InferX runtime to `/opt/inferx/bin/inferx`
2. Configure daemon.json with inferx runtime
3. THEN install GPU operator

**Why:**
GPU operator's toolkit will merge configurations but won't add missing runtimes.

#### 7. The Toolkit Binary Path

**Wrong Paths We Tried:**
- `/usr/bin/nvidia-container-runtime` (where nvidia-docker2 installs it)
- `/usr/local/bin/nvidia-container-runtime`

**Correct Path:**
- `/usr/local/nvidia/toolkit/nvidia-container-runtime` (where GPU operator installs it)

**Where to Set This:**
In `/etc/containerd/config.d/99-nvidia.toml`:
```toml
BinaryName = "/usr/local/nvidia/toolkit/nvidia-container-runtime"
```

#### 8. Pre-install Drivers is Simpler

**Two Options:**
1. Let GPU operator install drivers (driver.enabled=true)
2. Pre-install drivers on nodes (driver.enabled=false)

**We Chose Option 2 Because:**
- More control over driver version
- Faster cluster rebuild (drivers already installed)
- Easier to troubleshoot
- InferX likely expects specific driver versions

#### 9. CUDA Validator is Your Friend

**What to Watch:**
When GPU operator installs, watch for:
```
nvidia-cuda-validator-xxxxx    0/1    Completed
```

**If This Shows CrashLoopBackOff:**
Your GPU stack is broken. Check:
1. nvidia-smi on the node
2. Driver installation
3. containerd nvidia runtime config

#### 10. RuntimeClass Exists But Doesn't Mean It Works

**False Positive:**
```bash
kubectl get runtimeclass nvidia
# Shows: nvidia exists ✓
```

**But pods still fail with "RuntimeHandler not supported"**

**Why:**
RuntimeClass is just a K8s object. containerd must be configured separately to handle it.

### Common Misconceptions Corrected

| Misconception | Reality |
|--------------|---------|
| "K3s with --docker means Docker handles everything" | K3s still uses containerd for RuntimeClass pods |
| "GPU operator configures everything automatically" | Not for K3s - manual containerd config needed |
| "If nvidia-smi works, GPU access should work" | Driver working ≠ container GPU access working |
| "daemon.json applies to both Docker and containerd" | No - they have separate configs |
| "Setting default-runtime=nvidia is required" | No - keep it as runc for K3s |
| "InferX docs cover K3s setup completely" | No - missing critical containerd configuration |

### Documentation Gaps in InferX K8s Guide

What InferX's official K8s deployment guide is missing:

1. ❌ No mention of containerd configuration for K3s
2. ❌ No explanation of RuntimeClass vs Docker runtime
3. ❌ No guidance on where to create nvidia runtime configs
4. ❌ No troubleshooting for "RuntimeHandler not supported"
5. ❌ No clear order of operations (InferX runtime before GPU operator)
6. ❌ No explanation of why both Docker and containerd need configuration
7. ❌ No mention of config.d vs conf.d path difference
8. ❌ No specific version recommendations for GPU operator

**This document fills those gaps.**

---

## Quick Reference: File Locations

### On GPU Nodes

| File/Directory | Purpose | Created By |
|----------------|---------|------------|
| `/opt/inferx/bin/inferx` | InferX runtime binary | Manual install |
| `/opt/inferx/*` | InferX working directories | Manual creation |
| `/etc/docker/daemon.json` | Docker runtime config | Manual + GPU operator |
| `/etc/containerd/config.d/99-nvidia.toml` | containerd nvidia runtime | Manual creation |
| `/var/lib/rancher/k3s/agent/etc/containerd/config.toml` | K3s containerd main config | K3s |
| `/usr/local/nvidia/toolkit/*` | GPU operator toolkit | GPU operator |

### On Control Plane

| File/Directory | Purpose |
|----------------|---------|
| `/etc/rancher/k3s/k3s.yaml` | kubeconfig |
| `/var/lib/rancher/k3s/server/node-token` | Token for joining nodes |

---

## Quick Reference: Commands

### Check GPU Availability in K8s
```bash
kubectl get nodes -o json | jq '.items[] | {name: .metadata.name, gpus: .status.capacity."nvidia.com/gpu"}'
```

### Test GPU Pod
```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: gpu-test
spec:
  restartPolicy: Never
  containers:
  - name: gpu-test
    image: nvidia/cuda:12.8.0-base-ubuntu22.04
    command: ["nvidia-smi"]
    resources:
      limits:
        nvidia.com/gpu: 1
EOF

kubectl logs gpu-test
kubectl delete pod gpu-test
```

### Check GPU Operator Status
```bash
kubectl get pods -n gpu-operator
kubectl get runtimeclass
kubectl describe node <gpu-node> | grep nvidia.com/gpu
```

### On GPU Node: Test Docker GPU Access
```bash
docker run --rm --runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all nvidia/cuda:12.8.0-base-ubuntu22.04 nvidia-smi
```

### On GPU Node: Check Configs
```bash
cat /etc/docker/daemon.json
cat /etc/containerd/config.d/99-nvidia.toml
cat /var/lib/rancher/k3s/agent/etc/containerd/config.toml
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-19 | Initial comprehensive documentation |

---

## Support and Troubleshooting

### When Things Go Wrong

1. **Start with verification**: Run all checks in [Verification and Testing](#verification-and-testing)
2. **Check logs systematically**: GPU operator → device plugin → containerd → Docker
3. **Verify file paths**: Most issues are wrong paths or wrong directories
4. **Compare configs**: Use this guide's exact configs
5. **Clean reinstall**: When in doubt, follow [Clean Reinstall Procedures](#clean-reinstall-procedures)

### Getting Help

When asking for help, provide:
1. Output of `kubectl get pods -n gpu-operator`
2. Output of `kubectl get nodes`
3. Contents of `/etc/docker/daemon.json`
4. Contents of `/etc/containerd/config.d/99-nvidia.toml`
5. Output of `nvidia-smi` on the GPU node
6. Logs from failing pods

---

## Conclusion

This implementation successfully achieves:
- ✅ GPU access from Kubernetes pods
- ✅ Docker configured with InferX runtime
- ✅ containerd configured with nvidia runtime
- ✅ GPU operator managing device plugin and monitoring
- ✅ K3s cluster with GPU scheduling capability
- ✅ Foundation ready for InferX deployment

The key insight is understanding the two-layer GPU access model and configuring both Docker and containerd appropriately for their respective roles.

**Next Steps:**
1. Deploy InferX platform services
2. Configure InferX nodeagent and ixproxy
3. Test InferX snapshot/restore functionality
4. Deploy inference workloads

---

**Document maintained by:** LexIQ Development Team  
**Last verified:** November 19, 2025  
**Environment:** K3s v1.33.5+k3s1, GPU Operator v25.3.0, InferX v0.1.5.beta10