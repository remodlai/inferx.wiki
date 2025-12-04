# InferX Service Deployment Guide with Crunchy PostgreSQL

**Last Updated:** 2025-12-03T19:50:47Z
**InferX Version:** v0.1.5.beta17
**PostgreSQL:** Crunchy Operator v5.8.5, PostgreSQL 17

---

## Overview

This guide documents the deployment of InferX platform services on a K3s hybrid cloud cluster, integrating with Crunchy PostgreSQL for persistent storage.

---

## Prerequisites

**Infrastructure:**
- ✅ K3s cluster with WireGuard-native backend
- ✅ Storage: EBS CSI (AWS), HyperStack CSI, Longhorn (RWX volumes)
- ✅ Monitoring: Rancher Monitoring (Prometheus + Grafana + Loki + Alloy)
- ✅ PostgreSQL: 3 Crunchy clusters deployed (auditdb-pg, secretdb-pg, keycloak-pg)
- ✅ NVIDIA GPU Operator: GPU resources available (nvidia.com/gpu: 1)

**Node Labels:**
```bash
# CPU workers
kubectl label node inferx-cpu-worker-1 ip-172-31-80-204 inferx-cpu-worker=true

# GPU worker
kubectl label node gpu-workerx2 inferx-gpu-worker=true
kubectl taint node gpu-workerx2 nvidia.com/gpu=1:NoSchedule
```

**Required Ports (AWS Security Group):**
- 2379 (etcd)
- 6443 (K8s API)
- 6444 (K3s supervisor)
- 10250 (kubelet)

---

## Deployment Order

Deploy InferX services in this specific order to satisfy dependencies:

1. **Service Monitors** (gateway, scheduler)
2. **Jaeger** (distributed tracing)
3. **etcd** (KV store)
4. **Keycloak** (authentication)
5. **statesvc** (state management)
6. **gateway** (API gateway)
7. **scheduler** (workload scheduler)
8. **ixproxy** (GPU proxy)
9. **nodeagent** (node agent)
10. **dashboard** (UI)

---

## Critical Configuration Fixes

### Fix 1: Simplify Crunchy PostgreSQL Passwords

**Problem:** Crunchy-generated passwords contain special characters `*()>[]<` that cause authentication failures even when URL-encoded.

**Solution:** Change to simple alphanumeric passwords.

```bash
# Audit database
kubectl exec auditdb-pg-aws-mpxl-0 -n default -c database -- \
  psql -U postgres -c "ALTER USER audituser WITH PASSWORD 'AuditUser12345';"

# Keycloak database
kubectl exec keycloak-pg-aws-4gv9-0 -n default -c database -- \
  psql -U postgres -c "ALTER USER keycloak WITH PASSWORD 'KeycloakUser12345';"

# Secret database
kubectl exec secretdb-pg-aws-7qpn-0 -n default -c database -- \
  psql -U postgres -c "ALTER USER secret WITH PASSWORD '123456';"
```

**Passwords to use:**
- `audituser`: `AuditUser12345`
- `keycloak`: `KeycloakUser12345`
- `secret`: `123456`

### Fix 2: Create Service Alias for Backward Compatibility

**Problem:** Gateway embedded config references `secret-db:5432` but Crunchy creates `secretdb-pg-primary:5432`.

**Solution:** Create service alias pointing to Crunchy primary.

```bash
# Create service
kubectl create service clusterip secret-db --tcp=5432:5432 -n default

# Point to secretdb-pg primary
kubectl patch service secret-db -n default -p '{
  "spec": {
    "selector": {
      "postgres-operator.crunchydata.com/cluster": "secretdb-pg",
      "postgres-operator.crunchydata.com/role": "master"
    }
  }
}'

# Verify
kubectl get endpoints secret-db -n default
```

**Expected:** Endpoint pointing to `secretdb-pg-primary` pod IP.

### Fix 3: Keycloak Database Owner Permissions

**Problem:** Keycloak can't create Liquibase lock tables due to schema permissions.

