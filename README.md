# Awesome-Cloud-Workload-Protection

## Top Cloud Workload Protection Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Cloud Workload Protection Platforms (CWPP), eBPF Runtime Security, Container Defense & Kubernetes Hardening*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Cloud Workload Protection (CWPP)**. These tools monitor, detect, and block runtime threats across containers, Kubernetes clusters, virtual machines, and serverless workloads using kernel-level eBPF telemetry, behavioral anomaly detection, vulnerability scanning, and least-privilege policy enforcement.



**Examples** include Datadog Cloud Workload Security (CWS), Sysdig Secure, Aqua Security, Wiz Runtime, CrowdStrike Falcon, SentinelOne, Prisma Cloud, Lacework, Upwind, and Falco (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for eBPF kernel instrumentation, container runtime defense, Kubernetes admission control, and automated vulnerability scanning — ideal for DevSecOps engineers, SREs, and cloud security architects building transparent runtime defense.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Market Cap & Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palo Alto Prisma Cloud](https://paloaltonetworks.com)** | Enterprise CNAPP and CWPP suite providing runtime defense, container/host vulnerability management, WAAS, and microsegmentation. | ~$9,000+/year (minimum 100 Prisma Cloud Credits; credit-based consumption) | 30-day PoC / evaluation via sales or AWS Marketplace (no self-serve free tier) | ~$360B market cap (~$11.48B annual revenue) |
| **[CrowdStrike Falcon Cloud Security](https://crowdstrike.com)** | Unified CNAPP combining lightweight sensor-based runtime workload protection, EDR, and adversary threat intelligence. | $59.99/device/year (Falcon Go, capped at 100 devices); Cloud Security quoted per workload | 15-day free trial (no credit card required; excludes Falcon Complete & Next-Gen SIEM) | ~$240B–$278B market cap (~$4.81B annual revenue) |
| **[Lacework FortiCNAPP](https://lacework.com)** | Data-driven cloud workload protection and anomaly detection platform leveraging behavioral Polygraph baselining across multi-cloud workloads. | Consumption-based by protected cloud resources/vCPUs (custom Fortinet enterprise quote) | Sales-assisted PoC / demo via Fortinet or cloud marketplace (no self-serve free tier) | ~$125B–$135B market cap (~$6.8B–$7.1B TTM revenue) |
| **[Datadog Cloud Workload Security (CWS)](https://datadoghq.com)** | eBPF-powered real-time threat detection and file integrity monitoring integrated directly into the Datadog observability agent. | $15/host/month (annual) or $18/host/month (on-demand), plus Infrastructure plan ($15/host/mo Pro) | 14-day free trial across platform and security modules (no credit card required) | ~$63B–$67B market cap (~$1.2B/quarter revenue) |
| **[Wiz Runtime Sensor](https://wiz.io)** | Agentless cloud security graph paired with a lightweight eBPF runtime sensor for real-time process, network, and file anomaly detection. | ~$24,000–$25,000/year (baseline tier covering up to ~100 workloads) | 14-day free trial (full access to connect a cloud environment via request) | $32B valuation (~$750M–$1B ARR) |
| **[SentinelOne Singularity Cloud Workload Security](https://sentinelone.com)** | Autonomous AI-driven runtime protection and EDR platform defending Linux/Windows cloud servers, containers, and Kubernetes workloads. | $159–$179.99/endpoint or workload/year | Sales-assisted PoC / evaluation window via sales or certified partners (no self-serve free tier) | ~$11.1B–$11.6B market cap (~$1.0B–$1.09B TTM revenue) |
| **[Upwind](https://upwind.io)** | Runtime-first CNAPP utilizing eBPF telemetry to map live application topology, prioritize exploitable vulnerabilities, and block active runtime attacks. | Custom quote based on cloud footprint (workloads, containers, AWS/Azure scale) | Free trial available via AWS Marketplace / sales for eligible enterprise customers | $3.8B valuation (~$80M+ ARR) |
| **[Sysdig Secure](https://sysdig.com)** | Enterprise cloud-native runtime security platform built atop open-source Falco, offering real-time threat detection, inline drift control, and posture management. | Host-based licensing (custom quote based on nodes/compute instances) | 30-day free trial for Sysdig Secure / CNAPP (14-day trial for Sysdig AI Defense) | $2.5B valuation (~$283M est. ARR) |
| **[Aqua Security](https://aquasec.com)** | Full-lifecycle cloud-native security platform covering container image assurance, eBPF runtime protection, and Kubernetes security posture management. | ~$10,000+/year (priced per code repo for Dev Security and per workload for Cloud Security) | Sales-assisted sandbox/PoC trial (no commercial free tier; open-source Trivy is free forever) | $1B valuation (~$90M–$100M+ est. revenue) |



## Open-Source GitHub Projects



- **[Falco](https://github.com)**  

  CNCF-graduated cloud-native runtime security engine that parses Linux kernel syscalls via eBPF and kernel modules to detect anomalous container and host behavior in real time.



- **[Trivy](https://github.com)**  

  Comprehensive, fast open-source security scanner for container images, filesystems, Git repositories, Kubernetes clusters, and IaC configurations.



- **[Tetragon (Cilium)](https://github.com)**  

  eBPF-based security observability and runtime enforcement engine from the Cilium project capable of blocking malicious syscalls and network activity synchronously in-kernel.



- **[Tracee (Aqua Security)](https://github.com)**  

  Linux runtime security and forensics tool leveraging eBPF to trace system calls, detect container escape patterns, and capture security events.



- **[KubeArmor](https://github.com)**  

  CNCF sandbox cloud-native runtime security enforcement system restricting unwanted process execution, file access, and networking inside containers using eBPF and LSMs (AppArmor/SELinux).



- **[Wazuh](https://github.com)**  

  Unified open-source XDR and SIEM platform offering host-based intrusion detection (HIDS), file integrity monitoring, rootkit detection, and cloud workload compliance.



- **[Kyverno](https://github.com)**  

  Kubernetes-native policy engine allowing security teams to validate, mutate, and enforce workload hardening rules as standard Kubernetes resources without learning a new language.



- **[OPA Gatekeeper](https://github.com)**  

  CNCF-graduated customizable admission webhook for Kubernetes enforcing Rego-based security policies on pods, images, and workload privileges before deployment.



- **[Grype](https://github.com)** & **[Syft](https://github.com)**  

  Open-source vulnerability scanner and SBOM (Software Bill of Materials) generator by Anchore for inspecting container images and workload filesystems.



- **[Kubescape](https://github.com)**  

  CNCF-incubating Kubernetes security platform providing risk analysis, NSA/MITRE posture hardening, eBPF-driven runtime relevancy filtering, and RBAC visualization.



- **[NeuVector (SUSE Security)](https://github.com)**  

  Full-lifecycle open-source container security platform featuring deep packet inspection (DPI) container firewalls, zero-trust process/file baselines, and DLP.



- **[Clair](https://github.com)**  

  Open-source project for static analysis of vulnerabilities in OCI and Docker application containers, widely used in enterprise container registries.



- **[gVisor](https://github.com)**  

  Application kernel written in Go that provides an additional sandboxed isolation boundary between containerized workloads and the host Linux kernel.



- **[Firecracker](https://github.com)**  

  Open-source Virtual Machine Monitor (VMM) created by AWS for running ultra-lightweight, strongly isolated microVMs for serverless and multi-tenant workloads.



- **[Katacontainers](https://github.com)**  

  Open-source container runtime building lightweight virtual machines that feel and perform like containers while providing hardware-enforced workload isolation.



- **[osquery](https://github.com)**  

  SQL-powered operating system instrumentation and monitoring framework exposing Linux, macOS, and Windows workload state as relational tables.



- **[Kube-bench](https://github.com)** & **[Kube-hunter](https://github.com)**  

  Open-source security auditing tools checking Kubernetes clusters against CIS benchmarks and actively hunting for exposed workload weaknesses.



### Additional Strong Open-Source Options



- **[Cilium](https://github.com)** for eBPF-based L3–L7 network policy enforcement, transparent encryption, and identity-aware microsegmentation.

- **[Sigstore (Cosign)](https://github.com)** for cryptographic container image signing and admission verification before workloads execute.

- **[Parca](https://github.com)** and **[Pixie](https://github.com)** for continuous eBPF workload profiling and zero-instrumentation telemetry.

- **[Linux Auditd](https://github.com)** and **[SELinux / AppArmor](https://gitlab.com)** for kernel-level mandatory access control (MAC).

- Many community **Falcosidekick** integrations for routing real-time runtime alerts to Slack, PagerDuty, Kafka, and SIEM pipelines.



**Frameworks for building custom systems**: Combine **Falco** or **Tetragon**, **Trivy + Kyverno**, **Cilium**, and **Wazuh** for a zero-lock-in, defense-in-depth Cloud Workload Protection stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Kernel-level eBPF and LSM enforcement policies should be thoroughly tested in audit/monitor mode before enabling inline blocking in production workloads.

- Self-hosted open-source security stacks require continuous threat-rule updates, CVE feed synchronization, and tamper-resistant alert forwarding.



---



**Made for DevSecOps engineers, SREs, platform teams, and cloud security architects.**  

Let's make cloud workload protection more transparent, deterministic, and open.
