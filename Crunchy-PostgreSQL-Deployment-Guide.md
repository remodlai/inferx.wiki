# Crunchy PostgreSQL Deployment Guide
## Step-by-Step Operational Procedures for Hybrid Cloud

**Document Type:** Operational / Deployment Guide
**Audience:** Engineers deploying or maintaining the system
**Last Updated:** December 2, 2025
**Estimated Time:** 45-60 minutes (first deployment)

---

## Before You Begin

This guide assumes you have:
- A working K3S cluster with WireGuard-native backend
- AWS and HyperStack nodes properly configured with dual IPs
- kubectl access to the cluster
- SSH access to all nodes

If your cluster is not yet set up, see `/Users/brianbagdasarian/projects/dev-notes/docs/rancher/K3S-hybrid-cloud-setup-guide.md` first.

---

## Phase 1: Verify Cluster Health

Before deploying databases, confirm the underlying infrastructure is sound. Skipping this phase will lead to difficult-to-debug issues later.

### Verify Node Configuration

Check that all nodes are registered with correct IP addresses:

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,INTERNAL-IP:.status.addresses[?(@.type=="InternalIP")].address,EXTERNAL-IP:.status.addresses[?(@.type=="ExternalIP")].address'
```

**What You Should See:**
```
NAME                  INTERNAL-IP     EXTERNAL-IP
gpu-workerx2          <GPU_VPC_IP>      <GPU_TAILSCALE_IP>
inferx-control        <CONTROL_PLANE_VPC_IP>    <CONTROL_PLANE_TAILSCALE_IP>
inferx-cpu-worker-1   <WORKER1_VPC_IP>     <WORKER1_TAILSCALE_IP>
```

**Critical Checks:**
- AWS nodes show Internal=172.31.x.x (AWS VPC range)
- HyperStack nodes show Internal=10.0.1.x (HyperStack VPC range)
- ALL nodes show External=100.x.x.x (Tailscale range)
- NO IPv6 addresses appear (no fd7a:... entries)

**If You See IPv6 Addresses:**
Your nodes were configured with `--vpn-auth` instead of wireguard-native. This will cause performance problems. Each node needs its `/etc/rancher/k3s/config.yaml` updated to specify `node-ip` explicitly, then k3s restarted. See the troubleshooting section for detailed steps.

### Test Cross-Cloud Pod Connectivity

Create test pods on different clouds and verify they can communicate:

```bash
# Deploy test pod on AWS worker
kubectl run test-aws --image=busybox --restart=Never \
  --overrides='{"spec":{"nodeSelector":{"kubernetes.io/hostname":"inferx-cpu-worker-1"}}}' \
  -- sleep 3600

# Deploy test pod on HyperStack GPU
kubectl run test-gpu --image=busybox --restart=Never \
  --overrides='{"spec":{"nodeSelector":{"kubernetes.io/hostname":"gpu-workerx2"}}}' \
  -- sleep 3600

# Wait for pods to be ready
kubectl wait --for=condition=Ready pod/test-aws pod/test-gpu --timeout=60s

# Get pod IPs
kubectl get pods test-aws test-gpu -o wide
```

You'll see output showing the pod IPs. Note these down, then test connectivity:

```bash
# Test HyperStack → AWS
kubectl exec test-gpu -- ping -c 3 <AWS_POD_IP>

# Test AWS → HyperStack
kubectl exec test-aws -- ping -c 3 <GPU_POD_IP>
```

**Expected Results:**
- 0% packet loss on both tests
- Round-trip time: 15-35ms (acceptable for cross-cloud)
- No "Destination Host Unreachable" errors

**If Ping Fails:**
WireGuard is not functioning. Check:
- WireGuard interface exists: `kubectl exec test-aws -- ip link | grep flannel-wg`
- Flannel external IPs configured: `kubectl get nodes -o yaml | grep -A5 flannel.alpha`
- Security groups allow UDP 51820 (WireGuard)

Clean up test pods when done:
```bash
kubectl delete pod test-aws test-gpu
```

### Verify DNS Resolution

Pods must be able to resolve external hostnames for CSI drivers to work:

```bash
kubectl run dns-test --image=busybox --rm -it --restart=Never -- nslookup google.com
```

**Expected Output:**
```
Server:    10.43.0.10
Address 1: 10.43.0.10 kube-dns.kube-system.svc.cluster.local

Name:      google.com
Address 1: 142.250.x.x
```

If DNS fails, CoreDNS likely needs patching to use upstream resolvers (8.8.8.8, 1.1.1.1) instead of /etc/resolv.conf.

---

## Phase 2: Install CSI Drivers

Storage drivers must be installed before deploying any stateful workloads. We need two drivers because we're using two different storage backends.

### Install AWS EBS CSI Driver

The EBS CSI driver allows Kubernetes to provision and attach Amazon EBS volumes to EC2 instances.

```bash
kubectl apply -k "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.53"
```

This command deploys:
- Controller deployment (2 replicas for HA)
- Node DaemonSet (runs on every Linux node)
- RBAC roles and bindings
- CSIDriver resource registration

**Wait for deployment to complete:**
```bash
kubectl wait --for=condition=available deployment/ebs-csi-controller -n kube-system --timeout=120s
```

You should see:
```
deployment.apps/ebs-csi-controller condition met
```

**CRITICAL NEXT STEP - Exclude HyperStack Nodes:**

By default, the EBS CSI node DaemonSet runs on ALL Linux nodes. This includes HyperStack GPU nodes, where it will crash because they're not AWS EC2 instances. We must patch the DaemonSet to exclude HyperStack nodes:

```bash
kubectl patch daemonset ebs-csi-node -n kube-system --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/affinity",
    "value": {
      "nodeAffinity": {
        "requiredDuringSchedulingIgnoredDuringExecution": {
          "nodeSelectorTerms": [
            {
              "matchExpressions": [
                {
                  "key": "cloud",
                  "operator": "NotIn",
                  "values": ["hyperstack"]
                }
              ]
            }
          ]
        }
      }
    }
  }
]'
```

**What This Does:**
The patch adds a nodeAffinity rule that says "only schedule on nodes where the label 'cloud' is NOT equal to 'hyperstack'". This prevents the EBS CSI node pod from running on GPU nodes while still allowing it on all AWS nodes.

**Verify the patch worked:**
```bash
kubectl get pods -n kube-system -l app=ebs-csi-node -o wide
```

You should see ebs-csi-node pods ONLY on AWS nodes (inferx-control, inferx-cpu-worker-1, etc.), NOT on gpu-workerx2.

### Install HyperStack CSI Driver

The HyperStack CSI driver provisions and attaches HyperStack block volumes to VMs. This is a custom driver maintained by Remodl AI as a fork of the upstream NexGenCloud driver.

**Step 1: Get Current VM ID from HyperStack**

This is **critical** and often overlooked. The VM ID changes when VMs are recreated, hibernated/restored, or cloned. You cannot assume the ID is the same as it was yesterday.

Query the HyperStack API to get the current, active VM ID:

```bash
curl -s -H "api_key: <YOUR_HYPERSTACK_API_KEY>" \
  https://infrahub-api.nexgencloud.com/v1/core/virtual-machines | \
  jq -r '.instances[] | select(.status=="ACTIVE") | {id, name, status}'
