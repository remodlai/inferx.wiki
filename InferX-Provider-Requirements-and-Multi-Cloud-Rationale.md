# InferX Provider Requirements and Multi-Cloud Rationale

**Last Updated:** 2025-11-24
**Applies To:** InferX v0.1.5+
**Difficulty:** Intermediate

---

## Understanding InferX's Infrastructure Requirements

When evaluating InferX for GPU inference workloads, organizations quickly encounter a fundamental infrastructure constraint that eliminates most major cloud providers from consideration. InferX achieves its signature sub-2-second cold starts through GPU and CPU memory snapshotting at the hypervisor level. This approach requires either bare metal access to GPUs or full KVM virtualization with nested virtualization support. Understanding this limitation and its architectural implications is essential before beginning any deployment planning.

The requirement for hypervisor-level access creates a narrow set of viable cloud providers. Most popular managed Kubernetes services and serverless platforms abstract away the hypervisor layer that InferX depends on for its performance characteristics. This constraint drives a multi-cloud architecture that separates platform services from GPU compute, optimizing each layer for its specific requirements.

## Cloud Providers That Cannot Support InferX

### AWS Elastic Kubernetes Service

AWS EKS presents the most common deployment blocker for InferX users. EKS runs on EC2 instances, and EC2 GPU instances use Xen or Nitro virtualization without exposing the `/dev/kvm` device to guest operating systems. This architectural decision makes nested virtualization impossible, which InferX requires for memory snapshots.

AWS does offer bare metal instance types like `p3dn.24xlarge` that provide direct hardware access. However, these instances are equipped with Tesla V100 GPUs from NVIDIA's Volta generation, which are outdated for modern inference workloads. The pricing for these bare metal instances approaches $31 per hour, and availability is limited across regions. For production deployments requiring modern GPU architectures like Ampere (A100) or Hopper (H100), AWS's GPU infrastructure is effectively incompatible with InferX at any reasonable price point.

### Serverless GPU Platforms

Platforms like modal.com, Banana.dev, and Replicate have optimized their infrastructure for container-based workloads with rapid scaling characteristics. These services abstract away hypervisor access entirely, providing only container runtime environments. While these platforms excel at their intended use cases, they cannot provide the KVM-level access that InferX requires for memory snapshotting. Organizations committed to serverless GPU execution should evaluate these platforms for their specific workloads rather than attempting to deploy InferX.

### RunPod

RunPod presents a more nuanced incompatibility. The platform primarily offers container-based GPU orchestration, though bare metal offerings exist. However, RunPod's pricing targets cryptocurrency mining and rendering workloads rather than inference-optimized deployments. Network configuration for Kubernetes clusters on RunPod adds operational complexity without providing cost advantages over purpose-built inference infrastructure providers. For production InferX deployments, RunPod does not offer competitive economics or operational simplicity.

### Managed Kubernetes Services Beyond AWS

Google Kubernetes Engine (GKE), Azure Kubernetes Service (AKS), and DigitalOcean Kubernetes face similar constraints to EKS. These services provision GPU nodes on virtualized instances without KVM passthrough to the guest operating system. The managed Kubernetes abstraction, while valuable for many workloads, prevents the hypervisor-level access that InferX requires.

An important exception exists: if an entire Kubernetes cluster runs on bare metal or KVM-capable infrastructure (such as a complete cluster deployed on Hyperstack virtual machines), managed Kubernetes can function correctly. The key distinction is whether the underlying compute layer exposes KVM to the Kubernetes nodes, not whether Kubernetes itself is managed or self-hosted.

## Compatible Infrastructure Providers

### Hyperstack: The Recommended GPU Provider

Hyperstack has emerged as the primary recommendation for InferX GPU workloads due to its combination of full KVM virtualization with GPU passthrough, modern GPU availability, and cost-effective pricing. The platform provides access to NVIDIA's latest GPU architectures including A100 (40GB and 80GB variants), H100, H200, B200, L40, and RTX A6000. This GPU selection covers the full spectrum from cost-optimized inference (L40, A6000) to high-performance training and inference (H100, H200, B200).

