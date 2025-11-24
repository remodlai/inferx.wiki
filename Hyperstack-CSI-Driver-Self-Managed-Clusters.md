# Hyperstack CSI Driver for Self-Managed Multi-Cloud Kubernetes

**Last Updated:** 2025-11-24
**Status:** Production Fork - Remodl AI
**Difficulty:** Advanced
**Prerequisites:** [Node Selector Tags](Node-Selector-Tags-and-Workload-Placement.md), [Tailscale Networking](Tailscale-Networking-for-Multi-Cloud-Clusters.md)

---

## The Problem: CSI Drivers Expect Managed Clusters

Cloud providers' CSI (Container Storage Interface) drivers assume you're running their managed Kubernetes service. When you deploy a self-managed Kubernetes cluster (like K3S) on cloud VMs, these drivers encounter missing metadata and fail. The Hyperstack CSI driver exemplifies this challenge - it's designed exclusively for Hyperstack-managed Kubernetes clusters and cannot provision volumes in self-managed deployments without modifications.

For multi-cloud architectures where you run the control plane on one provider (AWS) and GPU workers on another (Hyperstack), the problem compounds. The upstream Hyperstack CSI driver attempts to run on all cluster nodes, crashing repeatedly on AWS nodes where it cannot attach Hyperstack volumes. The driver also requires cluster metadata labels that only exist in Hyperstack's managed Kubernetes offering, making it completely non-functional for self-managed clusters.

This creates a dilemma. You need Hyperstack CSI for dynamic volume provisioning to support stateful applications like MinIO, but the upstream driver won't work in your multi-cloud environment. The solution requires forking the driver and adding support for self-managed cluster deployments.

## Remodl AI Fork: Multi-Cloud Support

Remodl AI maintains a fork of the Hyperstack CSI driver at https://github.com/remodlai/csi-hyperstack with enhancements specifically for self-managed multi-cloud Kubernetes deployments.

### Customizations

The fork adds three critical capabilities absent from the upstream driver.

#### NodeSelector and Toleration Support

The upstream Helm chart provides no mechanism to restrict the CSI node DaemonSet to specific nodes. In a multi-cloud cluster, this causes the DaemonSet to attempt scheduling on AWS nodes where it cannot function. The fork adds standard Kubernetes nodeSelector and tolerations support to the DaemonSet template.

The modified `daemonset-node.yaml` template now includes:

```yaml
{{- with .Values.nodeSelector }}
nodeSelector:
  {{- toYaml . | nindent 8 }}
{{- end }}
{{- with .Values.tolerations }}
tolerations:
  {{- toYaml . | nindent 8 }}
{{- end }}
```

This enables configuration like:

```yaml
nodeSelector:
  cloud: hyperstack

tolerations:
- key: nvidia.com/gpu
  operator: Exists
  effect: NoSchedule
```

The DaemonSet now runs exclusively on Hyperstack GPU nodes, avoiding AWS nodes entirely.

#### Environment Parameter Override

The upstream controller requires a `hyperstack.cloud/cluster-id` label on nodes to look up the cluster's environment for volume creation. Self-managed clusters have no cluster ID since they weren't provisioned through Hyperstack's managed service.

The fork modifies the controller logic to check for an `environment` parameter in the StorageClass before attempting cluster lookup:

```go
var volEnvironment string
if envOverride, ok := req.GetParameters()["environment"]; ok && envOverride != "" {
    volEnvironment = envOverride
    klog.Infof("Using environment from storage class: %s", volEnvironment)
} else if clusterId != "" {
    clusterDetail, err := cloud.GetClusterDetail(ctx, clusterIdInt)
    if err != nil {
        return nil, status.Errorf(codes.Internal, "Failed to get cluster: %v", err)
    }
    volEnvironment = *clusterDetail.EnvironmentName
} else {
    return nil, status.Error(codes.Internal, "No cluster ID or environment parameter")
}
```

This allows creating a StorageClass with:

```yaml
parameters:
  type: Cloud-SSD
  environment: inferx-ev
```

The controller creates volumes in the specified environment without requiring cluster metadata.

## Required Node Configuration

For the CSI driver to function on Hyperstack nodes, specific labels must be present and the node name must match the Hyperstack VM name exactly.

### Instance ID Label

The CSI driver requires the `hyperstack.cloud/instance-id` label to identify which Hyperstack VM to attach volumes to. Determine your instance ID via the Hyperstack API:

```bash
curl -X GET "https://infrahub-api.nexgencloud.com/v1/core/virtual-machines" \
  -H "api_key: YOUR_API_KEY" | jq '.instances[] | {id, name}'
```

Example output:
```json
{
  "id": 447048,
  "name": "gpu-workerx"
}
```

Add the label to your node:

```bash
kubectl label node gpu-workerx hyperstack.cloud/instance-id=447048
```

### Node Name Matching

The node name in Kubernetes must match the Hyperstack VM name exactly. If your cloud-init generates random suffixes (like `gpu-worker-a7k-h100-2`), the CSI driver cannot correlate the Kubernetes node with the Hyperstack VM.

Update your cloud-init to use consistent, predictable node names that match your Hyperstack VM naming:

```yaml
# In cloud-init
NODE_NAME="gpu-workerx"  # Must match Hyperstack VM name

# K3S config
node-name: ${NODE_NAME}
```

Avoid random suffixes or dynamic naming that prevents matching.

## Installation

### Add Helm Repository

The forked chart is not yet published to a Helm repository. Clone the repository and install from the local chart:

```bash
git clone https://github.com/remodlai/csi-hyperstack.git
cd csi-hyperstack
```

### Create Values File

Create a values file with your Hyperstack API key and multi-cloud node targeting:

```yaml
hyperstack:
  apiKey: "YOUR_HYPERSTACK_API_KEY"

nodeSelector:
  cloud: hyperstack

tolerations:
- key: nvidia.com/gpu
  operator: Exists
  effect: NoSchedule

components:
  csiHyperstack:
    image: remodlai/csi-hyperstack
    tag: v0.0.6-remodl2
```

### Install CSI Driver

```bash
helm install csi-hyperstack ./charts/csi-hyperstack \
  --namespace kube-system \
  -f csi-values.yaml
```

Verify the installation:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=csi-hyperstack
```

Expected output shows controller pod on any node and node pod only on Hyperstack GPU nodes:

```
NAME                              READY   STATUS    AGE   NODE
csi-hyperstack-77d68d6b44-xxxxx   4/4     Running   30s   aws-cpu-worker-1
csi-hyperstack-node-xxxxx         3/3     Running   30s   gpu-workerx
```

### Create Custom StorageClass

The default storage class won't work for self-managed clusters. Create one with the environment parameter:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-hyperstack-inferx
provisioner: hyperstack.csi.nexgencloud.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: Cloud-SSD
  environment: inferx-ev  # Your Hyperstack environment name
reclaimPolicy: Delete
allowVolumeExpansion: true
```

Apply the storage class:

```bash
kubectl apply -f hyperstack-storageclass.yaml
```

## Using the Storage Class

Applications can now request Hyperstack volumes via PersistentVolumeClaims:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: minio-data
  namespace: minio-hyperstack
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 500Gi
  storageClassName: csi-hyperstack-inferx
```

The CSI driver dynamically provisions a 500GB Hyperstack volume, attaches it to the GPU node where the pod schedules, and mounts it into the pod.

## Critical Known Issue: fsGroup Not Honored

A significant bug in the current CSI driver implementation prevents proper volume ownership configuration. When Kubernetes pods specify `securityContext.fsGroup` to control file ownership on mounted volumes, the CSI driver ignores this setting and mounts all volumes as `root:root`. This breaks applications running as non-root users, which is the security best practice for container workloads.

### Understanding the Problem

Modern container security requires running applications as non-root users. When MinIO specifies it should run as user ID 1000 with group ID 1000, and sets `fsGroup: 1000` to ensure the mounted volume is writable by that group, Kubernetes should configure the volume accordingly. The fsGroup mechanism instructs the kubelet to apply group ownership and the setgid bit to mounted volumes, allowing the application to write files.

The Hyperstack CSI driver's `NodeStageVolume` implementation does not read or apply the fsGroup setting from the volume context. Volumes mount with root ownership, and when MinIO attempts to create its `.minio.sys` directory structure, the operation fails with "file access denied" errors. The pod enters a crash loop despite the volume being successfully provisioned and attached.

### The Workaround

Until the CSI driver implements fsGroup support, manual intervention is required after each new volume provisions for the first time.

When a pod crashes with permission errors, SSH to the node where the pod is scheduled and locate the volume mount path:

```bash
# From your local machine, find the pod's node
kubectl get pod <pod-name> -n <namespace> -o jsonpath='{.spec.nodeName}'

# Get the PVC ID from the pod
kubectl describe pod <pod-name> -n <namespace> | grep "pvc-"

# SSH to the node
ssh ubuntu@<node-tailscale-ip>

# Find the exact mount path
mount | grep <pvc-id>
# Shows: /dev/vdX on /var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~csi/<pvc-id>/mount

# Fix ownership (adjust UID:GID to match your application)
sudo chown -R 1000:1000 /var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~csi/<pvc-id>/mount

