---
id: "80838410f5b927f0"
title: "Show HN: Scuro – A lightweight, security-focused MicroVM engine for Linux"
url: "https://github.com/frizzoot/Scuro"
link: "https://github.com/frizzoot/Scuro"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-26T04:32:09Z"
published_date: "2026-12-26"
collected_at: "2026-12-27T13:03:01Z"
authors: ["frizzx"]
language: "en"
summary: "Hello, I want to share a project I've been working on called Scuro, it's a lightweight security-focused microVM engine for Linux and Scuro Desktop, an optional desktop client for Linux and Windows (WSL2). Today I'm releasing the first alpha, it includes CPU support with one additional step for building the GPU kernel (NVIDIA only). I developed it in private and started with fresh repos for the…"
tags: []
orgs: ["Nvidia", "Intel", "AMD"]
topics: ["chips & infrastructure", "policy & regulation", "products & launches", "agents & coding"]
content_source: "fulltext"
word_count: 1335
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51057430"
score: 10
comments: 2
community: "Hacker News"
---

# Show HN: Scuro – A lightweight, security-focused MicroVM engine for Linux

GitHub · frizzx · 2026-12-26

A lightweight, security-focused microVM engine for Linux.
Scuro brings virtual machine management, network isolation, encrypted storage and access control together in a single system.
Each VM has a policy that defines its resources, what it can access, and which protections it requires.
Scuro includes a command-line interface (CLI) and a terminal dashboard. Scuro Desktop is a graphical app for Linux and Windows 11 with WSL2. It is a separate, optional download and requires an existing Scuro installation. Use it to create VMs, open terminals, copy files, and review network access.
AI agents can inspect VMs through the Model Context Protocol (MCP) server. If you grant permission, they can start and use VMs under saved policies.
- Keep a workspace between sessions. A saved Debian VM keeps installed packages and
project files in its encrypted vault. Create it once and log in with scuro create -connect Debian.
To resume the saved workspace after you stop it, run scuro start Debian.
Create a Debian workspace
- Use a temporary environment. Run a build, test, or file analysis in a separate VM.
scuro try -in task.sh -out result.txt debian -- bash task.sh starts a new Debian VM,
runs the task, copies result.txt to the host, and removes the VM and its vault.
Try one isolated task
- Connect isolated environments. The policy router allows a client VM to reach a
service VM when the client’s routes rule and the service’s listen rule agree.
For a client VM named client, run scuro info client on the host to see why the
router denied a connection. Configure connections between VMs
- Group VMs in a project. Run scuro project create NAME, then create its VMs with scuro create -project NAME LABEL, or add a saved VM with scuro project add NAME VM.
Connect them with scuro project connect NAME FROM TO PORT. Each change checks that the policies allow
exactly what the project lists. Projects
- Use an existing environment. Use scuro import-oci to build a VM image from a
supported container archive. Use scuro import to install an existing VM disk as a
signed Scuro image.
Import an image or disk
- VM manager. Manages running and saved KVM VMs. Each VM runs in a sandboxed QEMU process without a virtual network card or shared folders.
- Policy router. Checks guest connection requests against the VM’s policy and protects authenticated Scuro channels with post-quantum cryptography.
- Secret manager. Stores credentials on the host. The policy router can supply a credential to a specified HTTPS destination.
- Vault manager. Encrypted scratch storage lasts for one run. A vault keeps data across boots. Scuro can bind a vault key to boot measurements and protect backup recovery data with post-quantum cryptography.
- Peer tunnel. Connects VMs on paired hosts over SSH when both policies allow the connection. Peering is experimental.
- Image and kernel manager. Manages guest kernels and images with hybrid Ed25519 and ML-DSA-65 signatures. Scuro verifies native root filesystems and checks release versions at startup.
- GPU broker. Assigns an NVIDIA GPU (GTX 16, RTX 20 or newer) to one VM. Scuro can wipe GPU memory on supported configurations.
- Agent tools. Includes JSON output, scuro exec, a portable skill, and an MCP server
with read-only access by default.
- Terminal dashboard. Shows the host and its VMs. Use it to manage VMs and inspect their policies.
The first public alpha targets CPU-only Debian VMs on x86-64 Linux hosts. Check the host requirements before you install.
Choose a package for your distribution or use the standalone archive. Both include
the signed CPU kernel, the signed Debian image, and the debian policy. Install a package ·
Standalone archive ·
GitHub releases
Run the source installer as your regular user. It uses sudo when it needs root access.
If tools are missing, it lists the packages to install.
Source quick start
git clone --branch v0.1.0-alpha.1 --depth 1 https://github.com/frizzoot/Scuro.git &&
cd Scuro &&
sh packaging/install.sh
This installs the newest release. The main branch has the unfinished next version, and its
guides can describe changes that are not released. Read the
guides of the release instead.
After installation, with an SSH key in ~/.ssh, create the Debian VM and log in. Run this
on the host.
scuro create -connect Debian
The first boot installs Debian into the VM’s encrypted vault. This takes several minutes,
and the latest console message shows while Scuro waits. The supplied policy allows
downloads from the Debian package sources. Type exit to disconnect: the VM keeps running.
The vault keeps the packages you install and the files you save.
In the dashboard (scuro dashboard), press n on Machines: the New VM form comes filled in.
Change any setting, then choose Create and Connect. Try one isolated task ·
When installation stops ·
Uninstall
To remove a source or standalone install, run scuro uninstall -check to
preview removal, then scuro uninstall. Uninstall
Use an x86-64 Linux host with hardware virtualization, /dev/kvm, systemd, cgroup v2,
and nftables. Ubuntu 26.04 is the reference host. CPU guest boot is experimental on
Windows 11 with WSL2. Host requirements ·
WSL2 requirements
CPU VMs do not use the GPU, so they run on a host with any graphics card or none. GPU passthrough requires a Linux host, an IOMMU, and an NVIDIA GPU of the Turing generation (GTX 16, RTX 20) or newer. Scuro does not support AMD or Intel GPUs. See supported GPUs and the wipe limits.
Scuro’s security model covers what a VM boots, what it can access, and how it handles credentials and data. The root helper checks the VM’s policy and verifies signed boot files before startup. KVM isolates each VM, and the QEMU sandbox limits what its process can access on the host. The policy router enforces network rules for guests with the Scuro guest agent.
- Secure channels. Scuro uses hybrid X25519 and ML-KEM-768 key exchange and ML-DSA-65 authentication on its authenticated channels. This covers guest agent connections to the policy router and end-to-end VM connections.
- Signed artifacts. Scuro requires both Ed25519 and ML-DSA-65 signatures on guest images, kernels, read-only volumes, and release checksums.
- Vault recovery. Scuro uses X-Wing to protect the recovery data in a sealed
vault backup. Generate the key pair with scuro vault keygen.
These protections apply to specific Scuro functions. External HTTPS, OpenSSH, and TPM attestation use their own cryptographic settings. Security model
Scuro relies on a trusted host and trusted image publishers. The host’s root user can read guest memory, keys, and data. The guest profile determines which protections are available. Security model · Guest profiles
Report a vulnerability privately.
- Run scuro dashboard to manage VMs and inspect their policies.
Dashboard guide · CLI reference
- Use Scuro Desktop to manage the same VMs and projects in a graphical interface.
- List projects with scuro project ls. To move a project, copy ~/.config/scuro/projects/NAME/. Back up VM data separately.
Move or back up a project
- Give an AI agent scoped access to VMs. Agent setup
- Define what a VM can reach and how it handles credentials and data. Policy · Host access · Secrets · Storage
- Prepare a guest environment or connect paired hosts. Images · Importing · Kernels · Peers
- See how Scuro works and which uses each guest profile supports. Architecture · Features and use cases
The Scuro™ core engine, CLI, and terminal dashboard are open-source software licensed under the Apache License, Version 2.0. You can use, modify, and distribute the source code under the terms of that license.
Scuro™ and the Scuro logo are trademarks of @frizzoot (Scuro Project). The Apache 2.0 license does not grant permission to use our trade names, trademarks, service marks, or product names.
You may use the name Scuro to describe unmodified official releases or state that your software integrates with or runs on Scuro. Get prior written permission to use Scuro or a confusingly similar name or logo to brand, distribute, or sell modified forks, hosted services, or derivative products.
