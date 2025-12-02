# Crunchy PostgreSQL in Hybrid Cloud: Architecture and Design Decisions

**Document Type:** Educational / Conceptual
**Audience:** Engineers, architects, AI agents learning the system
**Last Updated:** December 2, 2025

---

## Introduction

This document explains the architecture, design decisions, and trade-offs involved in deploying Crunchy PostgreSQL Operator across a hybrid cloud Kubernetes cluster spanning AWS and HyperStack. Understanding these concepts is essential for maintaining, troubleshooting, and extending the system.

---

## The Problem We're Solving

The InferX platform has specific infrastructure requirements that led to this hybrid cloud architecture:

**HyperStack Requirements:**
- Bare-metal GPU instances with KVM support
- Fast internal networking (8-15 Gbps) for GPU-to-GPU communication
- Lower cost for GPU resources
- Full control over GPU memory and snapshots

**AWS Requirements:**
- Reliable control plane infrastructure
- Mature managed services (S3, IAM, Route53)
- Better suited for CPU workloads and databases
- Lower operational overhead

**The Challenge:**
How do you run a single Kubernetes cluster across these two clouds while maintaining:
- Fast local networking within each cloud
- Reliable cross-cloud communication
- Production-grade stateful workloads (PostgreSQL with replication)

---

## Understanding the Networking Foundation

### Why Traditional CNI Fails in Hybrid Cloud

A standard Kubernetes CNI like Flannel or Calico makes assumptions that break in hybrid cloud:

**Assumption 1: All nodes share a common network**
In AWS, all nodes exist in a VPC with direct layer-3 connectivity. In hybrid cloud, AWS nodes cannot directly reach HyperStack nodes - they're in completely separate networks behind different NAT gateways.

**Assumption 2: Overlay network can use any interface**
CNIs typically bind to a single network interface (like eth0 or ens5). When you have nodes using different interface types (AWS uses ens5, HyperStack uses ens3), the overlay network cannot establish consistent tunneling.

**Assumption 3: All nodes advertise the same type of IP**
If AWS nodes advertise private VPC IPs (172.31.x.x) and HyperStack nodes advertise public IPs (185.x.x.x), the CNI's routing logic breaks because it cannot determine which IPs are reachable via overlay vs direct routing.

### The K3S WireGuard Solution

K3S provides a `wireguard-native` Flannel backend that solves these problems:

**How It Works:**
1. Each node runs a WireGuard interface (`flannel-wg`) managed by Flannel
2. Flannel uses `node-external-ip` to determine where to send encrypted packets
3. WireGuard establishes direct UDP connections between nodes
4. Pod traffic flows through WireGuard tunnels, appearing as normal pod-to-pod communication

**Why This Matters for Hybrid Cloud:**
- WireGuard can traverse NAT automatically (UDP hole-punching)
- Encrypted by default (required when crossing public internet)
- Flannel handles routing - you just tell it which IPs are "external"
- Works identically whether nodes are 1ms apart (same VPC) or 50ms apart (different clouds)

**The Role of Tailscale:**
Tailscale provides stable, NAT-traversing IP addresses that WireGuard uses as its endpoints. Think of Tailscale as the "phone numbers" and WireGuard as the "phone calls". Tailscale ensures nodes can always reach each other (DNS, NAT traversal, firewall bypassing), then WireGuard carries the actual cluster traffic.

### The Dual-IP Configuration Pattern

This is the critical concept that enables high-performance hybrid cloud:

**node-ip (Internal IP):**
- Used for pod-to-pod communication **when pods are on the same node**
- Used for kubelet → API server communication
- Should be the **fastest available network** (VPC IP)

Examples:
- AWS node: `<CONTROL_PLANE_VPC_IP>` (AWS VPC - fast to other AWS nodes)
- HyperStack node: `<GPU_VPC_IP>` (HyperStack VPC - fast to other HyperStack nodes)

**node-external-ip (External IP):**
- Used for **cross-node pod communication** (via WireGuard tunnels)
- Used for kubelet registration with API server
- Should be **stable and reachable across clouds** (Tailscale IP)

