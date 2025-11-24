# Tailscale Networking for Multi-Cloud Kubernetes Clusters

**Last Updated:** 2025-11-24
**Prerequisites:** [Cross-Cloud Kubernetes with Rancher](Setting-Up-Cross-Cloud-Kubernetes-with-Rancher.md)
**Difficulty:** Intermediate

---

## Understanding the Cross-Cloud Networking Challenge

When you decide to deploy InferX across multiple cloud providers—AWS for platform services and Hyperstack for GPU resources—you immediately encounter a fundamental networking problem. Your Kubernetes nodes exist in completely isolated networks. AWS nodes live in their private VPC subnets with addresses like `172.31.x.x`, while Hyperstack nodes occupy their own private network space at `10.0.1.x`. These addresses are not routable between clouds, creating an impenetrable barrier to communication.

Traditional solutions all carry significant drawbacks. VPN tunnels using IPsec or WireGuard require complex per-provider configuration, manual IP management, and cloud-specific firewall rules that become increasingly difficult to maintain as you add or remove nodes. Cloud provider VPC peering only works between accounts on the same platform—AWS can peer with AWS, but cannot reach third-party providers like Hyperstack. Attempting direct connections over public IPs introduces security vulnerabilities and NAT traversal problems that plague production deployments.

Tailscale provides an elegant solution to this problem by creating a zero-trust mesh network that treats nodes across different clouds as if they share a local network. The system automatically handles NAT traversal, establishes encrypted peer-to-peer connections, and works seamlessly across any cloud provider. The free tier supports up to 100 devices, which is sufficient for most deployments. You gain built-in SSH access without managing additional keys, and Tailscale handles IP address assignment automatically.

The primary tradeoff is throughput. In our testing, Tailscale connections achieve approximately 1.29 Gbps for GPU-to-GPU transfers and up to 1.69 Gbps for direct connections, compared to 15.4 Gbps (with peaks at 16.3 Gbps) on Hyperstack's native VPC network. This represents a 10-12× speed difference. However, this limitation is manageable when you understand how to architect your system correctly: use Tailscale for cross-cloud management and control plane traffic, while leveraging native provider VPCs for high-bandwidth workloads like GPU-to-GPU data transfers.

---

## Setting Up Tailscale Infrastructure

