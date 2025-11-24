# Advanced: Multi-Cloud Model Storage with MinIO for Cost Optimization

**Last Updated:** 2025-11-24
**Status:** Optional Enhancement
**Difficulty:** Advanced
**Prerequisites:** [InferX Provider Requirements](InferX-Provider-Requirements-and-Multi-Cloud-Rationale.md), [Tailscale Networking](Tailscale-Networking-for-Multi-Cloud-Clusters.md)

---

## Understanding the Problem

When deploying InferX across multiple cloud providers, organizations quickly encounter a storage dilemma that has no perfect solution. Hyperstack provides the KVM virtualization and GPU access that InferX requires for sub-2-second cold starts, but the platform's storage architecture creates significant operational and financial constraints. Understanding these constraints and their cascading effects is essential before evaluating whether a multi-cloud storage strategy provides value for your deployment.

Hyperstack offers block volumes rather than S3-compatible object storage. These volumes attach to a single virtual machine at a time, preventing shared access across multiple GPU nodes. This architectural limitation becomes immediately problematic when managing model libraries. If you have three GPU nodes and need to serve the same model on all three, you cannot simply mount a shared volume. Instead, you must duplicate the model onto three separate volumes attached to each node, tripling storage consumption and costs.

The economics of this duplication quickly become unsustainable. Hyperstack block volumes cost $70 per terabyte per month, approximately three times the cost of AWS S3 at $23 per terabyte per month. Consider a typical production deployment managing 75 models averaging 10GB each, totaling 750GB. If only 10-20 of these models see active usage at any given time, storing the entire library on Hyperstack volumes wastes significant resources. The 55 inactive models consume expensive storage while providing no operational value.

This creates a classic multi-cloud cost optimization opportunity. AWS provides cheap, unlimited object storage through S3, while Hyperstack provides expensive but fast block storage. The challenge is architecting a system that leverages each cloud's strengths while avoiding their weaknesses.

## Why This Solution Is Optional

Before diving into implementation details, it's critical to understand when this architecture provides value and when simpler approaches suffice. Multi-cloud storage optimization is not required for InferX deployments. It solves a specific problem that only emerges at certain scales and usage patterns.

If your deployment serves fewer than 20 models and all of them are actively used, the complexity of multi-cloud storage orchestration outweighs its benefits. Simply storing all models on Hyperstack volumes provides operational simplicity, eliminates cross-cloud networking concerns, and reduces moving parts in your infrastructure. The cost difference for 20 actively-used models totals approximately $15-20 per month, which rarely justifies the engineering effort required to implement and maintain a dual-tenant MinIO architecture with Temporal workflow orchestration.

The break-even point occurs around 30 total models, where the ratio of inactive to active models begins to favor tiered storage. Above this threshold, the economics shift decisively toward multi-cloud optimization. A deployment with 75 models where only 20 are active wastes approximately $38 per month on inactive model storage in a single-cloud architecture, while the multi-cloud approach adds only $18 per month in AWS egress costs for staging operations.

Beyond pure economics, this architecture provides operational benefits that may justify adoption even at smaller scales. The ability to stage models on-demand enables rapid experimentation with new models without committing expensive GPU node storage. Automatic eviction of unused models prevents storage exhaustion without manual intervention. Centralized model library management in AWS S3 simplifies backup, versioning, and disaster recovery. If these capabilities align with your operational requirements, the architecture delivers value independent of cost savings.

## The Three-Tier Architecture

The solution implements a three-tier storage hierarchy that separates model lifecycle states across appropriate infrastructure. Each tier optimizes for different access patterns, cost profiles, and operational characteristics.

### Tier 1: Cold Storage in AWS S3

The foundation of the architecture stores the complete model library in AWS S3. When a user clicks "Add Model" in the InferX dashboard and enters a HuggingFace model identifier, a Temporal workflow downloads the model from HuggingFace and uploads it directly to S3. This model becomes part of the organization's permanent library, available for provisioning to InferX at any time.

Storage in S3 costs $23 per terabyte per month, making it economical to maintain large libraries of hundreds of models. The model exists in the "Available" state at this tier. It consumes no Hyperstack storage, cannot serve inference requests, and requires provisioning before becoming operational. This trade-off between availability and cost defines the cold storage tier.

The AWS S3 tier also provides durability guarantees that block volumes cannot match. S3 offers eleven nines of durability through automated replication across availability zones. If a Hyperstack GPU node fails or a volume becomes corrupted, models stored only on Hyperstack are lost. Models in S3 remain safe and can be re-provisioned to replacement infrastructure without data loss.