Examples:
- All nodes: `100.x.x.x` (Tailscale CGNAT range)

**Traffic Routing Logic:**
1. Pod A wants to talk to Pod B
2. Kubernetes determines Pod B is on a different node
3. Flannel routes packet to remote node's `flannel-wg` interface
4. WireGuard encrypts and sends to remote node's `node-external-ip` (Tailscale IP)
5. Remote node's WireGuard decrypts and delivers to Pod B

**Why This Gives Us Both Speed and Reliability:**
- AWS pod → AWS pod: Uses AWS VPC directly (10 Gbps, <1ms)
- HyperStack pod → HyperStack pod: Uses HyperStack VPC directly (8-15 Gbps, <1ms)
- AWS pod → HyperStack pod: Uses WireGuard over Tailscale (~1.5 Gbps, 15-25ms)

---

## PostgreSQL Replication Across Clouds

### Why PostgreSQL Needs Pod-to-Pod Connectivity

PostgreSQL streaming replication is fundamentally different from many other distributed systems:

**Direct Connection Requirement:**
When a replica starts, it connects directly to the primary's PostgreSQL port (5432) to stream write-ahead log (WAL) records. This connection is **not mediated by Kubernetes services** - Patroni (the HA manager) tells the replica the exact pod IP to connect to.

**Why This Matters:**
- Service meshes that only expose services won't work
- Load balancers can't intercept this traffic
- The underlying network must support direct pod-to-pod TCP connections
- If pod IPs aren't routable, replication fails immediately

**What Happens During Bootstrap:**
1. Replica pod starts and asks Patroni "who is the leader?"
2. Patroni responds with leader's pod IP (e.g., `10.42.1.17`)
3. Replica runs `pg_basebackup` against that IP to copy initial data
4. Replica then maintains a streaming connection to receive ongoing changes

This entire process requires the network to route packets between pod IPs across clouds.

### Why Crunchy Operator for Hybrid Cloud

We chose Crunchy PostgreSQL Operator specifically because it handles multi-replica deployments gracefully:

**Instance Sets:**
Crunchy's concept of "instance sets" allows you to define separate replica groups with different affinities:
- `aws` instance set: Runs on AWS nodes
- `hyperstack` instance set: Runs on HyperStack nodes

Each instance set can have its own storage class, resources, and placement rules.

**Patroni Integration:**
Crunchy uses Patroni for HA, which:
- Automatically handles failover if primary fails
- Manages streaming replication configuration
- Provides observability (patronictl list shows lag in real-time)
- Works across network boundaries as long as pods can reach each other

**pgBackRest for Disaster Recovery:**
- Automated S3 backups to AWS S3
- Point-in-time recovery capability
- Works from any replica (not dependent on primary being alive)
- Backup metadata stored in database, survives cluster rebuilds

---

## The CSI Driver Challenge

### Why We Need Two CSI Drivers

CSI (Container Storage Interface) drivers are responsible for provisioning and attaching volumes. In a hybrid cluster:

**AWS Nodes Need EBS CSI:**
- Provisions Amazon EBS volumes
- Attaches them to EC2 instances
- Communicates with AWS API (ec2.amazonaws.com)

**HyperStack Nodes Need HyperStack CSI:**
- Provisions HyperStack block volumes
- Attaches them to HyperStack VMs via their API
- Communicates with HyperStack API (infrahub-api.nexgencloud.com)

**The Problem:**
Both CSI drivers default to running on ALL nodes. This causes:
- EBS CSI tries to provision volumes on HyperStack nodes (fails - no AWS credentials)
- HyperStack CSI tries to manage volumes on AWS nodes (fails - no HyperStack API access)

**The Solution:**
Use Kubernetes affinity rules to ensure:
- EBS CSI node pods: Run only on nodes WITHOUT `cloud=hyperstack` label
- HyperStack CSI node pods: Run only on nodes WITH `cloud=hyperstack` label

### The HyperStack CSI fsGroup Bug

