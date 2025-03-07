Yes, several companies and platforms offer Inference Function-as-a-Service (FaaS) or serverless inference solutions today, but they often work around GPU cold start limitations through compromises like pre-provisioning, warm pools, or hybrid approaches. Below is an overview of current offerings and their trade-offs:

1. Cloud Provider Offerings
Major cloud providers have launched serverless inference products, but they face GPU cold start challenges:

AWS SageMaker Serverless Inference
Description: On-demand inference for PyTorch/TensorFlow models without managing servers.

Limitations:

Cold starts can take 10–30 seconds for GPU-based endpoints.

Pre-warmed instances are used to mitigate latency, reducing true "serverless" efficiency.

Google Cloud Vertex AI
Serverless Endpoints: Scales GPU/TPU resources automatically.

Limitations:

Cold starts are masked by pre-provisioned "minimum compute nodes," which idle during low traffic.

Focuses more on CPU/TPU scalability; GPU support is less mature.

Microsoft Azure Functions + AI Services
Integration: Allows triggering serverless functions with preloaded ML models.

Limitations:

Primarily optimized for CPU workloads; GPU support requires dedicated instances (not truly serverless).

2. Specialized GPU Serverless Startups
Several startups aim to tackle GPU inference FaaS with novel optimizations:

Banana Dev
Focus: Serverless GPU inference for AI models (e.g., LLMs, Stable Diffusion).

Approach: Pre-warms GPU instances in shared pools to reduce cold starts.

Trade-off: Limited by GPU memory sharing—pre-warmed instances are model-specific, reducing utilization.

Lambda Labs
Serverless GPUs: Offers on-demand NVIDIA GPUs with containerized inference.

Limitation: Cold starts persist (~10–20 seconds for large models), requiring users to pay for pre-warmed instances.

RunPod
Serverless Workers: GPU-powered serverless containers for inference.

Workaround: Users can configure "always-on" instances to avoid cold starts, sacrificing cost efficiency.

Hugging Face Inference Endpoints
Serverless Option: Auto-scales GPU resources for Hugging Face models.

Limitation: Cold starts are mitigated via pre-provisioned warm instances, billed per-second.

3. Open-Source Frameworks (DIY FaaS)
Projects like Nuclio, Kubeless, or OpenFaaS allow building custom GPU inference FaaS:

Use Case: Deploy GPU-accelerated inference functions on Kubernetes.

Challenges:

Requires manual optimization (e.g., pre-loading models, GPU sharing).

Cold starts remain a problem unless paired with warm-up scripts.

4. Workarounds and Hybrid Approaches
To mask cold starts, many platforms use:

Pre-warmed Pools: Keeping idle GPU instances "warm" for hot starts (e.g., AWS SageMaker, Banana Dev).

Model Streaming: Loading model weights progressively (e.g., Run:ai’s Model Streamer).

Burst to CPU: Running lightweight inference on CPU during GPU cold starts (not viable for LLMs).

Key Limitations in Today’s Market
Cold Start vs. Cost Trade-off:

True "pay-per-request" serverless GPUs are rare—most bill for pre-warmed instances.

GPU Utilization:

Pre-provisioning or warm pools keep GPUs underutilized (closer to 30–50%, not FaaS-like 80%+).

Large Model Support:

Multi-GPU inference (e.g., for 70B+ LLMs) is rarely serverless due to cold start complexity.

Is It Truly Serverless?
Most "serverless GPU inference" platforms today are serverless in name only:

They abstract infrastructure management but rely on pre-provisioned resources.

Cold starts are masked, not solved, limiting scalability and cost efficiency.

The Bottom Line
While inference FaaS solutions exist, they have not fully solved the GPU cold start problem. Until framework initialization and GPU context-switching overheads are reduced (e.g., via hardware innovations or lightweight runtimes), true serverless GPU inference with low latency and high utilization remains aspirational. Current platforms are pragmatic hybrids, blending pre-provisioning with on-demand scaling.