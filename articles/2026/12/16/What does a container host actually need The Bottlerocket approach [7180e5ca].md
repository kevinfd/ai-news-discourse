---
id: "7180e5ca2cc22171"
title: "What does a container host actually need? The Bottlerocket approach"
url: "https://thenewstack.io/bottlerocket-minimal-container-os"
link: "https://thenewstack.io/bottlerocket-minimal-container-os"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-16T14:30:00Z"
published_date: "2026-12-16"
collected_at: "2026-12-17T13:03:29Z"
authors: ["Viral Vrajlal Hirani"]
language: "en"
summary: "Containers were supposed to make the machine underneath fade into the background. You package your application once, ship it anywhere, and stop worrying about what’s on the host. That mostly worked for the container, but the node underneath it didn’t get the memo: provision a Kubernetes node and you still inherit a full general-purpose Linux distribution, with a package manager, a shell, an SSH…"
tags: ["Containers", "Linux", "Security", "sponsor-aws-marketplace", "sponsored-post-contributed"]
orgs: ["Amazon", "Nvidia"]
topics: ["models & research", "products & launches", "business & funding", "chips & infrastructure"]
content_source: "summary"
word_count: 2148
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# What does a container host actually need? The Bottlerocket approach

The New Stack · Viral Vrajlal Hirani · 2026-12-16