### Tier 2: Hot Storage on Hyperstack MinIO

When a user creates an InferX function configuration and clicks "Deploy", the architecture moves the model from cold storage to hot storage. A Temporal workflow executes the provisioning sequence: validate that the model exists in AWS S3, check available space on Hyperstack MinIO, copy the model from S3 to Hyperstack using the MinIO client, and finally create the InferX function that will load the model.

The copy operation traverses the Tailscale network connecting AWS and Hyperstack, achieving approximately 1.69 Gbps throughput. A typical 10GB model transfers in 48 seconds. This delay occurs once per model during initial provisioning and represents the cost of on-demand staging rather than continuous replication.

Once staged on Hyperstack MinIO, the model exists within the high-speed Hyperstack VPC network. GPU nodes access MinIO via VPC addresses at 15.4 Gbps, approaching local disk speed. Loading a 10GB model from Hyperstack MinIO to GPU memory takes approximately 6 seconds, only one second slower than loading from local NVMe storage. This performance characteristic makes shared MinIO storage on the Hyperstack VPC functionally equivalent to local storage for model loading operations.

Storage at this tier costs $70 per terabyte per month, but the architecture only stores actively-provisioned models. In a deployment serving 20 active models out of a 75-model library, Tier 2 stores 200GB rather than 750GB, dramatically reducing costs compared to storing the entire library on Hyperstack.

### Tier 3: GPU Snapshots on Local Disk

After vLLM loads a model from Hyperstack MinIO into GPU memory, InferX creates a snapshot of the GPU state on local disk. This snapshot enables the signature sub-2-second cold starts that define InferX's value proposition. The snapshot exists only on the specific GPU node where the model was loaded and represents the final tier of the storage hierarchy.

Snapshots consume local disk space on GPU nodes, which is why evicting unused models matters. If models accumulate snapshots across multiple GPU nodes without cleanup, local disk exhaustion eventually blocks new deployments. The three-tier architecture addresses this through coordinated lifecycle management across all tiers.

## Dual MinIO Tenant Design

The architecture deploys two independent MinIO tenants rather than a single distributed MinIO cluster. This design decision stems from MinIO's erasure coding requirements, which impose strict latency constraints that cross-cloud networking cannot satisfy.

MinIO distributed mode uses erasure coding to provide data redundancy and integrity. This approach splits data into chunks, adds parity information, and distributes chunks across multiple drives. When writing data, MinIO must successfully write to a quorum of drives before acknowledging the write operation to the client. This quorum requirement means that all nodes in the distributed cluster must respond within milliseconds of each other.

AWS and Hyperstack connect via Tailscale with latencies typically ranging from 50-200ms depending on routing and geographic distance. MinIO's erasure coding cannot tolerate this latency. Write operations would timeout, the cluster would constantly report degraded health, and performance would be unusable. MinIO's documentation explicitly warns against deploying distributed clusters across high-latency networks, making a single cross-cloud cluster architecturally infeasible.

The solution deploys two completely independent MinIO tenants, each optimized for its environment. Data moves between these tenants on-demand via explicit copy operations orchestrated by Temporal workflows rather than through continuous replication.

### MinIO-AWS: Centralized Model Registry

The AWS tenant runs as a high-availability deployment with four servers configured in erasure coding mode with EC:2 (two parity drives). This configuration tolerates up to two simultaneous server failures while maintaining data availability. Each server attaches a 50GB EBS volume using the `ebs-csi-default-sc` storage class, providing 200GB total capacity after accounting for erasure coding overhead.

Node affinity rules ensure that all four MinIO pods schedule on AWS nodes only, keeping the entire deployment within AWS's low-latency network. This placement enables erasure coding to function correctly and provides fast access from other AWS-hosted platform services like Temporal workers, the InferX dashboard, and administrative tools.

The tenant hosts three buckets serving different purposes. The `models` bucket stores the complete model library downloaded from HuggingFace. The `logs` bucket provides centralized log aggregation for InferX components, Temporal workflows, and Kubernetes events. The `branding` bucket stores organization logos, custom themes, and dashboard assets.

Access to MinIO-AWS occurs through multiple network paths. AWS-hosted services access MinIO via Kubernetes internal DNS at `minio.minio-aws.svc.cluster.local:443`. This path provides the lowest latency for platform services running on AWS nodes. Services running on Hyperstack nodes access MinIO-AWS via Tailscale, routing through the encrypted mesh network that connects both clouds.