This is a critical operational issue you will encounter:

**What's Supposed to Happen:**
When a pod specifies `securityContext.fsGroup: 26`, Kubernetes should ensure mounted volumes have group ownership set to 26. The CSI driver's `NodeStageVolume` call receives this fsGroup value and applies it during mount.

**What Actually Happens with HyperStack CSI:**
The driver ignores fsGroup entirely. Volumes mount as `root:root` (uid 0, gid 0) regardless of what the pod requests. This causes PostgreSQL (which runs as uid 26) to fail with permission denied errors.

**Why This Happens:**
The HyperStack CSI driver's NodeStageVolume implementation doesn't read or apply the VolumeContext.fsGroup parameter. This is a known limitation documented in `/Users/brianbagdasarian/projects/csi-hyperstack/TECH-DEBT.md`.

**The Workaround:**
After volume provisioning, manually SSH to the node and chown the mount path to the required uid:gid. This is a one-time operation per volume - the ownership persists across pod restarts.

**Why We Haven't Fixed It:**
Fixing this requires modifying the CSI driver's Go code, testing with the CSI sanity test suite, and ensuring it doesn't break existing volumes. This is planned work but not required for initial deployment.

---

## Storage Architecture Decisions

### Why Separate Instance Sets Instead of Single Pool

We deploy postgres with two separate instance sets (aws + hyperstack) rather than a single set with multiple replicas:

**Storage Isolation:**
- AWS instances use EBS (aws-ebs-csi-driver, gp3 volumes)
- HyperStack instances use HyperStack block storage (hyperstack-csi)
- Different storage classes have different performance characteristics
- Billing and cost tracking separated by cloud

**Failure Domain Isolation:**
If HyperStack's entire region goes down, AWS replicas continue operating (and can be promoted to primary). If AWS has an outage, HyperStack replicas can be promoted.

**Different Resource Constraints:**
- AWS nodes: Memory-optimized (no GPUs)
- HyperStack nodes: GPU-heavy (may have memory pressure)
- Separate instance sets allow different resource limits

**The Trade-off:**
More complex configuration (two instance sets per cluster) but better isolation and flexibility.

### Why WaitForFirstConsumer Volume Binding

Both storage classes use `volumeBindingMode: WaitForFirstConsumer`:

**What This Means:**
When a PVC is created, the CSI driver does NOT immediately provision a volume. Instead, it waits until a pod that uses the PVC is scheduled to a node. Only then does it provision the volume in the correct availability zone/region.

**Why This Matters for Hybrid Cloud:**
- Prevents provisioning AWS volumes that can't attach to HyperStack nodes
- Ensures volumes are created in the same zone as the pod
- Avoids orphaned volumes from scheduling failures

**The Downside:**
Initial pod startup is slower (volume provisioning happens during pod creation). For long-running databases, this one-time delay is acceptable.

---

## Understanding PostgreSQL Version Choices

### Why PostgreSQL 17 Instead of 14

The original InferX deployments used PostgreSQL 14.5 (from `postgres:14.5` image). We chose PostgreSQL 17 for Crunchy:

**Technical Reasons:**
- Crunchy operator v5.8.5 doesn't ship PostgreSQL 14 images
- Available versions: 15, 16, 17, 18
- PostgreSQL 17 is latest stable (released Sept 2024)
- Performance improvements in parallel query execution
- Better VACUUM efficiency (important for audit logs)

**Compatibility:**
PostgreSQL has excellent backwards compatibility. The schemas from dashboard/sql/ (written for PG 14) work identically on PG 17. The SQL is standard DDL - no version-specific syntax.

**Migration Path:**
If we had existing data, we could use pg_upgrade. Since we're starting fresh (databases were corrupted), using the latest stable version is the right choice.

### Why PostgreSQL 17 Instead of 18

PostgreSQL 18 is available but:
- Released recently (not yet battle-tested in production)
- PostgreSQL follows annual major releases - v17 is "mature stable", v18 is "cutting edge"
- Similar to using Ubuntu 22.04 LTS vs 24.04 LTS - the older LTS is more proven

