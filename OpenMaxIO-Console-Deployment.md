# OpenMaxIO Console - Restoring MinIO Admin Functionality

**Last Updated:** 2025-11-24
**Status:** Deployed
**Difficulty:** Intermediate
**Prerequisites:** [MinIO Multi-Cloud Storage](Advanced-Multi-Cloud-Model-Storage-with-MinIO.md)

---

## The Problem: Missing Admin Features in Modern MinIO

Recent versions of MinIO removed significant administrative functionality from the built-in web console. Features that operations teams depend on for bucket lifecycle management, user administration, and advanced configuration disappeared in the push toward enterprise-only features. Organizations running self-hosted MinIO found themselves unable to perform routine administrative tasks through the UI, forcing reliance on command-line tools or rolling back to older MinIO versions with known security vulnerabilities.

OpenMaxIO Object Browser emerged as a community response to this problem. The project forked MinIO's console codebase before the feature removals and continues to maintain the full administrative feature set. This provides a path forward for organizations that need comprehensive admin capabilities without vendor lock-in to enterprise MinIO licenses.

## Why Deploy OpenMaxIO Alongside MinIO

OpenMaxIO is not a replacement for MinIO itself. It functions as an alternative administrative console that connects to standard MinIO S3 API endpoints. Your MinIO tenants continue to serve object storage operations while OpenMaxIO provides enhanced management capabilities through its web interface.

This separation of concerns provides flexibility. You can deploy OpenMaxIO temporarily to perform specific administrative tasks, remove it when not needed, or run it continuously for teams that prefer web-based administration over CLI tools. The console consumes minimal resources (approximately 100-200MB RAM, negligible CPU) and adds no latency to S3 API operations.

## Building OpenMaxIO from Source

OpenMaxIO requires compilation from source to create container images. The project provides both a React-based frontend and a Go backend that serves the compiled assets and proxies requests to MinIO.

### Prerequisites

The build process requires Node.js (version specified in `.nvmrc`), Go 1.21 or later, yarn package manager, and Docker with buildx support for multi-architecture builds.

### Build Process

Clone the OpenMaxIO repository and navigate to the project directory:

```bash
git clone https://github.com/OpenMaxIO/openmaxio-object-browser
cd openmaxio-object-browser
```

Build the Go backend binary. The binary must be cross-compiled for Linux since container images run on Linux regardless of your development machine's OS:

```bash
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -trimpath \
  --tags=kqueue \
  --ldflags "-s -w" \
  -o console-linux-amd64 \
  ./cmd/console
```

The critical flags here ensure a statically-linked Linux binary. `GOOS=linux GOARCH=amd64` targets 64-bit Linux, `CGO_ENABLED=0` eliminates C library dependencies, and `-ldflags "-s -w"` strips debugging symbols to reduce binary size.

Verify the binary was built correctly:

```bash
file console-linux-amd64
# Should output: console-linux-amd64: ELF 64-bit LSB executable, x86-64
```

If the output shows "Mach-O" or "PE32", you built for the wrong platform. Ensure the `GOOS=linux` environment variable is set.

Copy the Linux binary to the location expected by the Dockerfile:

```bash
cp console-linux-amd64 console-amd64
```

### Creating the Container Image

Build the Docker image using buildx for multi-architecture support:

```bash
docker buildx build \
  --platform linux/amd64 \
  -t remodlai/openmaxio-console:v1.7.6-linux \
  -f Dockerfile.release \
  --build-arg TARGETARCH=amd64 \
  --output type=docker \
  .
```

The `Dockerfile.release` uses Google's distroless base image for minimal attack surface. The `--output type=docker` flag loads the image into your local Docker daemon rather than just building it.

### Publishing to Docker Hub

Push the image to Docker Hub for deployment:

```bash
docker push remodlai/openmaxio-console:v1.7.6-linux
```

For private registries like Harbor, adjust the image tag and push to your Harbor instance. The advantage of Docker Hub is avoiding consumption of your private registry storage quota for publicly-available code.

## Creating the Helm Chart

A Helm chart packages the OpenMaxIO deployment configuration for reusable installation across MinIO tenants. Create the chart structure:

```bash
mkdir -p helm/openmaxio-console/templates
```

### Chart Metadata (Chart.yaml)

```yaml
apiVersion: v2
name: openmaxio-console
description: OpenMaxIO Object Browser - Enhanced MinIO admin console
type: application
version: 1.7.6
appVersion: "1.7.6"
maintainers:
  - name: Remodl AI
    email: brian@remodl.ai
```

### Default Values (values.yaml)

