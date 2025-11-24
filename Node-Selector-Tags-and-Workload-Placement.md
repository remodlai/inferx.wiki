# Node Selector Tags and Workload Placement

## The Multi-Cloud Placement Challenge

In a multi-cloud Kubernetes deployment spanning AWS and Hyperstack infrastructure, controlling precisely where workloads execute becomes a critical operational requirement. Without deliberate placement controls, Kubernetes will schedule pods according to resource availability alone, potentially placing GPU-intensive workloads on CPU-only nodes, or scattering platform services across cloud providers in ways that increase latency and complicate troubleshooting.

The InferX platform addresses this through a comprehensive labeling and tainting strategy that provides fine-grained control over pod placement. This system balances upstream InferX requirements with production-specific needs introduced by Remodl for multi-cloud operations.

## Understanding the Label Taxonomy

The labeling strategy organizes nodes into several logical dimensions. Cloud provider labels distinguish between infrastructure origins. InferX upstream labels identify node capabilities required by the core platform. Component placement labels pin singleton services to specific nodes. Storage labels designate nodes hosting persistent storage systems. GPU metadata labels capture hardware characteristics that affect workload compatibility and performance.

### Cloud Provider Identification

Every node in the cluster receives a cloud provider label that identifies its infrastructure origin. Nodes provisioned in AWS receive `cloud=aws`, while Hyperstack infrastructure nodes receive `cloud=hyperstack`. These labels enable workloads to target specific cloud environments, which becomes essential when dealing with cloud-specific storage systems, networking configurations, or compliance requirements.

The IxProxy component demonstrates this pattern in practice. Running as a DaemonSet, it must deploy exclusively on Hyperstack GPU nodes where it manages inference execution:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ixproxy
spec:
  template:
    spec:
      nodeSelector:
        cloud: "hyperstack"
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
```

This configuration ensures IxProxy pods only schedule on Hyperstack nodes, avoiding AWS nodes entirely. The toleration allows the pods to schedule on GPU nodes despite the taint that would otherwise prevent scheduling.

### InferX Upstream Requirements

The upstream InferX platform defines two critical label pairs that identify node capabilities. The `inferx_nodeType` label distinguishes between file-based storage nodes (`inferx_file`) and blob-based storage nodes (`inferx_blob`). This distinction affects how the NodeAgent component interacts with model storage and caching subsystems. The `inferx_storage` label marks nodes that provide data storage capabilities, typically set to `data`.

These labels are typically applied during node provisioning through cloud-init configuration. For Hyperstack GPU workers, the cloud-init script automatically applies these labels as nodes join the cluster:

```yaml
# From hyperstack-gpu-worker-cloud-init.yaml
kubelet-arg:
  - "node-labels=inferx_nodeType=inferx_file"
  - "node-labels=inferx_storage=data"
  - "node-labels=cloud=hyperstack"
```

The NodeAgent DaemonSet relies on these labels to ensure it deploys only on nodes with appropriate storage capabilities:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nodeagent-file
spec:
  template:
    spec:
      nodeSelector:
        inferx_nodeType: inferx_file
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
```

A separate NodeAgent DaemonSet targets blob storage nodes:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nodeagent-blob
spec:
  template:
    spec:
      nodeSelector:
        inferx_nodeType: inferx_blob
```

This separation allows the platform to maintain distinct storage architectures while ensuring the correct agent variant deploys to each node type.

### Component Placement Labels

Production deployments require precise control over where singleton platform services execute. The InferX architecture includes several services that must run as single instances with predictable placement: StateSvc maintains cluster state, Scheduler orchestrates inference requests, etcd provides distributed configuration storage, PostgreSQL databases store audit and authentication data, Keycloak handles identity management, and Gateway manages external API access.

These services receive dedicated placement labels that administrators apply manually to specific nodes after cluster creation. Unlike cloud provider and storage labels which appear in cloud-init, component placement labels require explicit application because they designate unique responsibilities to specific nodes.

The Scheduler illustrates this pattern. It must run as a single replica on a GPU-capable node, and it receives the `inferx-scheduler=true` label:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scheduler
spec:
  replicas: 1
  template:
    spec:
      nodeSelector:
        inferx-scheduler: "true"
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
      hostPID: true
```

The requirement for a GPU node stems from the Scheduler's need to inspect GPU state and make informed placement decisions. The toleration permits scheduling on tainted GPU nodes, while the nodeSelector ensures it lands on the designated node.

