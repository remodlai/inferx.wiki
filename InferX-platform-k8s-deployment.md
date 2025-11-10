# InferX Platform Kubernetes Deployment (v0.1.5.beta10)

> This guide aligns with the current InferX codebase (version `v0.1.5.beta10`).  
> For Docker Compose deployment, refer to [InferX-platform-v0.1.5-beta10-deployment](https://github.com/inferx-net/inferx/wiki/InferX-platform-v0.1.5-beta10-deployment).

## System Requirements
* **OS**: Linux Kernel > 5.8.0, tested on Ubuntu 20.04 and 22.04
* **Processor**: x86-64/amd64
* **Docker**: ≥ 17.09.0
* **KVM**: Bare metal or VM with nested virtualization enabled in BIOS (usually in Security tab)
* **Memory**: ≥ 64GB
* **CUDA**: ≥ 12.5
* **Kubernetes**: K8s or K3s cluster

## Container Images
The following container images are used:
  1. `inferx/inferx_dashboard:v0.1.5.beta10` – Web UI dashboard
  2. `inferx/inferx_platform:v0.1.5.beta10` – API gateway, scheduler, state service
  3. `inferx/inferx_na:v0.1.5.beta10` – Node agent for GPU resource management
  4. `inferx/inferx_postgres:v0.1.5.beta10` – PostgreSQL for audit logs and secrets
  5. `inferx/spdk-container:v0.1.5.beta10` – Optional blob store support (SPDK wrapper)
  6. `quay.io/keycloak/keycloak:latest` – Authentication provider
  7. `quay.io/coreos/etcd:v3.5.13` – Configuration store 
## Kubernetes Cluster Setup Steps
1. Label the the GPU node <NodeName>
```sh
kubectl label node <NodeName> inferx_storage=data --overwrite
kubectl label node <NodeName>-precision-7960-tower inferx_nodeType=inferx_file --overwrite
```
2. Clone the InferX repository:
```sh
git clone https://github.com/inferx-net/inferx.git
cd inferx
# Optional: pin to the released tag once it is published
git checkout v0.1.5.beta10
```
Ensure the `Makefile` reports `VERSION := v0.1.5.beta10`. This value drives both local image names and the Kubernetes manifests.

3. Build or pull container images (if building locally):
```sh
make svcdeploy        # builds inferx/inferx_platform:v0.1.5.beta10
make db               # builds inferx/inferx_postgres:v0.1.5.beta10
make dash             # builds inferx/inferx_dashboard:v0.1.5.beta10
make spdk             # optional: builds inferx/spdk-container:v0.1.5.beta10
# Note: inferx_na image is built separately - check Makefile for na-specific targets
```

4. Adjust nodeagent parameters: update the `k8s/nodeagent.yaml` 

   4.1. Update memory size: The model container resources will be allocated from the nodeagent pod. Please update the memory to a suitable size per node's memory:
   ```yaml
   resources:
     requests:
       cpu: "20"
       memory: "180Gi"              # Regular memory request (RAM)
     limits:
       cpu: "20"
       memory: "180Gi"              # Regular memory request (RAM)
       nvidia.com/gpu: 1
   ```

   4.2. Update cache size: The cache size is the memory size which caches models in CPU memory. It will take part of the memory size in 4.1. Please make sure it is less than 50% of memory size in 4.1:
   ```yaml
   - name: CACHE_MEMORY
     value: "90Gi"
   ```

5. Start the pods: in the inferx folder run 
```sh
make runkblob
```
This deploys the full stack including gateway, scheduler, state service, node agents, dashboard, databases, etcd, and Keycloak.

6. Verify the deployment:
   - Check the dashboard at `http://<nodeip>:31250/demo/`
   - Verify gateway health: `curl http://localhost:31501/healthz`

## Submit Models

1. Set up environment variables:
```sh
export INFX_GATEWAY_URL="http://localhost:31501" # the gateway service exposes 31501 as the node port 
export INFERX_APIKEY="87831cdb-d07a-4dc1-9de0-fb232c9bf286" # this is admin apikey, configured in the gateway yaml
```
2. Submit your first model:
```sh
cd inferx/config
/opt/inferx/bin/ixctl create public.json # create tenant
/opt/inferx/bin/ixctl create Qwen_namespace.json # create namespace
/opt/inferx/bin/ixctl create Qwen2.5-Coder-1.5B-Instruct.json # create first model
```




