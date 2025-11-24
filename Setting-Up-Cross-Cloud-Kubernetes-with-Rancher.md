# Setting Up Cross-Cloud Kubernetes with Rancher

**Last Updated:** 2025-11-24
**Prerequisites:** [InferX Provider Requirements](InferX-Provider-Requirements-and-Multi-Cloud-Rationale.md)
**Difficulty:** Advanced

---

## The Cross-Cloud Management Challenge

Operating a Kubernetes cluster that spans AWS and Hyperstack introduces operational complexity that standard Kubernetes tooling cannot fully address. Different cloud providers expose distinct APIs for node provisioning, requiring separate automation for infrastructure management in each environment. Without a unified control plane, operators must manually switch kubectl contexts when working across clouds, making routine operations error-prone. Visualizing cluster state across multiple cloud providers becomes difficult when using only native Kubernetes tools.

Rancher solves these challenges by providing a unified management layer for multi-cloud Kubernetes operations. Running Rancher on the AWS platform cluster creates a central control point for managing the distributed InferX cluster, offering a single dashboard for node management, workload deployment, and cluster monitoring regardless of which cloud provider hosts each node.

## Architecture Design

The multi-cloud deployment separates concerns between two distinct Kubernetes clusters. The platform cluster runs entirely on AWS and hosts Rancher along with its web UI. This cluster serves as the management plane for all other Kubernetes infrastructure, providing unified dashboards, future automated node provisioning capabilities, and centralized visibility. The platform cluster also hosts supporting services including Grafana, Prometheus, and other observability tools.

The InferX cluster spans both AWS and Hyperstack, managed by Rancher but operating as a single logical Kubernetes cluster. AWS nodes within this cluster run the control plane and platform services, while Hyperstack GPU nodes run IxProxy, NodeAgent, and Scheduler components. Tailscale mesh networking connects nodes across both clouds, presenting them as a unified subnet to Kubernetes networking.

This separation ensures that management infrastructure remains stable on AWS's reliable infrastructure while GPU compute scales independently on cost-effective Hyperstack resources.

## Deploying the Platform Cluster

### Creating the Foundation on AWS

The platform cluster requires two AWS EC2 instances, typically t3.xlarge or larger depending on the scale of clusters being managed. Both instances must reside in the same VPC and subnet to simplify networking. Security groups must allow port 6443 for the Kubernetes API, ports 80 and 443 for the Rancher web interface, and UDP port 41641 for Tailscale connectivity.

Begin by installing K3S on the first node, which will serve as the cluster's initial control plane. SSH to the instance and run the K3S installation script with cluster initialization enabled. The `--cluster-init` flag configures this node as the founding member of a highly-available control plane. Disabling Traefik prevents conflicts if you plan to use alternative ingress controllers.

```bash
curl -sfL https://get.k3s.io | sh -s - server \
  --cluster-init \
  --disable=traefik
```

After the first node initializes successfully, retrieve its join token from `/var/lib/rancher/k3s/server/node-token`. On the second AWS instance, use this token to join the cluster as an additional server node, creating a two-node highly-available control plane.

```bash
# On second node
curl -sfL https://get.k3s.io | K3S_URL=https://<FIRST_NODE_IP>:6443 \
  K3S_TOKEN=<TOKEN> sh -s - server
```

### Installing Rancher

With the platform cluster operational, install Rancher using Helm. Begin by adding the Rancher stable Helm repository and creating the `cattle-system` namespace where Rancher components will run.

Rancher depends on cert-manager for TLS certificate management. Install cert-manager first and wait for its deployment to become available before proceeding. This ensures Rancher can properly generate and manage certificates during installation.

```bash
# Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# Wait for cert-manager to be ready
kubectl wait --for=condition=Available --timeout=300s \
  deployment/cert-manager -n cert-manager
```

Install Rancher via Helm, specifying a hostname for the UI, a bootstrap password for initial access, and replica count for high availability. The hostname should match your DNS configuration if you're exposing Rancher externally, or can be any value if you're accessing it through port forwarding.

```bash
helm install rancher rancher-stable/rancher \
  --namespace cattle-system \
  --set hostname=rancher.yourdomain.com \
  --set bootstrapPassword=admin \
  --set replicas=2
```

If you didn't set a bootstrap password during installation, retrieve the automatically generated password from the `bootstrap-secret` in the `cattle-system` namespace.

### Accessing Rancher

For initial access without configuring ingress or load balancers, use kubectl port forwarding to reach the Rancher service. Forward local port 8443 to the Rancher service's HTTPS port:

```bash
kubectl port-forward -n cattle-system svc/rancher 8443:443
```

Navigate to `https://localhost:8443` in your browser. Accept the self-signed certificate warning (expected for initial setup) and login using the bootstrap password. Rancher will prompt you to set a permanent admin password and configure the server URL on first login.