### MinIO-Hyperstack: High-Speed Model Cache

The Hyperstack tenant runs as a single-server deployment without erasure coding. High availability is not required because all data in this tenant is ephemeral cache that can be regenerated from AWS S3. If the MinIO-Hyperstack pod fails, Temporal workflows simply re-stage affected models from S3.

The single server attaches a 2TB block volume using Hyperstack's `local-path` storage class. This volume provides ample space for staging 20-30 active models plus GPU snapshots and temporary data. The pod schedules on a specific GPU node labeled with `minio-node=true` and includes tolerations for the `nvidia.com/gpu:NoSchedule` taint that Kubernetes applies to GPU nodes.

Scheduling MinIO on a GPU node rather than a dedicated storage node is intentional. GPU nodes in Hyperstack have excellent networking (15.4 Gbps VPC throughput), while CPU-only nodes suffer from severely degraded networking (18 MB/s). Placing MinIO on a GPU node ensures that model transfers between nodes occur at high speed.

The tenant hosts three buckets optimized for different access patterns. The `models` bucket stores staged models ready for vLLM to load. The `snapshots` bucket stores GPU memory snapshots created by InferX. The `cache` bucket provides temporary storage for intermediate data during model processing.

Network access to MinIO-Hyperstack follows two paths depending on the client. GPU nodes access MinIO via the Hyperstack VPC network at `10.0.1.x:9000`, achieving 15.4 Gbps throughput. AWS-hosted management tools access MinIO via Tailscale at `100.x:9000`, sufficient for administrative operations but too slow for model loading during inference.

## Temporal Workflow Orchestration

The three-tier architecture requires sophisticated orchestration to maintain consistency across storage locations, enforce eviction policies, and handle error conditions. Temporal provides the durable workflow engine that coordinates these operations.

### Add Model Workflow: HuggingFace to AWS S3

When a user adds a model through the dashboard, the system initiates the add model workflow. This workflow executes a single activity that downloads the model from HuggingFace and uploads it to AWS S3.

```python
from huggingface_hub import snapshot_download
import subprocess
from temporalio import activity

@activity.defn
async def download_model_from_huggingface(model_id: str) -> str:
    """Download model from HuggingFace and upload to AWS S3"""

    # Download model to temporary location
    local_path = snapshot_download(
        repo_id=model_id,
        cache_dir="/tmp/hf-cache",
        resume_download=True
    )

    # Upload to AWS S3 via MinIO client
    subprocess.run([
        "mc", "mirror",
        local_path,
        f"aws-s3/inferx-models/{model_id}",
        "--overwrite"
    ], check=True)

    return f"s3://inferx-models/{model_id}"
```

The workflow completes by inserting a record into the model library table with status "Available". The model consumes no Hyperstack storage at this point and cannot serve inference requests until provisioned.

This separation between adding and provisioning models enables library management independent of GPU resource consumption. Organizations can add hundreds of models to their library for experimentation without committing GPU node storage. Only models that prove valuable progress to the provisioning stage.

### Provision Model Workflow: AWS S3 to Hyperstack MinIO

The provision workflow implements a multi-step sequence that validates preconditions, stages the model, creates the InferX function, and waits for snapshot creation.

```typescript
import { proxyActivities, sleep } from '@temporalio/workflow';
import type * as activities from '../activities';

const {
  validateModelInS3,
  checkHyperstackSpace,
  copyModelToHyperstack,
  createInferXFunction,
  waitForSnapshot
} = proxyActivities<typeof activities>({
  startToCloseTimeout: '10 minutes',
  retry: {
    maximumAttempts: 3,
    initialInterval: '10s'
  }
});

export async function provisionModelWorkflow(config: ModelConfig): Promise<ProvisionResult> {
  // Validate model exists in AWS S3
  const modelInfo = await validateModelInS3(config.model_id);

  // Check available space on Hyperstack MinIO
  const availableSpace = await checkHyperstackSpace();
  if (availableSpace < modelInfo.sizeGB) {
    throw new Error(`Insufficient space. Need ${modelInfo.sizeGB}GB, have ${availableSpace}GB`);
  }

  // Copy model from AWS S3 to Hyperstack MinIO
  await copyModelToHyperstack(config.model_id);

  // Create InferX function that will load the model
  const functionId = await createInferXFunction(config);

  // Wait for vLLM to load model and create snapshot
  await waitForSnapshot(functionId);

  return {
    functionId,
    status: 'Provisioned',
    stagedAt: new Date()
  };
}
```

