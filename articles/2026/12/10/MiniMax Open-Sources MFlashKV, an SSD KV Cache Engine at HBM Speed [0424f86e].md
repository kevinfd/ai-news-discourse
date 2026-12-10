---
id: "0424f86e994d64f8"
title: "MiniMax Open-Sources MFlashKV, an SSD KV Cache Engine at HBM Speed"
url: "https://marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine"
link: "https://marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-10T04:21:02Z"
published_date: "2026-12-10"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "MiniMax has open-sourced MFlashKV , the SSD KV cache engine behind its MiniMax-M4 serving stack. MFlashKV is a model and storage co-design that serves sparse attention from GPU HBM plus NVMe SSDs. It needs no host DRAM tier for KV. The released code is the GPU-driven NVMe read and write engine, under an MIT license . \n\n TL;DR \n\n What: Serving infrastructure for the 3T-parameter-class MiniMax-M4…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["DeepSeek", "Hugging Face"]
topics: ["models & research", "chips & infrastructure", "agents & coding"]
content_source: "summary"
word_count: 973
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# MiniMax Open-Sources MFlashKV, an SSD KV Cache Engine at HBM Speed

MarkTechPost · Asif Razzaq · 2026-12-10

MiniMax has open-sourced MFlashKV , the SSD KV cache engine behind its MiniMax-M4 serving stack. MFlashKV is a model and storage co-design that serves sparse attention from GPU HBM plus NVMe SSDs. It needs no host DRAM tier for KV. The released code is the GPU-driven NVMe read and write engine, under an MIT license . 

 TL;DR 

 What: Serving infrastructure for the 3T-parameter-class MiniMax-M4 (68 layers), tested on prompts averaging 114.4K tokens. 

 Runs on: Hopper or newer GPU with a RoCEv2 NIC (DOCA GPUNetIO 3.4), or Huawei Ascend 950 AIV. Needs a dedicated NVMe SSD. Paper testbed: 32 SSDs across 4 nodes. 

 Performance: Matches all-HBM throughput while KV fits in HBM, then keeps scaling on SSD. 

 Best: 53.8K tokens/s under a 25 ms median TPOT target, 1.39x all-HBM. 

 Worst: Needs model retraining. Untrained 2-layer lookahead drops RULER-32K multi-key accuracy from 81.8% to 70.2%. 

 What is MFlashKV? 

 MFlashKV lets accelerators read and write KV blocks on remote NVMe SSDs directly. It targets sparse attention models running multi-turn agents. Agent sessions pause for tool calls but must keep their KV history. In the research paper’s DeepSWE traces, a median session holds 5.48 GB of KV. A 2-node serving unit would need 9.4 to 21.9 TB, against 4 TB of DRAM. 

 How does MFlashKV hide SSD latency? 

 Remote reads are slow. A single 4 KiB read over RoCEv2 takes 65.6 µs at P50, double the local 32.3 µs. MFlashKV hides this latency behind computation with 4 design choices. 

 2-layer lookahead. Layer L’s indexer is trained to pick its Top-k blocks from layer L-2’s pre-MoE state. The research ties this to MSA2, MiniMax Sparse Attention 2. That early pick is final, so no corrective reads are needed. 

 Compressed index. A learned Softmax Pool merges every 4 index keys into 1 and stores them in FP4. The full index stays resident in HBM. 

 Page-aligned KV. Each 16-token FP8 block maps to 1 aligned 4 KiB page. Every cache miss costs exactly 1 SSD read. 

 GPU-driven I/O. The GPU writes NVMe commands and rings doorbells on remote SSDs over one-sided RDMA. No CPU sits on the data path. 

 A shared exact-LRU cache per GPU, warmed from prefill, keeps misses low. Prefill warm-up lifts the per-request hit rate from 81.6% to 90.5%. Batching matters too. 64 batched remote reads finish in 137.0 µs, while 16 serial reads take 802.1 µs. 