Network performance within Hyperstack VPC subnets reaches 15.4 Gbps, approaching local NVMe throughput speeds. This high-bandwidth networking is critical for GPU-to-GPU communication in distributed inference scenarios and for rapid model loading from network storage. Pricing for A100 80GB instances starts around $1.50 per hour as of November 2025, representing approximately 60-70% cost savings compared to equivalent AWS EC2 instances.

Hyperstack does impose specific limitations that influence architecture decisions. CPU-only instances within the platform experience significantly slower networking, typically around 18 MB/s, making them unsuitable for platform services that require frequent data transfer. The platform provides block volumes rather than S3-equivalent object storage, and these volumes can only attach to a single virtual machine at a time. These constraints around CPU networking and storage architecture drive the multi-cloud approach described later in this document.

### CoreWeave: Enterprise Alternative

CoreWeave provides bare metal GPU infrastructure with full KVM support across a wide selection of GPUs including A100, H100, A40, and RTX A6000. The platform is Kubernetes-native, simplifying cluster deployment and management. CoreWeave targets enterprise customers with comprehensive support offerings and SLAs.

The primary limitation of CoreWeave is pricing, which runs significantly higher than Hyperstack for equivalent GPU resources. This premium buys enterprise-grade support, guaranteed availability, and simplified billing structures. Organizations with budget flexibility, existing CoreWeave relationships, or strict enterprise SLA requirements should evaluate CoreWeave. For cost-sensitive deployments, Hyperstack delivers better price-performance ratios.

### Other Bare Metal Providers

Additional providers offering virtualized KVM with GPU passthrough may support InferX deployments. Lambda Labs, certain Vast.ai bare metal instances, and on-premises infrastructure with KVM can potentially host InferX. Before committing to any provider, verify KVM support by SSHing to a test instance and running the following checks:

```bash
# Verify KVM device exists
ls -la /dev/kvm

# Confirm CPU virtualization extensions
lscpu | grep -E 'vmx|svm'

# Validate GPU detection
nvidia-smi
```

If all three commands return successful results (KVM device exists, virtualization extensions are present, and GPU is detected), the provider is likely compatible with InferX requirements.

## Multi-Cloud Architecture Design

The infrastructure constraints described above lead naturally to a multi-cloud architecture that separates platform services from GPU compute. This design places each workload category on infrastructure optimized for its specific requirements.

### AWS: Control Plane and Platform Services

The AWS layer hosts the Kubernetes control plane, cluster management tools, databases, observability infrastructure, and application platform services. Specifically, this includes:

The control plane runs Rancher and the Rancher UI for cluster management across both clouds. Stateful services including PostgreSQL (either self-hosted or AWS RDS), Prometheus, Grafana, Loki, Cassandra, Elasticsearch, and Temporal provide data persistence and observability. Workflow orchestration runs on Temporal, backup operations use Velero, and the MinIO-AWS tenant handles S3-compatible object storage for cold model storage. InferX control plane components including the Gateway, StateService, and LiteLLM gateway run here alongside authentication via Keycloak and distributed consensus through etcd.

AWS excels for these workloads because EC2 CPU instances (t3.xlarge, m5.2xlarge) provide cost-effective compute with excellent networking. GP3 EBS volumes cost approximately $0.08 per GB per month, dramatically cheaper than GPU provider block storage. AWS's deep integration between EC2, EBS, and Kubernetes simplifies provisioning and management. The platform benefits from standard tooling, extensive documentation that large language models have been trained on, and broad ecosystem support. Many third-party GPU providers run their underlying infrastructure on AWS, making hybrid connectivity simpler. The critical limitation that AWS lacks (KVM access for GPUs) does not impact any workloads in this layer.

This AWS layer typically consists of 2-5 nodes depending on scale, with resource sizing driven by stateful service requirements and request routing load.

### Hyperstack: GPU Workers

The Hyperstack layer provides all GPU compute through dedicated worker nodes. This layer runs IxProxy for GPU management, NodeAgent for snapshot creation, a single Scheduler instance, and optionally a MinIO-Hyperstack tenant for hot model storage within the high-speed VPC network.