```yaml
replicaCount: 1

image:
  repository: remodlai/openmaxio-console
  pullPolicy: IfNotPresent
  tag: "v1.7.6-linux"

service:
  type: ClusterIP
  port: 9090
  targetPort: 9090

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 128Mi

env:
  CONSOLE_MINIO_SERVER: "https://minio.minio-aws.svc.cluster.local"
  CONSOLE_PBKDF_PASSPHRASE: "changeme-secret-passphrase"
  CONSOLE_PBKDF_SALT: "changeme-secret-salt"
```

The `CONSOLE_MINIO_SERVER` environment variable points to the MinIO S3 API endpoint. The passphrase and salt provide encryption for console session storage and should be changed to secure random values in production.

### Deployment Template

The Helm chart templates directory requires standard Kubernetes manifests. Create `templates/deployment.yaml`, `templates/service.yaml`, `templates/serviceaccount.yaml`, and `templates/_helpers.tpl` following standard Helm chart patterns. These files are available in the example at `/Users/brianbagdasarian/projects/object-console/helm/openmaxio-console/`.

## Publishing the Helm Chart

Package the chart into a distributable archive:

```bash
helm package helm/openmaxio-console -d /tmp
# Creates: /tmp/openmaxio-console-1.7.6.tgz
```

Push the chart to Harbor's OCI registry:

```bash
helm push /tmp/openmaxio-console-1.7.6.tgz oci://harbor.tail972298.ts.net/inferx
```

This makes the chart available to any cluster with access to your Harbor instance at `oci://harbor.tail972298.ts.net/inferx/openmaxio-console`.

## Deploying OpenMaxIO Console

Since you're running dual MinIO tenants (AWS and Hyperstack), deploy two instances of OpenMaxIO console, one per tenant.

### Deploy for MinIO-AWS

```bash
helm install openmaxio-console-aws \
  oci://harbor.tail972298.ts.net/inferx/openmaxio-console \
  --version 1.7.6 \
  --namespace minio-aws \
  --set env.CONSOLE_MINIO_SERVER=https://minio.minio-aws.svc.cluster.local \
  --set env.CONSOLE_PBKDF_PASSPHRASE=inferx-aws-secret-passphrase \
  --set env.CONSOLE_PBKDF_SALT=inferx-aws-secret-salt \
  --set image.tag=v1.7.6-linux
```

### Deploy for MinIO-Hyperstack

```bash
helm install openmaxio-console-hyperstack \
  oci://harbor.tail972298.ts.net/inferx/openmaxio-console \
  --version 1.7.6 \
  --namespace minio-hyperstack \
  --set env.CONSOLE_MINIO_SERVER=https://minio.minio-hyperstack.svc.cluster.local \
  --set env.CONSOLE_PBKDF_PASSPHRASE=inferx-hyperstack-secret-passphrase \
  --set env.CONSOLE_PBKDF_SALT=inferx-hyperstack-secret-salt \
  --set image.tag=v1.7.6-linux
```

Verify both deployments are running:

```bash
kubectl --context inferx-cluster get pods -n minio-aws | grep openmaxio
kubectl --context inferx-cluster get pods -n minio-hyperstack | grep openmaxio
```

Expected output shows pods in Running state within 30-60 seconds.

## Accessing OpenMaxIO Console

OpenMaxIO consoles run as ClusterIP services, accessible only within the Kubernetes cluster. For administrative access, use Rancher's built-in service proxy rather than creating custom ingress routes or load balancers.

### Access Through Rancher UI

Navigate to Rancher at `https://infra-hub-307.remodl.ai`, select the InferX cluster, and go to Services. Filter by the appropriate namespace (`minio-aws` or `minio-hyperstack`) and click the service name (`openmaxio-console-aws` or `openmaxio-console-hyperstack`). Rancher automatically proxies your connection to the service.

### Direct URLs

For bookmark or programmatic access, use Rancher's service proxy URL pattern:

**OpenMaxIO-AWS Console:**
```
https://infra-hub-307.remodl.ai/k8s/clusters/c-2wzkh/api/v1/namespaces/minio-aws/services/http:openmaxio-console-aws:9090/proxy/
```

**OpenMaxIO-Hyperstack Console:**
```
https://infra-hub-307.remodl.ai/k8s/clusters/c-2wzkh/api/v1/namespaces/minio-hyperstack/services/http:openmaxio-console-hyperstack:9090/proxy/
```

### Login Credentials

OpenMaxIO authenticates against the MinIO server it connects to. Use your MinIO tenant credentials:

**For MinIO-AWS:**
- Username: `admin`
- Password: `InferX-MinIO-AWS-2025`

**For MinIO-Hyperstack:**
- Username: `admin`
- Password: `InferX-MinIO-Hyperstack-2025`

## What OpenMaxIO Provides

The OpenMaxIO console restores administrative capabilities removed from recent MinIO versions. Specific features include advanced bucket lifecycle policies with custom transition rules, detailed user and group management with inline policy editing, service account creation and credential management, bucket replication configuration for disaster recovery, and comprehensive logging and auditing interfaces.