Containers were supposed to make the machine underneath fade into the background. You package your application once, ship it anywhere, and stop worrying about what’s on the host. That mostly worked for the container, but the node underneath it didn’t get the memo: provision a Kubernetes node and you still inherit a full general-purpose Linux distribution, with a package manager, a shell, an SSH server, dozens of services your containers never touch. You slimmed everything down to a tidy container image, then landed it on an OS you still have to secure, patch every time a CVE lands, and keep identical across the fleet. 

 Bottlerocket is a free, open-source Linux OS built to do only one job: run containers. It brings the same discipline you applied to your containers down to the host itself: only what a container host needs, nothing it doesn’t. Less to secure, less to patch, less that can drift from one node to the next. 

 “Bottlerocket starts from the opposite question: not ‘what might someone run?’ but ‘what does a container host actually need?'” 

 A general-purpose Linux distribution is built to run anything: a web server, a database, someone’s cron jobs, your containers. On a container host, most of that is weight you carry but never use. Bottlerocket starts from the opposite question: not “what might someone run?” but “what does a container host actually need?” The list is short: 

 The Linux kernel. 

 An init system, which manages the boot sequence. 

 A container runtime, which handles each container’s lifecycle. 

 An orchestrator agent, such as the kubelet for Kubernetes or the Amazon ECS agent, which takes instructions from the orchestrator (the system that places containers on hosts). 

 An API to configure the operating system 

 Figure 1 shows how a Bottlerocket host is organized. 

 Bottlerocket comes in variants, each built for a specific orchestrator, version, and hardware, such as aws-k8s-1.37 (Kubernetes 1.37 on AWS) or an Nvidia variant for GPU nodes. Three design choices shape how you work with it: 

 You configure it through an API, not by editing files. You write settings in TOML and pass them in EC2 user data or with the apiclient tool, and they carry over across updates. 

 Updates replace the whole OS at once. An update writes a full, signed image to a second partition and the host restarts into it. If the new kernel fails to boot, the bootloader rolls back to the previous image. 

 You get in through host containers, not SSH. The control container connects to AWS Systems Manager, and the admin container provides deeper access when you enable it. 

 Bottlerocket is open source, dual-licensed under Apache-2.0 and MIT, and developed on GitHub, where design discussions, issues, and code reviews all happen in public. The OS is built from public package kits using a build tool called Twoliter . AWS services that run on Bottlerocket build their variants with the same tools, and you can use them too if you need a package or setting the official variants don’t include. See Build a custom Bottlerocket AMI variant for a walkthrough. 

 Why it matters 

 Stripping the host down isn’t the goal in itself. It’s what the smaller host buys you, and it comes down to three things: less to attack, less to chase, and less to wait on. 

 Less to attack 

 Every package on a host is code that can introduce risk and that you have to patch when an issue turns up. That matters more than ever in 2026, as AI-assisted tools find vulnerabilities faster and disclosed CVEs keep climbing. Ship less software, and there’s simply less to watch, and less to remediate when the next CVE lands. On top of that smaller base, Bottlerocket turns on protections by default that you’d otherwise set up and maintain yourself: a read-only root filesystem verified at every read, SELinux in enforcing mode, and no shell or SSH left running for someone to reach. You inherit that posture rather than building it. 

 Less to chase 

 On a package-based host, two machines patched on different days can drift into running different software, and that drift is what you end up debugging when one node misbehaves, and the others don’t. Bottlerocket avoids this: every host on a given version runs the same image, so nothing drifts apart. Just as important, you don’t have to build the machinery to keep nodes current: Amazon Elastic Kubernetes Service (EKS) managed node groups, Karpenter , Amazon EKS Auto Mode , and the open-source Bottlerocket update operator can all roll nodes to new images for you. 

 Less to wait on 

 Fewer services to start means less time between “instance launched” and “workload running.” When a cluster scales out under load, that startup time is the gap you’re waiting on, and a host that boots only what a container host needs gets there faster. Bottlerocket has also kept cutting the remaining startup time over the last year; more on that in What’s new. 

 These are some of the reasons several AWS services, including AWS Fargate, Amazon EKS Auto Mode, and Amazon Bedrock Mantle, run on Bottlerocket. 

 Things that surprise first-time users 

 If you come from a general-purpose distribution, a few things about Bottlerocket will feel wrong at first. Each one is deliberate, and each one is a day-one instinct you’ll unlearn quickly. 

 You can’t SSH in. The first time a node acts up, you’ll reach for SSH, and there’s nothing to connect to: no SSH server, no shell on the host. It feels wrong for about a day. Then the logic lands: nothing to log into is nothing for an attacker to land on, and no one making one-off changes by hand means every node stays identical. When you do need to dig in, the admin container gives you a way in, so you’re never actually stuck (see below). 

 Changes made as root don’t last. In the admin container, sheltie gives you a root shell on the host. Most changes you make there are gone after the host restarts, which is the point: the host returns to its known state rather than drifting from whatever someone last did by hand. 

 You change settings through the API, not files. Kernel parameters, for example, go in settings.kernel.sysctl, not /etc/sysctl.conf. That keeps a node’s configuration declarative and reproducible, not a pile of hand-edits no one remembers making. 

 There’s no package manager. You can’t install software onto a running host: there’s no yum or apt. Anything extra goes in when the image is built, or runs as a container alongside your workload. It’s a strange constraint coming from a general-purpose distro, and it’s exactly why every host on a given version is identical, down to the byte. 

 You collect logs with logdog . Run logdog in the admin container to get one archive of host logs for a support case, instead of hunting through files across the system. 

 Bootstrap commands and containers replace boot scripts. Instead of a startup shell script, you run a setup step, such as preparing a local disk, as a bootstrap command or container before your workloads start. 

 “For an OS, boring is a feature: less running means less to secure, less to break, and less to think about.” 

 TL;DR: It’s quiet, and that’s the point . The first time you look around a Bottlerocket host, there’s almost nothing there: no extra services humming, no tools you didn’t ask for. For an OS, boring is a feature: less running means less to secure, less to break, and less to think about. 

 What’s new in the last 12 months 

 Bottlerocket ships a new release every few weeks. Between November 2025 and October 2026, that added up to 18 releases, v1.50.0 through v1.67.0. Most of what landed falls into four themes. For the full list, see the CHANGELOG . 

 Security and supply chain 

 Most of this year’s security work focused on trusting what runs on the node, from the images you pull to the cryptography underneath. 

 Verify images before they run: Container image signature verification is now available on Kubernetes 1.33 through 1.37 variants, with trust policies for every supported verifier plugin (v1.56.0, v1.63.0). 

 Moving FIPS variants to FIPS 140-3 : All FIPS variants moved to Go’s built-in FIPS 140-3 support (v1.54.0), and Nvidia FIPS variants were added for Kubernetes 1.29 through 1.34 (v1.51.0). 

 A compact, read-only root filesystem: Since v1.53.0, every variant uses EROFS, a compressed, read-only Linux filesystem, for the root partition. The OS takes up less space, and it still can’t be changed while the node runs. 

 A software bill of materials in every image: An SBOM lists every software component in the image, so you can see exactly what’s on the node (v1.67.0).  

 A steady patch cadence: Most releases this year included kernel, containerd, or runc security fixes, so you pick them up like any other update. 

 GPU and AI/ML workloads 

 A GPU node isn’t useful until the right driver loads and Kubernetes can see the GPU, and every step in between is a place a node can stall. Bottlerocket’s Nvidia variants have always shipped the driver and device plugin on the image. This year the focus was on what happens after that: 

 Newer drivers across the board: All Nvidia variants moved to the R580 driver branch (v1.53.0). 

 R595 alongside R580, starting with Kubernetes 1.37: Nvidia variants for Kubernetes 1.37 and later ship both the R580 and R595 driver branches. Different GPUs need different branches, and a node that loads the wrong one never becomes Ready, so Bottlerocket detects the GPU at boot and turns on the right one. That’s what lets newer instances like G7, which require R595, work out of the box (v1.66.0). 

 GPU allocation options: Nvidia Multi-Process Service (MPS) support landed in v1.54.0, and opt-in support for the Nvidia DRA driver arrived for Kubernetes 1.34 through 1.37 in v1.66.0. 

 Use DRA instead of the device plugin: You can now turn off the built-in device plugin and use the Nvidia DRA driver instead (v1.63.0). 

 Better placement on large instances: New topology settings help the kubelet keep a workload’s CPUs, memory, and GPUs close together on multi-socket hosts (v1.60.0). 

 AWS Trainium3 support: Bottlerocket now recognizes Trainium3 devices (v1.54.0). 

 Faster from launch to running 

 Fewer services already make Bottlerocket quick to boot. This year the team went after the time that was left: 

 Networking starts earlier: The network stack used to wait for the data partition to be ready. Now it comes up alongside storage setup, so the node reaches the orchestrator sooner ( core-kit #638 ). 

 Faster image pulls: You can now set how many images the kubelet pulls in parallel (v1.51.0), and Kubernetes variants support the SOCI snapshotter’s parallel-pull mode for large layers. 

 Configuration and operations 

 Pull settings from where they already live : apiclient apply now reads from S3, AWS Secrets Manager, and AWS Systems Manager Parameter Store (v1.55.0). 

 Huge pages : Static and transparent huge pages can now be configured through settings (v1.64.0). 

 Registry mirrors in containerd native format: Mirror settings are now written into containerd’s native hosts.toml format (v1.56.0). 

 More kubelet settings: New settings include memory reservation and throttling, PID reservations, image garbage-collection age, and parallel image pulls. 

 Easier troubleshooting: logdog, Bottlerocket’s log collection tool, now captures kernel crash dumps (v1.65.0). 

 New variants and base components 

 Kubernetes 1.35, 1.36, and 1.37 variants shipped through the year, each in standard, Nvidia, FIPS, and Nvidia FIPS flavors. Recent Kubernetes variants run Linux kernel 6.12 or 6.18, containerd 2.1 to 2.3, and systemd 257, and the admin and control containers moved to Amazon Linux 2023 (v1.53.0). 

 Conclusion 

 Containers were supposed to make the machine underneath fade into the background. Bottlerocket is our attempt to finish that job: a host that does less on purpose, so you can focus on shipping, not maintaining the OS beneath your containers. If we’ve done it right, the most exciting thing about your nodes will be how little you think about them. 

 “Nothing to log into is nothing for an attacker to land on, and no one making one-off changes by hand means every node stays identical.” 

 If you use Amazon EKS Auto Mode or AWS Fargate, you’re already running Bottlerocket. For other EKS clusters, choose a Bottlerocket AMI type in a managed node group, or select Bottlerocket in a Karpenter node class. See Create nodes with optimized Bottlerocket AMIs for EKS, or the Amazon ECS quickstart . Try it on a test node group and see what you stop worrying about. Bottlerocket is open source, and its build tools let you create variants for platforms beyond AWS. 

 If something you need is missing, open an issue or start a conversation in GitHub Discussions . Want to contribute? Start with CONTRIBUTING.md and issues labeled “good first issue.” Please report security issues privately through SECURITY.md . 

 Bottlerocket documentation 

 Bottlerocket on GitHub 
 
 The post What does a container host actually need? The Bottlerocket approach appeared first on The New Stack .
