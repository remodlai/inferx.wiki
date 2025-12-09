# Docker ulimit Configuration for InferX

**Date:** 2025-12-08
**Issue:** Docker containers defaulting to 1024 file descriptor limit
**Impact:** statesvc and other services crash with "Too many open files"
**Solution:** Configure Docker daemon default ulimits

---

## Problem

**Symptoms:**
- Cannot create/delete models, namespaces, or tenants in InferX dashboard
- statesvc crashes with error: `Error { kind: Io(Os { code: 24, kind: Uncategorized, message: "Too many open files" })`
- Services appear Running but don't respond to requests
- Control plane operations fail silently

**Root Cause:**
Docker containers inherit system ulimits, which default to 1024 open files. InferX services (especially statesvc) require 1M file descriptors for:
- Database connections (PostgreSQL, etcd)
- gRPC connections from multiple clients
- File logging and state management
- Snapshot/cache operations

---

## Diagnosis

### Check Container Limits

```bash
# From within pod
kubectl exec <pod-name> -- sh -c 'ulimit -n'
# Should show: 1048576
# If shows 1024: Docker ulimits not configured

# Check actual process limits
kubectl exec <pod-name> -- cat /proc/1/limits | grep "open files"
```

### Check Host Limits

```bash
# SSH to node
ssh ubuntu@<node-ip>

# Check current session ulimit (may differ from container)
ulimit -n

# Check system limits configuration
grep nofile /etc/security/limits.conf
cat /etc/sysctl.conf | grep fs.file-max
```

### Check Docker Configuration

```bash
# Check if Docker daemon.json exists
cat /etc/docker/daemon.json

# If missing or doesn't have default-ulimits:
# Docker will use system defaults (1024)
```

---

## Solution

### Configure Docker Default ulimits

**On ALL nodes running InferX services:**
- inferx-cpu-worker-1 (gateway, statesvc, etcd, databases)
- gpu-workerx2 (scheduler, ixproxy, nodeagent)
- Any additional worker nodes

**Steps:**

1. **Create /etc/docker/daemon.json** with ulimit configuration:

```bash
cat <<'EOF' | sudo tee /etc/docker/daemon.json
{
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 1048576,
      "Soft": 1048576
    }
  }
}
EOF
```

2. **Restart Docker** to apply configuration:

```bash
sudo systemctl restart docker
```

**WARNING:** Restarting Docker will restart all running containers on the node.

3. **Verify configuration applied:**

```bash
# Check Docker info
sudo docker info | grep -A 5 "Default Runtime"

# Check running container limits
docker ps --format '{{.Names}}' | head -1 | xargs -I {} docker exec {} sh -c 'ulimit -n'
# Should show: 1048576
```

4. **Wait for pods to restart** (Kubernetes will automatically restart them):

```bash
kubectl get pods -n default -w
# Wait for all pods to show Running status
```

5. **Verify InferX services have correct limits:**

```bash
# Check statesvc
kubectl exec deployment/statesvc -- sh -c 'ulimit -n'
# Should show: 1048576

# Check gateway
kubectl exec deployment/gateway -- sh -c 'ulimit -n'
# Should show: 1048576

# Check nodeagent (DaemonSet)
kubectl exec daemonset/nodeagent-file -- sh -c 'ulimit -n'
# Should show: 1048576
```

---

## Applied Configuration

**Date Applied:** 2025-12-08
**Nodes Configured:**
- ✅ inferx-cpu-worker-1 (100.115.6.104 / 3.216.23.173)
- ✅ gpu-workerx2 (100.106.125.92 / 185.216.21.197)

**Verification:**
```bash
# CPU Worker
ssh ubuntu@100.115.6.104 'cat /etc/docker/daemon.json'
# GPU Worker
ssh ubuntu@100.106.125.92 'cat /etc/docker/daemon.json'
```

Both should show:
```json
{
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 1048576,
      "Soft": 1048576
    }
  }
}
```

---

## Why This Was Needed

**System limits (/etc/security/limits.conf) don't apply to containers:**
- System configured with 655,360 file descriptor limit
- Docker containers don't inherit these limits
- Docker uses hardcoded defaults (1024 soft, 524288 hard)
- InferX services need 1M for production workloads

**File Descriptor Usage in InferX:**
- statesvc: ~1000 connections/files during normal operation
- Can spike to 10,000+ during heavy workload (model deployments, snapshot operations)
- The 1024 limit was hit within hours of operation
- 1M provides safety margin for production

---

## Persistence

**Configuration persists across reboots:**
- `/etc/docker/daemon.json` is permanent
- Docker reads config on startup
- All new containers get 1M ulimit automatically

**Do NOT need to:**
- ❌ Manually set ulimits in pod specs
- ❌ Add securityContext to every deployment
- ❌ Restart pods after node reboot (gets correct limits automatically)

---

## Other Nodes

**If adding new nodes to cluster:**

```bash
# SSH to new node
ssh ubuntu@<new-node-ip>

# Apply same Docker daemon config
cat <<'EOF' | sudo tee /etc/docker/daemon.json
{
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 1048576,
      "Soft": 1048576
    }
  }
}
EOF

# Restart Docker
sudo systemctl restart docker

# Verify
docker run --rm alpine sh -c 'ulimit -n'
# Should show: 1048576
```

---

## Troubleshooting

### Container still shows 1024

**Check Docker version:**
```bash
docker --version
# Must be 20.10+ for default-ulimits support
```

**Check daemon.json syntax:**
```bash
sudo docker info | grep -i ulimit
# Should show: nofile: 1048576
```

**If Docker info doesn't show ulimits:**
- Check daemon.json for JSON syntax errors
- Restart Docker again
- Check Docker logs: `sudo journalctl -u docker -n 100`

### statesvc still crashing

**If ulimits are correct but still crashing:**
- Check actual error in logs (may be different issue)
- Check database connectivity
- Check etcd connectivity
- See: `/Users/brianbagdasarian/projects/dev-notes/docs/inferx/STATESVC-FILE-DESCRIPTOR-LEAK-2025-12-08.md`

---

## Related Documentation

- InferX Service Deployment: `/Users/brianbagdasarian/projects/dev-notes/docs/inferx/inferx-service-deployment-guide.md`
- statesvc FD Leak Bug: `/Users/brianbagdasarian/projects/dev-notes/docs/inferx/STATESVC-FILE-DESCRIPTOR-LEAK-2025-12-08.md`
- Hybrid Cloud Setup: `/Users/brianbagdasarian/projects/inferx.wiki/K3S-hybrid-cloud-setup-guide.md`

---

## Date Applied

**2025-12-08T17:00:00Z**
- Applied to inferx-cpu-worker-1
- Applied to gpu-workerx2
- Verified all InferX services working with 1M ulimit
