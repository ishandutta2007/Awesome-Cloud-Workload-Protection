<div align="center">
  <img src="./assets/banner.svg" alt="Awesome Cloud Workload Protection — CWPP, eBPF Runtime Security, Container & Kubernetes Defense" width="100%" />

  <p>
    <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
    <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
    <img src="https://img.shields.io/badge/Focus-CWPP%20%7C%20eBPF%20%7C%20K8s-0ea5e9?style=flat-square" alt="Focus: CWPP, eBPF, Kubernetes" />
    <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
  </p>
</div>

# 🛡️ Awesome Cloud Workload Protection (CWPP)

> **Curated List of Top Cloud Workload Protection Platforms (CWPP), eBPF Runtime Security Tools, Container Defense & Kubernetes Hardening Solutions**  
> **Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source GitHub projects** for **Cloud Workload Protection (CWPP)** and **Cloud-Native Application Protection (CNAPP)**. These tools monitor, detect, and block runtime threats across containers, Kubernetes clusters, virtual machines (VMs), and serverless workloads using kernel-level **eBPF** telemetry, behavioral anomaly detection, vulnerability scanning, and least-privilege policy enforcement.

Whether you are a **DevSecOps engineer**, **SRE**, **platform engineer**, or **cloud security architect**, this guide helps you compare commercial CWPP vendors (pricing, free trials, and company scale) alongside battle-tested open-source runtime security tools.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Cloud Workload Protection Platform (CWPP)** market is estimated at **$9 billion to $12 billion+** (and expanding rapidly as part of the broader $20B+ CNAPP ecosystem), driven by enterprise adoption of Kubernetes, multi-cloud architectures, and eBPF-based runtime defense. The sector is **moderately concentrated at the enterprise top end**—where major platform consolidators like Palo Alto Networks, CrowdStrike, Fortinet, Datadog, and Wiz capture significant market share—while remaining **vibrant and moderately fragmented** across specialized runtime, eBPF, and developer-first open-source tooling.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Trivy](https://github.com/aquasecurity/trivy)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive, fast open-source security scanner for container images, filesystems, Git repositories, Kubernetes clusters, and IaC configurations.

- **[Firecracker](https://github.com/firecracker-microvm/firecracker)** [![GitHub_Stars](https://img.shields.io/github/stars/firecracker-microvm/firecracker?style=social&color=white)](https://github.com/firecracker-microvm/firecracker/stargazers)  
  Open-source Virtual Machine Monitor (VMM) created by AWS for running ultra-lightweight, strongly isolated microVMs for serverless and multi-tenant workloads.

- **[Cilium](https://github.com/cilium/cilium)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  eBPF-based networking, observability, and L3–L7 security policy enforcement with transparent encryption and identity-aware microsegmentation.

- **[osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered operating system instrumentation and monitoring framework exposing Linux, macOS, and Windows workload state as relational tables.

- **[gVisor](https://github.com/google/gvisor)** [![GitHub_Stars](https://img.shields.io/github/stars/google/gvisor?style=social&color=white)](https://github.com/google/gvisor/stargazers)  
  Application kernel written in Go that provides an additional sandboxed isolation boundary between containerized workloads and the host Linux kernel.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Open-source XDR and SIEM platform providing unified endpoint, cloud workload, container, and Kubernetes threat detection and compliance monitoring.

- **[Grype](https://github.com/anchore/grype)** [![GitHub_Stars](https://img.shields.io/github/stars/anchore/grype?style=social&color=white)](https://github.com/anchore/grype/stargazers)  
  Fast vulnerability scanner by Anchore for container images, filesystems, and SBOMs.

- **[Kubescape](https://github.com/kubescape/kubescape)** [![GitHub_Stars](https://img.shields.io/github/stars/kubescape/kubescape?style=social&color=white)](https://github.com/kubescape/kubescape/stargazers)  
  CNCF-incubating Kubernetes security platform providing risk analysis, NSA/MITRE posture hardening, eBPF-driven runtime relevancy filtering, and RBAC visualization.

- **[Clair](https://github.com/quay/clair)** [![GitHub_Stars](https://img.shields.io/github/stars/quay/clair?style=social&color=white)](https://github.com/quay/clair/stargazers)  
  Open-source project for static analysis of vulnerabilities in OCI and Docker application containers, widely used in enterprise container registries.

- **[Syft](https://github.com/anchore/syft)** [![GitHub_Stars](https://img.shields.io/github/stars/anchore/syft?style=social&color=white)](https://github.com/anchore/syft/stargazers)  
  CLI tool and library by Anchore for generating Software Bills of Materials (SBOMs) from container images and filesystems.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF-graduated cloud-native runtime security engine that parses Linux kernel syscalls via eBPF and kernel modules to detect anomalous container and host behavior in real time.

- **[Kata Containers](https://github.com/kata-containers/kata-containers)** [![GitHub_Stars](https://img.shields.io/github/stars/kata-containers/kata-containers?style=social&color=white)](https://github.com/kata-containers/kata-containers/stargazers)  
  Open-source container runtime building lightweight virtual machines that feel and perform like containers while providing hardware-enforced workload isolation.

- **[Kyverno](https://github.com/kyverno/kyverno)** [![GitHub_Stars](https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white)](https://github.com/kyverno/kyverno/stargazers)  
  Kubernetes-native policy engine allowing security teams to validate, mutate, and enforce workload hardening rules as standard Kubernetes resources.

- **[kube-bench](https://github.com/aquasecurity/kube-bench)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/kube-bench?style=social&color=white)](https://github.com/aquasecurity/kube-bench/stargazers)  
  Open-source security auditing tool checking whether Kubernetes clusters are deployed securely against CIS Kubernetes Benchmarks.

- **[Project Calico](https://github.com/projectcalico/calico)** [![GitHub_Stars](https://img.shields.io/github/stars/projectcalico/calico?style=social&color=white)](https://github.com/projectcalico/calico/stargazers)  
  Cloud-native networking and network security solution for containers, virtual machines, and native host-based workloads.

- **[Pixie](https://github.com/pixie-io/pixie)** [![GitHub_Stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers)  
  CNCF open-source observability tool for Kubernetes applications using eBPF for zero-instrumentation telemetry and runtime visibility.

- **[Sigstore (Cosign)](https://github.com/sigstore/cosign)** [![GitHub_Stars](https://img.shields.io/github/stars/sigstore/cosign?style=social&color=white)](https://github.com/sigstore/cosign/stargazers)  
  Cryptographic container image signing, verification, and storage in OCI registries before workloads execute.

- **[Tetragon (Cilium)](https://github.com/cilium/tetragon)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers)  
  eBPF-based security observability and runtime enforcement engine from the Cilium project capable of blocking malicious syscalls and network activity synchronously in-kernel.

- **[kube-hunter](https://github.com/aquasecurity/kube-hunter)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/kube-hunter?style=social&color=white)](https://github.com/aquasecurity/kube-hunter/stargazers)  
  Open-source penetration testing tool that hunts for security weaknesses and exposed workloads in Kubernetes clusters.

- **[Parca](https://github.com/parca-dev/parca)** [![GitHub_Stars](https://img.shields.io/github/stars/parca-dev/parca?style=social&color=white)](https://github.com/parca-dev/parca/stargazers)  
  Continuous eBPF-based profiling for analyzing CPU, memory, and workload performance/anomalies with low overhead.

- **[Tracee (Aqua Security)](https://github.com/aquasecurity/tracee)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers)  
  Linux runtime security and forensics tool leveraging eBPF to trace system calls, detect container escape patterns, and capture security events.

- **[OPA Gatekeeper](https://github.com/open-policy-agent/gatekeeper)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/gatekeeper?style=social&color=white)](https://github.com/open-policy-agent/gatekeeper/stargazers)  
  CNCF-graduated customizable admission webhook for Kubernetes enforcing Rego-based security policies on pods, images, and workload privileges before deployment.

- **[KubeArmor](https://github.com/kubearmor/KubeArmor)** [![GitHub_Stars](https://img.shields.io/github/stars/kubearmor/KubeArmor?style=social&color=white)](https://github.com/kubearmor/KubeArmor/stargazers)  
  Cloud-native runtime security enforcement system using eBPF and Linux Security Modules (LSM) to restrict process, file, and network behavior at the kernel level.

- **[NeuVector (SUSE Security)](https://github.com/neuvector/neuvector)** [![GitHub_Stars](https://img.shields.io/github/stars/neuvector/neuvector?style=social&color=white)](https://github.com/neuvector/neuvector/stargazers)  
  Full-lifecycle open-source container security platform featuring deep packet inspection (DPI) container firewalls, zero-trust process/file baselines, and DLP.

- **[Falcosidekick](https://github.com/falcosecurity/falcosidekick)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falcosidekick?style=social&color=white)](https://github.com/falcosecurity/falcosidekick/stargazers)  
  Companion daemon for routing real-time Falco runtime security alerts to Slack, PagerDuty, Kafka, and SIEM pipelines.

> **💡 Frameworks for building custom systems**: Combine **Falco** or **Tetragon**, **Trivy + Kyverno**, **Cilium**, and **Wazuh** for a zero-lock-in, defense-in-depth Cloud Workload Protection stack.

---

## 🤝 How to Contribute

1. Fork the repository.
2. Add or edit entries in `README.md` (follow the existing table/list format).
3. Include: name, official link, concise 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a Pull Request with a short explanation.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Kernel-level eBPF and LSM enforcement policies should be thoroughly tested in audit/monitor mode before enabling inline blocking in production workloads.
- Self-hosted open-source security stacks require continuous threat-rule updates, CVE feed synchronization, and tamper-resistant alert forwarding.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Workload-Protection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Workload-Protection&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome Cloud Workload Protection**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your DevSecOps, SRE, and cloud security peers
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for DevSecOps engineers, SREs, platform teams, and cloud security architects.**  
Let's make cloud workload protection more transparent, deterministic, and open.
