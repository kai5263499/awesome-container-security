awesome-container-security [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

------------------------------------------------------------------------------------------

A collection of container related security resources

* [**Image**](#image)

* [**Build Management**](#build-management)

* [**Networking/Runtime**](#networkingruntime)

* [**Security profiles**](#security-profiles)

* [**Exploits**](#exploits)

* [**Honeypots**](#honeypots)

* [**Training**](#training)

* [**Presentations/Posts/Articles**](#presentationspostsarticles)

------------------------------------------------------------------------------------------

## Image

------------------------------------------------------------------------------------------
### [Deepfence Runtime Threat Mapper](https://github.com/deepfence/ThreatMapper)
* Identify vulnerabilities in running containers, images, hosts and repositories

### [Dagda](https://github.com/eliasgranderubio/dagda/)
* Static image analysis tool

### [Understanding and Hardening Linux Containers](https://web.archive.org/web/20221127014042/https://www.nccgroup.com/globalassets/our-research/us/whitepapers/2016/april/ncc_group_understanding_hardening_linux_containers-1-1.pdf)
* The "War and Peace" of container security (NCC Group whitepaper, archived copy)

### [Security Assurance Requirements for Linux Application Container Deployments](https://nvlpubs.nist.gov/nistpubs/ir/2017/NIST.IR.8176.pdf)
* Department of commerce guidance on container security

### [Dramatically Reducing Software Vulnerabilities](https://nvlpubs.nist.gov/nistpubs/ir/2016/NIST.IR.8151.pdf)
* NIST guidance on reducing software vulnerabilities
* [NIST security content automation protocol](https://csrc.nist.gov/projects/security-content-automation-protocol)
* [Extensible Configuration Checklist Description Format (XCCDF)](https://csrc.nist.gov/projects/security-content-automation-protocol/specifications/xccdf) - Goes along with the SCAP link above for specifying a security template that containers should conform to

### [Clair](https://github.com/quay/clair)
* Static vulnerability analysis for container images, originally from CoreOS and now maintained by the Quay project
* [Clair: The Container Image Security Analyzer (by Joey Schorr & Quentin Machu)](https://www.youtube.com/watch?v=Kri67PtPv6s) - Presentation about the Clair platform
* [A more polished presentation of Clair at CoreOS Fest 2016](https://www.youtube.com/watch?v=YDCa51BK2q0)

### [Actuary](https://github.com/diogomonica/actuary)
* Automated security profiling for Docker image
* [drydock](https://github.com/zuBux/drydock) - Inspired by docker-bench-security with the ability to apply custom security profiles
* [Docker Bench for Security](https://github.com/docker/docker-bench-security) - One of the first security linting utilities for Docker

### [Buildah](https://github.com/podman-container-tools/buildah)
* [Introduction](https://projectatomic.io/blog/2017/06/introducing-buildah/)
* Docker image building framework

### [Packer](https://developer.hashicorp.com/packer/integrations/hashicorp/docker/latest/components/builder/docker)
* Packer builds Docker containers without the use of Dockerfiles. By not using Dockerfiles, Packer is able to provision containers with portable scripts or configuration management systems that are not tied to Docker in any way. It also has a simple mental model: you provision containers much the same way you provision a normal virtualized or dedicated server.

### [LinuxKit](https://github.com/linuxkit/linuxkit)
* A toolkit for building custom minimal, immutable Linux distributions

### [Grafeas](https://github.com/grafeas/grafeas)
* An open-source API to audit and govern your software supply chain

### [Atomic Reactor](https://github.com/containerbuildsystem/atomic-reactor)
* Python library that extends docker build. It's part of the Red Hat Atomic project so it's rather opinionated

### [Containers Internals Lab](https://github.com/fatherlinux/container-internals-lab)
* A series of exercises that provide a deep dive into the internals of containers. Also has a good SELinux training component

### [Anchore](https://anchore.com/platform/)
* Commercial software supply chain security platform built on its open source tools
* Open source [Syft](https://github.com/anchore/syft) (SBOM generation) and [Grype](https://github.com/anchore/grype) (vulnerability scanning)

### [vens](https://github.com/venslabs/vens)
* Prioritize vulnerabilities by real risk, not just CVSS. Takes a Trivy or Grype scan and scores each CVE based on your system's actual context.

### [Alpine CVE Check](https://github.com/tomwillfixit/alpine-cvecheck)
* Specialized CVE scanner

### [Banyan Collector: A framework to peek inside containers](https://github.com/banyanops/collector)
* Framework for peering inside docker images. Useful for rolling your own image scanning system

### [Container Image Provenance Checker](https://github.com/edilec/container-image-provenance-checker)
* Offline, read-only CLI that checks an exported OCI image manifest and Ed25519-signed provenance bundle against a caller-supplied trust policy. It does not pull images or verify live registries.

### [php2shell-check](https://github.com/hoehyeonlab/php-cve-2026-109618-check)
* Read-only checker for PHP CVE-2026-109618/109619 (php2shell) that runs on the host and inside every running Docker container, finding vulnerable PHP that host package checks miss. CI-friendly exit codes.

### [Draugr](https://github.com/draugr-dev/draugr)
* Scans container images with Trivy (Grype opt-in) alongside dependency, secrets, SAST and IaC scanners, all configured in one YAML descriptor.
* Ranks each finding P1 to P4 by severity and by the exposure and criticality declared for the component that ships the image. Signals turned on in the descriptor move the severity: a CVE on CISA's KEV list or a malicious package goes straight to critical, and a high EPSS score raises a finding one band.
* Turns findings into actions grouped by the work: bump a dependency, wait for a release, rotate a credential and so on, each with the number of findings it clears.

### [Stackurity](https://github.com/stackurity/stackurity)
* Open-source (Apache-2.0), self-hosted software inventory and vulnerability management. Inventories container images from a registry reference with the bundled Syft (no Docker daemon needed), the images of running Docker containers through an opt-in host agent, and the images Kubernetes workloads run, by digest, through a read-only in-cluster reporter.
* Matches components against OSV and distribution advisories, flags end-of-life OS and runtime versions, and prioritises findings using CISA KEV, EPSS and whether a workload is exposed outside the cluster.
* Imports CycloneDX and SPDX SBOMs and OpenVEX or CycloneDX VEX, and recommends the version to upgrade to for each vulnerable component.

### [suppline](https://github.com/daimoniac/suppline)
* Open-source (Apache-2.0), self-hosted gate for the third-party images a Kubernetes cluster runs. Mirrors them into your own registry and scans every digest with Trivy, again on an interval and on the day CISA adds one of its CVEs to the KEV catalog.
* Fails images with critical or known-exploited CVEs or known-malicious packages (ossf/malicious-packages). Exceptions are VEX statements in Git that expire.
* Signs the verdict, SBOM and vulnerability report with cosign, and generates the Kyverno policies that verify them at admission and point pods at the mirror.

### [peek-quantum](https://github.com/xmpuspus/peek-quantum)
* Checks whether common tools inside a container image, such as curl, git and Python, offer post-quantum key exchange when they connect. One shell file, also a GitHub Action.

### [Vulnerability in a Box (VIB)](https://github.com/matijazezelj/vib)
* Open-source (MIT), self-hosted Docker Compose stack that scans the images of running containers with Trivy on a schedule, on one or more Docker hosts, and stores the results in VictoriaMetrics.
* Grafana dashboard with the severity trend, vulnerabilities per image, critical and high CVEs linked to NVD, and images whose last scan failed.
* The scanner mounts the Docker socket by default, which is equivalent to root on the host. It can use a remote daemon or a restricted Docker API proxy instead.

### [qnsqy-cbom](https://github.com/quantumsequrity/qnsqy-cbom)
* Open-source (Apache-2.0) command line scanner that lists the cryptography inside a container image: libraries, keys, certificates, settings, code and compiled programs, with the layer and the file. It reads the output of `docker save` and works offline.
* Says what is classical, weak or post-quantum already, and writes a Cryptography Bill of Materials (CBOM) in CycloneDX or SPDX, or SARIF.

### Commercial solutions
* [Aqua](https://www.aquasec.com/) - Full lifecycle container security management platform. Its scanner, [Trivy](https://github.com/aquasecurity/trivy), is open source

------------------------------------------------------------------------------------------

### [BloodVessel](https://github.com/z99wE/BloodVessel)
* Native container engine written in the Blood language that verifies OCI image artifacts by canonical SHA-256 digest and size, keeps a content-addressed blob store that re-hashes on every read, and assembles verified rootfs bundles — one ~0.8 MB static binary, no daemon.

## Build Management

------------------------------------------------------------------------------------------

### [Chef Habitat](https://community.chef.io/tools/chef-habitat)
* Source to deployment framework. An alternative to Kubernetes and Spinnaker. I include it here because it implements a concept of trusted images and dependency management

### [HimitsuShell](https://github.com/HimitsuShell/HimitsuShell)
* Compiles shell scripts into obfuscated binaries to protect proprietary build logic and scripts inside container images. (alternative to shc)

### Commercial solutions
* [Docker Hub](https://hub.docker.com) - Image registry with a free tier, image signing (Docker Content Trust) and vulnerability scanning

------------------------------------------------------------------------------------------

## Networking/Runtime

------------------------------------------------------------------------------------------
### [kubeadm](https://github.com/kubernetes/kubeadm)
* Bootstraps Kubernetes clusters with secure defaults such as TLS bootstrapping and RBAC

### [Secure Container Isolation: Problem Statement & Solution Space](https://docs.google.com/document/d/1QQ5u1RBDLXWvC8K3pscTtTRThsOeBSts_imYEoRyw8A/edit#heading=h.ypyhxoaw8f95)
* Comprehensive guide from Google engineers on securing and isolating containers

### [gVisor](https://github.com/gvisor/gvisor)
* User-space kernel designed to provide better isolation/sandboxing of containers

### [IronClaw](https://github.com/IronSecCo/ironclaw)
* gVisor-isolated runtime that sandboxes AI agent tool-calls, with an approval gateway, encrypted task queues, and signed, attested builds

### [Cilium](https://github.com/cilium/cilium)
* Network policy enforcement based on eBPF
* [Cilium - Container Security and Networking Using BPF and XDP - Thomas Graf, Covalent](https://www.youtube.com/watch?v=CcGtDMm1SJA) - Presentation of Cilium by its creator

### [Linux Monitoring at Scale with eBPF (Brendan Gregg & Alex Maestretti)](https://www.youtube.com/watch?v=44nV6Mj11uw)
* bSides SF 2017 talk about container monitoring at Netflix using eBPF

### [Calico](https://www.tigera.io/project-calico/)
* Security enforcement for [Flannel](https://github.com/flannel-io/flannel) SDN

### [Kube2IAM](https://github.com/jtblin/kube2iam)
* Apply Amazon Identity Management roles to Kubernetes Pods

### [Envoy](https://www.envoyproxy.io/)
* Sidecar and security enforcement system used at Lyft

### [segspec](https://github.com/dormstern/segspec)
* Extracts network dependencies from application config files and generates Kubernetes NetworkPolicies with evidence tracing

### [Scope](https://github.com/weaveworks/scope)
* Realtime metrics gathering across the cluster

### [Whispers in the Hyper-space: High-speed Covert Channel Attacks in the Cloud](https://www.usenix.org/conference/usenixsecurity12/technical-sessions/presentation/wu)
* An exploration of covert channels (USENIX Security 2012 paper)

### [Setting the Record Straight: containers vs. Zones vs. Jails vs. VMs](https://blog.jessfraz.com/post/containers-zones-jails-vms/)
* Contains an interesting point about how containers that share network namespaces can snoop on each other's traffic

### [Docker Layer 2 ICC Bug](https://github.com/brthor/docker-layer2-icc)
* Containers are able to send raw ethernet frames to other containers with inter-container communication disabled

### [Brood Box](https://github.com/stacklok/brood-box)
* CLI tool for running coding agents (Claude Code, Codex, OpenCode) inside hardware-isolated microVMs with workspace snapshot isolation, egress control, and MCP authorization

### [Tracekit](https://github.com/Cygnux-Labs/Tracekit)
* Records AI agents' tool calls from outside the agent's container: a signer in a sidecar with its own uid, or a central service agents reach with their projected service-account tokens, allows, denies or holds each call for a person and signs every call and decision into a hash-chained log that verifies offline
* [Tracekit with Kubernetes agent-sandbox](https://github.com/Cygnux-Labs/Tracekit/wiki/Integrations-Agent-Sandbox) - The signer runs in its own namespace, and the agent's run still verifies after its Sandbox is deleted

### [Mudroom](https://github.com/Kernel-Hunter/mudroom)
* Experimental coding-agent sandbox using per-session Linux VMs via Apple's container on Apple-silicon Macs, or Docker/Podman containers (shared host kernel on Linux). Runs on project copies, using copy-on-write where supported, and offers diff review and selective apply.
* Locked mode uses a destination-allowlist proxy; the Apple backend adds a guest firewall. Docker/Podman sessions share an internal network and unauthenticated proxy sidecars, allowing concurrent sessions to use each other's proxy policies. Credentials remain accessible to the agent and runtime, allowed destinations can receive project data, and open mode disables filtering.

### [KubeStellar Console](https://github.com/kubestellar/console)
* Multi-cluster Kubernetes dashboard with AI-powered operations, real-time observability, and CNCF project integrations across edge and cloud clusters.

### [Sockguard](https://github.com/CodesWhat/sockguard)
* Default-deny Docker socket proxy that filters API calls by method and path, inspects request bodies and writes JSON audit logs.

### Commercial solutions
* [StackRox](https://github.com/stackrox/stackrox) - Container security solution with adaptive threat protection. Open source upstream of Red Hat Advanced Cluster Security
* [NeuVector](https://github.com/neuvector/neuvector) - Continuous network security. Open source; commercial support from SUSE

------------------------------------------------------------------------------------------

## Security profiles

------------------------------------------------------------------------------------------

### [bane](https://github.com/genuinetools/bane)
* AppArmor profile generator for Docker containers

### [Container security as explained by the three pigs](https://www.youtube.com/watch?v=giFKMsIH4b0)
* [Bringing new security features to Docker](https://opensource.com/business/14/9/security-for-docker)
* [The Container Coloring Book](https://github.com/fedoradesign/coloringbook-containers/blob/master/Print-Ready/Web.pdf)

### [SELinux for Mere Mortals](https://www.youtube.com/watch?v=cNoVgDqqJmM)
* A gentle introduction to Security Enhanced Linux

### [SELinux is no Longer an Option](https://www.youtube.com/watch?v=dtclmj3H7ZU)

### [Firejail](https://github.com/netblue30/firejail)
* Linux namespaces and seccomp-bpf sandbox. Also works with GUI apps

### [Docker SELinux Capabilities reference](https://docs.docker.com/engine/containers/run/#runtime-privilege-and-linux-capabilities)
* A handy list of capabilities that are enabled by default in Docker

### [Detailed post about SELinux Capabilities](https://forums.grsecurity.net/viewtopic.php?f=7&t=2522)
* An SELinux deep dive

### [What capabilities do I really need in my container?](https://web.archive.org/web/20220603204633/https://danwalsh.livejournal.com/76358.html)
* Blog post about figuring out what capabilities a container needs (archived copy)

### [Secure Your Containers with this One Weird Trick](https://www.redhat.com/en/blog/secure-your-containers-one-weird-trick)
* Spoiler, it's using SELinux

### [Falco](https://www.sysdig.com/opensource/falco)
* Open source container security monitoring
* [Technical discussion](https://www.sysdig.com/blog/selinux-seccomp-falco-technical-discussion)
* [WTF, My Container Just Spawned a Shell - Jorge Salamero Sanz, Sysdig](https://www.youtube.com/watch?v=LPgjLzFcFVU)

### [Getting towards real sandbox containers](https://blog.jessfraz.com/post/getting-towards-real-sandbox-containers/)

### [Bubblewrap](https://github.com/containers/bubblewrap)

### [Subgraph](https://subgraph.com/)
* Bills itself as an adversary resistant computing platform. Under the hood the idea is to run containers in user space

### [Linux Containers in 500 Lines of Code](https://blog.lizzie.io/linux-containers-in-500-loc.html)
* An exercise that also takes you through the nitty gritty details of capabilities management

------------------------------------------------------------------------------------------

## Exploits

------------------------------------------------------------------------------------------

### [Threat Alert: Kinsing Malware Attacks Targeting Container Environments](https://www.aquasec.com/blog/threat-alert-kinsing-malware-container-vulnerability)
* From the intro: "We've been tracking an organized attack campaign that targets misconfigured open Docker Daemon API ports. This persistent campaign has been going on for months, with thousands of attempts taking place nearly on a daily basis."

### [Darkmoon](https://github.com/ASCIT31/Dark-Moon)
* Open-source autonomous AI pentest platform with offensive coverage of containers and Kubernetes, orchestrating 80+ tools with an evidence trail per finding

### [harpoon](https://github.com/ProfessionallyEvil/harpoon)
* Post exploitation framework

### [waitid](https://salls.github.io/Linux-Kernel-CVE-2017-5123/)
* CVE-2017-5123
* Privilege escalation using the waitid syscall. Detailed write-up of the exploit

### [nsenter](https://www.coderwall.com/p/xwbraq/attach-to-your-docker-containers-with-ease-using-nsenter)
* This isn't an exploit but it allows a user to access the host VM if run in privileged mode

### [Dirty COW](https://dirtycow.ninja/)
* CVE-2016-5195
* Privilege escalation vulnerability in Linux kernel
* [Proof of concept](https://github.com/scotty-c/dirty-cow-poc)
* [Proof of concept collection](https://github.com/dirtycow/dirtycow.github.io/wiki/PoCs)
* [Dirty COW and why lying is bad even if you are the Linux kernel](https://chao-tic.github.io/blog/2017/05/24/dirty-cow)

### [Docker CVE List](https://www.cvedetails.com/vulnerability-list/vendor_id-13534/product_id-28125/Docker-Docker.html)
* List of known security vulnerabilities for Docker

### [Three Overlooked Lessons about Container Security](https://thenewstack.io/three-overlooked-lessons-container-security/)
* Outlines an interesting spear-phishing attack on image maintainers

### [Docker Scan](https://github.com/cr0hn/dockerscan)
* Image scanning system with a red-team focus of exploitation

### [Twitter Vine Source Code Dump](https://avicoder.me/2016/07/22/Twitter-Vine-Source-code-dump/)
* A case study of a vulnerable private registry

------------------------------------------------------------------------------------------

## Honeypots

------------------------------------------------------------------------------------------

### [How I capture and monitor Wordpress attacks](https://medium.com/@misc_heading/how-i-capture-and-monitor-wordpress-attacks-ceda512b07)
* Capturing exploit attempts by emulating a Wordpress box

### [DShield](https://github.com/xme/dshield-docker)
* Docker container running cowrie with DShield output enabled

### [Dockerpot](https://www.itinsight.hu/blog/posts/2015-05-04-creating-honeypots-using-docker.html)
* Fairly old but a great idea for platform to build honeypots

### [Krawl](https://github.com/BlessedRebuS/Krawl)
* Web honeypot shipped as a container image, with fake login pages and canary tokens

------------------------------------------------------------------------------------------

## Training

------------------------------------------------------------------------------------------

### [RansomLeak Cloud and Container Security Exercises](https://ransomleak.com/catalogue/cloud-security/)
* Free, hands-on cloud, container, Kubernetes and IaC security exercises with no sign-up

------------------------------------------------------------------------------------------

## Presentations/Posts/Articles

------------------------------------------------------------------------------------------
### [Pets, cattle and insects](https://www.packtpub.com/en-us/learning/how-to-tutorials/pets-cattle-analogy-demonstrates-how-serverless-fits-software-infrastructure-landscape/)
* An extension of the helpful cattle and pets analogy
### [OWASP Kubernetes Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Kubernetes_Security_Cheat_Sheet.html)
* One of the many cheat sheets in the OWASP series, providing insight into the security of various components and capabilities of Kubernetes
### [Capability based sandboxing](https://archive.fosdem.org/2016/schedule/event/capsicum/)
* The author presents the intriguing notion of applying the microservices approach to containers where you divide an application apart by capabilities
* [Awesome Object Capabilities](https://github.com/dckc/awesome-ocap) - A language-level implementation of the capability based sandboxing methodology
* [Linux port of Capsicum](https://github.com/google/capsicum-linux) related to this [LWN post](https://lwn.net/Articles/604287/)
### [Introduction to Container Security](https://www.youtube.com/watch?v=ABFmXCGJlo8)
### [GoDaddy's Production Kubernetes Story & Moving Target Defense in Container Envs](https://www.youtube.com/watch?v=2nisq0stz-s)
### [Container Security Round Table](https://www.youtube.com/watch?v=eY0wIj7lsEw)
### [Secure Substrate: Least Privilege Container Deployment](https://www.youtube.com/watch?v=iHQCVFMBdCA)
### [A Docker Image Walks Into a Notary](https://www.youtube.com/watch?v=JvjdfQC8jxM)
### [Docker Security Deep Dive - Docker Track](https://www.youtube.com/watch?v=tL4IYSKu7ZU)
* Securing the image pipeline from creation to delivery
### [Scaling Application Defense with Intent Based Security - Michael Withrow (Twistlock)](https://www.youtube.com/watch?v=970keZ7VfCg)
* A security model to match the deployment model of many orchestration utilities
### [Container Performance Analysis](https://www.youtube.com/watch?v=bK9A5ODIgac)
* Container performance analysis at Netflix. Covers similar material to the BSides talk listed above
* [Evolution of Container Usage at Netflix](https://netflixtechblog.com/the-evolution-of-container-usage-at-netflix-3abfc096781b) - Also provides insight into container monitoring, logging, and security at Netflix.
### [Docker Networking in Production at Visa](https://www.youtube.com/watch?v=k3SeQPt0f0o)
* Chief Systems Architect Sasi Kannappan describes how Docker is used at Visa
### [The Golden Ticket- Docker and High Security Microservices - Black Belt Track](https://www.youtube.com/watch?v=346WmxQ5xtk)
### [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
* Common Docker security mistakes and how to harden the daemon, images and containers
### [Dance Madly on the Lip of a Volcano](https://www.youtube.com/watch?v=sNjylW8FV9A)
* Balancing moving fast and breaking things with securing against vulnerabilities
### [Making Security Invisible - Jessica Frazelle - JOTB17](https://www.youtube.com/watch?v=BuFTHOgsgAY)
* Great presentation on sandboxing containers
### [Vulnerability Exploitation In Docker Container Environments](https://www.youtube.com/watch?v=77-jaeUKH7c)
### [Docker Security Best Practices](https://dev.to/pbnj/docker-security-best-practices-45ih)
### [Kubernetes Security Best Practices](https://dev.to/pbnj/kubernetes-security-best-practices-hlk)
### [Podman Checkpoint CVE: How a Sandbox Bypass Works](https://devtoolhub.com/podman-checkpoint-cve-sandbox-bypass/)
### [Docker vs. Podman vs. Plain systemd: The Choice Is Who Holds Root](https://www.grep.tips/articles/docker-vs-podman-vs-systemd)
* Compares Docker's root daemon and docker group, rootless and daemonless Podman with Quadlet, and systemd-nspawn by who holds root and what each gives up
### [Paranoia Is Baseline Now: Security in the AI Era](https://depot.dev/blog/paranoia-is-baseline-now)
* Sorts Linux kernel hardening steps by what each one costs, using five 2026 local privilege escalation bugs as examples