The Crunchy operator will support 18 when it becomes the recommended version.

---

## S3 Backup Strategy

### Why Backups Go to AWS S3, Not MinIO

We have MinIO deployed in-cluster, so why not backup there?

**Disaster Recovery Principle:**
Backups must survive the disaster they're protecting against. If the entire cluster fails (hardware, network, configuration error), in-cluster storage fails too.

**AWS S3 Benefits:**
- External to both clusters (survives cluster destruction)
- 99.999999999% durability (11 nines)
- Automated lifecycle policies
- No operational overhead (fully managed)
- Accessible from anywhere for recovery

**The Trade-off:**
- Egress costs when backing up from HyperStack
- But backups run from AWS replicas (same region as S3 = no egress cost)
- Only cross-cloud traffic is replication itself, which we need anyway

### How pgBackRest Works

pgBackRest is PostgreSQL's enterprise backup solution:

**Full Backups:**
Periodic complete copies of the database. Large, slow, but self-contained.

**Incremental Backups:**
Only copy changes since last backup. Small, fast, but dependent on previous backups.

**Point-in-Time Recovery:**
Combine full backup + incremental backups + WAL archives to restore to any specific moment.

**Why This Is Better Than pg_dump:**
- Doesn't lock tables during backup
- Can backup from replica (no load on primary)
- Built-in compression and encryption
- Parallel backup/restore for large databases

---

## Replication Lag and What It Means

When you run `patronictl list`, you see a "Lag" column:

```
| auditdb-pg-hyperstack-4m9n-0 | ... | Replica | streaming | 1 | 0/6000060 | 0 | 0/6000060 | 0 |
```

**What Lag Represents:**
The number of bytes between what the primary has written and what the replica has applied. `Lag: 0` means the replica is completely caught up.

**Why Lag Happens:**
- Network latency between clouds (15-25ms per round trip)
- Write-heavy workloads where primary generates WAL faster than network can deliver it
- Replica under load (applying changes slower than receiving them)

**Acceptable Lag:**
- 0 bytes: Perfect (replicas are real-time)
- <1 MB: Excellent (< 1 second behind)
- 1-10 MB: Normal for cross-cloud (1-10 seconds behind)
- >100 MB: Investigation needed (network issues or replica overload)

**For InferX:**
Audit database is write-heavy but cross-cloud lag of even 10-30 seconds is acceptable. We're not doing synchronous commits where applications wait for replica confirmation.

---

## Security Context and User IDs

### Understanding PostgreSQL's User Requirements

PostgreSQL refuses to run as root for security reasons. The official postgres containers run as:
- UID: 26 (user "postgres")
- GID: 26 (group "postgres")

When PostgreSQL tries to write to `/pgdata`, the directory must be owned by 26:26.

### How fsGroup Is Supposed to Work

Kubernetes provides `securityContext.fsGroup` to solve this:

```yaml
securityContext:
  fsGroup: 26
  runAsUser: 26
  runAsGroup: 26
```

When a volume mounts:
1. CSI driver receives fsGroup=26 in VolumeContext
2. During NodeStageVolume, CSI runs: `chown -R :26 /mount/path`
3. Pod starts and can write to the volume

### Why HyperStack CSI Doesn't Do This

The driver's `NodeStageVolume` implementation:
1. Receives the mount request
2. Mounts the block device to `/var/lib/kubelet/.../mount`
3. Returns success

It never checks VolumeContext for fsGroup. The mount happens with default permissions (root:root).

**The Workaround:**
Manually SSH and run `chown -R 26:26` after the first mount. Since permissions are stored on the ext4 filesystem itself, they persist. Subsequent pod restarts don't need the fix.

**The Proper Fix:**
Add to the CSI driver's nodeserver.go:
```go
if fsGroup := req.GetVolumeContext()["csi.storage.k8s.io/fsGroup"]; fsGroup != "" {
    gid, _ := strconv.Atoi(fsGroup)
    os.Chown(targetPath, -1, gid)
}
```

