# InferX Component Requirements and Deployment

## The Problem

InferX has a specific architecture where certain components **must** run on GPU-enabled nodes while others **must** run on platform/control-plane nodes. The upstream YAMLs in `/Users/brianbagdasarian/projects/inferx-2/k8s/` are works-in-progress and do not properly implement the node affinity, tolerations, and resource requirements needed for production deployment.

This creates a critical issue: if you deploy using upstream YAMLs, components will be scheduled incorrectly, leading to:
- IxProxy attempting to schedule on non-GPU nodes (fails to communicate with NodeAgent)
- Scheduler running on platform nodes without GPU access (cannot properly schedule GPU workloads)
- NodeAgent missing GPU resources (inference fails)
- Platform services competing for GPU node resources

The production-ready configurations are maintained separately in `/Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/`, which implement proper placement constraints and resource allocations.

## Component Placement Architecture

InferX follows a two-tier node architecture:

### GPU Worker Nodes (Hyperstack/Cloud Providers)
These nodes run the actual inference workloads and require GPU hardware. They are labeled with:
```bash
cloud: "hyperstack"           # Or your cloud provider
inferx_nodeType: inferx_file  # Or inferx_blob for blob storage mode
```

### Platform Nodes (AWS/Control Plane)
These nodes run control plane services and do not have GPUs. They are labeled with:
```bash
inferx-gateway: "true"
inferx-statesvc: "true"
inferx-scheduler: "true"  # Note: Scheduler actually needs GPU node - see below
```

## GPU Node Components (DaemonSets)

### IxProxy: The Management Layer

**Purpose**: IxProxy acts as the orchestration layer that manages NodeAgent instances. It handles request routing, resource allocation decisions, and communication with the control plane but does NOT directly execute GPU operations.

**Deployment Type**: DaemonSet (runs on ALL GPU nodes)

**Critical Configuration**: IxProxy does **NOT** request GPU resources. The commented-out line in production configs is intentional:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ixproxy
  labels:
    app: ixproxy
spec:
  selector:
    matchLabels:
      app: ixproxy
  template:
    metadata:
      labels:
        app: ixproxy
    spec:
      nodeSelector:
        cloud: "hyperstack"  # Only GPU nodes
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
      containers:
        - name: ixproxy
          image: inferx/inferx_na:${VERSION}
          imagePullPolicy: IfNotPresent
          resources:
            requests:
              cpu: "10"
              memory: "10Gi"
              hugepages-2Mi: "0"
            limits:
              cpu: "20"
              memory: "50Gi"
              hugepages-2Mi: "0"
              # nvidia.com/gpu: 1  ← COMMENTED OUT INTENTIONALLY
```

**Why IxProxy Doesn't Need GPU Resources**:
1. It's a control/management process, not a compute process
2. It coordinates NodeAgent but doesn't run inference itself
3. Requesting GPU would prevent multiple IxProxies on multi-GPU nodes
4. It needs to run on GPU nodes for locality to NodeAgent, but doesn't consume GPU

**Key Environment Variables**:
```yaml
env:
  - name: STATESVC_ADDR
    value: "http://statesvc:1237"
  - name: RUN_SERVICE
    value: "IxProxy"
  - name: CACHE_MEMORY
    value: "10Gi"
  - name: CONTEXT_OVERHEAD
    value: "1500"
  - name: ENABLE_2MB_PAGE
    value: "false"
```

**Upstream vs Production Comparison**:

The upstream `/Users/brianbagdasarian/projects/inferx-2/k8s/ixproxy.yaml` is missing critical placement constraints:

```yaml
# UPSTREAM (INCOMPLETE)
spec:
  template:
    spec:
      # ❌ No nodeSelector - could schedule anywhere
      # ❌ No tolerations - won't schedule on tainted GPU nodes
      containers:
        - name: ixproxy
          resources:
            limits:
              # nvidia.com/gpu: 1  ← Commented but no context
