---
id: "54600b2ceb72231f"
title: "Zyphra Releases ZAYA1.5-8B-Diffusion: A Self-Speculative MoE Diffusion LLM With 1.3B Active Parameters and Up to 2.1x Faster Decoding"
url: "https://marktechpost.com/2026/12/11/zyphra-zaya1-5-8b-diffusion-release"
link: "https://marktechpost.com/2026/12/11/zyphra-zaya1-5-8b-diffusion-release"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-11T12:02:45Z"
published_date: "2026-12-11"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Zyphra has released ZAYA1.5-8B-Diffusion , an open-weight diffusion language model for coding and agentic work. It is a mixture-of-experts (MoE) model with 8.8B total and 1.3B active parameters. One set of weights drafts tokens with masked diffusion and verifies them autoregressively. Both steps happen in the same forward pass. Zyphra reports up to 2.1x faster decoding than autoregressive…"
tags: ["Agentic AI", "AI Infrastructure", "AI Paper Summary", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "For Devs", "Language Model", "Large Language Model", "Machine Learning", "New Releases"]
orgs: ["Nvidia", "Alibaba", "Hugging Face", "AMD"]
topics: ["models & research", "agents & coding", "chips & infrastructure"]
content_source: "summary"
word_count: 1015
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Zyphra Releases ZAYA1.5-8B-Diffusion: A Self-Speculative MoE Diffusion LLM With 1.3B Active Parameters and Up to 2.1x Faster Decoding

MarkTechPost · Asif Razzaq · 2026-12-11

Zyphra has released ZAYA1.5-8B-Diffusion , an open-weight diffusion language model for coding and agentic work. It is a mixture-of-experts (MoE) model with 8.8B total and 1.3B active parameters. One set of weights drafts tokens with masked diffusion and verifies them autoregressively. Both steps happen in the same forward pass. Zyphra reports up to 2.1x faster decoding than autoregressive decoding of the same weights. Per Zyphra, the output distribution matches autoregressive decoding. For developers, that means faster agent loops without serving a separate draft model. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 8.8B total, 1.3B active parameters (MoE, 16 experts, top-1 routing); 131,072-token context 

 Runs on: vLLM on NVIDIA Blackwell (B200, B300, GB200, GB300), H200, DGX Spark desktop and AMD Instinct MI355X. BF16 weights; speed measured in FP8 

 Performance: 49.5% average over 16 coding, agentic and reasoning evals, level with the 32B Nemotron 3.5 Lightning 

 Best: 61.1% on SWE-bench Verified, the top score in its comparison set 

 Worst: 57.7% on AA-LCR long-context reasoning, behind Qwen3.5-4B (64.0%) and Ling-3.0-Tiny (60.5%) 

 What is ZAYA1.5-8B-Diffusion? 

 ZAYA1.5-8B-Diffusion is a self-speculative diffusion language model from Zyphra, built on the ZAYA1 architecture. It starts from the ZAYA1-8B base checkpoint and changes only the later training. The model card lists 40 layers and 16 experts per layer. One expert is active per token. Diffusion draft heads add 0.67B parameters, for 9.5B in the checkpoint. The model is text only and ships under Apache 2.0. 

 How does self-speculative diffusion decoding work? 

 Standard speculative decoding pairs a small draft model with a larger target model. ZAYA1.5 folds both roles into 1 network. Each forward pass holds 2 regions: 

 An anchor token plus 7 drafted tokens, verified causally. 

 A canvas of 16 mask tokens, filled by one-step masked diffusion, which supplies the next draft. 

 A small Markov head, inspired by DSpark, corrects the draft logits. On average, 2.2 of 7 drafts are accepted per pass. Each pass therefore commits about 3.2 tokens instead of 1. The training setup builds on TiDAR , but Zyphra uses its own decoding scheme. 

 How was it trained? 

 Training ran in 3 stages after the base checkpoint: 

 Continued pretraining with a masked-block cross-entropy loss beside next-token prediction. 

 Agentic midtraining on repo-level code, agent sessions and long-context reasoning. 

 Staged reinforcement learning in autoregressive mode, with reasoning and agentic experts merged and distilled. 

 Zyphra states that it used open-source and self-generated synthetic data, with no data-vendor tasks. Token counts and training hardware are not disclosed. 

 How fast is ZAYA1.5-8B-Diffusion? 

 Zyphra measured speed on 1 NVIDIA B200 in FP8. The test used 478 prompts of up to 32k tokens from its prompt-packet dataset . Outputs were capped at 4,096 tokens. 

 1 request: 1,215 tokens/s, 2.1x over autoregressive decoding. 

 4 to 64 concurrent requests: 1.7x to 1.8x. 

 128 concurrent requests: 25,468 tokens/s, 1.4x. 

 The gain shrinks as concurrency grows. In a single-request demo, it solved a rod-diffusion problem in 13.6 s. Qwen3.5-4B with DFlash took 40.2 s. 

 How does it score on benchmarks? 

 All scores come from Zyphra’s own evaluation, with thinking forced on. They have not been independently reproduced. 

 SWE-bench Verified: 61.1%, ahead of the 33B Laguna XS 2.1 at 60.2%. 

 HMMT Feb 2026: 77.5%, the best in the comparison set. 

 LiveCodeBench v6: 77.3%, behind only Nemotron 3.5 Lightning at 78.2%. 

 16-eval average: 49.5%, tied with Nemotron 3.5 Lightning. 

 It loses ground elsewhere. On SWE-bench Pro v2 it scores 58.3%, versus 77.4% for Laguna XS 2.1. On AA-LCR it scores 57.7%. That trails Qwen3.5-4B and Ling-3.0-Tiny, both smaller in total size. 

