# Centralized Logging with Loki/Alloy/Grafana

This guide covers setting up centralized log collection for InferX using Grafana Alloy, Loki, and Grafana.

---

## Overview

InferX components write logs to `/opt/inferx/log/` on each node. The logging stack collects these logs and makes them searchable:

- **Grafana Alloy** (DaemonSet): Collects logs from each node
- **Loki**: Log aggregation and storage
- **Grafana**: Visualization and querying

---

## Log Files

InferX services write to these log files:

| File | Description |
|------|-------------|
| `inferx.log` | Runtime log with component-specific entries |
| `onenode.log` | Centralized aggregated log |
| `panic.log` | Panic/crash logs |

---

## Log Format

```
ComponentName[LEVEL] [PID/TIMESTAMP] Message
```

Example:
```
Gateway[ERROR] [294944/2025-12-09 05:07:56.133] Connection failed...
Scheduler[INFO] [123456/2025-12-09 05:08:00.000] Processing request...
```

---

## Prerequisites

- Kubernetes cluster with Rancher Monitoring installed (includes Loki, Alloy, Grafana)
- InferX services deployed and writing logs to `/opt/inferx/log/`

---

## Configuration

### Step 1: Create Alloy ConfigMap

Apply this ConfigMap to configure log collection:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: alloy
  namespace: cattle-monitoring-system
data:
  config.alloy: |
    // Loki client configuration
    loki.write "inferx_logs" {
      endpoint {
        url = "http://loki-gateway.cattle-monitoring-system.svc.cluster.local/loki/api/v1/push"
      }
    }

    // Discover InferX log files
    local.file_match "inferx_logs" {
      path_targets = [{
        __path__ = "/opt/inferx/log/*.log",
      }]
    }

    // Tail the log files
    loki.source.file "inferx_logs" {
      targets    = local.file_match.inferx_logs.targets
      forward_to = [loki.process.inferx_logs.receiver]
    }

    // Process and label the logs
    loki.process "inferx_logs" {
      forward_to = [loki.write.inferx_logs.receiver]

      stage.static_labels {
        values = {
          job = "inferx",
          cluster = "inferx-production",
        }
      }

      // Add node hostname as label
      stage.static_labels {
        values = {
          node = env("HOSTNAME"),
        }
      }

      // Extract filename as a label
      stage.regex {
        expression = "^/opt/inferx/log/(?P<filename>.+\\.log)$"
        source     = "__path__"
      }

      stage.labels {
        values = {
          filename = "",
        }
      }

      // Extract component name from log line
      stage.regex {
        expression = "^\\s*(?P<component>[A-Za-z]+)\\[(?P<level>[A-Z]+)\\]"
      }

      stage.labels {
        values = {
          component = "",
          level = "",
        }
      }

      // Normalize component to lowercase
      stage.template {
        source   = "component"
        template = "{{ ToLower .Value }}"
      }

      stage.labels {
        values = {
          component = "",
        }
      }
    }
```

### Step 2: Add HostPath Volume to Alloy DaemonSet

Patch the Alloy DaemonSet to mount the log directory:

```bash
kubectl patch daemonset alloy -n cattle-monitoring-system --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/volumes/-",
    "value": {
      "name": "inferx-logs",
      "hostPath": {
        "path": "/opt/inferx/log",
        "type": "DirectoryOrCreate"
      }
    }
  },
  {
    "op": "add",
    "path": "/spec/template/spec/containers/0/volumeMounts/-",
    "value": {
      "name": "inferx-logs",
      "mountPath": "/opt/inferx/log",
      "readOnly": true
    }
  }
]'
```

### Step 3: Add GPU Node Toleration (if applicable)

If you have GPU nodes with taints, add tolerations:

```bash
kubectl patch daemonset alloy -n cattle-monitoring-system --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/tolerations",
    "value": [
      {
        "key": "nvidia.com/gpu",
        "operator": "Exists",
        "effect": "NoSchedule"
      }
    ]
  }
]'
```

### Step 4: Verify Deployment

```bash
# Check Alloy pods running on all nodes
kubectl get pods -n cattle-monitoring-system -l app.kubernetes.io/name=alloy -o wide

# Verify volume mount
kubectl exec -n cattle-monitoring-system <alloy-pod> -c alloy -- ls /opt/inferx/log/

# Check labels in Loki
kubectl exec -n cattle-monitoring-system loki-0 -c loki -- \
  wget -qO- 'http://localhost:3100/loki/api/v1/label/component/values'
```

---

## Labels Available

After configuration, these labels are available for filtering:

| Label | Description | Example Values |
|-------|-------------|----------------|
| `job` | Static job name | `inferx` |
| `cluster` | Cluster identifier | `inferx-production` |
| `node` | Node hostname | `gpu-worker`, `cpu-worker` |
| `filename` | Log file path | `/opt/inferx/log/inferx.log` |
| `component` | InferX component | `gateway`, `scheduler`, `nodeagent`, `ixproxy`, `statesvc` |
| `level` | Log level | `ERROR`, `INFO` |

---

## Querying Logs in Grafana

Access Grafana through Rancher UI → Monitoring → Grafana.

### Common Queries

```logql
# All InferX logs
{job="inferx"}

# All errors
{job="inferx", level="ERROR"}

# Gateway errors only
{job="inferx", component="gateway", level="ERROR"}

# Scheduler logs from specific node
{job="inferx", component="scheduler", node="gpu-worker"}

# Panic logs only
{job="inferx", filename=~".*panic.log"}

# Search for specific text
{job="inferx"} |= "connection refused"

# Regex search
{job="inferx"} |~ "timeout|failed|error"

# Count errors by component (metric query)
sum by (component) (count_over_time({job="inferx", level="ERROR"}[5m]))
```

---

## Troubleshooting

### No logs appearing

1. Check Alloy pods are running on all nodes
2. Verify the hostPath volume mount exists
3. Ensure Alloy can read the log files
4. Check Alloy logs for errors

### Missing logs from GPU nodes

Ensure the Alloy DaemonSet has tolerations for GPU taints:

```bash
kubectl get daemonset alloy -n cattle-monitoring-system \
  -o jsonpath='{.spec.template.spec.tolerations}' | jq .
```

### Component label not extracted

Verify log format matches the expected pattern:
```
ComponentName[LEVEL] [PID/TIMESTAMP] Message
```

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    InferX Cluster                        │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │   Node 1    │  │   Node 2    │  │   Node 3    │      │
│  │             │  │             │  │             │      │
│  │ /opt/inferx │  │ /opt/inferx │  │ /opt/inferx │      │
│  │   /log/     │  │   /log/     │  │   /log/     │      │
│  │             │  │             │  │             │      │
│  │ [Alloy Pod] │  │ [Alloy Pod] │  │ [Alloy Pod] │      │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘      │
│         │                │                │              │
│         └────────────────┼────────────────┘              │
│                          │                               │
│                          ▼                               │
│              ┌───────────────────────┐                   │
│              │    Loki Gateway       │                   │
│              └───────────┬───────────┘                   │
│                          │                               │
│                          ▼                               │
│              ┌───────────────────────┐                   │
│              │       Grafana         │                   │
│              └───────────────────────┘                   │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## Related Documentation

- [Docker ulimit Configuration](docker-ulimit-configuration.md)
- [InferX Service Deployment Guide](inferx-service-deployment-guide.md)
- [GPU Operator Deployment Guide](gpu-operator-deployment-guide.md)