```

The production config at `/Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/ixproxy.yaml` properly implements:
```yaml
# PRODUCTION (COMPLETE)
spec:
  template:
    spec:
      nodeSelector:
        cloud: "hyperstack"  # ✅ GPU nodes only
      tolerations:
        - key: nvidia.com/gpu  # ✅ Allows scheduling on GPU-tainted nodes
          operator: Exists
          effect: NoSchedule
```

### NodeAgent: The Execution Layer

**Purpose**: NodeAgent is the actual inference engine that loads models, executes GPU operations, and serves requests. This is where the GPU compute happens.

**Deployment Type**: DaemonSet (runs on ALL GPU nodes)

**Critical Configuration**: NodeAgent MUST request GPU resources:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nodeagent-file
  labels:
    app: nodeagent
spec:
  selector:
    matchLabels:
      app: nodeagent
  template:
    metadata:
      labels:
        app: nodeagent
    spec:
      nodeSelector:
        inferx_nodeType: inferx_file  # GPU nodes with file-based storage
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
      containers:
        - name: nodeagent
          image: inferx/inferx_na:${VERSION}
          imagePullPolicy: IfNotPresent
          securityContext:
            privileged: true
            capabilities:
              add: ["SYS_ADMIN", "IPC_LOCK", "SYS_RAWIO"]
          resources:
            requests:
              cpu: "3"
              memory: "10Gi"
              hugepages-2Mi: "0"
            limits:
              cpu: "20"
              memory: "100Gi"
              hugepages-2Mi: "0"
              nvidia.com/gpu: 1  # ✅ CRITICAL: NodeAgent needs GPU
```

**Why NodeAgent Needs GPU**:
1. Loads model weights into GPU memory
2. Executes inference kernels on GPU
3. Manages KV cache in GPU memory
4. Performs actual tensor operations

**Key Environment Variables**:
```yaml
env:
  - name: STATESVC_ADDR
    value: "http://statesvc:1237"
  - name: RUN_SERVICE
    value: "NodeAgent"
  - name: CACHE_MEMORY
    value: "10Gi"
  - name: CONTEXT_OVERHEAD
    value: "500"
  - name: ENABLE_2MB_PAGE
    value: "false"
  - name: ALLOC_MEMORY
    valueFrom:
      resourceFieldRef:
        containerName: nodeagent
        resource: limits.memory
  - name: ALLOC_CPU
    valueFrom:
      resourceFieldRef:
        containerName: nodeagent
        resource: limits.cpu
```

**Blob vs File Mode**:

InferX supports two NodeAgent deployment modes based on storage architecture:

1. **File Mode** (`inferx_nodeType: inferx_file`):
   - Standard file-based model storage
   - Uses hostPath volumes for model caching
   - Requires GPU resource: `nvidia.com/gpu: 1`
   - Production config: `nodeagent-file` DaemonSet

2. **Blob Mode** (`inferx_nodeType: inferx_blob`):
   - Object storage (S3/MinIO) for models
   - Larger memory allocation for blob caching
   - GPU resource commented out in some configs (needs verification)
   - Production config: `nodeagent-blob` DaemonSet

## GPU Node Components (Deployment)

### Scheduler: The Placement Engine

**Purpose**: Scheduler makes GPU resource allocation decisions and coordinates workload placement across NodeAgent instances. It needs access to GPU topology and node information to make intelligent scheduling decisions.

**Deployment Type**: Deployment (ONE instance per cluster)

**Critical Requirement**: Scheduler MUST run on a GPU node despite being a singleton Deployment.

**Why Scheduler Needs GPU Node Access**:
1. Reads GPU topology and capabilities via nvidia-smi/NVML
2. Monitors GPU memory utilization for scheduling decisions
3. Understands GPU interconnect topology (NVLink, PCIe)
4. Makes placement decisions based on GPU affinity

**Production Configuration**:

The Remodl cluster uses a manual node label `inferx-scheduler: "true"` to ensure Scheduler lands on a GPU node:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scheduler
  labels:
    app: scheduler
spec:
  replicas: 1
  selector:
    matchLabels:
      app: scheduler
  template:
    metadata:
      labels:
        app: scheduler
    spec:
      nodeSelector:
        inferx-scheduler: "true"  # ✅ CRITICAL: Must be manually labeled GPU node
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
      hostPID: true
      containers:
        - name: scheduler
          image: inferx/inferx_platform:${VERSION}
          imagePullPolicy: IfNotPresent
          env:
            - name: RUN_SERVICE
              value: "Scheduler"
            - name: STATESVC_ADDR
              value: "http://statesvc:1237"
            - name: ETCD_ADDRS
              value: "http://etcd:2379"
            - name: SCHEDULER_PORT
              value: "1238"
```

**Setting the Scheduler Node**:

Before deploying Scheduler, you must manually label one GPU node:

```bash
# List GPU nodes
kubectl get nodes -l cloud=hyperstack

# Label the designated scheduler node
kubectl label node <gpu-node-name> inferx-scheduler=true

# Verify
kubectl get nodes -l inferx-scheduler=true
```

**Upstream Issue**:

The upstream `/Users/brianbagdasarian/projects/inferx-2/k8s/scheduler.yaml` lacks the node selector entirely:

```yaml
# UPSTREAM (INCORRECT)
spec:
  template:
    spec:
      hostPID: true
      # ❌ No nodeSelector - will schedule on random node (likely AWS platform node)
      # ❌ No tolerations - won't tolerate GPU node taints
      containers:
        - name: scheduler
```

This causes Scheduler to land on a platform node where it cannot access GPU information, breaking scheduling logic.

## Platform Service Components

These services run on AWS/control-plane nodes and do NOT require GPU access:

### Gateway

**Purpose**: API gateway and authentication layer for InferX platform

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gateway
spec:
  replicas: 1
  template:
    spec:
      nodeSelector:
        inferx-gateway: "true"  # AWS platform node
      containers:
        - name: gateway
          image: inferx/inferx_platform:${VERSION}
          env:
            - name: RUN_SERVICE
              value: "Gateway"
            - name: STATESVC_ADDR
              value: "http://statesvc:1237"
            - name: ETCD_ADDRS
              value: "http://etcd:2379"
```

### StateService

**Purpose**: Centralized state management and coordination service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: statesvc
spec:
  replicas: 1
  template:
    spec:
      nodeSelector:
        inferx-statesvc: "true"  # AWS platform node
      containers:
        - name: statesvc
          image: inferx/inferx_platform:${VERSION}
          env:
            - name: RUN_SERVICE
              value: "StateSvc"
            - name: STATESVC_PORT
              value: "1237"
```

### Supporting Infrastructure

These also run on platform nodes:

- **etcd**: Distributed configuration and service discovery
- **PostgreSQL**: Audit database and state persistence
- **Keycloak**: Identity and access management
- **MinIO**: Object storage (if using blob mode)

All use similar node selectors to pin to platform nodes:

```yaml
spec:
  template:
    spec:
      nodeSelector:
        inferx-platform: "true"  # Or specific service labels
```

## Component Communication Flow

The architecture creates a clear separation of concerns:

```
[User Request]
     ↓
[Gateway (AWS)] ← Auth/Rate Limiting
     ↓
[Scheduler (GPU Node)] ← GPU-aware placement decision
     ↓
[IxProxy (GPU Node)] ← Request routing and coordination
     ↓
[NodeAgent (GPU Node)] ← Actual GPU inference execution
     ↓
[Response Path] → Gateway → User
```

All components communicate through StateService for coordination:

```
     [StateService (AWS)]
       /      |      \
      /       |       \
   Gateway  Scheduler  IxProxy
                         ↓
                     NodeAgent