The copy operation represents the most critical activity in the workflow. This activity executes the MinIO client mirror command that transfers the model from AWS S3 to Hyperstack MinIO.

```python
@activity.defn
async def copy_model_to_hyperstack(model_id: str):
    """Copy model from AWS S3 to Hyperstack MinIO"""

    # Execute mc mirror command across Tailscale network
    result = subprocess.run([
        "mc", "mirror",
        f"aws-s3/inferx-models/{model_id}",
        f"minio-hyperstack/models/{model_id}",
        "--overwrite",
        "--preserve"
    ], capture_output=True, text=True)

    if result.returncode != 0:
        raise RuntimeError(f"Failed to copy model: {result.stderr}")

    # Record that model is now staged on Hyperstack
    await db.execute(
        "INSERT INTO hyperstack_staged_models (model_id, staged_at) VALUES ($1, NOW())",
        model_id
    )

    return f"Staged {model_id} on Hyperstack MinIO"
```

The transfer occurs over the Tailscale network at approximately 1.69 Gbps. For a 10GB model, this operation takes 48 seconds. The activity configuration specifies a 10-minute timeout to accommodate larger models and network variability, with automatic retry on transient failures.

After successful copying, the workflow creates the InferX function. This operation instructs vLLM to load the model from Hyperstack MinIO into GPU memory. The vLLM load operation accesses MinIO via the Hyperstack VPC at 15.4 Gbps, completing in approximately 6 seconds for a 10GB model.

The final workflow step waits for InferX to create a GPU snapshot. This step polls the InferX API until the function reports a healthy snapshot exists. Only after snapshot creation does the workflow mark the model as "Provisioned" and return success to the caller.

### Eviction Workflow: Automated Cleanup

The eviction workflow runs on a scheduled basis, typically every 24 hours. This workflow identifies models with no active snapshots, deletes them from Hyperstack MinIO, and updates tracking databases.

```typescript
import { proxyActivities } from '@temporalio/workflow';
import type * as activities from '../activities';

const {
  getEvictionGracePeriod,
  findUnusedModels,
  evictModel,
  logEvictionEvent
} = proxyActivities<typeof activities>({
  startToCloseTimeout: '5 minutes'
});

export async function evictUnusedModelsWorkflow(): Promise<EvictionReport> {
  // Get platform administrator's configured grace period
  const gracePeriodHours = await getEvictionGracePeriod();

  // Find models eligible for eviction
  const unusedModels = await findUnusedModels(gracePeriodHours);

  const evictionResults = [];

  // Evict each unused model
  for (const modelId of unusedModels) {
    try {
      await evictModel(modelId);
      await logEvictionEvent(modelId, 'success');
      evictionResults.push({ modelId, status: 'evicted' });
    } catch (error) {
      await logEvictionEvent(modelId, 'failed', error.message);
      evictionResults.push({ modelId, status: 'failed', error: error.message });
    }
  }

  return {
    totalChecked: unusedModels.length,
    evicted: evictionResults.filter(r => r.status === 'evicted').length,
    failed: evictionResults.filter(r => r.status === 'failed').length,
    gracePeriodHours,
    results: evictionResults
  };
}
```

The grace period provides critical protection against thrashing. If a model is provisioned, its snapshot deleted, and then immediately re-provisioned, the system wastes AWS egress charges staging the model twice. The grace period ensures that models remain staged on Hyperstack for a configurable duration after their last snapshot deletion, allowing rapid re-provisioning without re-staging.

Platform administrators configure the grace period through the InferX dashboard. Common values include 6 hours for aggressive cost optimization, 24 hours for balanced operation, 48 hours for stability-focused deployments, or 168 hours (7 days) for environments where re-provisioning costs exceed storage costs.

The activity that identifies unused models queries the InferX database across all tenants and namespaces to find models with no active snapshots.

```python
@activity.defn
async def find_unused_models(grace_period_hours: int) -> list[str]:
    """Find models with no active snapshots after grace period"""

    cutoff_time = datetime.now() - timedelta(hours=grace_period_hours)

    # Query across ALL tenants and namespaces
    unused = await db.fetch("""
        SELECT m.model_id
        FROM hyperstack_staged_models m
        WHERE m.staged_at < $1
        AND NOT EXISTS (
            SELECT 1 FROM inferx_functions f
            WHERE f.model_id = m.model_id
            AND f.status IN ('Provisioned', 'Ready')
        )
    """, cutoff_time)

    return [row['model_id'] for row in unused]
```

