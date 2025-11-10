# InferX Platform Deployment (v0.1.5.beta10)

> This guide aligns with the current InferX codebase (version `v0.1.5.beta10`).  
> For the legacy `0.1.0` release, refer to [InferX-platform-0.1.0-deployment](https://github.com/inferx-net/inferx/wiki/InferX-platform-0.1.0-deployment).

## System requirements
- **OS**: Ubuntu 20.04 / 22.04 (Linux kernel ≥ 5.8)
- **CPU**: x86-64 with virtualization enabled in BIOS
- **GPU**: NVIDIA Ampere or newer with CUDA ≥ 12.5 and matching driver
- **Memory**: ≥ 64 GB RAM
- **Docker**: Engine ≥ 23.x with Compose V2
- **NVIDIA Container Toolkit**: Required for GPU passthrough

## 1. Prepare the host
1. Install the latest NVIDIA driver and NVIDIA container toolkit by following the [official instructions](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
2. Install Docker Engine and Compose if they are not already present.
3. Create the InferX runtime directories:
   ```bash
   sudo mkdir -p /opt/inferx/{bin,config,data,log,cache,snapshot,work,run,dind}
   sudo mkdir -p /opt/inferx/{sockets,sockets_host}
   ```
4. Configure the Docker daemon with the InferX runtime helper:
   ```bash
   sudo install -m 0644 doc/daemon.json /etc/docker/daemon.json
   sudo systemctl restart docker
   ```
   The `daemon.json` shipped in the repo registers `/opt/inferx/bin/inferx` as a custom runtime. Adjust the path if you relocate the runtime binaries.

## 2. Check out the code
```bash
git clone https://github.com/inferx-net/inferx.git
cd inferx
# Optional: pin to the released tag once it is published
git checkout v0.1.5.beta10
```
Ensure the `Makefile` reports `VERSION := v0.1.5.beta10`. This value drives both local image names and the Compose stack.

## 3. Install runtime binaries and configuration
Build and stage the host-side binaries and configuration:
```bash
# Build the scheduler/gateway binary and populate /opt/inferx/config
make svc

# Build the control CLI and copy it to /opt/inferx/bin
make ctl

# Seed logging configuration (optional shortcut)
make sql
```
These targets copy the following files into `/opt/inferx`:
- `target/debug/svc` → `/opt/inferx/bin/svc`
- `target/debug/ixctl` → `/opt/inferx/bin/ixctl`
- `nodeconfig/node*.json` and logging configs → `/opt/inferx/config`

Review `node*.json` to align `hostIpCidr`, GPU allocation, and TLS paths with your environment.

## 4. Build or pull container images
You can either **pull** the published images or **build** them locally.

### Option A — Pull
```bash
docker pull inferx/inferx_platform:v0.1.5.beta10
docker pull inferx/inferx_na:v0.1.5.beta10
docker pull inferx/inferx_dashboard:v0.1.5.beta10
docker pull inferx/inferx_postgres:v0.1.5.beta10
docker pull inferx/spdk-container:v0.1.5.beta10   # optional blob store support
```

### Option B — Build from source
```bash
make svcdeploy        # builds inferx/inferx_platform:v0.1.5.beta10
make db               # builds inferx/inferx_postgres:v0.1.5.beta10
make dash             # builds inferx/inferx_dashboard:v0.1.5.beta10
make runmodel         # builds vllm-openai-upgraded:v0.1.5.beta10
make spdk             # optional: builds inferx/spdk-container:v0.1.5.beta10
```

## 5. Start the platform with Docker Compose
`make run` renders the required `.env` file (including `Version=v0.1.5.beta10`) and launches the stack:
```bash
sudo make run
```

This brings up the following services (host-networked):
- `inferx_platform` – API gateway, scheduler, state service (`inferx/inferx_platform`)
- `inferx_na` and `inferx_proxy` – node agent and execution proxy (`inferx/inferx_na`)
- `inferx_dashboard` – web UI on `http://localhost:81`
- `db` / `secret_db` – PostgreSQL instances seeded with audit and secret schemas
- `keycloak` + `keycloak-postgres` – identity provider
- `etcd` – configuration store

Logs are emitted under `/opt/inferx/log`.

To stop the stack:
```bash
sudo make stop
```

## 6. Configure Keycloak
After the containers are healthy:
1. Browse to `http://localhost:1260/authn`.
2. Log in with the default admin credentials (`admin` / `admin`).
3. Import the updated realm configuration:
   ```text
   inferx-realm.json
   ```
   The file lives at the root of the repository. Follow the detailed steps in [keycloak-configuration](https://github.com/inferx-net/inferx/wiki/keycloak-configuration) if you need a guided walkthrough.

## 7. Verify the deployment
1. Navigate to `http://localhost:81` and sign in via Keycloak.
2. Call the gateway health probe:
   ```bash
   curl http://localhost:4000/healthz
   ```
3. Review the logs in `/opt/inferx/log` for any errors.

## 8. Next steps
- Deploy your own models: [Submit-User-model-to-InferX-platform](https://github.com/inferx-net/inferx/wiki/Submit-User-model-to-InferX-platform)
- Configure blob store snapshots: [InferX-Snapshot-and-restore-configuration](https://github.com/inferx-net/inferx/wiki/InferX-Snapshot-and-restore-configuration)
- Historical release guide (`0.1.0`): [InferX-platform-0.1.0-deployment](https://github.com/inferx-net/inferx/wiki/InferX-platform-0.1.0-deployment)