**Solution:**
```bash
kubectl exec keycloak-pg-aws-4gv9-0 -n default -c database -- \
  psql -U postgres -c "ALTER DATABASE keycloak OWNER TO keycloak;"

kubectl exec keycloak-pg-aws-4gv9-0 -n default -c database -- \
  psql -U postgres -d keycloak -c "GRANT ALL ON SCHEMA public TO keycloak;"

kubectl exec keycloak-pg-aws-4gv9-0 -n default -c database -- \
  psql -U postgres -d keycloak -c "ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO keycloak;"
```

---

## Service Deployment Details

### 1. etcd

**File:** `k8s/remodl-cluster/etcd/etcd-with-pvc.yaml`

**Configuration:**
- Storage: 10Gi EBS CSI (ebs-csi-default-sc)
- Node: CPU worker (inferx-cpu-worker-1)
- Service: ClusterIP on port 2379

**Deploy:**
```bash
kubectl apply -f k8s/remodl-cluster/etcd/etcd-with-pvc.yaml
```

**Verify:**
```bash
kubectl exec etcd-<pod> -- etcdctl endpoint health
# Expected: 127.0.0.1:2379 is healthy
```

---

### 2. Keycloak

**File:** `k8s/remodl-cluster/keycloak_with_header.yaml`

**Configuration:**
- Image: quay.io/keycloak/keycloak:26.0.7
- Database: keycloak-pg-primary:5432
- Password: KeycloakUser12345
- Service: NodePort 31260
- Path: /authn

**Environment Variables:**
```yaml
- name: KC_DB_URL
  value: jdbc:postgresql://keycloak-pg-primary:5432/keycloak
- name: KC_DB_USERNAME
  value: keycloak
- name: KC_DB_PASSWORD
  value: "KeycloakUser12345"
- name: KC_HTTP_RELATIVE_PATH
  value: /authn
```

**Deploy:**
```bash
kubectl apply -f k8s/remodl-cluster/keycloak_with_header.yaml
```

**Verify:**
```bash
kubectl logs -l app=keycloak | grep "Keycloak.*started"
curl http://<NODE_IP>:31260/authn
```

---

### 3. statesvc

**File:** `k8s/remodl-cluster/statesvc/statesvc.yaml`

**Configuration:**
- Image: inferx/inferx_platform:v0.1.5.beta17
- Database: auditdb-pg-primary:5432
- Node: CPU worker
- Service: NodePort 1237

**Critical Environment Variables:**
```yaml
- name: RUN_SERVICE
  value: "StateSvc"
- name: AUDITDB_ADDR
  value: "postgresql://audituser:AuditUser12345@auditdb-pg-primary:5432/auditdb"
- name: STATESVC_PORT
  value: "1237"
```

**Note:** `AUDITDB_ADDR` environment variable **overrides** the embedded config in `/opt/inferx/config/node.json`.

**Deploy:**
```bash
kubectl apply -f k8s/remodl-cluster/statesvc/statesvc.yaml
```

**Verify:**
```bash
# Check logs
tail -50 /opt/inferx/log/onenode.log | grep StateSvc

# Should NOT see: "failed to lookup address" or "password authentication failed"
```

---

### 4. Gateway

**File:** `k8s/remodl-cluster/gateway/gateway.yaml`

**Configuration:**
- Image: inferx/inferx_platform:v0.1.5.beta17
- Databases: auditdb-pg-primary, secret-db (alias)
- Node: CPU worker
- Service: NodePort 31501 (port 4000)

**Critical Environment Variables:**
```yaml
- name: RUN_SERVICE
  value: "Gateway"
- name: AUDITDB_ADDR
  value: "postgresql://audituser:AuditUser12345@auditdb-pg-primary:5432/auditdb"
- name: STATESVC_ADDR
  value: "http://statesvc:1237"
- name: ETCD_ADDRS
  value: "http://etcd:2379"
```

**⚠️ Important:** Gateway `SECRETDB_ADDR` env var does **NOT** work. Gateway reads secretdb connection from embedded config. Must use service alias `secret-db` (see Fix 2 above).

**Liveness Probe:**
```yaml
livenessProbe:
  httpGet:
    path: /
    port: 4000
  initialDelaySeconds: 10
  periodSeconds: 10
  failureThreshold: 3
```

**Deploy:**
```bash
# Ensure secret-db service exists first!
kubectl apply -f k8s/remodl-cluster/gateway/gateway.yaml
```