The eviction activity removes the model from Hyperstack MinIO and updates tracking databases.

```python
@activity.defn
async def evict_model(model_id: str):
    """Remove model from Hyperstack MinIO"""

    # Delete from MinIO
    result = subprocess.run([
        "mc", "rm", "--recursive", "--force",
        f"minio-hyperstack/models/{model_id}"
    ], capture_output=True, text=True)

    if result.returncode != 0:
        raise RuntimeError(f"Failed to evict {model_id}: {result.stderr}")

    # Update database to reflect eviction
    await db.execute(
        "DELETE FROM hyperstack_staged_models WHERE model_id = $1",
        model_id
    )

    # Log eviction for audit trail
    await db.execute("""
        INSERT INTO model_lifecycle_events (model_id, event_type, timestamp)
        VALUES ($1, 'evicted', NOW())
    """, model_id)

    return f"Evicted {model_id} from Hyperstack"
```

The workflow ensures that models remain in AWS S3 even after eviction from Hyperstack. This provides the safety guarantee that eviction is reversible. If a model becomes needed again, the provision workflow simply re-stages it from S3 to Hyperstack without requiring a new download from HuggingFace.

## Detailed Cost Analysis

Understanding the economics of multi-cloud storage requires examining specific deployment scenarios with realistic usage patterns. Consider a production deployment managing 75 models averaging 10GB each, with 20 models actively provisioned and 55 in cold storage.

### Single-Cloud Hyperstack Baseline

Storing all 75 models on Hyperstack block volumes costs $52.50 per month (750GB at $70 per TB). This approach provides simplicity and eliminates cross-cloud complexity. All models load from local or VPC-attached storage at maximum speed. No egress charges apply since data never leaves Hyperstack.

The limitations of this approach emerge when the model library grows. Adding 25 more models to reach 100 total models increases storage costs to $70 per month, even if those 25 new models remain unused. Storage costs scale linearly with library size regardless of actual usage.

### Multi-Cloud Tiered Storage

The tiered architecture stores all 75 models in AWS S3 at $17.25 per month (750GB at $23 per TB). The 20 actively-provisioned models stage to Hyperstack MinIO, consuming 200GB at $70 per TB for $14 per month. AWS charges egress fees when staging models from S3 to Hyperstack, approximately $0.09 per GB, resulting in $18 per month for staging 20 models initially.

Total storage cost reaches $49.25 per month, saving $3.25 monthly compared to single-cloud. At this scale, the cost savings barely justify the complexity.

However, the economics shift dramatically as the model library grows. Adding 25 unused models to reach 100 total models increases AWS S3 storage to $23 per month (1TB at $23 per TB). Hyperstack storage remains $14 per month since only 20 models are actively provisioned. Egress remains $18 per month. Total cost reaches $55 per month, while single-cloud Hyperstack costs $70 per month, saving $15 per month.

At 150 models with 20 active, multi-cloud costs $71.75 per month while single-cloud costs $105 per month, saving $33.25 monthly. At 200 models with 20 active, multi-cloud costs $90.50 per month while single-cloud costs $140 per month, saving $49.50 monthly.

The break-even point occurs around 30 total models where the ratio of inactive to active models makes tiered storage economically favorable. Above this threshold, savings scale linearly with library size.

### Impact of Eviction and Re-Provisioning

The analysis above assumes each model provisions once and never re-provisions. Real deployments exhibit churn as tenants provision models, delete them, and later re-provision them. Each re-provisioning cycle incurs additional AWS egress charges.

If a model provisions, evicts after the grace period, and then re-provisions, the organization pays AWS egress charges twice for the same model. A 10GB model costs $0.90 in egress charges per provisioning cycle. If models churn frequently, these costs accumulate quickly.

The grace period mechanism mitigates this cost. A 24-hour grace period means models remain staged on Hyperstack for one day after their last snapshot deletion. If a tenant re-provisions the model within 24 hours, no re-staging occurs and no additional egress charges apply.

Monitoring re-provisioning frequency informs grace period tuning. If metrics show models rarely re-provision within 7 days of eviction, reducing the grace period to 24 hours saves Hyperstack storage costs. If metrics show frequent re-provisioning within 48 hours, extending the grace period to 3-4 days reduces egress costs.