Platform data services follow similar patterns. The PostgreSQL database that supports the audit system targets nodes with `inferx-postgres=true`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db
spec:
  template:
    spec:
      nodeSelector:
        inferx-postgres: "true"
```

StateSvc targets nodes labeled `inferx-statesvc=true`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: statesvc
spec:
  template:
    spec:
      nodeSelector:
        inferx-statesvc: "true"
      hostPID: true
```

The etcd key-value store requires `inferx-etcd=true`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: etcd
spec:
  template:
    spec:
      nodeSelector:
        inferx-etcd: "true"
```

These labels typically all point to the same AWS-based control plane node in production deployments. This consolidation simplifies operations by co-locating stateful services, reducing inter-service network latency, and centralizing persistent storage management through AWS EBS volumes.

### Storage System Labels

MinIO object storage receives its own placement label: `minio-node=true`. This label designates nodes that host MinIO tenant pods, which provide S3-compatible object storage for model artifacts, inference results, and other large binary objects.

Storage labels serve a distinct purpose from component placement labels. While component labels designate singleton services with specific cluster roles, storage labels may apply to multiple nodes that form storage pools or distribute storage workloads.

### GPU Metadata Labels

Nodes equipped with NVIDIA GPUs receive additional labels that capture hardware characteristics essential for workload compatibility and performance optimization. These labels encode three critical dimensions: GPU type, GPU count, and NVLink availability.

The `gpu.type` label identifies the specific GPU model present on the node. Common values include `a100` for NVIDIA A100 GPUs, `h100` for H100 GPUs, `l40` for L40 GPUs, and `a6000` for A6000 GPUs. Workloads that require specific GPU architectures or capabilities use this label to target compatible hardware.

The `gpu.count` label indicates how many GPUs are present on the node. Values typically range from `1` for single-GPU nodes to `8` for high-density GPU servers. This information helps the scheduler place multi-GPU workloads appropriately.

The `nvlink` label indicates whether GPUs on the node are connected via NVIDIA's NVLink high-bandwidth interconnect. A value of `true` signals that multi-GPU operations can leverage NVLink for fast GPU-to-GPU communication, while `false` indicates GPUs communicate through slower PCIe connections. This becomes critical for distributed training workloads and multi-GPU inference where inter-GPU bandwidth significantly impacts performance.

The cloud-init script for Hyperstack GPU workers automatically detects and applies these labels during node provisioning:

```bash
# Detect GPU info
GPU_INFO=$(sudo nvidia-smi --query-gpu=name --format=csv,noheader | head -1)
GPU_COUNT=$(sudo nvidia-smi --query-gpu=name --format=csv,noheader | wc -l)

# Determine GPU type and NVLink availability
if echo "$GPU_INFO" | grep -qi "A6000"; then
  GPU_TYPE="a6000"
  NVLINK="true"
elif echo "$GPU_INFO" | grep -qi "RTX 6000"; then
  GPU_TYPE="rtx6000"
  NVLINK="true"
elif echo "$GPU_INFO" | grep -qi "L40"; then
  GPU_TYPE="l40"
  NVLINK="false"
elif echo "$GPU_INFO" | grep -qi "H100"; then
  GPU_TYPE="h100"
  NVLINK="true"
elif echo "$GPU_INFO" | grep -qi "A100"; then
  GPU_TYPE="a100"
  NVLINK="true"
fi

# Apply labels via k3s config
echo "  - \"node-labels=gpu.type=${GPU_TYPE}\"" | sudo tee -a /etc/rancher/k3s/config.yaml
echo "  - \"node-labels=gpu.count=${GPU_COUNT}\"" | sudo tee -a /etc/rancher/k3s/config.yaml
echo "  - \"node-labels=nvlink=${NVLINK}\"" | sudo tee -a /etc/rancher/k3s/config.yaml
```

This automation ensures GPU metadata labels remain accurate and synchronized with actual hardware configuration as nodes join the cluster.

## The Role of Taints and Tolerations

While labels enable positive selection through nodeSelectors, taints provide negative selection by preventing pods from scheduling on nodes unless they explicitly tolerate the taint. This creates a defensive scheduling posture where GPU nodes reject general workloads unless specifically authorized.

All GPU nodes in the cluster receive the `nvidia.com/gpu=true:NoSchedule` taint. This taint prevents any pod without a matching toleration from scheduling on GPU hardware:

```yaml
# Applied via cloud-init on GPU nodes
kubelet-arg:
  - "register-with-taints=nvidia.com/gpu=true:NoSchedule"
