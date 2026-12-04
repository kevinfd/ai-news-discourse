---
id: "b410158e02b2734c"
title: "Meet MiniMax M4: A 2.74T Open-Weight MoE Model Built for Chip Limits"
url: "https://marktechpost.com/2026/12/03/minimax-m4-open-weight-2-74t-moe-model"
link: "https://marktechpost.com/2026/12/03/minimax-m4-open-weight-2-74t-moe-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-04T05:28:03Z"
published_date: "2026-12-04"
collected_at: "2026-12-04T13:04:28Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "MiniMax has released MiniMax M4 , a natively multimodal Mixture-of-Experts model with 2.74T total parameters, 66B active per token, and a 1M-token context . For developers, M4 is built to run well on accelerators with far less HBM than NVIDIA’s flagships. It is live on the MiniMax API at $0.80 input and $3.10 output per 1M tokens . \n\n TL;DR \n\n Size: 2.74T total parameters, 66B active per token,…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model", "New Releases"]
orgs: ["Anthropic", "Nvidia", "DeepSeek", "OpenAI", "Hugging Face"]
topics: ["models & research", "chips & infrastructure", "agents & coding"]
content_source: "summary"
word_count: 968
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Meet MiniMax M4: A 2.74T Open-Weight MoE Model Built for Chip Limits

MarkTechPost · Asif Razzaq · 2026-12-04

MiniMax has released MiniMax M4 , a natively multimodal Mixture-of-Experts model with 2.74T total parameters, 66B active per token, and a 1M-token context . For developers, M4 is built to run well on accelerators with far less HBM than NVIDIA’s flagships. It is live on the MiniMax API at $0.80 input and $3.10 output per 1M tokens . 

 TL;DR 

 Size: 2.74T total parameters, 66B active per token, 1M-token context. 

 Runs on: Datacenter supernodes (Huawei Ascend 950DT, Zhenwu M890). FP4 routed experts. KV cache can live on SSD. No minimum VRAM published. 

 Performance: Best open-weight score on 27 of 30 reported benchmarks; still behind top proprietary models on coding. 

 Best: Frontier Finance 64.1, above Claude Opus 5.5 (57.2) and GPT-6.2 Sol (47.0). 

 Worst: Terminal Bench 4.1 at 56.6, behind open-weight Kimi K3.1 Pro (68.2). 

 What is MiniMax M4? 

 MiniMax M4 is an open-weight MoE model from MiniMax designed to scale intelligence under compute constraints. The research team frames the problem directly. Many accelerators have limited HBM. Long agent sessions grow the KV cache per request. Larger models leave even less memory for active requests. 

 M4 has 68 layers with a hidden size of 7,168. The first 4 layers are dense. Each MoE layer has 384 routed experts with top-4 routing, and 1 shared expert. 

 How does MiniMax Sparse Attention 2 work? 

 M4 uses MiniMax Sparse Attention 2 (MSA2) in every attention layer. A lightweight Index Branch scores context in 16-token blocks. It selects 128 blocks, a 2,048-token budget per query. A Main Branch then runs exact softmax attention over only those tokens. 

 The main branch uses 128 query heads sharing a single KV head of dimension 256. MiniMax says this cuts per-token KV memory 4x versus the original MSA. The indexer runs 2 layers ahead. 

 That lookahead powers MFlashKV . Full session histories sit on local or remote SSDs. HBM keeps compressed indices and hot blocks. Because block selection is known 2 layers early, SSD reads overlap with computation. 

 Routed experts use block-scaled FP4 through quantization-aware training. Training, rollouts and deployment share one scheme. 

 How was MiniMax M4 trained? 

 Pre-training ran sparse attention from scratch at a 24K sequence length. Mid-training extended context to 192K, then 1M tokens. Post-training trained 28 domain-specialized RL experts in parallel across clusters. Multi-teacher on-policy distillation (MOPD) then merged them into one model. The report puts mid-training and RL at 20% and 21% of pre-training compute. 

 How does MiniMax M4 perform on benchmarks? 

 All scores are self-reported by MiniMax, at Max reasoning effort. 

 Coding: FrontierCode-AA 2.0 33.0, SWE-Marathon v1.2 44.0, ProgramBench 40.0. 

 Web and design: Code Arena (WebDev) 1725, DesignArena (HTML) 1440, near Claude Opus 5.5 (1445). 

 Computer use: OSWorld v2.1 80.0, 1.8 points below Claude Opus 5.5. 

 Finance: Finance Agent v2 66.7; YC-Bench net worth $2.9M, matching Claude Opus 5.5. 

 Claude Fable 5.2 scores 73.3 on SWE-Marathon v1.2 versus M4’s 44.0. Kimi K3.1 Pro leads M4 on Terminal Bench 4.1, 68.2 to 56.6. 

 M4 supports 5 effort levels: low, medium, high, xhigh and max. Moving from low to max adds 18.3 points on internal Code++ at 1.5x the output tokens. 