Platform administrators access these metrics through the InferX dashboard, which displays re-provisioning frequency per model, average time between eviction and re-provisioning, and total monthly egress costs. This visibility enables data-driven grace period optimization.

## Deployment Configuration

Implementing the dual-tenant MinIO architecture requires specific Kubernetes configurations for each tenant.

### MinIO-AWS Tenant Configuration

The AWS tenant YAML defines a four-server high-availability deployment with erasure coding.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: minio-aws-config
  namespace: minio-aws
stringData:
  config.env: |-
    export MINIO_ROOT_USER="admin"
    export MINIO_ROOT_PASSWORD="InferX-MinIO-AWS-2025"
    export MINIO_STORAGE_CLASS_STANDARD="EC:2"
    export MINIO_BROWSER="on"
type: Opaque
---
apiVersion: minio.min.io/v2
kind: Tenant
metadata:
  name: minio-aws
  namespace: minio-aws
spec:
  configuration:
    name: minio-aws-config
  image: quay.io/minio/minio:latest
  pools:
  - name: pool-0
    servers: 4
    volumesPerServer: 1
    volumeClaimTemplate:
      metadata:
        name: data
      spec:
        accessModes:
        - ReadWriteOnce
        resources:
          requests:
            storage: 50Gi
        storageClassName: ebs-csi-default-sc
    affinity:
      nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:
          - matchExpressions:
            - key: cloud
              operator: In
              values:
              - aws
    resources:
      requests:
        cpu: 250m
        memory: 1Gi
      limits:
        cpu: 1000m
        memory: 2Gi
  requestAutoCert: true
```

The configuration specifies four servers, each requesting a 50GB EBS volume. The storage class annotation `EC:2` configures erasure coding with two parity drives, providing redundancy while maximizing usable capacity. Node affinity rules constrain scheduling to nodes labeled `cloud=aws`, ensuring all pods remain within AWS's low-latency network.

Resource requests allocate 250 millicores CPU and 1GB memory per pod, with limits at 1 full CPU core and 2GB memory. This sizing accommodates typical model management workloads while preventing resource contention with other platform services.

The `requestAutoCert: true` setting instructs the MinIO Operator to generate TLS certificates using Kubernetes' certificate signing infrastructure, enabling encrypted communication between MinIO pods and clients.

### MinIO-Hyperstack Tenant Configuration

The Hyperstack tenant YAML defines a single-server deployment optimized for high-speed model staging.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: minio-hyperstack-config
  namespace: minio-hyperstack
stringData:
  config.env: |-
    export MINIO_ROOT_USER="admin"
    export MINIO_ROOT_PASSWORD="InferX-MinIO-Hyperstack-2025"
    export MINIO_BROWSER="on"
type: Opaque
---
apiVersion: minio.min.io/v2
kind: Tenant
metadata:
  name: minio-hyperstack
  namespace: minio-hyperstack
spec:
  configuration:
    name: minio-hyperstack-config
  image: quay.io/minio/minio:latest
  pools:
  - name: pool-0
    servers: 1
    volumesPerServer: 1
    volumeClaimTemplate:
      metadata:
        name: data
      spec:
        accessModes:
        - ReadWriteOnce
        resources:
          requests:
            storage: 2000Gi
        storageClassName: local-path
    affinity:
      nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:
          - matchExpressions:
            - key: minio-node
              operator: In
              values:
              - "true"
    tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
    resources:
      requests:
        cpu: 500m
        memory: 1Gi
      limits:
        cpu: 2000m
        memory: 4Gi
  requestAutoCert: true
```

The single-server configuration eliminates erasure coding overhead, providing full 2TB usable capacity from the attached volume. Node affinity targets nodes labeled `minio-node=true`, allowing administrators to designate a specific GPU node for MinIO deployment.

The tolerations block includes `nvidia.com/gpu:NoSchedule`, permitting the MinIO pod to schedule on GPU nodes despite Kubernetes' default behavior of reserving GPU nodes exclusively for GPU-requesting workloads. This toleration is essential because MinIO does not request GPU resources but must colocate with GPU nodes for optimal networking.

Resource requests allocate 500 millicores CPU and 1GB memory, with higher limits at 2 full cores and 4GB memory compared to the AWS tenant. This increased allocation reflects the higher throughput demands of serving model data to GPU nodes over the VPC network.