**Verify:**
```bash
curl http://<NODE_IP>:31501/
# Should return gateway response
```

---

### 5. Scheduler

**File:** `k8s/remodl-cluster/scheduler_with_remodl_node_selector.yaml`

**Configuration:**
- Image: inferx/inferx_platform:v0.1.5.beta17
- Node: GPU worker (gpu-workerx2)
- Service: NodePort 31502

**Environment Variables:**
```yaml
- name: RUN_SERVICE
  value: "Scheduler"
- name: STATESVC_ADDR
  value: "http://statesvc:1237"
- name: ETCD_ADDRS
  value: "http://etcd:2379"
- name: SCHEDULER_PORT
  value: "1238"
```

**Node Selector:**
```yaml
nodeSelector:
  inferx-gpu-worker: "true"
tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
```

**Deploy:**
```bash
kubectl apply -f k8s/remodl-cluster/scheduler_with_remodl_node_selector.yaml
```

**Verify:**
```bash
# Check logs for lease registration
tail -50 /opt/inferx/log/onenode.log | grep Scheduler

# Should see: "scheduler get leader SchedulerInfo"
# Should NOT see: "LeaseKeepalive expire" (requires port 2379 open)
```

---

### 6. ixproxy

**File:** `k8s/remodl-cluster/ixproxy-test.yaml`

**Configuration:**
- Image: inferx/inferx_na:v0.1.5.beta17
- Type: DaemonSet (runs on all GPU nodes)
- Privileged: true
- GPU: Does NOT request GPU resource (nodeagent handles it)

**Environment Variables:**
```yaml
- name: RUN_SERVICE
  value: "IxProxy"
- name: STATESVC_ADDR
  value: "http://statesvc:1237"
- name: CACHE_MEMORY
  value: "10Gi"
- name: HF_HOME
  value: "/opt/inferx/cache/hub"
```

**Volume Mounts (Critical):**
```yaml
volumeMounts:
  - mountPath: /opt/inferx/cache
    name: opt-inferx-cache     # Longhorn RWX PVC
  - mountPath: /opt/inferx/snapshot
    name: opt-inferx-snapshot  # Longhorn RWX PVC
  - mountPath: /opt/inferx/log
    name: opt-inferx-log       # Host path
  - mountPath: /var/lib/docker
    name: dind
    # Points to /ephemeral/inferx/dind on host
```

**Node Selector:**
```yaml
nodeSelector:
  inferx-gpu-worker: "true"
tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
```

**Deploy:**
```bash
kubectl apply -f k8s/remodl-cluster/ixproxy-test.yaml
```

**Verify:**
```bash
kubectl logs -l app=ixproxy | grep "GPUResourceMap"
# Should show: total vRam, slot count, mallocable memory
```

---

### 7. nodeagent

**File:** `k8s/remodl-cluster/nodeagent.yaml`

**Configuration:**
- Image: inferx/inferx_na:v0.1.5.beta17
- Type: DaemonSet (runs on all GPU nodes)
- Privileged: true
- GPU: Requests nvidia.com/gpu: 1

**Environment Variables:**
```yaml
- name: RUN_SERVICE
  value: "NodeAgent"
- name: STATESVC_ADDR
  value: "http://statesvc:1237"
```

**GPU Resource Request:**
```yaml
resources:
  limits:
    nvidia.com/gpu: 1  # Required for CUDA access
```

**Node Selector:**
```yaml
nodeSelector:
  inferx-gpu-worker: "true"
tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
```

**Deploy:**
```bash
kubectl apply -f k8s/remodl-cluster/nodeagent.yaml
```

**Verify:**
```bash
kubectl logs -l app=nodeagent-file | grep "NodeAgent"
# Should see NodeAgent initialization messages
```

---

## Service Monitoring

### ServiceMonitor Configuration

**Files:**
- `k8s/gateway-servicemonitor.yaml`
- `k8s/scheduler-servicemonitor.yaml`

**Critical Settings:**
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: gateway
  namespace: cattle-monitoring-system  # Must match Prometheus namespace
  labels:
    release: rancher-monitoring         # Must match Prometheus release label