&
 with the same id and script. -->

 ZAYA1.5-8B-Diffusion vs Ling-3.0-Tiny, Qwen3.5-4B and Laguna XS 2.1 

 Feature ZAYA1.5-8B-Diffusion Ling-3.0-Tiny Qwen3.5-4B Laguna XS 2.1 Developer Zyphra inclusionAI Qwen Poolside Total / active params 8.8B / 1.3B (MoE) 7.9B / 1.3B (MoE)* 4B LM; Hub lists 5B with vision encoder 33B / 3B (MoE) Context length 131,072 262,144 (YaRN) 262,144 native 256K License Apache 2.0 MIT Apache 2.0 OpenMDW-1.1 Modality Text Text Image, video, text Text Decoding Self-speculative diffusion Autoregressive Autoregressive Autoregressive (DFlash speculators released) Hardware / formats vLLM on Blackwell, H200, DGX Spark, MI355X 1 GPU (TP1); BF16, FP8, INT4 ( vLLM recipe ) Not disclosed BF16, FP8, INT4, NVFP4 SWE-bench Verified (%)† 61.1 48.1 51.1 60.2 SWE-bench Pro v2 (%)† 58.3 45.6 35.8 77.4 Terminal-Bench 2.1 (%)† 27.7 27.7 17.5 29.0 LiveCodeBench v6 (%)† 77.3 60.8 60.0** 59.0 AA-LCR (%)† 57.7 60.5 64.0** 43.0 16-eval average (%)† 49.5 40.5 37.2 41.8 

 † Zyphra’s evaluation harness, from the ZAYA1.5 model card . Not each vendor’s own reported numbers. * Zyphra’s table lists 1.4B active; inclusionAI and the vLLM recipe list 1.3B. ** Qwen’s own card reports LiveCodeBench v6 55.8 and AA-LCR 57.0 under its settings. 

 How do you deploy it? 

 Weights are on Hugging Face under Apache 2.0. Zyphra ships day-0 vLLM support through a dedicated vllm/vllm-openai:zaya Docker image. Diffusion decoding turns on with a single_forward speculative config: 

 Copy Code Copied Use a different Browser docker run --gpus all --ipc=host -p 8000:8000 \
 -v ~/.cache/huggingface:/root/.cache/huggingface \
 vllm/vllm-openai:zaya Zyphra/ZAYA1.5-8B-Diffusion \
 --speculative-config '{"method": "single_forward"}' \
 --enable-auto-tool-choice --tool-call-parser zaya --reasoning-parser zaya 

 Key Takeaways 

 1 MoE model drafts and verifies tokens in 1 forward pass. 

 Up to 2.1x faster decoding than autoregressive on the same weights. 

 61.1% on SWE-bench Verified with only 1.3B active parameters. 

 Weakest on AA-LCR (57.7%) and SWE-bench Pro v2 (58.3%). 

 Apache 2.0 weights with day-0 vLLM on Blackwell, H200, DGX Spark and MI355X. 

 Check out the model weights , technical blog and prompt-packet dataset . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Zyphra Releases ZAYA1.5-8B-Diffusion: A Self-Speculative MoE Diffusion LLM With 1.3B Active Parameters and Up to 2.1x Faster Decoding appeared first on MarkTechPost .