## Network Performance Validation

The architecture depends on specific network performance characteristics between different infrastructure layers. Validating these performance assumptions before production deployment prevents surprises after migration.

Between Hyperstack GPU nodes over the VPC network, iperf3 testing demonstrates consistent 15.4 Gbps throughput. This bandwidth approaches the 16 Gbps theoretical maximum of local NVMe storage, making network-attached MinIO storage functionally equivalent to local disk for model loading operations.

Testing a 10GB model load from Hyperstack MinIO to GPU memory consistently completes in 6 seconds. The same model loaded from local NVMe storage completes in 5 seconds. This one-second difference represents acceptable overhead considering the operational benefits of shared storage.

Between AWS and Hyperstack over the Tailscale network, iperf3 testing shows approximately 1.29 Gbps when both endpoints use Tailscale addresses. This bandwidth suffices for staging operations where 10GB models transfer in 48 seconds. While slower than VPC networking, Tailscale throughput remains acceptable because staging occurs once per model during provisioning rather than during every inference request.

Between Hyperstack GPU nodes using Tailscale addresses rather than VPC addresses, throughput drops to the same 1.29 Gbps. This performance degradation occurs when workloads mistakenly connect to MinIO via Tailscale addresses instead of VPC addresses. Ensuring that vLLM configurations specify VPC addresses for MinIO prevents this performance loss.

Local disk on Hyperstack GPU nodes delivers approximately 16 Gbps sustained read throughput, providing the baseline against which network storage compares. The 15.4 Gbps VPC networking represents 96% of local disk performance, explaining why shared MinIO storage does not create perceptible latency during model loading.

## Implementation Guide

Deploying the dual-tenant MinIO architecture follows a specific sequence that ensures dependencies are satisfied before dependent components deploy.

### Step 1: Deploy MinIO Operator

The MinIO Operator manages MinIO tenants as Kubernetes custom resources, handling pod lifecycle, volume management, and TLS certificate generation.

```bash
kubectl kustomize "github.com/minio/operator?ref=v7.1.1" | \
  kubectl --context inferx-cluster apply -f -
```

Verify operator deployment before proceeding:

```bash
kubectl --context inferx-cluster get pods -n minio-operator

# Expected output:
# NAME                              READY   STATUS    RESTARTS   AGE
# minio-operator-xxxxxxxxx-xxxxx   1/1     Running   0          30s
```

### Step 2: Deploy MinIO-AWS Tenant

Create the minio-aws namespace and apply the tenant configuration:

```bash
kubectl --context inferx-cluster create namespace minio-aws

kubectl --context inferx-cluster apply -f \
  /path/to/minio-aws-tenant.yaml
```

Monitor tenant initialization:

```bash
kubectl --context inferx-cluster get tenant -n minio-aws
kubectl --context inferx-cluster get pods -n minio-aws
kubectl --context inferx-cluster get pvc -n minio-aws
```

The tenant reaches healthy state when all four pods report Running status, all four PersistentVolumeClaims show Bound status, and the tenant resource displays STATE as "green".

### Step 3: Deploy MinIO-Hyperstack Tenant

Label the target GPU node before creating the tenant:

```bash
kubectl --context inferx-cluster label node <gpu-node-name> minio-node=true
```

Create namespace and apply configuration:

```bash
kubectl --context inferx-cluster create namespace minio-hyperstack

kubectl --context inferx-cluster apply -f \
  /path/to/minio-hyperstack-tenant.yaml
```

Verify deployment on the correct node:

```bash
kubectl --context inferx-cluster get pods -n minio-hyperstack -o wide

# Verify the pod scheduled on the labeled GPU node
```

### Step 4: Configure MinIO Client

Temporal workers require MinIO client configuration to execute model staging operations.

```bash
# Install MinIO client
curl https://dl.min.io/client/mc/release/linux-amd64/mc \
  --create-dirs -o $HOME/minio-binaries/mc
chmod +x $HOME/minio-binaries/mc

# Configure AWS S3 alias
mc alias set aws-s3 https://s3.amazonaws.com \
  $AWS_ACCESS_KEY $AWS_SECRET_KEY

# Configure MinIO-AWS tenant alias
mc alias set minio-aws https://minio.minio-aws.svc.cluster.local \
  admin InferX-MinIO-AWS-2025

# Configure MinIO-Hyperstack tenant alias
mc alias set minio-hyperstack https://minio.minio-hyperstack.svc.cluster.local \
  admin InferX-MinIO-Hyperstack-2025

# Test connectivity
mc admin info minio-aws
mc admin info minio-hyperstack
```