spec:
  selector:
    matchLabels:
      app: gateway
  namespaceSelector:
    matchNames:
      - default  # Where gateway Service runs
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
```

**RBAC:**
```yaml
subjects:
- kind: ServiceAccount
  name: rancher-monitoring-prometheus
  namespace: cattle-monitoring-system
```

**Deploy:**
```bash
kubectl apply -f k8s/gateway-servicemonitor.yaml
kubectl apply -f k8s/scheduler-servicemonitor.yaml
```

**Verify in Grafana:**
1. Open Grafana (via Rancher UI → Monitoring)
2. Explore → Prometheus
3. Query: `up{job="gateway"}` or `up{job="scheduler"}`
4. Should return `1` (up)

---

## Logging Configuration

### Alloy Log Shipping

Alloy (Grafana Alloy) ships logs from `/opt/inferx/log/*.log` to Loki.

**Log Files:**
- `onenode.log` - Combined logs from all services
- `inferx.log` - InferX-specific logs
- `panic.log` - Panic/crash logs
- `raw.log` - Raw logs

**Alloy Configuration:**
```yaml
# Mounted volumes on Alloy daemonset
extraVolumes:
  - name: inferx-logs
    hostPath:
      path: /opt/inferx/log
      type: DirectoryOrCreate

extraVolumeMounts:
  - name: inferx-logs
    mountPath: /opt/inferx/log
    readOnly: true
```

**View Logs in Grafana:**
1. Open Grafana → Explore
2. Select **Loki** data source
3. Query: `{job="inferx"}` - All InferX logs
4. Query: `{filename="onenode.log"}` - Specific log file
5. Query: `{job="inferx"} |= "ERROR"` - Errors only

---

## Environment Variable Overrides

InferX services read configuration from embedded `/opt/inferx/config/node.json` but **some** fields can be overridden via environment variables:

| Service | Env Var | Works? | Notes |
|---------|---------|--------|-------|
| statesvc | `AUDITDB_ADDR` | ✅ Yes | Overrides auditdb connection |
| gateway | `AUDITDB_ADDR` | ✅ Yes | Overrides auditdb connection |
| gateway | `SECRETDB_ADDR` | ❌ No | Ignored - use service alias instead |
| gateway | `STATESVC_ADDR` | ✅ Yes | Overrides statesvc endpoint |
| gateway | `ETCD_ADDRS` | ✅ Yes | Overrides etcd endpoints |
| scheduler | `STATESVC_ADDR` | ✅ Yes | Overrides statesvc endpoint |
| scheduler | `ETCD_ADDRS` | ✅ Yes | Overrides etcd endpoints |

**Recommendation:** For connections that can't be overridden, use service aliases or mount custom `node.json` ConfigMap.

---

## Common Deployment Issues

### Issue 1: statesvc CrashLoopBackOff - "password authentication failed"

**Cause:** Special characters in Crunchy password not URL-encoded properly.

**Fix:** Change password to simple alphanumeric (see Fix 1).

**Verify:**
```bash
tail -50 /opt/inferx/log/onenode.log | grep "StateSvc"
# Should NOT see: "password authentication failed"
```

---

### Issue 2: gateway CrashLoopBackOff - "failed to lookup address"

**Error:**
```
GetTokenCache error SqlxError(Io(Custom { kind: Uncategorized, error: "failed to lookup address information: Name or service not known" }))
Panic occurred: auth_layer.rs line 53
```

**Cause:** Gateway can't resolve `secret-db:5432` service.

**Fix:** Create service alias (see Fix 2).

**Verify:**
```bash
kubectl get svc secret-db -n default
kubectl get endpoints secret-db -n default
# Should point to secretdb-pg-primary pod IP
```

---

### Issue 3: scheduler "LeaseKeepalive expire ... ttl 0"

**Cause:** Scheduler (on gpu-workerx2) can't reach etcd (on inferx-cpu-worker-1) due to missing security group rule.

**Fix:** Open port 2379 in AWS security group.

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0afb58a314c2efb92 \
  --protocol tcp --port 2379 --cidr 0.0.0.0/0
```

**Verify:**
```bash
kubectl exec scheduler-<pod> -- wget -qO- http://etcd:2379/health
# Expected: {"health":"true","reason":""}
```

---

### Issue 4: ixproxy/nodeagent "Insufficient nvidia.com/gpu"

**Cause:** GPU operator not installed or GPU resources not detected.

**Fix:** Install GPU operator and label GPU node (see gpu-operator-deployment-guide.md).

**Verify:**
```bash
kubectl get node gpu-workerx2 -o jsonpath='{.status.allocatable.nvidia\.com/gpu}'
# Expected: 1
```

---

### Issue 5: Keycloak "permission denied for schema public"

**Cause:** keycloak user not database owner.

**Fix:** See Fix 3.

---

## Verification Checklist

After deployment, verify all services:

```bash
# Check all InferX pods
kubectl get pods -n default | grep -E "etcd|keycloak|statesvc|gateway|scheduler|ixproxy|nodeagent"

# All should be Running with 0 or minimal restarts
```

**Expected Status:**
- ✅ etcd-*: 1/1 Running
- ✅ keycloak-*: 1/1 Running
- ✅ statesvc-*: 1/1 Running
- ✅ gateway-*: 1/1 Running
- ✅ scheduler-*: 1/1 Running
- ✅ ixproxy-*: 1/1 Running
- ✅ nodeagent-*: 1/1 Running

**Check logs for errors:**
```bash
# Combined logs on CPU worker
ssh ubuntu@<CPU_WORKER_IP> 'tail -100 /opt/inferx/log/onenode.log | grep ERROR'

# Combined logs on GPU worker
ssh ubuntu@<GPU_WORKER_IP> 'tail -100 /opt/inferx/log/onenode.log | grep ERROR'
```

**Check ServiceMonitors:**
```bash
kubectl get servicemonitor -n cattle-monitoring-system

# Should show: gateway, scheduler
```

**Check in Prometheus:**
```
up{job="gateway"}
up{job="scheduler"}
# Both should return 1
```

---

## Service Dependencies

```
etcd (independent)
  ↓
statesvc → auditdb-pg
  ↓
scheduler → statesvc, etcd
  ↓
gateway → statesvc, etcd, auditdb-pg, secret-db, keycloak
  ↓
ixproxy → statesvc
nodeagent → statesvc
```

**Deploy in this order to satisfy dependencies.**

---

## Configuration Files Summary

| Service | File Path | Node | Database |
|---------|-----------|------|----------|
| etcd | k8s/remodl-cluster/etcd/etcd-with-pvc.yaml | CPU | None |
| keycloak | k8s/remodl-cluster/keycloak_with_header.yaml | CPU | keycloak-pg |
| statesvc | k8s/remodl-cluster/statesvc/statesvc.yaml | CPU | auditdb-pg |
| gateway | k8s/remodl-cluster/gateway/gateway.yaml | CPU | auditdb-pg, secretdb-pg |
| scheduler | k8s/remodl-cluster/scheduler_with_remodl_node_selector.yaml | GPU | None |
| ixproxy | k8s/remodl-cluster/ixproxy-test.yaml | GPU | None |
| nodeagent | k8s/remodl-cluster/nodeagent.yaml | GPU | None |

---

## Related Documentation

- GPU Operator: `gpu-operator-deployment-guide.md`
- PostgreSQL: `crunchy-postgresql-deployment-guide.md`
- K3s Networking: `K3S-hybrid-cloud-setup-guide.md`
- Architecture: `hybrid-cloud-architecture.md`

---

## Quick Reference

**All services status:**
```bash
kubectl get pods -n default -o wide | grep -E "etcd|keycloak|statesvc|gateway|scheduler|ixproxy|nodeagent"
```

**Combined logs:**
```bash
# CPU worker
ssh ubuntu@100.115.6.104 'tail -f /opt/inferx/log/onenode.log'

# GPU worker
ssh ubuntu@100.106.125.92 'tail -f /opt/inferx/log/onenode.log'
```

**Service endpoints:**
- Gateway: http://<NODE_IP>:31501
- Keycloak: http://<NODE_IP>:31260/authn
- Prometheus: Via Rancher UI → Monitoring
- Grafana: Via Rancher UI → Monitoring