---

## Why We Don't Use --vpn-auth

The K3S documentation shows a `--vpn-auth="name=tailscale,joinKey=..."` flag for Tailscale integration. We explicitly avoid this.

**What --vpn-auth Does:**
It integrates Tailscale directly into K3S's networking stack. K3S then:
- Uses Tailscale for node-to-node communication
- Uses Tailscale IPs as node internal IPs
- Routes ALL traffic (including pod-to-pod) through Tailscale

**Why This Seems Attractive:**
- Simpler configuration
- K3S manages Tailscale automatically
- Fewer moving parts

**Why We Don't Use It:**
It overrides `node-ip` settings. You cannot specify a VPC IP for local traffic - everything goes through Tailscale. This means:
- AWS pod → AWS pod: 1.5 Gbps (Tailscale) instead of 10 Gbps (VPC)
- HyperStack pod → HyperStack pod: 1.5 Gbps (Tailscale) instead of 15 Gbps (VPC)

For InferX, where GPU workloads may transfer large model weights between pods, this performance loss is unacceptable.

**Our Approach Instead:**
- Use WireGuard-native backend (K3S manages WireGuard)
- Use Tailscale manually for stable node IPs only
- Explicitly configure dual IPs (node-ip=VPC, node-external-ip=Tailscale)
- Get both local VPC speed AND cross-cloud reliability

---

## Failure Modes and Recovery

### Scenario: AWS Primary Goes Down

**What Happens:**
1. Patroni on HyperStack replica detects primary is unreachable
2. After timeout (default 30s), initiates failover
3. HyperStack replica promotes itself to primary
4. Cluster continues operating with HyperStack as primary

**Data Safety:**
- If primary crashed after acknowledging writes, some transactions may be lost (async replication)
- If primary is network-isolated (still running), you could have split-brain
- Patroni uses distributed consensus to prevent this, but human intervention may be needed

**Recovery:**
When AWS comes back online:
- Old primary detects it's no longer leader
- Automatically rejoins as replica
- Resyncs from new primary (now on HyperStack)
- No data loss once resync completes

### Scenario: HyperStack Replica Goes Down

**What Happens:**
- Primary continues serving reads/writes normally
- Replication stops but this doesn't affect primary operation
- No failover occurs (primary is still healthy)

**Impact:**
- Loss of disaster recovery (only one copy of data)
- Loss of read replica capacity
- If primary then fails, you have downtime until primary recovers

**Recovery:**
When HyperStack comes back:
- Replica automatically reconnects to primary
- Streams changes since disconnect
- Catches up (time depends on how much data changed)

### Scenario: Network Partition Between Clouds

**What Happens:**
Primary and replica can't communicate but both are healthy.