### Step 5: Deploy Temporal Workflows

Deploy workflow definitions and activities to the Temporal cluster, ensuring workers can access MinIO credentials from Kubernetes secrets:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: minio-credentials
  namespace: temporal
type: Opaque
stringData:
  aws-access-key: "AKIA..."
  aws-secret-key: "..."
  minio-aws-password: "InferX-MinIO-AWS-2025"
  minio-hyperstack-password: "InferX-MinIO-Hyperstack-2025"
```

Configure Temporal workers to mount these credentials as environment variables, enabling workflow activities to execute MinIO client commands with proper authentication.

## Troubleshooting Common Issues

### MinIO Pod Fails to Schedule on GPU Node

When the MinIO-Hyperstack pod remains in Pending state with events showing "had untolerated taint {nvidia.com/gpu: true}", the pod cannot schedule because Kubernetes reserves GPU nodes exclusively for GPU-requesting workloads. The solution adds a toleration to the tenant specification:

```yaml
tolerations:
- key: nvidia.com/gpu
  operator: Exists
  effect: NoSchedule
```

This toleration instructs Kubernetes that the MinIO pod intentionally colocates with GPU workloads and should ignore the GPU taint.

### Model Staging Fails with Network Timeout

When Temporal activities timeout during the copy operation from AWS S3 to Hyperstack MinIO, investigate network connectivity between Temporal workers and both storage systems. SSH to the Temporal worker pod and test connectivity:

```bash
kubectl exec -it <temporal-worker-pod> -- sh

# Test AWS S3 connectivity
mc alias set test-aws https://s3.amazonaws.com $KEY $SECRET
mc ls test-aws/inferx-models/

# Test Hyperstack MinIO connectivity
mc alias set test-hyperstack https://minio.minio-hyperstack.svc.cluster.local admin $PASS
mc ls test-hyperstack/models/
```

Common causes include incorrect MinIO credentials, Tailscale daemon not running on the worker node, or firewall rules blocking cross-cloud connectivity.

### Insufficient Space Errors During Provisioning

When the provision workflow fails with "Insufficient space" errors, the Hyperstack MinIO tenant has consumed its allocated 2TB capacity. Query current storage usage:

```bash
mc admin info minio-hyperstack

# Check specific bucket usage
mc du minio-hyperstack/models
```

If the models bucket approaches 2TB, either increase the volume size or manually trigger eviction of unused models to free space. The automated eviction workflow runs daily, but manual triggering accelerates cleanup:

```bash
temporal workflow start \
  --workflow-id manual-eviction-$(date +%s) \
  --type evictUnusedModelsWorkflow \
  --task-queue inferx-workflows
```

## Operational Considerations

Operating this architecture in production requires monitoring, alerting, and maintenance procedures beyond initial deployment.

Platform administrators should configure Prometheus metrics collection from both MinIO tenants, tracking storage utilization, request rates, and error rates. Alert when Hyperstack MinIO storage exceeds 80% capacity, providing advance notice before provisioning operations fail.

Monitor AWS egress costs monthly to detect unexpected cost increases from excessive re-provisioning. If egress costs exceed projections, investigate whether the grace period requires tuning or whether specific models exhibit high churn rates.

Schedule periodic backups of the MinIO-AWS models bucket to protect against accidental deletions. While S3 provides durability, it does not protect against application-level delete operations. Velero or AWS S3 versioning provides recovery mechanisms for deleted models.

Document runbooks for common operational scenarios including adding new models to the library, manually evicting specific models, recovering from MinIO tenant failures, and troubleshooting staging operation failures. These runbooks reduce incident response time when issues occur.

## Conclusion

The dual-tenant MinIO architecture with three-tier model storage represents an advanced optimization that solves specific problems at specific scales. Organizations managing large model libraries with mixed usage patterns benefit significantly from this approach through reduced storage costs and improved operational flexibility. Organizations with smaller deployments should carefully evaluate whether the operational complexity justifies the cost savings before implementing this architecture.

The break-even point around 30 models provides a concrete decision threshold. Below this threshold, simpler approaches suffice. Above this threshold, the architecture delivers progressively larger benefits. Understanding this threshold and honestly assessing your deployment's scale prevents over-engineering infrastructure for problems you do not have.