Begin by creating a Tailscale account at [https://tailscale.com/](https://tailscale.com/). You can sign up using Google, GitHub, or email authentication. The free tier provides everything needed for most InferX deployments, supporting up to 100 devices.

Once your account is active, you need to generate an authentication key that allows nodes to join your tailnet automatically. Navigate to the Tailscale Admin Console, select Settings, then Keys. Click "Generate auth key" to create a new key. This step requires careful attention to the options presented. Enable the "Reusable" option—this is critical because it allows you to use the same key across all your nodes rather than generating individual keys for each machine. You can optionally check "Ephemeral" if you want nodes automatically removed from your tailnet after being offline for more than 30 minutes. Adding tags like `tag:gpu-worker` helps organize nodes by function.

The resulting key will look like `tskey-auth-xxxxx`. This key functions as the master credential for joining your tailnet, so protect it carefully. Anyone with access to this key can add devices to your network. The reusable nature of the key significantly simplifies automation through cloud-init scripts, and you can revoke the key from the admin console if it becomes compromised.

---

## Configuring K3S for Tailscale Networking

Kubernetes nodes must advertise their Tailscale IP addresses rather than cloud provider internal IPs for cross-cloud communication to function. Without proper configuration, nodes will advertise their cloud-local addresses—`172.31.x.x` on AWS or `10.0.1.x` on Hyperstack—which are completely unreachable from other clouds.

K3S requires two specific flags to use Tailscale correctly. First, retrieve your node's Tailscale IP:

```bash
tailscale ip -4
```

This command returns an address in the `100.x.x.x` range, which is globally routable across your tailnet. Configure K3S to use this address:

```bash
k3s server --node-ip $(tailscale ip -4) --flannel-iface tailscale0
```

The `--node-ip` flag tells K3S to advertise the Tailscale IP as the node's identity. The `--flannel-iface tailscale0` flag instructs Flannel CNI to bind to the Tailscale network interface, ensuring pod-to-pod traffic routes through the mesh network. These two flags transform your isolated cloud nodes into a unified cluster.

---

## Automating Node Configuration with Cloud-Init

Cloud-init scripts automate the entire Tailscale and K3S configuration process, allowing nodes to join your cluster without manual intervention. The workflow differs slightly between GPU worker nodes and CPU worker nodes due to GPU detection requirements.

For GPU worker nodes on Hyperstack, the cloud-init script performs several critical operations. First, it installs Tailscale using the official installation script:

```bash
curl -fsSL https://tailscale.com/install.sh | sudo sh
```

Next, it authenticates the node with your tailnet using the reusable key and enables SSH access:

```bash
sudo tailscale up --auth-key=tskey-auth-YOUR-KEY-HERE --ssh
```

The script then captures the Tailscale IP and stores it in the system environment:

```bash
echo "TAILSCALE_IP=$(tailscale ip -4)" | sudo tee -a /etc/environment
```

With the Tailscale IP available, the script generates the K3S configuration file. This step integrates GPU detection logic to automatically label nodes based on their hardware:

```bash
TAILSCALE_IP=$(tailscale ip -4)

sudo mkdir -p /etc/rancher/k3s
cat << EOF | sudo tee /etc/rancher/k3s/config.yaml
node-ip: ${TAILSCALE_IP}
flannel-iface: tailscale0
kubelet-arg:
  - "node-labels=inferx_nodeType=inferx_file"
  - "node-labels=inferx_storage=data"
  - "node-labels=cloud=hyperstack"
  - "node-labels=gpu.type=${GPU_TYPE}"
  - "node-labels=gpu.count=${GPU_COUNT}"
  - "node-labels=nvlink=${NVLINK}"
  - "register-with-taints=nvidia.com/gpu=true:NoSchedule"
EOF
```

Finally, the script joins the K3S cluster using the control plane's Tailscale IP:

```bash
NODE_NAME="inferx-gpu-worker-${RANDOM_ID}-${GPU_TYPE}-${GPU_COUNT}"

curl -sfL https://get.k3s.io | K3S_URL=https://100.65.227.120:6443 \
  K3S_TOKEN=YOUR-CLUSTER-TOKEN \
  INSTALL_K3S_EXEC="--docker --with-node-id" sh -
```

The `K3S_URL` references the control plane's Tailscale IP (`100.65.227.120`), ensuring the worker can reach it regardless of cloud boundaries. You'll need to retrieve your cluster token from the control plane node:

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

CPU worker nodes follow a simplified version of this process without GPU detection logic. After installing Tailscale and capturing the Tailscale IP, the script creates a basic K3S configuration:

```bash
TAILSCALE_IP=$(tailscale ip -4)
RANDOM_ID=$(cat /dev/urandom | tr -dc 'a-z0-9' | fold -w 3 | head -n 1)
NODE_NAME="inferx-cpu-worker-${RANDOM_ID}"

sudo mkdir -p /etc/rancher/k3s
cat << EOF | sudo tee /etc/rancher/k3s/config.yaml
node-ip: ${TAILSCALE_IP}
flannel-iface: tailscale0
node-name: ${NODE_NAME}
EOF
```

The node then joins the cluster with the same pattern:

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://100.65.227.120:6443 \
  K3S_TOKEN=YOUR-CLUSTER-TOKEN \
  INSTALL_K3S_EXEC="--docker --with-node-id --node-name=${NODE_NAME}" sh -
```

---

## Configuring SSH Access Control

By default, Tailscale SSH does not permit access between nodes or from your user account to tagged devices. This security-first approach requires explicit configuration of Access Control Lists (ACLs) to define who can access what.

Access the ACL configuration through the Tailscale Admin Console under Access Controls → SSH. The simplest configuration allows any member of your tailnet to SSH to any device using common user accounts:

```json
{
  "ssh": [
    {
      "action": "accept",
      "src": ["autogroup:member"],
      "dst": ["autogroup:self"],
      "users": ["autogroup:nonroot", "root", "ubuntu"]
    }
  ]
}
```

This ACL grants members access to all devices as the `ubuntu`, `root`, or any non-root user. The `ubuntu` user is particularly important because most cloud providers default to this username for SSH access rather than `root`. Without explicitly listing `ubuntu` in the users array, you'll find yourself unable to connect despite Tailscale showing the connection as active.

For production environments, a more sophisticated tagged approach provides better security and auditability:

```json
{
  "tagOwners": {
    "tag:gpu-worker": ["autogroup:admin"],
    "tag:platform-node": ["autogroup:admin"]
  },
  "ssh": [
    {
      "action": "accept",
      "src": [
        "autogroup:member",
        "user@example.com",
        "tag:platform-node"
      ],
      "dst": ["tag:gpu-worker"],
      "users": ["root", "ubuntu", "autogroup:nonroot"]
    },
    {
      "action": "accept",
      "src": ["autogroup:member"],
      "dst": ["tag:platform-node"],
      "users": ["root", "ubuntu", "autogroup:nonroot"]
    }
  ]
}
```

This configuration allows platform nodes to access GPU workers, but prevents GPU workers from accessing platform nodes—a sensible security boundary. Individual users can be granted access by email address, and the audit trail shows exactly who accessed which systems.

Once ACLs are configured, verify SSH access from your local machine:

```bash
ssh ubuntu@100.x.x.x
```

You can also use hostnames if DNS resolution is working:

```bash
ssh ubuntu@inferx-gpu-worker-a7k-h100-8
```

If SSH connections fail, first verify Tailscale SSH is enabled on the target node:

```bash
sudo tailscale up --ssh
```

Then check the Tailscale status to confirm all nodes are connected:

```bash
tailscale status
```

The output should show all nodes as "active; relay" or "active; direct" connections.

---

## Understanding Network Performance Characteristics

Testing conducted in November 2025 reveals the performance profile of Tailscale versus native cloud networking. Cross-cloud transfers between AWS and Hyperstack through Tailscale achieve speeds between 1.29 Gbps for GPU-to-GPU transfers and 1.69 Gbps for direct node connections. Latency typically ranges from 25-50ms, meaning a 10GB model file takes approximately 48 seconds to transfer.

By contrast, Hyperstack's native VPC network on the `10.0.1.x` subnet delivers 15.4 Gbps average throughput with peaks reaching 16.3 Gbps. Latency drops below 1ms, and the same 10GB transfer completes in roughly 6 seconds. This represents a 10-12× performance advantage for the native VPC.

These characteristics dictate the network architecture strategy. Use Tailscale for cross-cloud management tasks: running kubectl commands, accessing SSH sessions, collecting metrics for Prometheus, and querying logs through Grafana. The 1.29 Gbps throughput is perfectly adequate for these operations, which involve relatively small data volumes. One-time operations like staging models from AWS S3 to Hyperstack MinIO can tolerate the 48-second transfer time for a 10GB file.

Reserve Hyperstack VPC connectivity for performance-critical operations: GPU-to-GPU data sharing, loading models from MinIO during inference startup, high-bandwidth inference workloads, and accessing snapshot storage. The 6-second transfer time for 10GB makes a substantial difference when models must load quickly to serve inference requests.

For example, consider a model staging workflow. When initially deploying a model, a Temporal worker on AWS might retrieve it from S3 and push it to MinIO running on Hyperstack. This one-time operation uses the Tailscale network and takes 48 seconds for a 10GB model—acceptable for a setup task. However, when vLLM on a GPU node needs to load that model for inference, it should access MinIO over the Hyperstack VPC network, completing the same 10GB transfer in 6 seconds. This frequent operation benefits enormously from the native network performance.

---

## Verifying Cluster Networking

Once nodes join your cluster, verification ensures everything functions correctly. Start by testing basic Tailscale connectivity from the control plane:

```bash
ping 100.x.x.x
```

This ping should succeed immediately if Tailscale networking is working. View all devices on your tailnet:

```bash
tailscale status
```

The output shows connection types (direct or relay), last-seen timestamps, and hostnames for all nodes. Test SSH connectivity directly:

```bash
ssh ubuntu@100.x.x.x
```

The critical verification step involves checking that K3S uses Tailscale IPs rather than cloud-local addresses. Query the cluster for node details:

```bash
kubectl get nodes -o wide
```

Examine the INTERNAL-IP column carefully. If you see cloud-local addresses like `172.31.4.10` for AWS nodes or `10.0.1.35` for Hyperstack nodes, your configuration failed—these addresses are unreachable across clouds. The correct output shows Tailscale addresses:

```
NAME            INTERNAL-IP      ...
aws-control     100.65.227.120
hyperstack-gpu  100.82.199.10
```

These `100.x.x.x` addresses confirm that nodes advertise their Tailscale IPs, making them reachable from anywhere in your tailnet regardless of cloud provider.

For deeper verification, test pod-to-pod communication across clouds by deploying a test pod on an AWS node:

```bash
kubectl run test-aws --image=busybox -it --rm -- sh
```

From inside this pod, attempt to ping a pod running on a GPU node:

```bash
ping <gpu-pod-ip>
```

Success indicates that Flannel CNI correctly routes traffic through the Tailscale interface.

---

## Troubleshooting Common Issues

When nodes show cloud-local IPs instead of Tailscale addresses in the kubectl output, the K3S configuration is missing the required Tailscale settings. SSH to the affected node and edit the configuration:

```bash
sudo vi /etc/rancher/k3s/config.yaml
```

Add the missing configuration:

```yaml
node-ip: $(tailscale ip -4)
flannel-iface: tailscale0
```

Restart the K3S service to apply changes:

```bash
sudo systemctl restart k3s-agent
```

If the node is a control plane, restart the main K3S service instead:

```bash
sudo systemctl restart k3s
```

Tailscale SSH connection failures manifest as timeouts, connection refused errors, or unexpected password prompts. First, ensure SSH is enabled on the target node:

```bash
sudo tailscale up --ssh
```

If problems persist, review the ACLs in the Tailscale Admin Console under Access Controls → SSH. Verify that the `src` field includes your user or `autogroup:member`, that the `dst` field includes the target node or its tag, and that the `users` array includes `ubuntu`. Check node connectivity status:

```bash
tailscale status
```

All nodes should show "active" status with either "relay" or "direct" connection types.

Performance slower than expected warrants investigation into connection types. Check if nodes use DERP relay servers instead of direct peer-to-peer connections:

```bash
tailscale status
```

Look for "direct" versus "relay" in the connection type field. Direct connections achieve better performance through peer-to-peer routing, while relay connections route through Tailscale's coordination servers and introduce additional latency. If most connections show "relay" status, network firewalls may be preventing direct UDP connections. Verify that your cloud provider isn't applying bandwidth throttling and check for network congestion during peak usage periods.

---

## Security Best Practices

Never commit authentication keys to version control. The reusable auth key provides access to your entire tailnet, making it a critical secret. Use environment variables in CI/CD pipelines, store keys in cloud provider secret management services like AWS Secrets Manager, and rotate keys periodically. If a key becomes compromised, revoke it immediately through the Tailscale Admin Console under Settings → Keys → Revoke.

Organize nodes using tags for granular access control. Define tag ownership in your ACLs:

```json
{
  "tagOwners": {
    "tag:gpu-worker": ["autogroup:admin"],
    "tag:cpu-worker": ["autogroup:admin"],
    "tag:control-plane": ["autogroup:admin"]
  }
}
```

Apply tags when nodes authenticate with Tailscale:

```bash
sudo tailscale up \
  --auth-key=tskey-auth-xxx \
  --advertise-tags=tag:gpu-worker \
  --ssh
```

Tags enable sophisticated ACL rules—for example, allowing control plane nodes to access workers while preventing workers from accessing the control plane. They provide easy identification in the admin console and allow updating access rules without touching individual nodes.

Limit potential security breaches by using separate tailnets for production, staging, and development environments. Alternatively, segment access within a single tailnet using ACL rules:

```json
{
  "acls": [
    {
      "action": "accept",
      "src": ["tag:production"],
      "dst": ["tag:production:*"]
    }
  ]
}
```

This configuration ensures production nodes cannot reach staging infrastructure, containing any security incident to a single environment.

---

## Implementing Dual-Network Architecture

MinIO presents an interesting architectural challenge—it must be accessible from AWS nodes for management operations through Tailscale, while also serving high-bandwidth model loading requests from GPU nodes over the Hyperstack VPC. Kubernetes services provide the mechanism to support both access patterns.

Create two services for MinIO. The standard ClusterIP service provides access through Kubernetes DNS:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: minio
  namespace: minio-hyperstack
spec:
  type: ClusterIP
  ports:
  - port: 443
    targetPort: 9000
  selector:
    app: minio-hyperstack
```

A headless service allows direct pod access, bypassing the cluster proxy layer:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: minio-hyperstack-hl
spec:
  type: ClusterIP
  clusterIP: None
  ports:
  - port: 9000
  selector:
    app: minio-hyperstack
```

AWS nodes access MinIO through the standard Kubernetes service DNS, which routes through Tailscale:

```bash
curl https://minio.minio-hyperstack.svc.cluster.local
```

GPU nodes on Hyperstack bypass this routing by accessing the pod directly via its VPC IP address:

```bash
curl http://10.0.1.35:9000
```

Alternatively, they can use the headless service, which resolves directly to the pod IP:

```bash
curl http://minio-hyperstack-hl.minio-hyperstack.svc.cluster.local:9000
```

This architecture automatically selects the optimal network path based on the requesting node's location, maximizing performance where it matters while maintaining cross-cloud accessibility.

---

## Monitoring Network Health

The Tailscale Admin Console provides real-time visibility into network status. Monitor connection types to ensure nodes maintain direct connections rather than relying on relay servers. Track data transfer rates to identify performance issues. Watch for nodes going offline unexpectedly, and pay attention to certificate expiration warnings.

From any node, check the status of your entire tailnet:

```bash
tailscale status
```

This command lists all peers, their connection types, and when they were last seen. Test connectivity and measure latency to specific nodes:

```bash
tailscale ping 100.x.x.x
```

For deeper debugging of connectivity issues, examine your NAT configuration and relay server connectivity:

```bash
tailscale netcheck
```

This diagnostic command reveals which relay servers are reachable, your NAT traversal capabilities, and potential connectivity problems that might prevent direct peer-to-peer connections.

---

## Cost Analysis

Tailscale offers a generous free tier supporting up to 100 devices with a single user and community support. Most InferX deployments fit comfortably within this tier—100 devices accommodate 100 Kubernetes nodes, which represents a substantial cluster. Personal Pro accounts cost $48 per year and maintain the 100-device limit while adding priority support. The Team tier charges $15 per user per month, removes device limits, and adds SSO integration. Enterprise pricing is customized and includes advanced features like custom DERP servers and enhanced support.

For InferX deployments, evaluate the Team tier if you need multiple administrators with shared access, SSO integration with Keycloak or Okta, or advanced ACL features. Otherwise, the free tier provides everything required. Bandwidth charges for relay server usage are typically negligible unless you have misconfigured networking that forces all traffic through relay servers instead of direct connections.

---

## Rejecting Alternative Solutions

Several alternatives to Tailscale exist, but none match its combination of simplicity and cost-effectiveness. n2x.io offers similar mesh networking capabilities but requires a minimum $99 monthly subscription and involves more complex setup procedures. ZeroTier provides comparable functionality to Tailscale but suffers from a less polished user interface and smaller community, leading to fewer examples and less community support.

Building a custom WireGuard network offers maximum flexibility and control but demands significant manual configuration. You must handle key distribution, implement NAT traversal logic, configure routing tables manually, and manage firewall rules across providers. This approach makes sense for organizations with dedicated networking teams but represents overkill for most deployments.

Using direct public IP connections requires layering in a VPN solution like IPsec or OpenVPN, manual firewall configuration on every cloud provider, and careful security hardening since connections are not secure by default. The operational overhead dramatically exceeds Tailscale's automated approach.

For the vast majority of InferX deployments, Tailscale's zero-configuration mesh networking, free tier, and automatic NAT traversal make it the obvious choice.

---

## Summary and Decision Matrix

Tailscale solves the cross-cloud networking problem with minimal configuration overhead. Sign up for the free tier supporting 100 devices. Generate a single reusable auth key for all nodes. Use cloud-init scripts to automate node configuration. Configure SSH ACLs to establish secure access patterns. Adopt a hybrid networking strategy where Tailscale handles management traffic while native VPC networks carry high-bandwidth workloads.

The 1.29 Gbps throughput limitation is acceptable precisely because performance-critical operations use provider-native VPC networks. Use the following decision matrix to choose the appropriate network for each use case:

For K3S control plane communication with workers, use Tailscale at 1.29 Gbps—this cross-cloud management traffic involves low bandwidth. For kubectl exec commands and log streaming, use Tailscale—security matters more than raw speed. When staging models from S3 to MinIO, use Tailscale at 1.69 Gbps—this one-time operation tolerates the 48-second transfer time for 10GB. For GPU nodes loading models from MinIO, use Hyperstack VPC at 15.4 Gbps—speed is critical for rapid inference startup. For GPU-to-GPU data sharing during distributed inference, use Hyperstack VPC—bandwidth directly impacts job completion times. For Prometheus metrics collection and Grafana log queries, use Tailscale—the data volumes are small and latency is tolerable.

---

## Quick Reference Commands

Retrieve your node's Tailscale IP address:

```bash
tailscale ip -4
```

Enable Tailscale SSH access on a node:

```bash
sudo tailscale up --ssh
```

Test connectivity to another node:

```bash
tailscale ping 100.x.x.x
```

Verify K3S uses Tailscale IPs:

```bash
kubectl get nodes -o wide
```

The INTERNAL-IP column should display `100.x.x.x` addresses, not cloud-local IPs.

View all devices on your tailnet:

```bash
tailscale status
```

Retrieve the K3S cluster token from the control plane:

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Diagnose Tailscale connectivity issues:

```bash
tailscale netcheck
```

Connect to a node via SSH using its Tailscale IP:

```bash
ssh ubuntu@100.x.x.x
```

Or use the hostname if DNS is configured:

```bash
ssh ubuntu@inferx-gpu-worker-a7k-h100-8
```

Next, learn how to control workload placement across your multi-cloud cluster in [Node Selector Tags and Workload Placement](Node-Selector-Tags-and-Workload-Placement.md).
