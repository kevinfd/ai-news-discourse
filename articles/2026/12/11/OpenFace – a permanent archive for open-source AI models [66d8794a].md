---
id: "66d8794ac0ddebc4"
title: "OpenFace – a permanent archive for open-source AI models"
url: "https://openface.co"
link: "https://openface.co"
source: "OpenFace"
domain: "openface.co"
source_type: "community"
collector: "hackernews"
date: "2026-12-11T08:57:01Z"
published_date: "2026-12-11"
collected_at: "2026-12-11T13:04:39Z"
authors: ["RachelF"]
language: "en"
summary: "The permanent archive for open-source AI.\n              Open models and datasets archived across BitTorrent v2 swarms, direct HTTP WebSeeds, and drop-in HF_ENDPOINT mirrors.\n            \nNot a company, commercial product, or HF rival — an MIT-licensed open archive nobody controls and anyone can mirror.\nSwarm Health & Volunteer Seeding\nVolunteer nodes continuously monitor which archived models…"
tags: []
orgs: ["Hugging Face"]
topics: ["models & research", "products & launches", "jobs & society", "business & funding"]
content_source: "fulltext"
word_count: 482
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50850418"
score: 56
comments: 15
community: "Hacker News"
---

# OpenFace – a permanent archive for open-source AI models

OpenFace · RachelF · 2026-12-11

The permanent archive for open-source AI.
              Open models and datasets archived across BitTorrent v2 swarms, direct HTTP WebSeeds, and drop-in HF_ENDPOINT mirrors.
            
Not a company, commercial product, or HF rival — an MIT-licensed open archive nobody controls and anyone can mirror.
Swarm Health & Volunteer Seeding
Volunteer nodes continuously monitor which archived models have the fewest active copies and replicate them automatically within each operator's disk budget.
Storage Pledge Planner
Pick how much spare storage you want to allocate. Your node immediately seeds verified archives that fit and automatically grows into upcoming Tier-0 releases up to your disk cap.
Priority Catalog Slice for Your Pledge
Why Downloads Stay Fast — Even on Day 1
config.json or a single shard immediately without pulling unrelated files.
            Archive Any Hugging Face Repository
Submit any public model or dataset URL. Volunteer openface worker nodes stream-hash every file through RAM (zero disk storage), verify upstream LFS SHA-256 digests, sign with Ed25519 witness keys, and publish the canonical .torrent.
Submit Repository
Run a Zero-Disk Witness Worker
Donate bandwidth without storing weights — hashes files in RAM and signs manifests with Ed25519.
openface keygen --out witness.key
openface worker --api https://openface.co --sign-key witness.key --witness-id my-node
Keep Open-Source AI Alive Forever
OpenFace hosts zero model binaries centrally so anyone can run a mirror, donate spare disk space, or share models they already have cached locally.
Read https://openface.co/agent-setup.txt and set up an OpenFace contributor node on this machine. First inspect my OS, free disk space, Docker availability, and ~/.cache/huggingface/hub, recommend the best path and a safe STORAGE_BUDGET, confirm with me once, then install and verify it is actively seeding.
Seed Your Existing HF Cache
Already downloaded open weights via Hugging Face across one or multiple disks? Seed them via zero-copy symlinks using zero extra disk space — verifies LFS blob SHA-256s, matches both full and partial from_pretrained() caches into canonical swarms, and auto-submits healthy unindexed repos to the witness queue.
openface seed-hf-cache --seed
Launch an Independent Mirror
openface.co is completely forkable. Continuously mirror the full catalog JSONL and cryptographically verified .torrent blobs on any domain, university host, or Tor .onion.
docker run -d --name openface-mirror --restart unless-stopped \
  --security-opt no-new-privileges:true \
  -p 8080:8080 -v openface-mirror:/data \
  -e OPENFACE_UPSTREAM_MIRROR=https://openface.co \
  ghcr.io/openface-ai/openface-api:latest
Built-in failover mirrors: US · NL · SE · Tracker: udp://tracker.openface.co:6969/announce
Install the OpenFace CLI
SHA-256 verified static binaries for macOS, Linux, and Windows with parallel WebSeed pulls, native BitTorrent P2P/DHT, automatic multi-mirror failover, opt-in zero-copy auto-seeding (openface pull <repo> --seed / openface daemon on --autostart), drop-in HF_ENDPOINT proxy, and HF cache seeding.
curl -fsSL https://openface.co/install.sh | sh
Why the Catalog Costs Almost Nothing to Run
Because openface.co stores only kilobyte-scale manifests and .torrent metadata, anyone can mirror the entire hub on a single modest VPS.
Contribute Infrastructure or Funding
No paywalls on open weights and no speculative tokens. Support OpenFace by seeding storage, mirroring on university networks, or funding core bandwidth.