```

**Expected Output:**
```json
{
  "id": <CURRENT_VM_ID>,
  "name": "gpu-workerx2",
  "status": "ACTIVE"
}
```

Note the `id` field. In this example, it's <CURRENT_VM_ID>. Your ID will likely be different. **Do not hardcode this value** - always query the API.

**Step 2: Label the GPU Node**

The CSI driver uses node labels to:
- Determine which node to attach volumes to (via instance ID)
- Target where the CSI node pod should run (via cloud label)

Apply both labels:

```bash
kubectl label node gpu-workerx2 \
  cloud=hyperstack \
  hyperstack.cloud/instance-id=<CURRENT_VM_ID> \
  --overwrite
```

Replace `<CURRENT_VM_ID>` with the actual ID from Step 1.

**Why --overwrite:**
If the node was previously labeled with an old ID, `--overwrite` ensures we update to the current ID. Without it, kubectl will error if the label already exists.

**Step 3: Install CSI Driver via Helm**

The Hyperstack CSI driver is installed from a local Helm chart (the fork with multi-cloud support).

```bash
helm install csi-hyperstack \
  /Users/brianbagdasarian/projects/csi-hyperstack/charts/csi-hyperstack \
  --namespace kube-system \
  -f /Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/csi-hyperstack-values.yaml