```

The `NoSchedule` effect instructs Kubernetes to refuse scheduling new pods on tainted nodes unless they include an appropriate toleration. Pods already running on the node before taint application remain unaffected.

Workloads that require GPU access must declare a toleration matching the taint. The NodeAgent provides a representative example:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nodeagent-file
spec:
  template:
    spec:
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
```

The toleration key matches the taint key (`nvidia.com/gpu`), the operator `Exists` indicates the toleration applies regardless of the taint's value, and the effect matches the taint effect (`NoSchedule`). This toleration permits the NodeAgent to schedule on GPU nodes despite the protective taint.

DaemonSets like NodeAgent and IxProxy require this toleration because they must deploy on every GPU node in their target set. Without the toleration, the taint would prevent deployment, leaving GPU nodes without essential management agents.

The Scheduler Deployment also includes this toleration because it must run on a GPU node to inspect GPU state, but it is not itself a GPU workload requesting GPU resources through Kubernetes resource limits.

## Distinguishing Cloud-Init Labels from Manual Labels

Understanding which labels belong in cloud-init configuration versus which require manual application prevents inconsistency and operational errors. This distinction reflects the difference between node-intrinsic properties that can be detected during provisioning versus cluster-role assignments that administrators decide after nodes join.

### Labels Applied Through Cloud-Init

Cloud-init scripts should apply labels that reflect inherent node properties or infrastructure characteristics known at provisioning time. These include cloud provider identity (`cloud=aws` or `cloud=hyperstack`), InferX node type (`inferx_nodeType=inferx_file` or `inferx_blob`), storage capability (`inferx_storage=data`), GPU hardware metadata (`gpu.type`, `gpu.count`, `nvlink`), and the GPU taint (`nvidia.com/gpu=true:NoSchedule`).

The Hyperstack GPU worker cloud-init demonstrates this pattern:

```yaml
kubelet-arg:
  - "node-labels=inferx_nodeType=inferx_file"
  - "node-labels=inferx_storage=data"
  - "node-labels=cloud=hyperstack"
  - "node-labels=gpu.type=${GPU_TYPE}"
  - "node-labels=gpu.count=${GPU_COUNT}"
  - "node-labels=nvlink=${NVLINK}"
  - "register-with-taints=nvidia.com/gpu=true:NoSchedule"
```

These labels and taints apply automatically as the node joins the cluster, ensuring immediate correct classification without administrator intervention.

### Labels Applied Manually After Cluster Join

Component placement labels require manual application after cluster creation because they designate specific cluster roles rather than inherent node properties. These include `inferx-scheduler=true`, `inferx-postgres=true`, `inferx-etcd=true`, `inferx-keycloak=true`, `inferx-statesvc=true`, `inferx-gateway=true`, and `minio-node=true`.

Administrators apply these labels using kubectl commands targeting specific nodes:

```bash
# Designate scheduler node (must be a GPU node)
kubectl label nodes <node-name> inferx-scheduler=true

# Designate platform services node (typically AWS control plane)
kubectl label nodes <node-name> inferx-postgres=true
kubectl label nodes <node-name> inferx-etcd=true
kubectl label nodes <node-name> inferx-keycloak=true
kubectl label nodes <node-name> inferx-statesvc=true
kubectl label nodes <node-name> inferx-gateway=true

# Designate MinIO storage nodes
kubectl label nodes <node-name> minio-node=true
```

This manual approach provides flexibility to reorganize cluster roles, move services between nodes, or designate multiple nodes for redundancy without modifying cloud-init configurations and reprovisioning nodes.

## Complete Labeling Reference

The full taxonomy of labels and taints provides a comprehensive view of the placement control system:

**Cloud Provider Labels:**
- `cloud=aws` - Node provisioned in Amazon Web Services
- `cloud=hyperstack` - Node provisioned in Hyperstack infrastructure

**InferX Upstream Labels:**
- `inferx_nodeType=inferx_file` - File-based storage node
- `inferx_nodeType=inferx_blob` - Blob-based storage node
- `inferx_storage=data` - Node provides data storage capabilities

**Component Placement Labels (Manual):**
- `inferx-scheduler=true` - Designates the scheduler node (must be GPU-capable)
- `inferx-postgres=true` - Designates PostgreSQL database host nodes
- `inferx-etcd=true` - Designates etcd distributed configuration storage nodes
- `inferx-keycloak=true` - Designates Keycloak identity management nodes
- `inferx-statesvc=true` - Designates StateSvc cluster state management nodes
- `inferx-gateway=true` - Designates API Gateway nodes