Hyperstack's value proposition for this layer centers on KVM virtualization, which is the hard requirement for InferX. The platform's modern GPU selection (A100, H100, H200, B200) supports current inference workloads and provides upgrade paths. The 15.4 Gbps VPC networking approaches local disk performance, critical for loading large models and GPU-to-GPU communication. Cost-effective GPU pricing makes scaling economically viable.

The limitations that make Hyperstack unsuitable for platform services (slow CPU instance networking, absence of S3-equivalent storage) do not affect GPU worker nodes. GPU instances have excellent networking, and models stage to local block volumes attached to each GPU node.

GPU worker count scales from single nodes for development to 20+ nodes for production workloads, driven purely by inference throughput requirements.

### Tailscale: Cross-Cloud Networking

Tailscale provides secure connectivity between AWS and Hyperstack, presenting both clouds as a unified network to Kubernetes. This zero-trust mesh network requires no exposed public IPs, supports up to 100 devices on the free tier, enables SSH access across clouds, and simplifies node discovery during cluster bootstrapping.

Tailscale throughput typically reaches approximately 1.29 Gbps, which is adequate for cross-cloud management traffic and model staging from AWS S3 to Hyperstack nodes. Staging a 10GB model over Tailscale takes approximately 48 seconds, an acceptable delay for model provisioning workflows. However, Tailscale throughput is insufficient for GPU-to-GPU communication and real-time model loading during inference.

The architecture addresses this by routing different traffic classes over appropriate networks. Management traffic (kubectl commands, metrics scraping, log collection) traverses Tailscale. Model staging from AWS S3 to Hyperstack uses Tailscale. GPU-to-GPU communication and model loading from the MinIO-Hyperstack tenant leverage the native Hyperstack VPC network at 15.4 Gbps.

## Economic Analysis: Single-Cloud Versus Multi-Cloud

Consider a production deployment with 8 GPU workers plus full platform services to compare single-cloud and multi-cloud economics.

### Single-Cloud Hyperstack Deployment

Running the entire infrastructure on Hyperstack costs approximately $9,630 per month. This breaks down to $8,760 per month for 8 A100 GPU nodes at $1.50 per hour (730 hours per month), $800 per month for 4 CPU nodes hosting platform services at approximately $200 per node, and $70 per month for 1TB of block storage.

This deployment faces operational challenges beyond pure cost. CPU instance networking at 18 MB/s degrades platform service performance, particularly for database replication, log aggregation, and metrics collection. The absence of S3-equivalent storage forces all model storage onto expensive block volumes with single-attachment limitations. The deployment creates single-provider dependency, concentrating business continuity risk.

### Multi-Cloud Deployment: AWS Platform + Hyperstack GPUs

The recommended multi-cloud architecture costs approximately $9,552 per month, providing a modest $80 monthly savings. However, the economic comparison extends far beyond this single number.

The AWS platform layer costs $244 per month for 2 t3.xlarge control plane nodes, $244 per month for 2 t3.xlarge worker nodes, $125 per month for an RDS Postgres db.t3.large instance, $16 per month for 200GB of EBS storage, and $23 per month for 1TB of S3 cold storage. The Hyperstack GPU layer costs $8,760 per month for 8 A100 nodes (identical to single-cloud) plus $140 per month for 2TB of block volumes staging actively-used models.

The multi-cloud architecture delivers fast AWS networking for platform services, eliminating database replication delays and log collection bottlenecks. AWS RDS provides automated backups, point-in-time recovery, and read replicas. S3 offers unlimited, inexpensive cold storage for model libraries. AWS infrastructure management benefits from mature tooling and broad operational expertise. Hyperstack VPC delivers 15.4 Gbps for GPU-to-GPU communication. Cloud diversity reduces single-provider outage risk.

## Real-World Cost Optimization: Tiered Model Storage

The multi-cloud architecture enables sophisticated cost optimization for organizations managing large model libraries. Consider a deployment serving 75 models totaling 750GB, with 20 models actively used and 55 in cold storage.

A single-cloud Hyperstack deployment stores all 750GB on block volumes at $70 per TB, costing $52.50 per month. No egress costs apply since all access is local.

The multi-cloud architecture stores all 75 models in AWS S3 at $23 per TB, costing $17.25 per month for 750GB. The 20 actively-used models stage to Hyperstack block storage (200GB at $70 per TB) costing $14 per month. AWS egress charges for staging 20 models of 10GB each at $0.09 per GB cost $18 per month. Total storage cost reaches $49.25 per month.

