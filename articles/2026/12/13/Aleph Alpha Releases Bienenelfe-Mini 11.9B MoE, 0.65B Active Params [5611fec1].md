---
id: "5611fec15a2892e9"
title: "Aleph Alpha Releases Bienenelfe-Mini: 11.9B MoE, 0.65B Active Params"
url: "https://marktechpost.com/2026/12/13/aleph-alpha-bienenelfe-mini-moe-model"
link: "https://marktechpost.com/2026/12/13/aleph-alpha-bienenelfe-mini-moe-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-13T16:54:20Z"
published_date: "2026-12-13"
collected_at: "2026-12-14T13:04:52Z"
authors: ["Michal Sutter"]
language: "en"
summary: "Aleph Alpha has released Bienenelfe-Mini , a small English-German mixture-of-experts (MoE) model with open weights. It has 11.9B total parameters but activates only 0.65B per token. The license is Apache 2.0. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . \n\n TL;DR \n\n Size: 11.9B total, 0.65B active; 262,144-token native context (about 1M by…"
tags: ["AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Embedding Model", "For Devs", "Language Model", "Large Language Model", "New Releases", "Software Engineering", "Staff"]
orgs: ["Hugging Face"]
topics: ["models & research", "chips & infrastructure", "products & launches"]
content_source: "summary"
word_count: 914
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Aleph Alpha Releases Bienenelfe-Mini: 11.9B MoE, 0.65B Active Params

MarkTechPost · Michal Sutter · 2026-12-13

Aleph Alpha has released Bienenelfe-Mini , a small English-German mixture-of-experts (MoE) model with open weights. It has 11.9B total parameters but activates only 0.65B per token. The license is Apache 2.0. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 11.9B total, 0.65B active; 262,144-token native context (about 1M by extrapolation) 

 Runs on: 1 GPU. FP8 weights about 12.2 GB (H100, B200); BF16 about 23.8 GB (1 A100); GGUF Q4_K_M 8 GB for laptops and CPUs 

 Performance: 65.5 overall on Aleph Alpha’s suite, ahead of Qwen3.5 4B (59.4), behind Inkling 2 Mini (77.5) 

 Best: AIME 2026 (EN) at 86.9 

 Worst: Humanity’s Last Exam Diamond (EN) at 5.4 

 What is Bienenelfe-Mini? 

 Bienenelfe-Mini is a sparse MoE language model from Aleph Alpha for English and German. It is the smallest member of the Bienenelfe family. The Aleph Alpha blog says the team used it as a proxy while building Bienenelfe 1.0 and 1.1. Short ablations could not test a full pipeline. A small but complete model could. 

 It supports 4 reasoning efforts (none, low, medium, high) and tool calling. 

 How does the architecture work? 

 The model has 50 layers, and every layer is an MoE layer. Each layer holds 384 routed experts plus 1 shared expert. The router picks 6 routed experts per token. Expert hidden size is 192, and model dimension is 1,024. 

 Attention mixes 2 types in a 4:1 ratio. Sliding-window layers use a 512-token window. Every 5th layer uses full attention. Grouped-query attention uses 20 query heads and 2 KV heads, with per-head QK normalization. The vocabulary has 128,000 tokens. 

 Native context is 262,144 tokens. Extrapolation reaches 1,048,576 tokens. Aleph Alpha recommends staying at or under 262,144 for complex tasks. 

 How was it trained? 

 Pre-training ran from scratch on about 10T tokens. Mid-training added 2T tokens, then 100B long-context tokens. The optimizer was Muon for 2D backbone weights and AdamW for the rest. 

 Post-training used about 268B tokens of SFT over 8,000 steps. RL followed for 2,000 steps. A second RL run added on-policy distillation (OPD) from Bienenelfe 1.1. The blog says the reasoning-length penalty in Bienenelfe 1.1 was developed on this model. 

 Reported training compute is about 5.05×10²² FLOPs. Synthetic data generation used roughly 1.35×10²³ FLOPs on top. 

 Which checkpoints are open? 

 This is the unusual part. The model card lists: 

 main : the final FP8 model after 2,000 RL steps 

 BF16 RL checkpoints every 500 steps, with and without OPD 

 Separate Base and SFT repos, including pre- and mid-training checkpoints 

 A GGUF repo with 4 quantizations 

 Aleph Alpha team states that RL training fits on 1 node of 8 A100 or H100 GPUs. 

 How does it perform on benchmarks? 

 All numbers below come from Aleph Alpha’s own eval framework . They are self-reported. 

 The post-trained model scores 65.5 overall (EN 63.0, DE 68.0). Qwen3.5 4B scores 59.4, and MiniCPM5 2B scores 57.7. Inkling 2 Mini, with 3.4B active parameters, leads at 77.5. 

 Selected scores: 

 AIME 2026 (EN): 86.9 

 Tau2-Bench Telecom: 82.5 

 LiveCodeBench v6: 76.5 

 GPQA Diamond (EN): 73.9 (78.0 with OPD) 

 SWE-Bench Verified: 57.8 

 RULER: 72.6 at 128k, 55.6 at 1M 

 The pre-trained base scores 71.0 overall, versus 66.9 for Marco-Mini and 65.2 for Qwen3.5 4B. 

 &&

 Bienenelfe-Mini vs similar small open models 

 Feature Bienenelfe-Mini Qwen3.5 4B Granite 4.0-H-Tiny Gemma 4 E2B Total params 11.9B 4B LM (5B with vision encoder) 7B 5.1B incl. embeddings Active params 0.65B 4.66B ( Aleph Alpha table ) about 1B 2.3B effective Architecture MoE, 384 experts, 6 active + 1 shared Gated DeltaNet + Gated Attention hybrid MoE + Mamba2 hybrid, 64 experts, 6 active Not disclosed Native context 262,144 262,144 128K 128K Extended context about 1M (extrapolation) 1,010,000 (YaRN) Not disclosed Not disclosed Input modality Text Text, image, video Text Text, image, audio License Apache 2.0 Apache 2.0 Apache 2.0 Apache 2.0 Overall ( Aleph Alpha suite ) 65.5 59.4 27.8 39.8 GPQA Diamond ( Aleph Alpha eval ) 73.9 78.0 33.3 39.6 GPQA Diamond (vendor card) 73.9 76.2 Not disclosed 43.4 AA-Omniscience Index ( Aleph Alpha eval ) −18.0 −62.0 −73.0 −23.8 

 How do you run it? 

 Serving uses vLLM through Aleph Alpha’s aleph-alpha-inference package, version 3 or later. Key flags enable an FP8 KV cache plus bienenelfe1 reasoning and tool-call parsers. Recommended sampling is temperature 1.0, top_p 0.99 and top_k 128. 

 On GPUs without FP8, use the rl-step2000-bf16 revision. For laptops and CPUs, the GGUF build runs in llama.cpp, Ollama and LM Studio. Quantization has a cost. Q6_K moves the overall score by +0.2. Q4_K_M drops 2.0 points, and IQ3_XXS drops 13.4. 

 Key Takeaways 

 11.9B total, 0.65B active: a sparse English-German MoE under Apache 2.0. 

 Runs on 1 GPU: about 12.2 GB in FP8, 8 GB as Q4_K_M GGUF. 

 Scores 65.5 overall, ahead of Qwen3.5 4B at 59.4 (self-reported). 

 Checkpoints from base to RL are open for further training. 

 Check out the model card , GGUF weights , tech report and blog post . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Aleph Alpha Releases Bienenelfe-Mini: 11.9B MoE, 0.65B Active Params appeared first on MarkTechPost .
