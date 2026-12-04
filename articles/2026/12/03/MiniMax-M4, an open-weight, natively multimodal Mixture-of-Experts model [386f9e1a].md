---
id: "386f9e1a00807ab0"
title: "MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model"
url: "https://github.com/MiniMax-AI/MiniMax-M4"
link: "https://github.com/MiniMax-AI/MiniMax-M4"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-03T15:52:34Z"
published_date: "2026-12-03"
collected_at: "2026-12-04T13:04:28Z"
authors: ["cmrdporcupine"]
language: "en"
summary: "We will release the weights soon.\nMiniMax-M4 Technical Report (PDF)\nWe present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window. To con- tinue scaling model intelligence, we maximize compute efficiency through deep model–system co- design while expanding our usable compute…"
tags: []
orgs: []
topics: ["models & research", "chips & infrastructure", "agents & coding"]
content_source: "fulltext"
word_count: 217
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50747624"
score: 521
comments: 176
community: "Hacker News"
---

# MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model

GitHub · cmrdporcupine · 2026-12-03

We will release the weights soon.
MiniMax-M4 Technical Report (PDF)
We present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window. To con- tinue scaling model intelligence, we maximize compute efficiency through deep model–system co- design while expanding our usable compute capacity across a broader range of accelerators. Through hardware-aware model design, we push training and inference workloads to the hardware power wall, achieving high compute utilization. To mitigate HBM capacity constraints across diverse hardware, we introduce MiniMax Sparse Attention 2 (MSA2) alongside MFlashKV, enabling runtime KV caches to be offloaded directly to SSDs without compromising latency. Building on these foundations, we adopt a scale-out-then-scale-in strategy to scale the compute devoted to reinforcement learning (RL): we scale out across multiple clusters, collaborating with domain experts to train specialized models in paral- lel, and then scale in by consolidating their capabilities into a single unified model via multi-teacher on-policy distillation (MOPD). Evaluations show that M4 advances the intelligence frontier of open- weight models, demonstrating competitive performance on long-horizon coding and agentic tasks. At the same time, it delivers high inference efficiency—on the Ascend 950DT accelerator, M4 achieves higher throughput and lower latency than many smaller open-weight models running on GB300.
For model inquiries, email model@minimax.io.