**Patroni's Behavior:**
- Primary: Continues as leader (has lock in DCS)
- Replica: Cannot reach primary, stays as replica (doesn't promote)
- Applications connected to primary: No impact
- Applications connected to replica: Read-only, stale data

**Why This Doesn't Cause Split-Brain:**
Patroni uses etcd (distributed consensus store) to maintain leader election. The cluster definition specifies etcd is on AWS nodes, so:
- AWS primary can reach etcd: Maintains leader lock
- HyperStack replica cannot reach etcd: Cannot promote itself

Network partition doesn't cause split-brain, but it does mean replica stops receiving updates.

---

## Resource Allocation Decisions

### Why Different Storage Sizes

| Database | AWS Size | HyperStack Size | Rationale |
|----------|----------|-----------------|-----------|
| keycloak | 10 GB | 10 GB | Small dataset, mostly read-heavy |
| secretdb | 10 GB | 10 GB | Minimal data (API keys, user roles) |
| auditdb | 20 GB | 20 GB | Write-heavy, grows continuously, needs room |

**Growth Projections:**
- Audit database: ~1 GB/month (request logs, pod state changes)
- Secret database: ~100 MB total (static after initial population)
- Keycloak: ~500 MB (user sessions, client configs)

**Expansion Strategy:**
All storage classes have `allowVolumeExpansion: true`. To expand:
```bash
kubectl patch pvc auditdb-pg-aws-9mrz-pgdata -p '{"spec":{"resources":{"requests":{"storage":"40Gi"}}}}'
```

No downtime required - CSI handles online expansion.

---

## What Makes This Production-Grade

### High Availability Characteristics

**Multi-Zone AWS:**
AWS instance sets schedule on nodes in `us-east-1a` or `us-east-1f`. If one AZ fails, postgres survives.

**Cross-Cloud Redundancy:**
Complete cloud failure (AWS or HyperStack) doesn't cause data loss. Surviving replica can be promoted.

**Automated Failover:**
Patroni detects primary failure within 30 seconds and promotes replica. Total downtime: <60 seconds.

**No Single Points of Failure:**
- etcd: 3 replicas
- Crunchy operator: Can be redeployed from manifests
- Data: Exists in AWS, HyperStack, and S3 backups

### Disaster Recovery Capabilities

**Recovery Time Objective (RTO):**
- Primary failure: <60 seconds (automatic failover)
- Complete cluster loss: <30 minutes (Velero restore + promote replica)
- Accidental data deletion: <2 hours (pgBackRest point-in-time restore)

**Recovery Point Objective (RPO):**
- Replication lag: 0-10 seconds typical
- S3 backup frequency: Every 24 hours (configurable)
- WAL archiving: Continuous (can recover to any second)

**Worst Case:**
- Both AWS and HyperStack destroyed simultaneously
- Data loss: Maximum 24 hours (since last S3 backup)
- Recovery: Restore from S3 to new cluster

---

## Monitoring and Observability

### Key Metrics to Watch

**Replication Health:**
```bash
# Check lag on all clusters
for pod in $(kubectl get pods -l postgres-operator.crunchydata.com/role=replica -o name); do
  kubectl exec $pod -c database -- patronictl list
done
```

Watch for:
- State: Must be "streaming" (not "start failed" or "in archive recovery")
- Lag: Should be <10 MB typically

**Volume Health:**
```bash
# Check PVC status
kubectl get pvc | grep pg-

# Check for provisioning errors
kubectl get events --sort-by='.lastTimestamp' | grep -i "failedattach\|failedprovision"
```

**CSI Driver Health:**
```bash
# EBS CSI
kubectl get pods -n kube-system -l app=ebs-csi-controller
# Expected: 2 pods Running

# HyperStack CSI
kubectl get pods -n kube-system -l app.kubernetes.io/name=csi-hyperstack
# Expected: 1 controller Running, 1 node on gpu-workerx2 Running
```

**Connection Pool Usage:**
```bash
# pgBouncer handles connection pooling
kubectl exec <pg-pod> -c pgbouncer -- psql -p 5432 -U postgres -d pgbouncer -c "SHOW POOLS;"
```

---

## Advanced Topics

### Adding a Second HyperStack GPU Node

When you add another GPU worker:

1. **Label the new node:**
```bash
# Get VM ID from HyperStack API first
curl -H "api_key: <key>" https://infrahub-api.nexgencloud.com/v1/core/virtual-machines | \
  jq -r '.instances[] | select(.name=="<node-name>") | .id'

# Apply labels
kubectl label node <node-name> \
  cloud=hyperstack \
  hyperstack.cloud/instance-id=<VM_ID>
```

2. **CSI node pod will automatically deploy** (DaemonSet with nodeSelector)

3. **Postgres replicas won't automatically move** (StatefulSets are sticky)

4. **To rebalance postgres across both GPU nodes:**
- Increase replica count in PostgresCluster spec
- Or delete one replica pod and let it reschedule on the new node

### Testing Failover

**Simulate Primary Failure:**
```bash
# Stop postgres on primary
kubectl exec auditdb-pg-aws-9mrz-0 -c database -- patronictl pause auditdb-pg-ha
kubectl exec auditdb-pg-aws-9mrz-0 -c database -- pg_ctl stop -m fast

# Watch failover
kubectl exec auditdb-pg-hyperstack-4m9n-0 -c database -- patronictl list
# After 30-60s, HyperStack should show as Leader

# Resume cluster (make primary rejoin as replica)
kubectl exec auditdb-pg-aws-9mrz-0 -c database -- patronictl resume auditdb-pg-ha
```

**Test Application During Failover:**
Applications using `auditdb-pg-ha` service continue working - the service automatically points to the new leader.

### Monitoring Replication Lag in Production

Set up Prometheus alerts:
```yaml
groups:
- name: postgres-replication
  rules:
  - alert: PostgreSQLReplicationLag
    expr: pg_replication_lag_bytes > 104857600  # 100 MB
    for: 5m
    annotations:
      summary: "Replica is lagging behind primary by >100MB"
```

---

## Comparison to Alternatives

### Why Not Standalone PostgreSQL Pods?

We had these before (db, secret-db, keycloak-postgres deployments).

**Problems:**
- No automated failover (manual intervention to recover)
- No replication (data only in one location)
- No automated backups (would need separate cron jobs)
- EBS volumes tied to specific AZ (can't failover to different zone)

**Operator Benefits:**
- Patroni handles failover automatically
- Replication configured declaratively
- S3 backups integrated
- Proper connection pooling via pgBouncer

### Why Not Use External Managed PostgreSQL (RDS)?

**Latency:**
- HyperStack pods → AWS RDS: 40-80ms (high latency for every query)
- HyperStack pods → In-cluster postgres: 15-25ms (acceptable)

**Cost:**
- RDS Multi-AZ: $200-400/month per database
- Crunchy on our VMs: Included in existing compute costs

**Control:**
- RDS: Limited configuration, AWS-managed
- Crunchy: Full control, custom configs, can run anywhere

**Lock-in:**
- RDS: Tied to AWS, difficult to migrate
- Crunchy: Portable (can move entire cluster to different provider)

---

## Key Insights

### The Dual-IP Pattern Is Critical

This is the most important architectural decision. Without it, you're forced to choose:
- All traffic through Tailscale (slow local networking)
- All traffic through VPC (can't reach cross-cloud)

Dual-IP gives you both. This pattern applies to any hybrid cloud Kubernetes, not just InferX.

### WireGuard Over Tailscale Is Not Redundant

It may seem like "double VPN" but they serve different purposes:
- **Tailscale:** Provides stable IPs and NAT traversal (the "dialtone")
- **WireGuard:** Encrypts and routes pod traffic (the "conversation")

Tailscale doesn't see pod traffic. It only sees node-to-node WireGuard UDP packets.

### Volume Permissions Are a One-Time Fix

The HyperStack CSI fsGroup bug is annoying but manageable:
- Only affects initial deployment (not day-to-day operations)
- Once fixed, permissions persist
- Adding new PVCs requires the fix again, but this is rare

Compare to alternatives:
- Rewriting CSI driver: Weeks of work, testing, risk
- Init container workaround: Adds complexity to every deployment
- Manual fix: 2 minutes per volume, one-time

For production, we accept the manual fix and plan to fix the CSI driver during a dedicated sprint.

---

## References

**K3S Documentation:**
- Distributed Hybrid Cloud: https://docs.k3s.io/networking/distributed-multicloud
- Flannel Backend Options: https://docs.k3s.io/installation/network-options

**Crunchy PostgreSQL Operator:**
- Architecture: https://access.crunchydata.com/documentation/postgres-operator/latest/architecture
- Disaster Recovery: https://access.crunchydata.com/documentation/postgres-operator/latest/tutorials/backups-disaster-recovery

**Tailscale:**
- Subnet Routers: https://tailscale.com/kb/1019/subnets
- ACL Reference: https://tailscale.com/kb/1337/acl-syntax

**PostgreSQL:**
- Replication: https://www.postgresql.org/docs/17/warm-standby.html
- pgBackRest: https://pgbackrest.org/user-guide.html

---

**End of Architecture Document**