```

## Verification After Deployment

After deploying with production configs, verify component placement:

### Check GPU Node Components

```bash
# Verify IxProxy is on all GPU nodes and NOT requesting GPU
kubectl get pods -l app=ixproxy -o wide
kubectl describe pod -l app=ixproxy | grep -A5 "Requests:"
# Should show: No nvidia.com/gpu in requests/limits

# Verify NodeAgent is on all GPU nodes and IS requesting GPU
kubectl get pods -l app=nodeagent -o wide
kubectl describe pod -l app=nodeagent | grep -A5 "Requests:"
# Should show: nvidia.com/gpu: 1

# Verify Scheduler is on a GPU node
kubectl get pod -l app=scheduler -o wide
# Should show node with cloud=hyperstack label
```

### Check Platform Node Components

```bash
# Verify Gateway, StateService, etcd are on AWS nodes
kubectl get pods -l app=gateway -o wide
kubectl get pods -l app=statesvc -o wide
kubectl get pods -l app=etcd -o wide
# Should show AWS/platform nodes, NOT GPU nodes
```

### Verify Node Labels

```bash
# Check GPU nodes have correct labels
kubectl get nodes -l cloud=hyperstack --show-labels

# Check platform nodes have correct labels
kubectl get nodes -l inferx-gateway=true --show-labels

# Verify scheduler node specifically
kubectl get nodes -l inferx-scheduler=true
```

### Check Resource Allocation

```bash
# Verify GPU allocation
kubectl describe node <gpu-node-name> | grep -A10 "Allocated resources:"
# Should show NodeAgent consuming nvidia.com/gpu
# Should NOT show IxProxy consuming nvidia.com/gpu

# Check for proper toleration
kubectl get pod -l app=ixproxy -o yaml | grep -A3 tolerations
kubectl get pod -l app=nodeagent -o yaml | grep -A3 tolerations
# Both should tolerate nvidia.com/gpu taint
```

### Test Component Communication

```bash
# Check StateService is reachable from all components
kubectl logs -l app=ixproxy | grep "Connected to StateService"
kubectl logs -l app=nodeagent | grep "Connected to StateService"
kubectl logs -l app=scheduler | grep "Connected to StateService"

# Verify Scheduler can query GPU nodes
kubectl logs -l app=scheduler | grep -i "gpu\|node registration"

# Check IxProxy → NodeAgent communication
kubectl logs -l app=ixproxy | grep -i "nodeagent"
```

## Common Deployment Issues

### Issue 1: Scheduler on Wrong Node

**Symptom**: Scheduler fails to make GPU-aware decisions, logs show "No GPU information available"

**Cause**: Scheduler deployed to AWS platform node without GPU access

**Fix**:
```bash
# Label a GPU node for scheduler
kubectl label node <gpu-node-name> inferx-scheduler=true

# Delete scheduler pod to reschedule
kubectl delete pod -l app=scheduler

# Verify new placement
kubectl get pod -l app=scheduler -o wide
```

### Issue 2: IxProxy Requesting GPU

**Symptom**: Only one IxProxy pod per GPU node, or IxProxy failing to schedule

**Cause**: `nvidia.com/gpu: 1` uncommented in IxProxy DaemonSet

**Fix**:
```bash
# Edit the DaemonSet
kubectl edit daemonset ixproxy

# Ensure nvidia.com/gpu line is commented or removed:
# resources:
#   limits:
#     # nvidia.com/gpu: 1  ← Must be commented

# Pods will restart automatically
```

### Issue 3: NodeAgent Without GPU

**Symptom**: NodeAgent starts but inference fails with "No GPU available"

**Cause**: `nvidia.com/gpu` resource not requested in NodeAgent spec

**Fix**:
```bash
# Edit the DaemonSet
kubectl edit daemonset nodeagent-file

# Ensure GPU is requested:
# resources:
#   limits:
#     nvidia.com/gpu: 1  ← Must be present