```

**What This Deploys:**
- CSI controller (Deployment): Handles volume provisioning API calls to HyperStack
- CSI node (DaemonSet): Runs only on nodes with `cloud=hyperstack` label
- Service account and RBAC for API access
- Secret containing HyperStack API key

The values file (`csi-hyperstack-values.yaml`) contains:
- HyperStack API endpoint: `https://infrahub-api.nexgencloud.com/v1`
- API key: `<YOUR_HYPERSTACK_API_KEY>`
- Environment: `<YOUR_HYPERSTACK_ENVIRONMENT>` (this is NOT a Kubernetes cluster ID - it's the HyperStack environment name)

**Verify Installation:**
```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=csi-hyperstack
```

**Expected Output:**
```
NAME                              READY   STATUS    RESTARTS   AGE
csi-hyperstack-6fb6b555b8-xxxxx   4/4     Running   0          30s
csi-hyperstack-node-xxxxx         3/3     Running   0          30s
```

**Critical Verification - Node Pod Location:**
```bash
kubectl get pods -n kube-system csi-hyperstack-node-xxxxx -o wide
```

The `NODE` column must show `gpu-workerx2`. If it shows an AWS node, the nodeSelector didn't work and you need to check the Helm values.

**Note on Restarts:**
The CSI node pod may restart 2-4 times during initial startup. This is normal - it's registering with kubelet and may hit temporary communication issues. As long as it eventually reaches 3/3 Running and stays there, it's healthy.

---

## Phase 3: Create Storage Classes

Storage classes tell Kubernetes how to provision volumes. We need two - one for each CSI driver.

### Create EBS Storage Class

```bash
kubectl apply -f - <<'EOF'
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-csi-default-sc
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
parameters:
  type: gp3
  encrypted: "true"
EOF
```

**Parameter Explanations:**

**volumeBindingMode: WaitForFirstConsumer**
The CSI driver waits until a pod using this PVC is scheduled to a node before provisioning the volume. This ensures:
- Volume is created in the same availability zone as the pod
- No orphaned volumes if pod scheduling fails
- Multi-AZ clusters work correctly (volume follows pod)

**allowVolumeExpansion: true**
Enables online volume expansion. You can increase PVC size without downtime:
```bash
kubectl patch pvc database-pvc -p '{"spec":{"resources":{"requests":{"storage":"50Gi"}}}}'
```
The CSI driver handles expanding the underlying EBS volume and filesystem automatically.

**type: gp3**
AWS EBS volume type. gp3 provides:
- 3,000 IOPS baseline (sufficient for database workloads)
- 125 MB/s throughput baseline
- Lower cost than gp2 or io2
- Configurable IOPS/throughput if needed

**encrypted: "true"**
All volumes are encrypted at rest using AWS KMS default key. This is a compliance requirement for production databases containing user data.

### Create HyperStack Storage Class

```bash
kubectl apply -f - <<'EOF'
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-hyperstack-inferx
provisioner: hyperstack.csi.nexgencloud.com
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
parameters:
  environment: <YOUR_HYPERSTACK_ENVIRONMENT>
  type: Cloud-SSD
EOF
```

**Parameter Explanations:**

**environment: <YOUR_HYPERSTACK_ENVIRONMENT>**
This is the HyperStack environment name (previously called "cluster ID" in older CSI versions). The CSI driver uses this to determine which HyperStack environment to provision volumes in. This is NOT a Kubernetes cluster identifier - it's specific to HyperStack's API.

To find your environment name:
```bash
curl -H "api_key: <YOUR_HYPERSTACK_API_KEY>" \
  https://infrahub-api.nexgencloud.com/v1/core/environments | \
  jq -r '.environments[] | select(.region=="CANADA-1") | .name'
```

**type: Cloud-SSD**
HyperStack volume type. Cloud-SSD provides:
- NVMe-backed storage
- 8,000+ IOPS capability
- Lower latency than HDD options
- Required for database workloads

**Verify Both Storage Classes:**
```bash
kubectl get storageclass
```

You should see at minimum:
- `ebs-csi-default-sc` (provisioner: ebs.csi.aws.com)
- `csi-hyperstack-inferx` (provisioner: hyperstack.csi.nexgencloud.com)
- `local-path` (default K3S local storage - not used for production databases)

---

## Phase 4: Install Crunchy PostgreSQL Operator

The operator manages PostgreSQL clusters declaratively. You define the desired state (2 replicas, S3 backups, etc.), and the operator ensures reality matches that state.

### Create Operator Namespace

```bash
kubectl create namespace postgres-operator
```

Namespaces provide:
- Logical separation of operator components from application workloads
- RBAC boundaries (operator has cluster-admin in its namespace only)
- Resource quotas if needed later

### Install Operator via Helm

```bash
helm install pgo \
  oci://registry.developers.crunchydata.com/crunchydata/pgo \
  --namespace postgres-operator
```

**What Happens During Installation:**
1. Helm pulls the chart from Crunchy's OCI registry
2. Deploys the operator pod (single replica)
3. Creates ServiceAccount, ClusterRole, ClusterRoleBinding for operator permissions
4. Operator begins watching for PostgresCluster custom resources

**Wait for operator to be ready:**
```bash
kubectl wait --for=condition=available deployment/pgo -n postgres-operator --timeout=120s
```

**Common Issue - Missing CRDs:**
Crunchy Helm chart does not include CRDs (by design - they're cluster-scoped resources). You must install them separately:

```bash
kubectl apply --server-side \
  -f https://raw.githubusercontent.com/CrunchyData/postgres-operator/v5.8.5/config/crd/bases/postgres-operator.crunchydata.com_postgresclusters.yaml
```

**Why --server-side:**
Server-side apply ensures CRD updates are handled correctly if you re-apply. Client-side apply would error on fields managed by Kubernetes.

**Verify CRD installed:**
```bash
kubectl get crd postgresclusters.postgres-operator.crunchydata.com
```

You should see the CRD with creation timestamp.

### Configure S3 Backup Credentials

PostgreSQL clusters backup to AWS S3 for disaster recovery. The operator needs IAM credentials to access the S3 bucket.

**Create IAM user** (if not already done):
```bash
# Create dedicated backup user
aws iam create-user --user-name inferx-postgres-backup

# Create policy allowing S3 access to backup bucket
aws iam create-policy \
  --policy-name inferx-postgres-backup-policy \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject", "s3:ListBucket"],
        "Resource": [
          "arn:aws:s3:::inferx-postgres-backups",
          "arn:aws:s3:::inferx-postgres-backups/*"
        ]
      }
    ]
  }'

# Attach policy to user
aws iam attach-user-policy \
  --user-name inferx-postgres-backup \
  --policy-arn arn:aws:iam::<YOUR_AWS_ACCOUNT_ID>:policy/inferx-postgres-backup-policy

# Create access keys
aws iam create-access-key --user-name inferx-postgres-backup
```

**Create Kubernetes secret with credentials:**
```bash
kubectl create secret generic pgo-s3-creds -n default \
  --from-literal=aws-access-key-id=<YOUR_AWS_ACCESS_KEY_ID> \
  --from-literal=aws-secret-access-key=<YOUR_AWS_SECRET_ACCESS_KEY>
```

**Why namespace=default:**
The PostgresCluster resources are created in the default namespace, so the secret must be accessible from there. The operator running in postgres-operator namespace can still reference secrets in default namespace due to its ClusterRole permissions.

**Verify secret created:**
```bash
kubectl get secret pgo-s3-creds -n default
```

---

## Phase 5: Deploy PostgreSQL Clusters

We deploy three separate PostgresCluster resources to provide isolation between different types of data.

### Why Three Separate Clusters

Each database serves a distinct purpose:

**keycloak-pg:**
- Authentication and authorization data
- User sessions, client configurations
- Requires high availability (login failures are user-visible)
- Read-heavy workload (session validation)

**secretdb-pg:**
- API keys and user role mappings
- Critical for authentication pipeline
- Small dataset (<100 MB typically)
- Security-sensitive (needs isolation)

**auditdb-pg:**
- Request audit logs, pod state tracking
- Write-heavy (every request generates an audit entry)
- Largest dataset (grows continuously)
- Has PostgreSQL NOTIFY trigger for real-time events

**Why Not One Cluster with Three Databases:**
- Blast radius: Failure affects only one concern (not all three)
- Resource isolation: Audit DB can scale independently
- Security: Separate RBAC policies per cluster
- Backup/restore granularity: Restore keycloak without touching audit logs

### Deploy Keycloak Database Cluster

```bash
kubectl apply -f /Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/database/crunchy-keycloak.yaml
```

**What This Creates:**
- 2 StatefulSets: `keycloak-pg-aws` and `keycloak-pg-hyperstack`
- 4 Services: `-primary` (write endpoint), `-replicas` (read endpoint), `-ha` (smart routing), `-pods` (headless for Patroni)
- 2 PVCs: One on AWS (ebs-csi-default-sc), one on HyperStack (csi-hyperstack-inferx)
- Secret with auto-generated postgres password
- ConfigMaps for patroni, pgBouncer, and monitoring configs

**Watch the deployment:**
```bash
kubectl get pods -w | grep keycloak-pg
```

**Expected Progression:**
1. `keycloak-pg-aws-xxxx-0`: 0/4 Pending → 0/4 Init → 4/4 Running (30-60 seconds)
2. `keycloak-pg-hyperstack-xxxx-0`: 0/4 Pending → 0/4 Init → 0/4 Init:Error

**Why HyperStack Pod Errors Initially:**
This is expected and documented. The HyperStack volume will mount as root:root, but postgres needs 26:26 ownership. We'll fix this in Phase 6.

**Do Not Panic** when you see:
```
keycloak-pg-hyperstack-xxxx-0   0/4     Init:CrashLoopBackOff   3 (45s ago)   2m
```

This is the known fsGroup bug. Continue with the next deployments.

### Deploy SecretDB Cluster

```bash
kubectl apply -f /Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/database/crunchy-secretdb.yaml
```

Same pattern as keycloak - AWS pod will succeed, HyperStack pod will error initially.

### Deploy AuditDB Cluster

```bash
kubectl apply -f /Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/database/crunchy-auditdb.yaml
```

AuditDB is larger (20Gi vs 10Gi) because audit logs grow continuously.

**Verify All Clusters Created:**
```bash
kubectl get postgrescluster
```

**Expected Output:**
```
NAME          AGE
auditdb-pg    2m
keycloak-pg   3m
secretdb-pg   2m
```

**Check Pod Status:**
```bash
kubectl get pods | grep pg-
```

**Expected at This Point:**
- 3 AWS pods: 4/4 Running
- 3 HyperStack pods: 0/4 Init:Error or Init:CrashLoopBackOff

**What You Should NOT See:**
- AWS pods in Error state (if they are, CSI or networking issue)
- "ImagePullBackOff" (registry connectivity problem)
- "Pending" for more than 5 minutes (scheduling or volume issue)

---

## Phase 6: Fix HyperStack Volume Permissions

This is the most critical operational step and where deployments commonly stall.

### Understanding the fsGroup Bug

When the HyperStack CSI driver mounts a volume, it does so with default filesystem permissions - owner root (uid 0), group root (gid 0), mode 0755. However, the PostgreSQL container runs as user "postgres" (uid 26, gid 26) and needs write access to /pgdata.

Normally, Kubernetes handles this automatically via the fsGroup security context parameter. The CSI driver's NodeStageVolume function is supposed to read fsGroup and apply the correct ownership. The HyperStack CSI driver's fork does not implement this.

The result: PostgreSQL's init container tries to create /pgdata/pg17 and fails with "permission denied", causing the pod to crash and restart indefinitely.

### Identify Which Volumes Need Fixing

First, confirm that volumes are actually attached and mounted:

```bash
# SSH to GPU node
ssh ubuntu@<GPU_TAILSCALE_IP>

# Check for mounted volumes
mount | grep pvc-
```

**Expected Output:**
```
/dev/vdc on /var/lib/kubelet/pods/.../pvc-xxxxx/mount type ext4 (rw,relatime)
/dev/vdd on /var/lib/kubelet/pods/.../pvc-yyyyy/mount type ext4 (rw,relatime)
/dev/vde on /var/lib/kubelet/pods/.../pvc-zzzzz/mount type ext4 (rw,relatime)
```

If you see no output, the volumes haven't attached yet. Wait another minute and check pod events:
```bash
kubectl describe pod keycloak-pg-hyperstack-xxxx-0 | grep FailedAttachVolume
```

If attachment is failing with 404 errors, you have the wrong VM ID label. Go back to Phase 2 Step 1.

### Apply Permission Fix

For each mounted volume, we need to recursively change ownership to uid 26 (postgres):

```bash
# Still on GPU node
sudo chown -R 26:26 /var/lib/kubelet/pods/*/volumes/kubernetes.io~csi/pvc-*/mount/
```

**What This Command Does:**
- `chown -R`: Recursively change ownership (affects directory and all contents)
- `26:26`: Set user ID to 26 (postgres), group ID to 26 (postgres)
- Wildcard paths: Matches all CSI volume mounts regardless of pod UID or PVC ID

**Why This Is Safe:**
We're only touching CSI-mounted volumes under kubelet's management. We're not affecting:
- Host filesystem
- Other container filesystems
- Kubernetes system directories

**Verify Permissions Changed:**
```bash
ls -la /var/lib/kubelet/pods/*/volumes/kubernetes.io~csi/pvc-*/mount/
```

**Expected Output:**
```
drwxr-xr-x 3 postgres postgres 4096 Dec  2 06:52 .
drwxr-xr-x 2 postgres postgres 16384 Dec  2 06:52 lost+found
```

Notice owner changed from `root root` to `postgres postgres`.

### Restart HyperStack Pods

Exit the SSH session and return to your local kubectl context:

```bash
# Delete pods to trigger restart with corrected permissions
kubectl delete pod -l postgres-operator.crunchydata.com/instance-set=hyperstack
```

**What Happens:**
1. StatefulSet controller detects pods are missing
2. Recreates pods with same names (StatefulSets have stable identities)
3. Pods reattach to same PVCs (volumes persist)
4. Init containers now succeed because permissions are correct
5. PostgreSQL starts and begins streaming from AWS primaries

**Monitor Restart:**
```bash
kubectl get pods -w | grep hyperstack
```

**Expected Progression:**
```
keycloak-pg-hyperstack-t6t2-0   0/4     Pending         0          0s
keycloak-pg-hyperstack-t6t2-0   0/4     Init:0/2        0          2s
keycloak-pg-hyperstack-t6t2-0   0/4     Init:1/2        0          8s
keycloak-pg-hyperstack-t6t2-0   0/4     PodInitializing 0          15s
keycloak-pg-hyperstack-t6t2-0   3/4     Running         0          18s
keycloak-pg-hyperstack-t6t2-0   4/4     Running         0          25s
```

**Typical Timing:**
- Init phase: 10-20 seconds (setting up pgdata directory, configs)
- 3/4 Running: Database container starting, connecting to primary
- 4/4 Running: Replication established, ready to serve

If a pod stays at 3/4 for more than 2 minutes, check:
```bash
kubectl logs <pod> -c database --tail=50
```

Look for "bootstrap from leader in progress" - this means replication is actively syncing.

---

## Phase 7: Apply Database Schemas

With all six postgres pods running, we initialize the databases with their schemas. Schemas define tables, indexes, functions, and initial data.

### Understanding Schema Application

PostgreSQL clusters start empty. For keycloak, the Keycloak application itself creates tables on first connection. For secretdb and auditdb, we manually apply SQL schemas.

**Why Apply to Primary Only:**
Schemas applied to the primary automatically replicate to standbys. Never apply schemas to replicas - they're read-only and will reject DDL operations.

**Why We Use Primary Pods, Not Services:**
While we could use the `-primary` service, applying directly to the pod ensures we're hitting the exact database we expect and can see clear error messages.

### Copy Schema Files to Pods

```bash
# Copy secretdb schema
kubectl cp /Users/brianbagdasarian/projects/inferx-2/dashboard/sql/secret.sql \
  default/secretdb-pg-aws-<pod-name>:/tmp/secret.sql \
  -c database

# Copy auditdb schema
kubectl cp /Users/brianbagdasarian/projects/inferx-2/dashboard/sql/audit.sql \
  default/auditdb-pg-aws-<pod-name>:/tmp/audit.sql \
  -c database
```

**Note:** Replace `<pod-name>` with the actual pod name from `kubectl get pods`.

**Why -c database:**
Crunchy pods run multiple containers (database, pgbackrest, replication-cert-copy, etc.). We must specify which container to copy to. The `-c database` flag targets the main PostgreSQL container.

### Apply SecretDB Schema

```bash
kubectl exec secretdb-pg-aws-<pod> -c database -- \
  psql -U postgres -d secretdb -c "\i /tmp/secret.sql"
```

**Expected Output:**
```
CREATE TABLE
CREATE INDEX
CREATE TABLE
CREATE INDEX
```

**What Was Created:**
- `Apikey` table: Stores API keys with username and keyname
- `UserRole` table: Maps users to roles
- Indexes for efficient lookups

**Verify Schema Applied:**
```bash
kubectl exec secretdb-pg-aws-<pod> -c database -- \
  psql -U postgres -d secretdb -c "\dt"
```

You should see both tables listed.

### Apply AuditDB Schema

```bash
kubectl exec auditdb-pg-aws-<pod> -c database -- \
  psql -U postgres -d auditdb -c "\i /tmp/audit.sql"
```

**Expected Output Includes:**
```
CREATE TABLE (x6)
CREATE FUNCTION
CREATE TRIGGER
CREATE ROLE
GRANT (x2)
```

**You Will Also See Errors - This Is Normal:**
```
ERROR:  cannot drop the currently open database
ERROR:  database "auditdb" already exists
ERROR:  table "pod" does not exist
```

**Why These Errors Are Safe:**
The audit.sql file begins with:
```sql
DROP DATABASE auditdb;
CREATE DATABASE auditdb;
```

These commands are meant for docker-entrypoint-initdb.d execution (run once at container creation). When running manually against an existing database:
- DROP DATABASE fails (you're connected to it)
- CREATE DATABASE fails (it already exists)
- DROP TABLE fails (tables don't exist yet - this is a fresh database)

**The important part is the CREATE TABLE commands succeeded.** Ignore the errors.

**Verify Critical Components:**
```bash
kubectl exec auditdb-pg-aws-<pod> -c database -- \
  psql -U postgres -d auditdb -c "\dt"
```

You should see 6 tables:
- Pod, PodAudit, PodFailLog, FuncState, SnapshotSchedule, ReqAudit

**Verify Trigger:**
```bash
kubectl exec auditdb-pg-aws-<pod> -c database -- \
  psql -U postgres -d auditdb -c "SELECT tgname FROM pg_trigger WHERE tgname='capture_change_trigger';"
```

**Expected:**
```
       tgname
----------------------
 capture_change_trigger
```

This trigger is critical - it sends PostgreSQL NOTIFY events when audit records are inserted, enabling real-time monitoring.

---

## Phase 8: Verify Replication

With schemas applied, verify that changes are replicating from AWS primaries to HyperStack standby replicas.

### Check Cluster Status

Patroni provides a built-in status command that shows cluster topology:

```bash
kubectl exec auditdb-pg-hyperstack-4m9n-0 -c database -- patronictl list
```

**Example Output:**
```
+ Cluster: auditdb-pg-ha (7579145865303539800) -------------------------------+---------+-----------+----+-------------+-----+------------+-----+
| Member                       | Host                                         | Role    | State     | TL | Receive LSN | Lag | Replay LSN | Lag |
+------------------------------+----------------------------------------------+---------+-----------+----+-------------+-----+------------+-----+
| auditdb-pg-aws-9mrz-0        | auditdb-pg-aws-9mrz-0.auditdb-pg-pods        | Leader  | running   |  1 |             |     |            |     |
| auditdb-pg-hyperstack-4m9n-0 | auditdb-pg-hyperstack-4m9n-0.auditdb-pg-pods | Replica | streaming |  1 |   0/6000060 |   0 |  0/6000060 |   0 |
+------------------------------+----------------------------------------------+---------+-----------+----+-------------+-----+------------+-----+
```

**Column Explanations:**

**Role:**
- `Leader`: The primary accepting writes
- `Replica`: Standby receiving changes from leader

**State:**
- `running`: Healthy and serving queries
- `streaming`: Healthy replication (applies changes as they arrive)
- `start failed`: Cannot connect to primary (network or auth issue)
- `in archive recovery`: Catching up from WAL archives (slower than streaming)

**TL (Timeline):**
PostgreSQL's timeline counter. Increases on failover. If primary and replica have different TLs, they diverged.

**Receive LSN / Replay LSN:**
- Receive: Position in WAL that replica has downloaded
- Replay: Position in WAL that replica has applied
- Difference between them is the "apply lag" (usually 0 or very small)

**Lag (both columns):**
- Bytes between primary's current position and replica's position
- First lag column: Receive lag (network transmission delay)
- Second lag column: Replay lag (apply delay)
- Both should be 0 or very small (<1 MB)

**Healthy Replication Indicators:**
- State = "streaming"
- Both Lag columns = 0 or <100,000
- Receive LSN and Replay LSN are equal or very close

**Repeat for All Clusters:**
```bash
kubectl exec secretdb-pg-hyperstack-s2rx-0 -c database -- patronictl list
kubectl exec keycloak-pg-hyperstack-t6t2-0 -c database -- patronictl list
```

All should show 0 lag and streaming state.

### Test Write → Replication

Insert data on primary and verify it appears on replica:

```bash
# Insert test row on primary
kubectl exec auditdb-pg-aws-9mrz-0 -c database -- \
  psql -U postgres -d auditdb -c "INSERT INTO Pod (tenant, namespace, fpname, fprevision, id, nodename, state, updatetime) VALUES ('test', 'default', 'test-func', 1, 'test-id', 'test-node', 'running', NOW());"

# Query on replica (should see same row)
kubectl exec auditdb-pg-hyperstack-4m9n-0 -c database -- \
  psql -U postgres -d auditdb -c "SELECT * FROM Pod WHERE tenant='test';"
```

**If Row Appears on Replica:**
Replication is working correctly. Data written to AWS is streaming to HyperStack in real-time.

**If Row Does NOT Appear:**
- Check lag: `patronictl list`
- Check replication state: `State` column should be "streaming"
- Check logs: `kubectl logs <replica-pod> -c database --tail=100`

**Clean Up Test Data:**
```bash
kubectl exec auditdb-pg-aws-9mrz-0 -c database -- \
  psql -U postgres -d auditdb -c "DELETE FROM Pod WHERE tenant='test';"
```

---

## Phase 9: Extract Connection Credentials

InferX services need database credentials to connect. Crunchy auto-generates secure random passwords stored in Kubernetes secrets.

### Retrieve Passwords

For each database, get the generated password:

```bash
# AuditDB password
kubectl get secret auditdb-pg-pguser-audituser -o jsonpath='{.data.password}' | base64 -d
# Example output: q8F3mK9pL2nR7sT1vX4yZ6

# SecretDB password
kubectl get secret secretdb-pg-pguser-secret -o jsonpath='{.data.password}' | base64 -d
# Example output: a3H8jM5lP9qS2tV7wY1zC4

# Keycloak password
kubectl get secret keycloak-pg-pguser-keycloak -o jsonpath='{.data.password}' | base64 -d
# Example output: b5K2mN8pQ3rT6vX1zA9cE7
```

**Save these passwords** in your password manager or secret vault. You'll need them for updating service configurations.

**Why Secrets, Not ConfigMaps:**
Passwords in secrets are:
- Not logged by kubectl
- Can be encrypted at rest (if you enable secret encryption)
- Have restricted RBAC access
- Industry standard for sensitive data

### Build Connection Strings

InferX services expect PostgreSQL connection strings in specific formats:

**For auditdb (used by gateway):**
```
postgresql://audituser:<password>@auditdb-pg-primary:5432/auditdb
```

**For secretdb:**
```
postgresql://secret:<password>@secretdb-pg-primary:5432/secretdb
```

**For keycloak (JDBC format):**
```
jdbc:postgresql://keycloak-pg-primary:5432/keycloak
```

**Service Name Pattern:**
Crunchy creates a service named `<clustername>-primary` that always points to the current leader. Applications use this service - they don't need to know which pod is primary. During failover, the service automatically updates to point to the new leader.

---

## Phase 10: Update InferX Service Configurations

This phase connects InferX platform services to the new Crunchy databases.

### Identify Services That Need Updates

**Gateway:**
- Location: `/Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/gateway/gateway.yaml`
- Environment variable: `AUDITDB_ADDR`
- Connects to: auditdb-pg

**Keycloak:**
- Location: `/Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/keycloak.yaml`
- Environment variables: `KC_DB_URL`, `KC_DB_USERNAME`, `KC_DB_PASSWORD`
- Connects to: keycloak-pg

**StateService:**
- May use node.json configuration file
- Check `/opt/inferx/config/node.json` for database references

### Update Gateway Configuration

Edit the gateway deployment to use the new audit database:

**Current (old standalone postgres):**
```yaml
env:
  - name: AUDITDB_ADDR
    value: "postgresql://audit_user:123456@db:5432/auditdb"
```

**Updated (Crunchy cluster):**
```yaml
env:
  - name: AUDITDB_ADDR
    valueFrom:
      secretKeyRef:
        name: auditdb-connection-string
        key: uri
```

**Or, if using direct value:**
```yaml
env:
  - name: AUDITDB_ADDR
    value: "postgresql://audituser:<password-from-phase-9>@auditdb-pg-primary:5432/auditdb"
```

**Note on User Name:**
The Crunchy cluster creates user `audituser` (not `audit_user`). PostgreSQL user names cannot contain underscores when created via the operator's users specification. The SQL schema's `CREATE USER audit_user` won't conflict - that's a separate user.

**Best Practice - Use Secret References:**
Instead of hardcoding passwords, reference the Crunchy-managed secret:
```yaml
env:
  - name: PGPASSWORD
    valueFrom:
      secretKeyRef:
        name: auditdb-pg-pguser-audituser
        key: password
  - name: AUDITDB_ADDR
    value: "postgresql://audituser@auditdb-pg-primary:5432/auditdb"
```

The application uses PGPASSWORD environment variable for authentication.

### Update Keycloak Configuration

Edit the keycloak deployment:

**Current:**
```yaml
env:
  - name: KC_DB_URL
    value: "jdbc:postgresql://keycloak-postgres:5432/keycloak"
  - name: KC_DB_USERNAME
    value: "keycloak"
  - name: KC_DB_PASSWORD
    value: "123456"
```

**Updated:**
```yaml
env:
  - name: KC_DB_URL
    value: "jdbc:postgresql://keycloak-pg-primary:5432/keycloak"
  - name: KC_DB_USERNAME
    value: "keycloak"
  - name: KC_DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: keycloak-pg-pguser-keycloak
        key: password
```

**Why This Matters:**
Keycloak creates its own schema (40+ tables) on first connection. If it connects to an empty database, it initializes automatically. If it connects to a database with existing schema, it verifies compatibility and upgrades if needed.

**After Updating:**
Apply the changes:
```bash
cd /Users/brianbagdasarian/projects/inferx-2

# Apply updated gateway
VERSION=v0.1.5.beta17 envsubst < k8s/remodl-cluster/gateway/gateway.yaml | kubectl apply -f -

# Apply updated keycloak
kubectl apply -f k8s/remodl-cluster/keycloak.yaml
```

Watch pods restart:
```bash
kubectl get pods | grep -E "gateway|keycloak"
```

### Delete Old Standalone PostgreSQL Deployments

Once services are successfully connecting to Crunchy databases, remove the old standalone deployments:

```bash
# Delete old deployments
kubectl delete deployment db secret-db keycloak-postgres

# Delete old PVCs (CAUTION: data loss)
kubectl delete pvc db-pvc secret-db-pvc keycloak-db-pvc

# Delete old services
kubectl delete service db secret-db keycloak-postgres
```

**Why Wait Until Services Are Working:**
This is your rollback point. If something goes wrong with Crunchy, you can still revert to old deployments. Once you delete them, you're committed to Crunchy.

**Backup First:**
```bash
velero backup create pre-old-db-deletion --wait
```

This backup captures the old deployments in case you need to roll back.

---

## Verification and Health Checks

### Verify All Pods Are Healthy

```bash
kubectl get pods | grep pg-
```

**Success Criteria:**
```
auditdb-pg-aws-9mrz-0           4/4     Running   0   45m
auditdb-pg-hyperstack-4m9n-0    4/4     Running   0   38m
keycloak-pg-aws-j7hj-0          4/4     Running   0   45m
keycloak-pg-hyperstack-t6t2-0   4/4     Running   0   38m
secretdb-pg-aws-zqgc-0          4/4     Running   0   45m
secretdb-pg-hyperstack-s2rx-0   4/4     Running   0   38m
```

All 6 pods should be 4/4 with 0 restarts (or very few restarts from initial deployment).

### Verify Replication Lag Is Acceptable

```bash
# Check all replicas
for pod in $(kubectl get pods -l postgres-operator.crunchydata.com/role=replica -o name | cut -d/ -f2); do
  echo "=== $pod ==="
  kubectl exec $pod -c database -- patronictl list
done
```

All replicas should show Lag: 0 or <1 MB.

### Verify Services Are Accessible

```bash
# Test connection to primary services
kubectl run pgtest --image=postgres:17 --rm -it --restart=Never -- \
  psql -h keycloak-pg-primary -U keycloak -d keycloak -c "SELECT version();"
```

You'll be prompted for the password (from Phase 9). A successful connection returns the PostgreSQL version.

### Verify S3 Backups Are Configured

```bash
# Check pgBackRest status
kubectl exec auditdb-pg-aws-9mrz-0 -c pgbackrest -- pgbackrest info
```

**Expected Output:**
```
stanza: db
    status: ok
    repo1: s3:inferx-postgres-backups
        status: ok
```

**If "stanza not initialized":**
The backup hasn't run yet. Trigger manual backup:
```bash
kubectl exec auditdb-pg-aws-9mrz-0 -c pgbackrest -- \
  pgbackrest --stanza=db --type=full backup
```

---

## Common Issues and Solutions

### Issue: HyperStack Pod Stuck at Init:0/2 for 10+ Minutes

**Diagnosis Steps:**
1. Check volume attachment events:
```bash
kubectl describe pod <stuck-pod> | grep FailedAttachVolume
```

2. If you see "404 error":
```bash
# Verify VM exists
curl -H "api_key: <YOUR_HYPERSTACK_API_KEY>" \
  https://infrahub-api.nexgencloud.com/v1/core/virtual-machines | \
  jq -r '.instances[] | {id, name, status}'

# Check node label
kubectl get node gpu-workerx2 -o jsonpath='{.metadata.labels.hyperstack\.cloud/instance-id}'
```

**If IDs don't match:**
Update label and delete pod:
```bash
kubectl label node gpu-workerx2 hyperstack.cloud/instance-id=<CORRECT_ID> --overwrite
kubectl delete pod <stuck-pod>
```

3. If you see "cannot change permissions":
Volume mounted but fsGroup bug. Fix permissions (Phase 6).

### Issue: Replica Shows "start failed" State

**Check Patroni Logs:**
```bash
kubectl logs <replica-pod> -c database --tail=100 | grep -i error
```

**Common Causes:**

**Primary Unreachable:**
```
FATAL:  could not connect to the primary server
```
Test connectivity:
```bash
kubectl exec <replica-pod> -c database -- ping -c 3 <primary-pod-ip>
```

If ping fails, WireGuard networking issue.

**Authentication Failed:**
```
FATAL:  password authentication failed for user "replicator"
```
Patroni manages replication user credentials. This usually means replica has stale certs. Delete pod to regenerate.

**Port Blocked:**
```
could not connect to server: Connection timed out
```
Check AWS security group allows TCP 5432:
```bash
aws ec2 describe-security-groups --group-ids <sg-id> --query 'SecurityGroups[0].IpPermissions[?FromPort==`5432`]'
```

### Issue: Cannot Access Pod Logs (TLS Handshake Timeout)

**Symptom:**
```
Error from server: Get "https://<GPU_TAILSCALE_IP>:10250/containerLogs/...": net/http: TLS handshake timeout
```

**Root Cause:**
kubectl logs command connects to kubelet on the node via its external-ip (Tailscale). TLS handshake may timeout over cross-cloud connection.

**Workaround:**
SSH directly to the node and use crictl:
```bash
ssh ubuntu@<GPU_TAILSCALE_IP>

# List containers
sudo crictl ps | grep postgres

# Get logs
sudo crictl logs <container-id>
```

**Or use node-local kubectl:**
```bash
ssh ubuntu@<GPU_TAILSCALE_IP>
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
sudo kubectl logs <pod> -c database
```

### Issue: Replica Lag Growing Over Time

**Check Network Bandwidth:**
```bash
# On replica node
iftop -i tailscale0
```

Look for sustained traffic to primary's Tailscale IP. If bandwidth is maxed (~150 MB/s), you're saturating the Tailscale link.

**Solutions:**
- Reduce write load on primary
- Increase pgbackrest parallelism (backups from replica instead of replication)
- Add second AWS replica to distribute load

---

## Operational Procedures

### Taking a Manual Backup

```bash
# Full backup
kubectl exec auditdb-pg-aws-9mrz-0 -c pgbackrest -- \
  pgbackrest --stanza=db --type=full backup

# Verify backup exists
kubectl exec auditdb-pg-aws-9mrz-0 -c pgbackrest -- pgbackrest info
```

### Performing a Failover (Maintenance)

When you need to take down the primary for maintenance:

```bash
# Promote HyperStack replica to primary
kubectl exec auditdb-pg-hyperstack-4m9n-0 -c database -- \
  patronictl failover auditdb-pg-ha --leader auditdb-pg-aws-9mrz-0 --candidate auditdb-pg-hyperstack-4m9n-0

# Verify failover
kubectl exec auditdb-pg-hyperstack-4m9n-0 -c database -- patronictl list
# HyperStack should now be Leader

# Do maintenance on AWS node/pod

# Fail back to AWS when done
kubectl exec auditdb-pg-aws-9mrz-0 -c database -- \
  patronictl failover auditdb-pg-ha --leader auditdb-pg-hyperstack-4m9n-0 --candidate auditdb-pg-aws-9mrz-0
```

### Expanding Volume Size

When a database is approaching capacity:

```bash
# Check current usage
kubectl exec auditdb-pg-aws-9mrz-0 -c database -- \
  psql -U postgres -d auditdb -c "SELECT pg_size_pretty(pg_database_size('auditdb'));"

# Expand PVC
kubectl patch pvc auditdb-pg-aws-9mrz-pgdata \
  -p '{"spec":{"resources":{"requests":{"storage":"40Gi"}}}}'

# Monitor expansion
kubectl describe pvc auditdb-pg-aws-9mrz-pgdata | grep -A5 Conditions
```

**No Downtime Required:**
EBS CSI and HyperStack CSI both support online expansion. The volume grows while postgres is running.

### Restoring from Backup

**Point-in-time restore:**
```bash
# List available backups
kubectl exec auditdb-pg-aws-9mrz-0 -c pgbackrest -- pgbackrest info

# Restore to specific time
kubectl exec auditdb-pg-aws-9mrz-0 -c database -- \
  patronictl pause auditdb-pg-ha

kubectl exec auditdb-pg-aws-9mrz-0 -c pgbackrest -- \
  pgbackrest --stanza=db --type=time --target="2025-12-01 18:30:00" restore

kubectl exec auditdb-pg-aws-9mrz-0 -c database -- \
  patronictl resume auditdb-pg-ha
```

---

## Success Criteria

Your deployment is complete and healthy when:

- [ ] All 6 postgres pods show 4/4 Running with <5 restarts
- [ ] `patronictl list` shows all replicas in "streaming" state with Lag: 0
- [ ] All PVCs show Bound status
- [ ] InferX services (gateway, keycloak) can connect to databases
- [ ] S3 backups configured (pgbackrest info shows repo accessible)
- [ ] No pods in CrashLoopBackOff or Error state
- [ ] Cross-cloud ping between pods succeeds with <50ms latency

---

## Next Steps

With databases operational:

1. Deploy remaining InferX platform services (scheduler, statesvc, etcd)
2. Deploy InferX GPU workloads (ixproxy, nodeagent)
3. Configure monitoring (Prometheus, Grafana)
4. Set up automated backup schedule
5. Document runbooks for common operational tasks
6. Configure alerts for replication lag, pod restarts, volume capacity

---

## Quick Reference Card

**Check Cluster Health:**
```bash
kubectl get pods | grep pg- && \
kubectl exec <any-replica> -c database -- patronictl list
```

**Get Database Password:**
```bash
kubectl get secret <cluster>-pg-pguser-<username> -o jsonpath='{.data.password}' | base64 -d
```

**Trigger Failover:**
```bash
kubectl exec <replica> -c database -- \
  patronictl failover <cluster>-pg-ha --candidate <replica-member>
```

**Check Replication Lag:**
```bash
kubectl exec <replica> -c database -- patronictl list | grep Lag
```

**Fix Volume Permissions (HyperStack):**
```bash
ssh ubuntu@<GPU_TAILSCALE_IP> 'sudo chown -R 26:26 /var/lib/kubelet/pods/*/volumes/kubernetes.io~csi/pvc-*/mount/'
kubectl delete pod -l postgres-operator.crunchydata.com/instance-set=hyperstack
```

---

**End of Deployment Guide**