The multi-cloud approach becomes more economical as the model library grows. The architecture can scale to thousands of models in S3 cold storage without increasing Hyperstack costs. Automatic eviction of unused staged models reduces block storage consumption. Models re-provision on demand when request patterns change.

The break-even point occurs around 30 total models. Below this threshold, single-cloud storage simplicity outweighs cost differences. Above 30 models, multi-cloud tiered storage provides progressively larger savings while improving operational flexibility.

## Decision Framework

Organizations should choose multi-cloud architecture when deployments require modern GPU architectures (A100 or newer), the model library exceeds 20 models or will scale beyond this threshold, cloud provider diversity provides meaningful risk reduction, platform services benefit from AWS integrations (RDS, S3, EBS), high-speed GPU-to-GPU communication is required, or cost optimization is a deployment priority.

Single-cloud Hyperstack deployments work well when the model library contains fewer than 10 models that fit comfortably on local storage, operational simplicity outweighs other considerations, the engineering team lacks multi-cloud operations experience, Hyperstack CPU networking limitations are acceptable for the workload, or volume attachment limits can be worked around through application-level coordination.

Organizations should reconsider InferX entirely if they are locked into AWS EKS without ability to evaluate alternative infrastructure, their workload requires serverless-only deployment (modal.com or similar platforms are better fits), they cannot access bare metal or KVM infrastructure through any provider, or their workload does not benefit from sub-2-second cold starts (traditional autoscaling may be more appropriate).

## Implementation Path

Organizations choosing multi-cloud deployment should begin with the [Setting Up Cross-Cloud Kubernetes with Rancher](Setting-Up-Cross-Cloud-Kubernetes-with-Rancher.md) guide, followed by [Tailscale Networking for Multi-Cloud Clusters](Tailscale-Networking-for-Multi-Cloud-Clusters.md) for network configuration, and finally [Node Selector Tags and Workload Placement](Node-Selector-Tags-and-Workload-Placement.md) for workload routing.

Organizations choosing single-cloud Hyperstack should deploy a full K3S cluster across Hyperstack nodes, follow standard InferX installation documentation, and skip the MinIO tiering and Tailscale networking articles.

## Frequently Asked Questions

**Can I use GCP or Azure instead of AWS for the platform layer?**
Yes. The critical requirement is avoiding managed Kubernetes services (GKE, AKS) that don't expose KVM. Deploy self-managed K3S on GCE or Azure VMs to retain full control over the virtualization layer.

**Do Lambda Labs or Vast.ai support InferX?**
They may work if they offer bare metal instances with KVM. Verify that `/dev/kvm` exists and is accessible before committing infrastructure spend.

**Can I run everything on Hyperstack despite the warnings?**
Yes, for small deployments. You will face CPU instance networking limitations (18 MB/s) and higher storage costs. This approach works when simplicity outweighs performance and cost optimization.

**Why not use AWS Outposts with GPUs?**
AWS Outposts requires significant upfront investment (typically $200,000 or more) and multi-year commitments. This option only becomes viable for large enterprise deployments with on-premises requirements.

**Is CoreWeave worth the pricing premium over Hyperstack?**
If your organization requires enterprise SLAs, dedicated support contracts, or simplified procurement processes, CoreWeave's premium is justified. For cost-sensitive deployments, Hyperstack offers superior price-performance ratios.

## Summary

InferX's requirement for KVM virtualization fundamentally constrains infrastructure choices. The multi-cloud architecture combining AWS platform services with Hyperstack GPU workers emerged not from preference but from optimizing for conflicting constraints.

The first constraint is that InferX requires KVM, which eliminates AWS GPU instances from consideration. The second constraint is that platform services require good networking and integrated storage, which eliminates Hyperstack CPU instances. The third constraint is that cost matters, which eliminates all-CoreWeave deployments.

The solution runs each workload where it performs best and costs least. This architectural pattern extends beyond InferX to any GPU workload requiring bare metal access, making the investment in multi-cloud operations transferable to future infrastructure needs.
