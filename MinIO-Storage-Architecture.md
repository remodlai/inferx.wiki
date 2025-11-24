# MinIO Storage Architecture for InferX

**Last Updated:** 2025-11-24
**Status:** Deployed and Operational

## Table of Contents

1. [Overview](#overview)
2. [Architecture Decision](#architecture-decision)
3. [Dual-Tenant Design](#dual-tenant-design)
4. [Model Lifecycle Management](#model-lifecycle-management)
5. [Network Configuration](#network-configuration)
6. [Deployment Guide](#deployment-guide)
7. [Cost Analysis](#cost-analysis)
8. [Temporal Workflows](#temporal-workflows)

---

## Overview

InferX uses a **dual-tenant MinIO architecture** to provide S3-compatible object storage across AWS and Hyperstack infrastructure. This design enables cost-effective model management, high-speed GPU access, and automatic lifecycle management.

### Why Two Separate Tenants?

MinIO's distributed mode uses **erasure coding** which requires low-latency synchronous operations across all nodes. Cross-cloud latency (50-200ms) is incompatible with erasure coding requirements. Therefore, we deploy:

1. **MinIO-AWS Tenant**: HA storage on AWS with EBS backing
2. **MinIO-Hyperstack Tenant**: High-speed cache on GPU node

These tenants are **independent**, not replicated. Data moves between them on-demand via Temporal workflows.

---

## Architecture Decision

### What We Considered

**Option 1: Single Distributed MinIO Across Clouds**
- ❌ Erasure coding requires low-latency (<10ms)
- ❌ AWS ↔ Hyperstack latency: 50-200ms
- ❌ MinIO explicitly recommends against network-attached storage
- ❌ Performance would be unusable

**Option 2: Continuous Replication Between Tenants**
- ❌ Unnecessary - most models never used on Hyperstack
- ❌ Expensive - AWS egress fees for all 75 models
- ❌ Wastes Hyperstack storage

**Option 3: On-Demand Staging (SELECTED)**
- ✅ Copy only when provisioning a model
- ✅ Automatic eviction of unused models
- ✅ Pay egress only when needed
- ✅ Optimal cost and performance

### Key Insight

**Models are not replicated** - they are **staged on-demand** and **evicted when unused**.

---

## Dual-Tenant Design

### MinIO-AWS Tenant (Cold Storage)

**Purpose:** Long-term model library and log archival

**Configuration:**
```yaml
Namespace: minio-aws
Replicas: 4 servers
Erasure Coding: EC:2 (2 parity drives)
Storage Per Server: 50Gi EBS
Total Capacity: 200Gi (with redundancy)
Node Placement: AWS nodes only
Storage Class: ebs-csi-default-sc
```

**Buckets:**
- `models` - Model library (all 75+ models)
- `logs` - Centralized logs (IxProxy, Scheduler, NodeAgent)
- `branding` - Organization logos and assets

**Network Access:**
- Internal: `minio.minio-aws.svc.cluster.local:443`
- Via Tailscale from all nodes
- Dashboard, Temporal workers access via K8s service DNS

**Cost:**
- EBS storage: ~$10/month for 200Gi
- S3 tiering for logs: $23/TB/month
- Bandwidth: Free within AWS

### MinIO-Hyperstack Tenant (Hot Storage)

**Purpose:** Fast model staging and snapshot storage for GPU nodes

**Configuration:**
```yaml
Namespace: minio-hyperstack
Replicas: 1 server (standalone)
Storage: 2000Gi Hyperstack block volume
Node Placement: GPU node (inferx-gpu-worker-tgd-a100-1-72f336a6)
Storage Class: local-path
Tolerations: nvidia.com/gpu:NoSchedule
```

**Buckets:**
- `models` - Staged models (10-20 active)
- `snapshots` - Model GPU snapshots
- `cache` - Temporary model data

**Network Access:**
- **VPC (10.0.1.x)**: GPU nodes access at 15.4 Gbps
- **Tailscale (100.x)**: Management access from AWS nodes
- Internal: `minio.minio-hyperstack.svc.cluster.local:443`

**Dual-Network Binding:**
MinIO pod must be accessible on:
1. Hyperstack VPC IP (10.0.1.x) - For GPU nodes
2. Tailscale IP (100.x) - For AWS management

**Cost:**
- Hyperstack volume: $70/TB/month (only for staged models)
- Bandwidth: Free within Hyperstack VPC

---

## Model Lifecycle Management

### Three-Tier Architecture

```
┌─────────────────────────────────────────────────────────┐
│ Tier 1: ADD MODEL (Cold Storage - AWS S3)              │
│                                                         │
│ User clicks "Add Model" in Dashboard                   │
│         ↓                                               │
│ HuggingFace download → AWS S3 bucket                   │
│         ↓                                               │
│ Model stored in library (not on Hyperstack yet)        │
│         ↓                                               │
│ Cost: One-time download + $23/TB/month S3 storage      │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ Tier 2: PROVISION MODEL (Stage to Hyperstack)          │
│                                                         │
│ User creates InferX config (vLLM, resources, etc.)     │
│         ↓                                               │
│ Temporal Workflow: mc mirror AWS S3 → Hyperstack MinIO │
│   - Transfer: ~48 seconds for 10GB @ 1.69 Gbps         │
│   - Cost: AWS egress ~$0.45-$0.90 per 10GB (one-time)  │
│         ↓                                               │
│ vLLM loads from Hyperstack MinIO via VPC               │
│   - Load: ~6 seconds @ 15.4 Gbps (Hyperstack VPC)      │
│         ↓                                               │
│ Snapshot created on local disk                         │
│         ↓                                               │
│ Cost: $70/TB/month Hyperstack volume (staged models)   │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ Tier 3: EVICTION (Automated Cleanup)                   │
│                                                         │
│ Temporal Scheduled Workflow (configurable interval)    │
│         ↓                                               │
│ Query: Does model have active snapshots?               │
│   - Check ALL tenants, ALL namespaces                  │
│         ↓                                               │
│ NO snapshots → Delete from Hyperstack MinIO            │
│   - Free storage space                                 │
│         ↓                                               │
│ YES snapshots → Keep model (still in use)              │
│         ↓                                               │
│ Grace period: Admin-configurable (default 24h)         │
│         ↓                                               │
│ Model ALWAYS remains in AWS S3                         │
└─────────────────────────────────────────────────────────┘
```

### Workflow Details

#### Add Model Workflow

**Trigger:** User clicks "Add Model" in dashboard

**Steps:**
1. User enters HuggingFace model ID (e.g., `meta-llama/Llama-3.2-1B-Instruct`)
2. Dashboard initiates download workflow
3. Temporal worker executes:
   ```python
   from huggingface_hub import snapshot_download

   # Download model to temp location
   model_path = snapshot_download(
       repo_id="meta-llama/Llama-3.2-1B-Instruct",
       cache_dir="/tmp/models"
   )

   # Upload to MinIO-AWS
   mc.copy(model_path, "aws-minio/models/llama-3.2-1B/")
   ```
4. Model appears in library (status: Available)

**Cost:** One-time download + S3 storage ($23/TB/month)

#### Provision Model Workflow

**Trigger:** User creates InferX function config and clicks "Deploy"

**Steps:**
1. Validate model exists in AWS S3
2. Check Hyperstack MinIO space available
3. Copy model using MinIO client:
   ```bash
   mc mirror \
     aws-s3/inferx-models/llama-3.2-1B \
     hyperstack-minio/models/llama-3.2-1B \
     --overwrite
   ```
4. Wait for copy completion (~48s for 10GB)
5. Update model status: "Staged"
6. Create InferX function (vLLM loads from Hyperstack MinIO)
7. Wait for snapshot creation
8. Update model status: "Provisioned"

**Cost:** AWS egress $0.45-$0.90 per 10GB (one-time)

#### Eviction Workflow

**Trigger:** Temporal scheduled workflow (runs every 24h by default)

**Steps:**
1. Get eviction grace period from admin config
2. Query InferX database:
   ```sql
   SELECT DISTINCT m.model_id
   FROM hyperstack_staged_models m
   WHERE m.last_used_at < NOW() - INTERVAL '24 hours'
   AND NOT EXISTS (
     SELECT 1 FROM inferx_functions f
     WHERE f.model_id = m.model_id
     AND f.status = 'Provisioned'
   )
   ```
3. For each unused model:
   ```bash
   mc rm --recursive hyperstack-minio/models/${model_id}
   ```
4. Update database: Remove from staged_models table
5. Log eviction for audit

**Cost Savings:** Free up Hyperstack storage for new models

**Safety:** Model always remains in AWS S3 - can re-provision anytime

---

## Network Configuration

### Hyperstack VPC Access (Primary)

**Purpose:** High-speed model loading for GPU nodes

**Network:** Hyperstack internal subnet (10.0.1.x)

**Speed:** 15.4 Gbps (nearly local disk speed)

**Access Pattern:**
```
GPU Node 1 (10.0.1.35)
    ↓ VPC (15.4 Gbps)
MinIO on GPU Node (10.0.1.x)
    ↓ VPC (15.4 Gbps)
GPU Node 2 (10.0.1.x)
```

**Configuration:**
MinIO service must expose VPC IP for direct access by other GPU nodes.

### Tailscale Access (Management)

**Purpose:** Cross-cloud communication and management

**Network:** Tailscale mesh (100.x addresses)

**Speed:** 1.29 Gbps (sufficient for management)

**Access Pattern:**
```
AWS Nodes (100.x)
    ↓ Tailscale (1.29 Gbps)
MinIO on GPU Node (100.x)
```

**Use Cases:**
- Dashboard accessing MinIO
- Temporal workers executing mc mirror
- Administrative operations

### Dual-Network Service Configuration

MinIO-Hyperstack requires both:
1. **ClusterIP Service**: Kubernetes internal DNS
2. **Headless Service**: Direct pod access via VPC

**Services Created:**
- `minio.minio-hyperstack.svc.cluster.local:443` - S3 API
- `minio-hyperstack-hl.minio-hyperstack.svc.cluster.local:9000` - Headless
- `minio-hyperstack-console:9443` - Console UI

---

## Deployment Guide

### Prerequisites

1. **Kubernetes 1.30.0+** (InferX uses v1.33.5 ✓)
2. **Storage Classes:**
   - AWS: `ebs-csi-default-sc`
   - Hyperstack: `local-path`
3. **Node Labels:**
   - AWS nodes: `cloud=aws`
   - GPU node: `minio-node=true`
4. **GPU Node Toleration:** MinIO must tolerate `nvidia.com/gpu:NoSchedule`

### Step 1: Install MinIO Operator

```bash
kubectl kustomize "github.com/minio/operator?ref=v7.1.1" | \
  kubectl --context inferx-cluster apply -f -
```

**Verify:**
```bash
kubectl --context inferx-cluster get pods -n minio-operator
```

**Expected:**
```
NAME                              READY   STATUS    RESTARTS   AGE
minio-operator-xxxxxxxxx-xxxxx   1/1     Running   0          30s
```

### Step 2: Deploy MinIO-AWS Tenant

**Create namespace:**
```bash
kubectl --context inferx-cluster create namespace minio-aws
```

**Apply tenant configuration:**

File: `/Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/minio-aws-tenant.yaml`

```bash
kubectl --context inferx-cluster apply -f \
  /Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/minio-aws-tenant.yaml
```

**Verify:**
```bash
kubectl --context inferx-cluster get tenant -n minio-aws
kubectl --context inferx-cluster get pods -n minio-aws
kubectl --context inferx-cluster get pvc -n minio-aws
```

**Expected:**
- Tenant STATE: green
- 4 pods Running on AWS nodes
- 4 EBS PVCs Bound (50Gi each)

### Step 3: Deploy MinIO-Hyperstack Tenant

**Label GPU node:**
```bash
kubectl --context inferx-cluster label node \
  inferx-gpu-worker-tgd-a100-1-72f336a6 \
  minio-node=true
```

**Create namespace:**
```bash
kubectl --context inferx-cluster create namespace minio-hyperstack
```

**Apply tenant configuration:**

File: `/Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/minio-hyperstack-tenant.yaml`

```bash
kubectl --context inferx-cluster apply -f \
  /Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/minio-hyperstack-tenant.yaml
```

**Verify:**
```bash
kubectl --context inferx-cluster get tenant -n minio-hyperstack
kubectl --context inferx-cluster get pods -n minio-hyperstack -o wide
```

**Expected:**
- Tenant STATE: green
- 1 pod Running on GPU node
- Pod has toleration for nvidia.com/gpu taint

### Step 4: Get MinIO Credentials

**MinIO-AWS:**
```bash
kubectl --context inferx-cluster get secret minio-aws-config -n minio-aws -o jsonpath='{.data.config\.env}' | base64 -d
```

**MinIO-Hyperstack:**
```bash
kubectl --context inferx-cluster get secret minio-hyperstack-config -n minio-hyperstack -o jsonpath='{.data.config\.env}' | base64 -d
```

**Default Credentials:**
- User: `admin`
- AWS Password: `InferX-MinIO-AWS-2025`
- Hyperstack Password: `InferX-MinIO-Hyperstack-2025`

### Step 5: Configure MinIO Client

**Install mc:**
```bash
curl https://dl.min.io/client/mc/release/linux-amd64/mc \
  --create-dirs -o $HOME/minio-binaries/mc
chmod +x $HOME/minio-binaries/mc
```

**Configure aliases:**
```bash
# AWS S3 (for model library source)
mc alias set aws-s3 https://s3.amazonaws.com \
  $AWS_ACCESS_KEY $AWS_SECRET_KEY

# MinIO-AWS tenant
mc alias set minio-aws https://minio.minio-aws.svc.cluster.local \
  admin InferX-MinIO-AWS-2025

# MinIO-Hyperstack tenant
mc alias set minio-hyperstack https://minio.minio-hyperstack.svc.cluster.local \
  admin InferX-MinIO-Hyperstack-2025
```

**Test connectivity:**
```bash
mc admin info minio-aws
mc admin info minio-hyperstack
```

---

## Model Lifecycle Management

### Add Model (Dashboard → AWS S3)

**User Action:** Click "Add Model" in dashboard

**Implementation:**

```python
# Temporal Activity: download_model_from_huggingface
@activity.defn
async def download_model_from_huggingface(model_id: str) -> str:
    """Download model from HuggingFace and upload to AWS S3"""

    # Download to temp location
    from huggingface_hub import snapshot_download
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

**Result:**
- Model stored in AWS S3
- Added to library table in database
- Status: "Available"
- No Hyperstack storage consumed yet

### Provision Model (AWS S3 → Hyperstack MinIO)

**User Action:** Create InferX function config, click "Deploy"

**Implementation:**

```python
# Temporal Workflow: provision_model
@workflow.defn
class ProvisionModelWorkflow:
    @workflow.run
    async def run(self, config: ModelConfig) -> ProvisionResult:

        # Activity 1: Validate model exists in AWS S3
        model_info = await workflow.execute_activity(
            validate_model_in_s3,
            args=[config.model_id],
            start_to_close_timeout=timedelta(minutes=2)
        )

        # Activity 2: Check Hyperstack MinIO space
        available_space = await workflow.execute_activity(
            check_hyperstack_space,
            start_to_close_timeout=timedelta(minutes=1)
        )

        if available_space < model_info.size_gb:
            raise InsufficientStorageError("Need to evict models first")

        # Activity 3: Copy model from AWS S3 to Hyperstack MinIO
        await workflow.execute_activity(
            copy_model_to_hyperstack,
            args=[config.model_id],
            start_to_close_timeout=timedelta(minutes=10),
            retry_policy=RetryPolicy(
                maximum_attempts=3,
                initial_interval=timedelta(seconds=10)
            )
        )

        # Activity 4: Create InferX function
        function_id = await workflow.execute_activity(
            create_inferx_function,
            args=[config],
            start_to_close_timeout=timedelta(minutes=5)
        )

        # Activity 5: Wait for snapshot creation
        await workflow.execute_activity(
            wait_for_snapshot,
            args=[function_id],
            start_to_close_timeout=timedelta(minutes=30)
        )

        return ProvisionResult(
            function_id=function_id,
            status="Provisioned"
        )
```

**Activity: copy_model_to_hyperstack**

```python
@activity.defn
async def copy_model_to_hyperstack(model_id: str):
    """Copy model from AWS S3 to Hyperstack MinIO"""

    # Execute mc mirror command
    result = subprocess.run([
        "mc", "mirror",
        f"aws-s3/inferx-models/{model_id}",
        f"minio-hyperstack/models/{model_id}",
        "--overwrite",
        "--preserve"
    ], capture_output=True, text=True)

    if result.returncode != 0:
        raise RuntimeError(f"Failed to copy model: {result.stderr}")

    # Update database: model is now staged
    await db.execute(
        "INSERT INTO hyperstack_staged_models (model_id, staged_at) VALUES ($1, NOW())",
        model_id
    )

    return f"Staged {model_id} on Hyperstack MinIO"
```

**Cost:** AWS egress ~$0.45-$0.90 per 10GB model (one-time)

### Eviction Workflow

**Trigger:** Temporal scheduled workflow (cron-like)

**Schedule:** Configurable by platform admin (default: every 24 hours)

**Implementation:**

```python
# Temporal Workflow: evict_unused_models
@workflow.defn
class EvictUnusedModelsWorkflow:
    @workflow.run
    async def run(self):

        # Activity 1: Get eviction policy from admin config
        grace_period = await workflow.execute_activity(
            get_eviction_grace_period,
            start_to_close_timeout=timedelta(seconds=30)
        )

        # Activity 2: Find unused models
        unused_models = await workflow.execute_activity(
            find_unused_models,
            args=[grace_period],
            start_to_close_timeout=timedelta(minutes=5)
        )

        # Activity 3: Evict each unused model
        for model_id in unused_models:
            await workflow.execute_activity(
                evict_model,
                args=[model_id],
                start_to_close_timeout=timedelta(minutes=5)
            )
```

**Activity: find_unused_models**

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

**Activity: evict_model**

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

    # Update database
    await db.execute(
        "DELETE FROM hyperstack_staged_models WHERE model_id = $1",
        model_id
    )

    # Log eviction for audit
    await db.execute("""
        INSERT INTO model_lifecycle_events (model_id, event_type, timestamp)
        VALUES ($1, 'evicted', NOW())
    """, model_id)

    return f"Evicted {model_id} from Hyperstack"
```

**Admin UI Control:**

```typescript
// Platform admin can configure eviction policy
interface EvictionPolicy {
  gracePeriodHours: number;  // 6, 12, 24, 48, 168 (7d), or 0 (never)
  enabled: boolean;
  lastRun: Date;
  modelsEvicted: number;
}

// Admin UI endpoint
PUT /api/admin/settings/eviction-policy
{
  "gracePeriodHours": 24,
  "enabled": true
}
```

**Cron Schedule:**
```python
# Register scheduled workflow in Temporal
await client.create_schedule(
    schedule_id="evict-unused-models",
    schedule=Schedule(
        action=ScheduleAction(
            workflow="EvictUnusedModelsWorkflow"
        ),
        spec=ScheduleSpec(
            cron_expressions=["0 2 * * *"]  # 2 AM daily
        )
    )
)
```

---

## Cost Analysis

### Storage Costs

**AWS S3 (Model Library):**
- 75 models × 10GB avg = 750GB
- Cost: 750GB × $0.023/GB = **$17.25/month**
- Includes: All models, always available

**MinIO-AWS (EBS):**
- 200Gi total (4 × 50Gi with EC:2 erasure coding)
- Cost: 200GB × $0.10/GB = **$20/month**
- Stores: Logs, branding assets, temporary data

**MinIO-Hyperstack (Active Models):**
- 20 active models × 10GB = 200GB used of 2TB
- Cost: 2TB × $70/TB = **$140/month** (volume cost)
- Stores: Staged models, snapshots

**Total Storage:** $177.25/month

### Transfer Costs

**Model Staging (AWS → Hyperstack):**
- 20 models × 10GB × $0.09/GB = **$18/month**
- Assumes each model provisioned once per month

**Re-provisioning:**
- If evict and re-provision: Additional $0.90 per 10GB
- Grace period optimization reduces re-provisioning

**Optimization:**
- 24-hour grace period: Minimal re-provisioning
- 7-day grace period: Almost zero re-provisioning (higher storage cost)

### Cost Comparison

**Option A: Keep All Models on Hyperstack (No Eviction)**
- Hyperstack: 75 models × 10GB = 750GB × $70/TB = $52.50/month
- No eviction workflow needed
- No re-provisioning costs
- **Total: ~$90/month**

**Option B: On-Demand with Eviction (Current Design)**
- Hyperstack: 20 active models = 200GB × $70/TB = $14/month
- Transfer: ~$18/month
- **Total: ~$177/month** (with AWS storage + MinIO-AWS EBS)

**Winner:** Eviction saves Hyperstack storage but adds AWS S3 + transfer costs. Break-even depends on model churn rate.

**Recommendation:** Start with 24h grace period, monitor usage, adjust based on actual re-provisioning frequency.

---

## Temporal Workflows

### Provision Workflow YAML

```typescript
// workflows/provision-model.ts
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
  // Step 1: Validate model exists
  const modelInfo = await validateModelInS3(config.model_id);

  // Step 2: Check space
  const availableSpace = await checkHyperstackSpace();
  if (availableSpace < modelInfo.sizeGB) {
    throw new Error(`Insufficient space. Need ${modelInfo.sizeGB}GB, have ${availableSpace}GB`);
  }

  // Step 3: Copy model (this is the 48-second operation)
  await copyModelToHyperstack(config.model_id);

  // Step 4: Create function
  const functionId = await createInferXFunction(config);

  // Step 5: Wait for snapshot
  await waitForSnapshot(functionId);

  return {
    functionId,
    status: 'Provisioned',
    stagedAt: new Date()
  };
}
```

### Eviction Workflow YAML

```typescript
// workflows/evict-unused-models.ts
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
  // Get admin-configured grace period
  const gracePeriodHours = await getEvictionGracePeriod();

  // Find models eligible for eviction
  const unusedModels = await findUnusedModels(gracePeriodHours);

  const evictionResults = [];

  // Evict each model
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

### Scheduling Eviction Workflow

```typescript
// Register scheduled workflow in Temporal
import { Client, ScheduleClient } from '@temporalio/client';

const client = new Client({
  connection: await Connection.connect({
    address: 'temporal-frontend.temporal.svc.cluster.local:7233'
  })
});

const scheduleClient = new ScheduleClient({ client });

await scheduleClient.create({
  scheduleId: 'evict-unused-models-daily',
  spec: {
    cronExpressions: ['0 2 * * *'], // 2 AM UTC daily
  },
  action: {
    type: 'startWorkflow',
    workflowType: 'evictUnusedModelsWorkflow',
    taskQueue: 'inferx-workflows',
  },
});
```

---

## Network Performance Validation

### Hyperstack VPC Speed Test Results

**Test:** `iperf3` between Hyperstack nodes on VPC subnet

**Results:**
```
Hyperstack VPC (10.0.1.x):     15.4 Gbps
Tailscale (100.x):              1.29 Gbps
AWS ↔ Hyperstack (Tailscale):   1.69 Gbps
Local Disk:                     16.0 Gbps
```

**Conclusion:** Hyperstack VPC is 96% of local disk speed - shared MinIO storage has negligible performance penalty.

**Transfer Time Examples:**
- 10GB model via VPC: 6 seconds
- 10GB model via Tailscale: 48 seconds
- 10GB model from local disk: 5 seconds

---

## Troubleshooting

### Issue: Pods Stuck in ContainerCreating

**Symptom:** CNI errors about "cannot find network namespace for terminated container"

**Root Cause:** Docker service not running (snap install vs systemd service)

**Fix:**
```bash
ssh ubuntu@<node-ip>
sudo systemctl status docker  # Check if service exists

# If "Unit docker.service could not be found"
which docker  # If shows /snap/bin/docker, Docker installed wrong

# Reinstall Docker properly
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl start docker
sudo systemctl enable docker
```

### Issue: MinIO Pod Won't Schedule on GPU Node

**Symptom:** Pod Pending with "had untolerated taint {nvidia.com/gpu: true}"

**Fix:** Add toleration to tenant spec:
```yaml
tolerations:
- key: nvidia.com/gpu
  operator: Exists
  effect: NoSchedule
```

### Issue: Model Copy Fails

**Symptom:** Temporal activity fails during mc mirror

**Debug:**
```bash
# Test connectivity from Temporal worker pod
kubectl exec -it <temporal-worker-pod> -- sh
mc alias set aws-s3 https://s3.amazonaws.com $KEY $SECRET
mc alias set hyperstack https://minio.minio-hyperstack.svc:443 admin $PASS
mc ls aws-s3/inferx-models/
mc ls hyperstack/models/
```

**Common Causes:**
- Credentials incorrect
- Network connectivity (Tailscale down)
- Insufficient space on Hyperstack MinIO

---

## Security Considerations

### Credentials Management

**DO NOT hardcode credentials in code!**

**Use Kubernetes Secrets:**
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
  minio-aws-key: "admin"
  minio-aws-secret: "InferX-MinIO-AWS-2025"
  minio-hyperstack-key: "admin"
  minio-hyperstack-secret: "InferX-MinIO-Hyperstack-2025"
```

**Mount in Temporal worker:**
```yaml
env:
- name: AWS_ACCESS_KEY
  valueFrom:
    secretKeyRef:
      name: minio-credentials
      key: aws-access-key
```

### TLS Configuration

MinIO Operator auto-generates TLS certificates using Kubernetes CA:
- Certificates signed by K8s cluster CA
- Automatic cert rotation
- mTLS between MinIO pods

**For external access:** Configure ingress with proper TLS termination.

---

## Future Enhancements

### 1. MinIO Tiering to S3

Configure MinIO-AWS to automatically tier old logs to S3:

```bash
# Add S3 tier
mc ilm tier add s3 minio-aws/TIER-S3 \
  --endpoint https://s3.amazonaws.com \
  --bucket inferx-cold-archive \
  --region us-east-1 \
  --access-key $AWS_KEY \
  --secret-key $AWS_SECRET

# Create lifecycle rule for logs bucket
mc ilm rule add minio-aws/logs \
  --transition-days 7 \
  --transition-tier TIER-S3
```

**Benefit:** Logs older than 7 days move to S3 (cheaper than EBS)

### 2. Batch Replication Instead of mc mirror

For production, use MinIO's batch replication (server-side):

```bash
# Generate replication template
mc batch generate minio-hyperstack replicate > replication.yaml

# Edit template with source/target details
# Start replication job
mc batch start minio-hyperstack replication.yaml
```

**Benefits:**
- Server-side operation (no client bandwidth bottleneck)
- Better retry handling
- Progress tracking

### 3. Smart Eviction Algorithm

Instead of fixed grace period, use scoring:

```python
# Consider:
- Last snapshot deletion time (recency)
- Number of times provisioned (popularity)
- Model size (larger = higher cost to keep)
- Tenant priority (enterprise tenants keep longer)

# Score-based eviction
eviction_score = (
    days_since_last_use * 2 +
    (1 / provision_count) * 10 +
    (size_gb / 100) * 5 -
    tenant_priority_bonus
)

# Evict highest-scoring models first when space needed
```

### 4. Pre-warming Popular Models

Monitor which models are frequently re-provisioned:

```python
# If model provisioned > 3 times in past week
# Keep it staged (don't evict)
# Saves egress costs
```

---

## References

- MinIO Operator: https://github.com/minio/operator
- MinIO Client (mc): https://min.io/docs/minio/linux/reference/minio-mc.html
- Temporal Workflows: https://docs.temporal.io/workflows
- InferX Architecture: /Users/brianbagdasarian/projects/dev-notes/docs/inferx/LEARNINGS.md
- Deployment Files: /Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/

---

## Quick Reference

**MinIO-AWS Endpoints:**
- S3 API: `https://minio.minio-aws.svc.cluster.local`
- Console: `https://minio-aws-console.minio-aws.svc.cluster.local:9443`

**MinIO-Hyperstack Endpoints:**
- S3 API: `https://minio.minio-hyperstack.svc.cluster.local`
- Console: `https://minio-hyperstack-console.minio-hyperstack.svc.cluster.local:9443`
- VPC Access: `http://10.0.1.x:9000` (for GPU nodes)

**MinIO Client Commands:**
```bash
# List models in library
mc ls aws-s3/inferx-models/

# List staged models
mc ls minio-hyperstack/models/

# Copy model manually
mc mirror aws-s3/inferx-models/llama-3.2-1B minio-hyperstack/models/llama-3.2-1B

# Check storage usage
mc admin info minio-hyperstack
```

**Temporal Commands:**
```bash
# Start provision workflow
temporal workflow start \
  --workflow-id provision-llama-3.2-1B \
  --type provisionModelWorkflow \
  --task-queue inferx-workflows \
  --input '{"model_id": "meta-llama/Llama-3.2-1B-Instruct"}'

# Check eviction schedule
temporal schedule list
temporal schedule describe --schedule-id evict-unused-models-daily
```