# Exit SSH and delete the pod to restart
kubectl delete pod <pod-name> -n <namespace>
```

The StatefulSet or Deployment controller recreates the pod, which now starts successfully with the correctly-owned volume.

### Why This is Only Required Once

The `chown` operation modifies the underlying Hyperstack block volume's filesystem. Once set, the ownership persists across pod restarts and even node rescheduling. You only need to perform this workaround once per PVC, not once per pod restart.

If you delete the PVC and Kubernetes provisions a new volume, you'll need to repeat the workaround for that new volume.

### The Proper Fix

The CSI driver's `NodeServer` implementation needs modification to honor fsGroup. The fix involves reading the `csi.storage.k8s.io/fsGroup` key from the VolumeContext passed to `NodeStageVolume` and applying ownership before returning success.

The implementation should:

1. Extract fsGroup from request context
2. Apply group ownership to the staged mount path
3. Set the setgid bit (mode 02775) so new files inherit the group
4. Handle cases where fsGroup is not specified (maintain current behavior)
5. Add error handling for chown failures

Reference implementation can be found in other CSI drivers that correctly support fsGroup, such as the AWS EBS CSI driver or the GCP PD CSI driver. The Kubernetes CSI specification provides detailed guidance on fsGroup support expectations.

This fix would eliminate the manual SSH step, enable true declarative deployments, and align the driver with Kubernetes security best practices.

## Why This Fork Matters

This fork enables production-grade storage orchestration in hybrid cloud deployments. Without it, you're forced to manually provision and attach Hyperstack volumes, losing Kubernetes' declarative storage management. StatefulSets cannot scale automatically, PVC expansion requires manual intervention, and disaster recovery becomes operationally complex.

The fork's multi-cloud awareness prevents resource waste and node failures. In a cluster with 10 nodes where only 2 are Hyperstack GPU workers, the upstream driver would crash on 8 nodes while consuming resources attempting retries. The fork's nodeSelector support eliminates this inefficiency.

Most critically, the environment parameter override makes self-managed Kubernetes viable on Hyperstack. Organizations can avoid vendor lock-in to Hyperstack's managed Kubernetes offering while still benefiting from dynamic storage provisioning, backup integration via volume snapshots, and standard Kubernetes storage workflows.

## Limitations and Considerations

The Hyperstack CSI driver, even with these enhancements, supports only ReadWriteOnce volumes. This matches Hyperstack's underlying volume attachment limitation where each volume attaches to a single VM. Applications requiring ReadWriteMany (shared volumes across pods) must use alternative solutions like NFS or object storage (MinIO).

Volume attachment limits apply - each Hyperstack node supports a maximum of 10 attached volumes. In a cluster with stateful workloads across many namespaces, this limit can become a constraint requiring careful capacity planning.

The fork currently builds against CSI driver version v0.0.6. As Hyperstack releases newer upstream versions, the fork requires maintenance to incorporate bug fixes and feature additions. Organizations deploying this fork should monitor the upstream repository and periodically merge changes.

## Future: Hyperstack Node Driver for Rancher

This CSI driver fork represents a stepping stone toward fuller Hyperstack integration. Remodl AI is developing a Rancher node driver for Hyperstack that will enable automated GPU node provisioning directly from the Rancher UI. When complete, the workflow becomes:

1. Configure Hyperstack API credentials in Rancher
2. Click "Add Node" in Rancher UI
3. Select GPU type, count, and attached volume sizes
4. Rancher provisions Hyperstack VM with cloud-init
5. Node auto-joins cluster with correct labels (including instance ID)
6. CSI driver ready to provision additional volumes as needed

This eliminates manual node provisioning, cloud-init template management, and label application while ensuring correct metadata for CSI driver integration.

## Summary

The Remodl AI fork of the Hyperstack CSI driver solves the fundamental incompatibility between cloud-native CSI drivers and self-managed multi-cloud Kubernetes deployments. By adding nodeSelector support, toleration configuration, and environment parameter overrides, the fork enables production storage orchestration on Hyperstack infrastructure without vendor lock-in to managed Kubernetes offerings. This provides the foundation for stateful applications like MinIO to operate reliably in hybrid cloud architectures optimized for GPU inference workloads.

---

## Quick Reference

**Fork Repository:** https://github.com/remodlai/csi-hyperstack

**Custom Image:** `remodlai/csi-hyperstack:v0.0.6-remodl2`

**Required Node Labels:**
```bash
kubectl label node <node-name> hyperstack.cloud/instance-id=<vm-id>
```

**Installation:**
```bash
helm install csi-hyperstack ./charts/csi-hyperstack \
  --namespace kube-system \
  --set hyperstack.apiKey=$API_KEY \
  --set nodeSelector.cloud=hyperstack \
  --set components.csiHyperstack.image=remodlai/csi-hyperstack \
  --set components.csiHyperstack.tag=v0.0.6-remodl2
```

**Storage Class:**
```yaml
storageClassName: csi-hyperstack-inferx
parameters:
  environment: inferx-ev
```