## Bootstrapping the InferX Cluster

### The Critical First Node Configuration

The first node in your InferX cluster must be configured with careful attention to Kubernetes role assignment. K3S requires at least one node with all three critical roles: etcd for distributed state storage, control-plane for the Kubernetes API server and controllers, and worker to actually run pods.

This requirement stems from K3S's initialization logic. When you create a cluster, K3S waits for a worker node to exist before fully completing startup procedures. If your first node is configured as control-plane-only without the worker role, the cluster enters an indefinite waiting state, appearing to hang during initialization.

The `--cluster-init` flag when creating the first server node automatically assigns all three roles, preventing this issue. Do not attempt to create a dedicated control-plane-only first node, even if you plan to add dedicated worker nodes later. The first node must be capable of running pods.

### Creating the First InferX Node

Provision a fresh EC2 instance on AWS, typically t3.xlarge or larger, which will serve as the InferX cluster's control plane. This node must have Tailscale installed and connected before initializing K3S, as the cluster will use Tailscale IP addresses for inter-node communication.

Install K3S with cluster initialization, specifying Tailscale as the network interface for Flannel (K3S's CNI) and using the node's Tailscale IP for the Kubernetes API endpoint. Disable Traefik to avoid conflicts with your chosen ingress solution.

```bash
curl -sfL https://get.k3s.io | sh -s - server \
  --cluster-init \
  --node-name inferx-control \
  --flannel-iface tailscale0 \
  --node-ip $(tailscale ip -4) \
  --disable=traefik
```

After installation completes, verify that the node has all three required roles:

```bash
kubectl get nodes
# The ROLES column should show: control-plane,etcd,master
```

### Adding CPU Worker Nodes

With the control plane operational, add dedicated CPU worker nodes on AWS to host platform services. These nodes join the cluster as agents (worker-only nodes) rather than servers, offloading workload execution from the control plane.

Retrieve the K3S join token from the control plane node and construct the K3S API URL using the control plane's Tailscale IP. On the new AWS instance, install Tailscale first and authenticate it to your network. Then create a K3S configuration file specifying the Tailscale interface, the node's Tailscale IP, and appropriate node labels for workload placement.

```bash
# Create K3S configuration
sudo mkdir -p /etc/rancher/k3s
cat << EOF | sudo tee /etc/rancher/k3s/config.yaml
node-ip: $(tailscale ip -4)
flannel-iface: tailscale0
node-name: inferx-cpu-worker-1
kubelet-arg:
  - "node-labels=cloud=aws"
EOF
```

Install K3S in agent mode, providing the control plane URL and join token. The node registers automatically and appears in the cluster within moments:

```bash
curl -sfL https://get.k3s.io | K3S_URL=$K3S_URL \
  K3S_TOKEN=$K3S_TOKEN \
  INSTALL_K3S_EXEC="--docker --with-node-id" sh -
```

Verify the cluster now shows two nodes: the control plane with three roles and the worker with no control plane responsibilities.

### Adding GPU Workers from Hyperstack

GPU worker nodes join the cluster following a similar pattern but require additional configuration for GPU detection and labeling. The detailed cloud-init configuration for automating GPU node provisioning is covered in the [Tailscale Networking article](Tailscale-Networking-for-Multi-Cloud-Clusters.md).

The high-level process involves provisioning a Hyperstack GPU virtual machine, using cloud-init to install Tailscale and authenticate it, detecting the GPU type and count for automatic labeling, creating K3S configuration with appropriate labels, and joining the cluster as an agent. After the node joins successfully and you verify GPU detection, manually add the `inferx-scheduler=true` label to exactly one GPU node to designate it as the InferX scheduler host.

## Importing the InferX Cluster into Rancher

### Generating the Import Manifest

With both the platform cluster (running Rancher) and the InferX cluster (running across AWS and Hyperstack) operational, connect them by importing the InferX cluster into Rancher's management interface.

In the Rancher UI, navigate to the cluster list and select "Import Existing" to begin the import process. Choose "Generic" as the cluster type, indicating a custom Kubernetes cluster not provisioned by Rancher. Enter a descriptive cluster name like `inferx-cluster` and generate the import command. Rancher provides a `kubectl apply` command containing a manifest URL unique to this import operation.

### Applying the Import Manifest

Switch your kubectl context to the InferX cluster. If you don't have the kubeconfig for the InferX cluster locally, retrieve it from the control plane node at `/etc/rancher/k3s/k3s.yaml`, replacing the `server:` URL with the control plane's Tailscale IP.

Apply the Rancher import manifest to the InferX cluster:

```bash
export KUBECONFIG=/path/to/inferx-cluster-kubeconfig
kubectl apply -f https://rancher.yourdomain.com/v3/import/xxxxx.yaml
```

The manifest deploys Rancher agents into the InferX cluster. These agents establish a connection back to the Rancher server running on the platform cluster, registering the InferX cluster and enabling management operations.

### Verifying Successful Import

Within a few minutes, the Rancher UI should show the InferX cluster with an "Active" status. Navigate into the cluster to verify that Rancher can see nodes, namespaces, and workloads. Test deploying a simple workload through the Rancher UI to confirm full management capabilities are operational.

## Future: Automated Node Provisioning

The current operational model requires manual VM provisioning through the Hyperstack dashboard followed by cloud-init-based cluster joining. This process works reliably but lacks the automation that Rancher provides for supported cloud providers like AWS.

Development of a Rancher node driver for Hyperstack will enable direct GPU node provisioning from the Rancher UI. This driver will allow you to define node templates specifying GPU type, instance size, and network configuration, then provision nodes directly through Rancher without touching the Hyperstack dashboard. Template-based provisioning will support automatic scaling policies that add or remove GPU nodes based on workload demand.

Until the Hyperstack node driver becomes available, use the cloud-init templates located in the `/Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/` directory for consistent GPU node configuration.

## Operational Patterns

### Node Lifecycle Management

Adding AWS nodes through Rancher leverages its native EC2 integration. Navigate to your cluster in the Rancher UI, select the Nodes tab, and click Add Node. Choose the AWS EC2 provider, configure instance type, region, and VPC settings, and Rancher provisions and registers the node automatically.

Adding Hyperstack nodes currently requires manual VM creation through the Hyperstack dashboard. Apply the cloud-init template during VM creation, and the node automatically installs Tailscale, joins the K3S cluster, and appears in Rancher within a few minutes.

Removing nodes gracefully requires first draining them to migrate pods to other nodes, then deleting the node from Kubernetes, and finally terminating the underlying cloud instance. From the command line, drain the node while ignoring DaemonSets and allowing emptyDir volume deletion:

```bash
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
kubectl delete node <node-name>
```

Then terminate the instance through your cloud provider's interface. Rancher's UI provides a streamlined workflow for AWS nodes where deletion can trigger automatic instance termination. For Hyperstack nodes, you must manually delete the VM after removing it from Kubernetes until the node driver becomes available.

## Troubleshooting Common Issues

### Cluster Import Hangs at "Waiting for Agent"

When importing the InferX cluster into Rancher, the process may hang indefinitely with a message indicating it's waiting for the agent to connect. This occurs when the Rancher agents deployed in the InferX cluster cannot establish network connectivity back to the Rancher server on the platform cluster.

Verify that Tailscale connectivity exists between both clusters by attempting to curl the Rancher server from an InferX cluster node. Check that the K3S API on the InferX control plane is accessible from the platform cluster. Ensure firewall rules allow port 6443 traffic from Rancher nodes to the InferX control plane.

### First Node Remains Stuck in "Not Ready" State

If your first node appears to reach Ready status but the cluster remains unusable with pods stuck in Pending state, you likely created a control-plane-only node without the worker role. K3S waits for a worker node to exist before fully initializing cluster functionality.

CoreDNS pods will typically remain unscheduled in this scenario, as they require a node with the worker role. The solution requires recreating the first node with the `--cluster-init` flag, which automatically includes the worker role alongside control-plane and etcd roles.

### SSH Access via Tailscale Fails

Tailscale enables SSH access across clouds without exposing public IP addresses, but this feature requires explicit enablement. If you cannot SSH to nodes using their Tailscale hostnames, verify that Tailscale SSH is enabled on each node:

```bash
sudo tailscale up --ssh
```

Alternatively, enable SSH for all devices through the Tailscale admin console under the SSH settings page. Also verify that your Tailscale ACL policies allow your user account to access nodes tagged as cluster infrastructure. The [Tailscale Networking article](Tailscale-Networking-for-Multi-Cloud-Clusters.md) covers ACL configuration in detail.

## Best Practices for Multi-Cloud Operations

Label nodes immediately after they join the cluster with metadata describing their cloud provider, GPU type, and intended workload classes. This labeling enables precise workload placement through node selectors and affinity rules. Keep the control plane lightweight by scheduling only essential cluster components on control plane nodes, moving all application workloads to dedicated worker nodes.

Organize namespaces using Rancher projects, which group related namespaces and simplify RBAC management across multiple teams or application environments. Monitor Tailscale network health actively, as it represents a single point of failure for cross-cloud connectivity. Document which services run on which nodes, maintaining an inventory that helps diagnose issues and plan capacity.

## Next Steps

Continue to [Tailscale Networking for Multi-Cloud Clusters](Tailscale-Networking-for-Multi-Cloud-Clusters.md) for detailed network configuration, ACL setup, and the cloud-init templates that automate GPU node provisioning.