&&

 Which hardware does MiniMax M4 run on? 

 MiniMax’s hmain claim is about serving. On a Huawei Ascend 950DT, M4 reaches 1,589 tokens/s per chip at 100 tokens/s per user . MiniMax says that matches GB300-served peers. Yet the 950DT has 0.50x the HBM capacity and 0.13x the FP4 peak of a GB300. GB200/GB300 baselines come from SemiAnalysis InferenceX. 

 MiniMax’s team also claims 3x the throughput of Kimi K3.1 on GB300 at 100 TPS. No minimum VRAM or GPU count is published for self-hosting. 

 MiniMax M4 vs open-weight rivals 

 Feature MiniMax M4 Kimi K3.1 Pro DeepSeek V4.1 Flash GLM-5.3 Total params 2.74T 2.8T 552B backbone (763B incl. Engram memory) 753B Active params 66B 104B 8B input / 16B output Not disclosed Context 1M 1,048,576 1M 1M Input modality Text, vision Text, image Text, image Text only License / weights Weights “soon” , license not disclosed Kimi K3.1 Pro License MIT GLM-5.3 License Self-host hardware Not disclosed Not disclosed Not disclosed Not disclosed (Ascend supported) API price (in / out, per 1M) $0.80 / $3.10 $2.00 / $10.00 $0.30 / $1.20 peak $1.40 / $4.40 FrontierCode-AA 2.0 33.0 25.5 28.2 21.6 Terminal Bench 4.1 56.6 68.2 32.3 40.9 OSWorld v2.1 80.0 79.6 69.3 Not reported Finance Agent v2 66.7 61.5 62.9 65.0 

 Benchmark rows come from Table 2 of the MiniMax M4 technical report (self-reported). DeepSeek scores are for the V4.1-Flash-1017 version. 

 Where can developers use MiniMax M4? 

 Use model ID MiniMax-M4 . Pricing is $0.80 input, $3.10 output and $0.05 cache read per 1M tokens . M4 also appears in MiniMax Code , the company’s desktop, web, mobile and terminal agent, and in the M Plan subscription. The public model has reduced cybersecurity capabilities; a separate Cyber edition goes to vetted institutions. 

 Key Takeaways 

 MiniMax M4: 2.74T total, 66B active, 1M context, natively multimodal. 

 MSA2 plus MFlashKV moves KV cache to SSD to ease HBM limits. 

 Best open-weight score on 27 of 30 self-reported benchmarks. 

 $0.80 / $3.10 per 1M tokens; open weights still pending. 

 Still trails Claude Fable 5.2 and Opus 5.5 on long coding tasks. 

 Check out the technical report , the GitHub repo and API pricing . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Meet MiniMax M4: A 2.74T Open-Weight MoE Model Built for Chip Limits appeared first on MarkTechPost .
