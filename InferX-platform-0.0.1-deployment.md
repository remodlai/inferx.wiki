# 1. System Requirement
* OS: Linux Kernel > 5.8.0, it has been tested in Ubuntu 20.04 and 22.4 
* Processor: X86-64/Amd64 
* Docker: > 17.09.0
* Enable virtualization technology in BIOS (Usually in Security tab of BIOS)
# 2. Components overview
InferX platform includes InferX runtime and InferX platform service.
* InferX runtime: It is released as a tgz package at the repo release https://github.com/inferx-net/inferx/releases/tag/0.0.1
* InferX platform service: It will be installed with docker compose as https://github.com/inferx-net/inferx/blob/main/docker-compose.yml. There are following container images:
  a. inferx/inferx_dashboard:v0.1.0: The inferx webui dashboard. 
  b. inferx/inferx_one:v0.1.0: The inferx platform services such as rest api gateway,scheduler, etc.
  c. inferx/spdk-container:v0.1.0: Optional. This is simple wrapper of https://spdk.io/. It is only needed when using InferX blob store. 
  d. quay.io/keycloak/keycloak:latest: Keycloak image which used for Authentication.
  e. postgres:14.5: Standard postgres container. It stores inferx audit log, secret and keycloak configuration
  f. quay.io/coreos/etcd:v3.5.13: Inferx configurations such as tenant, namespace and model functions. 
# 3. Install Steps