# Delete pods to recreate
kubectl delete pod -l app=nodeagent
```

### Issue 4: Components on Wrong Node Type

**Symptom**: GPU components on AWS nodes or platform components on GPU nodes

**Cause**: Missing or incorrect nodeSelector labels

**Fix**:
```bash
# Verify nodes have correct labels
kubectl label node <gpu-node> cloud=hyperstack
kubectl label node <aws-node> inferx-gateway=true

# Update deployment nodeSelector and recreate pods
kubectl delete pod -l app=<component>
```

## Best Practices

### 1. Use Production Configs as Reference

Always start with `/Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/` configs, not upstream:

```bash
# Copy production configs as starting point
cp -r /Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/* ./my-cluster/

# Customize for your environment
# Edit node labels, resource limits, storage paths
```

### 2. Label Nodes Before Deployment

```bash
# GPU nodes
kubectl label node <gpu-node-1> cloud=hyperstack
kubectl label node <gpu-node-1> inferx_nodeType=inferx_file
kubectl label node <gpu-node-1> inferx-scheduler=true  # Pick one for scheduler

# Platform nodes
kubectl label node <aws-node-1> inferx-gateway=true
kubectl label node <aws-node-2> inferx-statesvc=true
```

### 3. Deploy in Dependency Order

```bash
# 1. Platform infrastructure
kubectl apply -f etcd-with-pvc.yaml
kubectl apply -f db-deployment-with-csi-pvc.yaml
kubectl apply -f keycloak_postgres_with_csi_ebs_pvc.yaml

# 2. Platform services
kubectl apply -f statsvc_with_csi_pvc.yaml
# Use standard gateway.yaml from /Users/brianbagdasarian/projects/inferx-2/k8s/ directory
kubectl apply -f gateway.yaml

# 3. GPU components
kubectl apply -f scheduler_with_remodl_node_selector.yaml
kubectl apply -f ixproxy.yaml
kubectl apply -f nodeagent.yaml
```

### 4. Monitor Resource Utilization

```bash
# Watch GPU allocation
watch kubectl describe nodes -l cloud=hyperstack | grep -A10 "Allocated resources"

# Monitor component health
kubectl get pods -A -o wide -w

# Check logs for connection issues
kubectl logs -f -l app=scheduler
```

### 5. Document Your Node Labels

Create a node inventory document:

```yaml
# cluster-nodes.yaml
gpu_nodes:
  - name: hyperstack-gpu-1
    labels:
      cloud: hyperstack
      inferx_nodeType: inferx_file
      inferx-scheduler: "true"  # Scheduler runs here
    resources:
      nvidia.com/gpu: 8
      cpu: "192"
      memory: "1Ti"

platform_nodes:
  - name: aws-platform-1
    labels:
      inferx-gateway: "true"
      inferx-statesvc: "true"
    resources:
      cpu: "16"
      memory: "64Gi"
```

## Summary

InferX component placement requirements:

| Component | Type | Placement | GPU Resource | Why |
|-----------|------|-----------|--------------|-----|
| IxProxy | DaemonSet | GPU nodes | ❌ No | Management layer, routes to NodeAgent |
| NodeAgent | DaemonSet | GPU nodes | ✅ Yes | Executes GPU inference |
| Scheduler | Deployment | GPU node (labeled) | ❌ No | Needs GPU topology visibility |
| Gateway | Deployment | Platform nodes | ❌ No | API/Auth layer |
| StateService | Deployment | Platform nodes | ❌ No | State coordination |
| etcd | StatefulSet | Platform nodes | ❌ No | Configuration storage |
| PostgreSQL | Deployment | Platform nodes | ❌ No | Audit database |
| Keycloak | Deployment | Platform nodes | ❌ No | Identity management |

The upstream YAMLs at `/Users/brianbagdasarian/projects/inferx-2/k8s/` are incomplete and will cause misplacement. Always use the production-ready configurations at `/Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/` as your reference implementation.