&&

 How does MFlashKV perform on MiniMax-M4? 

 MiniMax replayed 429 DeepSWE agent sessions (51,225 requests) on MiniMax-M4. Baselines were all-HBM, SGLang HiCache, a DRAM-backed MFlashKV variant, and Janus . 

 768 sessions (KV fits in HBM): MFlashKV reached 38.5K tokens/s versus 38.8K for all-HBM, or 99.3%. The blog reports a 14.2 ms median TPOT, matching all-HBM. 

 1,152 sessions (KV exceeds HBM): All-HBM collapsed to 2.1K tokens/s. MFlashKV reached 47.6K tokens/s with a 0.8% read stall. 

 1,920 sessions: MFlashKV reached 53.8K tokens/s and 70.0 requests/s. Janus completed 42.9 requests/s. 

 Under a 25 ms median TPOT target, MFlashKV sustained 53.8K tokens/s. The DRAM variant reached 42.9K, HiCache 38.6K and all-HBM 38.8K. Janus never met that target under load. Overall, MFlashKV delivers 1.5 to 1.8x Janus throughput at 48 to 52% lower median TPOT. 

 Bandwidth grew 7.92x from 1 SSD to 8, or 99.0% of linear scaling. 

 Does MFlashKV hurt model accuracy? 

 After continued training and SFT, quality holds. On DeepSWE, MFlashKV scored 43.48 versus 40.22 for the baseline. AIME rose from 87.39 to 88.52. MMMU-Pro slipped from 73.86 to 73.37. 

 Training is not optional. Applying 4x average pooling without retraining drops RULER-32K multi-key accuracy from 81.8% to 28.2%. 

 MFlashKV vs Janus, HiSparse and HiCache 

 Feature MFlashKV Janus HiSparse SGLang HiCache Full KV history lives in Disaggregated NVMe SSD pool, no DRAM tier SSD-centric storage Host DRAM GPU, host DRAM, external storage (Mooncake, 3FS, NIXL) Prefetch method Trained 2-layer lookahead, no corrective reads Prediction from earlier states, plus corrective reads Fused LRU kernel, layer-wise prefetch for shared selections Tier-to-tier movement via cache controller Model retraining Required Not required Not required Not required Headline claim 1.5-1.8x Janus throughput TTFT up to 1.57-3.69x faster Up to 4.7x peak throughput Up to 6x throughput, up to 80% lower TTFT Hardware tested Hopper+ GPU or Ascend 950; 32 SSDs over RoCEv2 Not disclosed H200, B200, GH200 Not disclosed Models MiniMax-M4 DeepSeek-V4, GLM-5 series DSA, NSA, Quest families DeepSeek-R1-671B, Qwen3-Coder-480B (adopter reports) Code MIT, I/O engine only Not disclosed Merged into upstream SGLang Part of SGLang 

 Key claims come from each project’s own source and workloads. They are not directly comparable. 

 What hardware does MFlashKV need? 

 It has 2 initiator paths. The CUDA path needs Linux x86-64, a Hopper or newer GPU and a RoCEv2 NIC. It also needs DOCA 3.4 and GPUDirect RDMA. The Ascend path needs Linux AArch64, an Ascend 950 AIV, UDMA and CANN. It was verified with CANN 9.2.0. The blog says MFlashKV supports Huawei’s Ascend 950DT. The paper does not name its GPU model. 

 Key Takeaways 

 MFlashKV serves sparse-attention KV from NVMe SSDs at HBM-level speed. 

 A trained 2-layer lookahead removes corrective reads and hides SSD latency. 

 53.8K tokens/s under a 25 ms TPOT target, 1.39x all-HBM. 

 SSD capacity costs $1.25/GB versus $220/GB for HBM. 

 The MIT repo ships the I/O engine only; the model must be co-trained. 

 Check out the paper , the GitHub repo and the MiniMax blog post . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post MiniMax Open-Sources MFlashKV, an SSD KV Cache Engine at HBM Speed appeared first on MarkTechPost .
