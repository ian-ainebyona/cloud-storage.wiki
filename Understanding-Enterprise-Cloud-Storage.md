In pursuit of understanding cloud infrastructure models and the inner workings of cloud systems, I explored Module 2 of the Google Cloud Junior Cybersecurity Certification. During this module, I came across the Google Security Command Center (SCC). Diving into it, I found a multitude of tools that felt somewhat overwhelming, which led me to analyze the structural setup from the bottom up to build a deeper technical foundation.
I researched tools that offer features similar to SCC. While alternatives exist, I found that they do not offer the exact same suite of tools as SCC. I chose not to deploy complex security emulation environments right away—such as SadCloud, GCP Goat, KillerCoda, or Mad Kubernetes—as I lacked prior operational context on how these tools operate.
With the help of automated research (AI), I deconstructed what SCC offers and divided my hands-on research into four core working logical blocks:
# Working Logical Blocks
 ## Block 1: Local Compute & Storage Fundamentals
    • The execution model (Bare metal vs. Containers)
    • Object Storage Architecture
## Block 2: Identity and Access Controls (IAM)
    • Cloud Identities
    • Authorization Policies (IAM vs. ACLs)
## Block 3: Infrastructure as Code (IaC) & Security Posture
    • Declarative Infrastructure
    • Static Posture Management
## Block 4: Runtime Environment & Enterprise Correlation (WPP/SIEM)
    • Runtime & Kernel Monitoring
    • Log Aggregation & Dashboards

# Environment Setup
I used a Dedicated Virtual Machine (VM) for this project.
## Why a VM?
    • Dedicated IP address
    • Isolated firewall rules, system users, and system services
    • True remote boundary for testing security policies
## Host Environment: Linux Mint XFCE running under KVM / Virt-Manager.
I built this cloud lab entirely on local hardware. Relying on commercial cloud providers introduces recurring costs and external network dependencies. By using a local virtualization stack (virt-manager/KVM) with free and open-source software (FOSS), I replicated a private data center environment locally.

# Docker Engine & Permission Configuration
Before deploying any storage services, the underlying container runtime must be configured securely and efficiently within the Linux guest environment.
A. Installation and Group Permissions By default, Docker requires root privileges (sudo docker) to interact with the Docker daemon UNIX socket at /var/run/docker.sock. In an enterprise lab setting, running all container workflows as root introduces security anti-patterns and operational friction.
Remediation Command: To fix this, add the local user to the docker UNIX group:
sudo usermod -aG docker $USER
Why This Matters: This command updates user group memberships, granting the local account authorization to communicate directly with the Docker daemon socket without prefixing commands with sudo, while maintaining kernel-level container isolation.
Note: Applying group membership to your current shell requires a session refresh:
newgrp docker
(Or log out and log back in).

Object Storage Selection
The storage layer must provide S3-compatible object storage APIs while remaining lightweight and resilient for local testing. During research, I evaluated SeaweedFS and Garage.
SeaweedFS (chrislusf/seaweedfs): A distributed FOSS Object Storage Platform (OSP) designed for fast $O(1)$ disk lookups and S3 API compatibility.
    • FOSS Freedom: No enterprise paywalls.
    • Dual Interfaces: Provides a traditional S3 API port (8333) alongside a native File Server interface (8888) with a built-in Web UI.
    • Performance: Decouples metadata from raw blob storage (Volume Servers), mimicking how hyperscale cloud architectures operate under the hood.

CI/CD Modular Design Philosophy
When evaluating factors like automation, ease of maintenance, and workload overhead, I prefer working on concepts in lightweight, isolated environments. Building work in modular blocks allows new components to be integrated continuously, reflecting modern CI/CD integration workflows.