These capabilities are particularly valuable when implementing the three-tier model storage architecture described in the MinIO multi-cloud guide. Creating lifecycle rules to tier logs from EBS to S3, configuring bucket replication between AWS and Hyperstack tenants, and managing service accounts for Temporal workflows all benefit from the OpenMaxIO interface.

## Customizing for Your Deployment

Since you're building OpenMaxIO from source, you have the opportunity to customize branding and functionality before creating container images. Common customizations include replacing the MinIO logo with your organization's branding, adjusting color schemes in the React components located in `web-app/src`, and adding custom dashboard widgets for organization-specific metrics.

After making source code modifications, rebuild both the frontend and backend:

```bash
# Rebuild frontend
cd web-app
yarn install
yarn build

# Rebuild backend with frontend embedded
cd ..
make console

# Cross-compile for Linux
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -trimpath \
  --tags=kqueue --ldflags "-s -w" -o console-linux-amd64 ./cmd/console
```

Then repeat the Docker build and push process with an updated version tag to distinguish your customized build from the standard version.

## Operational Considerations

OpenMaxIO console instances are stateless, storing no persistent data. All configuration lives in the connected MinIO servers. This means you can safely delete and redeploy console pods without losing settings or requiring backups.

The console does cache session data using the PBKDF passphrase and salt you configured. If these values change between deployments, users will need to re-authenticate. Keep these values consistent across upgrades or store them in Kubernetes secrets for centralized management.

Resource consumption remains minimal even under heavy usage. The console handles administrative operations which are infrequent compared to S3 API traffic, so CPU and memory usage typically stays well below requested values.

## Troubleshooting

### Console Pod Crashes with "exec format error"

This indicates the binary was built for the wrong architecture. Verify you used `GOOS=linux GOARCH=amd64` during compilation. Check the binary format with `file console-linux-amd64` before building the Docker image.

### Cannot Login to Console

Verify the console can reach the MinIO server by checking logs:

```bash
kubectl --context inferx-cluster logs -n minio-aws deployment/openmaxio-console-aws
```

Look for connection errors to the MinIO S3 API. If the MinIO server uses self-signed certificates, you may need to configure the console to skip TLS verification, though this is not recommended for production.

### Console Shows "Server Offline"

This typically indicates the `CONSOLE_MINIO_SERVER` environment variable points to an unreachable endpoint. Verify the MinIO service is accessible from the console pod:

```bash
kubectl --context inferx-cluster exec -n minio-aws deployment/openmaxio-console-aws -- \
  curl -k https://minio.minio-aws.svc.cluster.local/minio/health/live
```

If this returns a health check response, the MinIO server is reachable and the issue lies in console configuration.

## Summary

OpenMaxIO Object Browser restores administrative capabilities to MinIO deployments without requiring enterprise licenses or rolling back to older, vulnerable MinIO versions. By deploying OpenMaxIO as separate console pods that connect to existing MinIO tenants, you maintain full admin functionality while keeping MinIO servers on current, secure versions. Access through Rancher's service proxy eliminates the need for complex ingress configurations while providing secure, authenticated access to console interfaces.

For InferX deployments using dual-tenant MinIO architecture, this pattern enables complete administrative control over both AWS and Hyperstack storage tiers through familiar web interfaces.

---

## Quick Reference

**Build Commands:**
```bash
git clone https://github.com/OpenMaxIO/openmaxio-object-browser
cd openmaxio-object-browser
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 make console
cp console console-amd64
docker buildx build --platform linux/amd64 -t remodlai/openmaxio-console:v1.7.6-linux \
  -f Dockerfile.release --build-arg TARGETARCH=amd64 --output type=docker .
docker push remodlai/openmaxio-console:v1.7.6-linux
```

**Deploy Commands:**
```bash
helm push /tmp/openmaxio-console-1.7.6.tgz oci://harbor.tail972298.ts.net/inferx
helm install openmaxio-console-aws oci://harbor.tail972298.ts.net/inferx/openmaxio-console \
  --version 1.7.6 --namespace minio-aws --set image.tag=v1.7.6-linux \
  --set env.CONSOLE_MINIO_SERVER=https://minio.minio-aws.svc.cluster.local
```

**Access URLs (via Rancher):**
- AWS: `https://infra-hub-307.remodl.ai/k8s/clusters/c-2wzkh/api/v1/namespaces/minio-aws/services/http:openmaxio-console-aws:9090/proxy/`
- Hyperstack: `https://infra-hub-307.remodl.ai/k8s/clusters/c-2wzkh/api/v1/namespaces/minio-hyperstack/services/http:openmaxio-console-hyperstack:9090/proxy/`