**Storage System Labels:**
- `minio-node=true` - Designates MinIO object storage nodes

**GPU Metadata Labels:**
- `gpu.type=<type>` - GPU model (a100, h100, l40, a6000, rtx6000, etc.)
- `gpu.count=<number>` - Number of GPUs on the node (1, 2, 4, 8, etc.)
- `nvlink=<boolean>` - NVLink interconnect availability (true/false)

**Taints:**
- `nvidia.com/gpu=true:NoSchedule` - Prevents non-GPU workloads from scheduling on GPU nodes

## Practical Patterns for Common Scenarios

Several common deployment patterns emerge from this labeling system. Understanding these patterns accelerates correct configuration and troubleshooting.

### DaemonSet Deployment Across Node Sets

DaemonSets that must deploy on all nodes of a particular type combine nodeSelector with appropriate tolerations. The NodeAgent file variant demonstrates this for GPU nodes:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nodeagent-file
spec:
  template:
    spec:
      nodeSelector:
        inferx_nodeType: inferx_file
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
```

The nodeSelector ensures pods only deploy on nodes labeled as file storage nodes, while the toleration permits scheduling on GPU nodes despite the protective taint.

### Singleton Service Placement

Deployments that must run as single replicas on designated nodes use component placement labels:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scheduler
spec:
  replicas: 1
  template:
    spec:
      nodeSelector:
        inferx-scheduler: "true"
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
```

The single replica count combined with the specific nodeSelector ensures exactly one instance runs on the designated node. The toleration is included because the scheduler must run on a GPU node, though it does not directly consume GPU resources.

### Cloud-Specific Deployments

Workloads that must remain within a specific cloud provider's infrastructure use cloud provider labels:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ixproxy
spec:
  template:
    spec:
      nodeSelector:
        cloud: "hyperstack"
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
```

This pattern ensures IxProxy only deploys on Hyperstack GPU nodes, avoiding AWS infrastructure entirely. This becomes essential when components have dependencies on cloud-specific networking, storage, or GPU driver configurations.

### Platform Services Consolidation

Platform data services typically consolidate on a single control plane node to reduce complexity and inter-service latency:

```yaml
# All targeting the same node
nodeSelector:
  inferx-postgres: "true"
---
nodeSelector:
  inferx-etcd: "true"
---
nodeSelector:
  inferx-statesvc: "true"
```

In practice, administrators apply all these labels to a single AWS-based node, co-locating etcd, PostgreSQL, StateSvc, Keycloak, and Gateway. This consolidation simplifies persistent storage management through shared AWS EBS volumes and reduces network hops between interdependent services.

## Operational Considerations

Several operational practices emerge from this labeling strategy. Verify labels immediately after node provisioning using `kubectl describe node <node-name>` to confirm cloud-init scripts applied labels correctly. This catches configuration errors before deploying workloads.

Apply component placement labels systematically following a documented procedure. Maintain a reference document listing which nodes carry which labels, or use kubectl label commands in scripts to ensure consistency across environments.

When troubleshooting pod scheduling failures, check nodeSelector requirements against available labeled nodes. Use `kubectl get nodes --show-labels` to display all labels, then compare against pod specifications to identify mismatches.

Remember that taints and tolerations work together as a security mechanism. GPU nodes reject workloads by default through taints, and only explicitly authorized workloads with matching tolerations can schedule. This prevents accidental resource waste by placing CPU-only workloads on expensive GPU hardware.

Monitor label accuracy over time. As infrastructure evolves, labels may drift from reality if nodes are updated or replaced without proper reprovisioning. Periodic audits comparing labels against actual node configurations maintain system integrity.

The distinction between cloud-init labels and manual labels reflects different change management practices. Cloud-init labels change through infrastructure-as-code updates and node reprovisioning, while manual labels change through runtime kubectl commands. Understanding this distinction prevents attempting to modify cloud-init labels at runtime or expecting manual labels to survive node replacement.

## Conclusion

The multi-cloud label taxonomy provides precise control over workload placement without sacrificing Kubernetes' native scheduling intelligence. By combining cloud provider labels, upstream InferX requirements, component placement labels, storage designations, GPU metadata, and protective taints, administrators achieve fine-grained control over where every workload executes while maintaining clear operational boundaries between automated provisioning and deliberate placement decisions.

This system scales from simple single-cloud deployments to complex multi-cloud topologies, providing the foundation for reliable, performant, and operationally manageable inference infrastructure.
