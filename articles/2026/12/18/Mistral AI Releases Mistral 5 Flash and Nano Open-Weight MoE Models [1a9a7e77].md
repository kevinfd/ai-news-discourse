---
id: "1a9a7e7735bd71fa"
title: "Mistral AI Releases Mistral 5 Flash and Nano Open-Weight MoE Models"
url: "https://marktechpost.com/2026/12/18/mistral-5-flash-nano-open-weight-moe"
link: "https://marktechpost.com/2026/12/18/mistral-5-flash-nano-open-weight-moe"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-18T08:24:50Z"
published_date: "2026-12-18"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Mistral AI released Mistral 5 Flash and Mistral 5 Nano as open-weight previews . Both are Mixture-of-Experts (MoE) models with a 1M-token context window. Mistral nicknames them the “NemoChonks.” NVIDIA co-pretrained both through the Nemotron Coalition. For developers, the message is strong agentic scores at low active parameter counts and low prices. Nano activates 6.7B parameters per token and…"
tags: ["Agentic AI", "AI Shorts", "Applications", "Artificial Intelligence", "Context Engineering", "Editors Pick", "Enterprise AI", "Harness", "Language Model", "Large Language Model", "Machine Learning", "New Releases"]
orgs: ["Mistral", "DeepSeek", "Nvidia", "OpenAI", "Amazon", "Hugging Face", "China"]
topics: ["models & research", "agents & coding", "chips & infrastructure", "business & funding"]
content_source: "summary"
word_count: 1043
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Mistral AI Releases Mistral 5 Flash and Nano Open-Weight MoE Models

MarkTechPost · Asif Razzaq · 2026-12-18

Mistral AI released Mistral 5 Flash and Mistral 5 Nano as open-weight previews . Both are Mixture-of-Experts (MoE) models with a 1M-token context window. Mistral nicknames them the “NemoChonks.” NVIDIA co-pretrained both through the Nemotron Coalition. For developers, the message is strong agentic scores at low active parameter counts and low prices. Nano activates 6.7B parameters per token and runs on a single H100 or H200. 

 TL;DR 

 Size: Flash 422.1B total, 24.1B active. Nano 95.2B total, 6.7B active. Both have 1M-token context. 

 Runs on: Nano fits 1x H100 or 1x H200 (MXFP4 weights). Flash needs 8x H100, 4x H200, 2x B200 or 2x B300. 

 Performance: Flash scores 40 and Nano 36 on the independent Artificial Analysis Intelligence Index. 

 Best: Flash tops open-weight models on the AA Cyber Index with 65. 

 Worst: Flash scores 44.4 on Terminal-Bench 4.1, versus 53.0 for DeepSeek V4.1 Flash 1214. 

 What are Mistral 5 Flash and Mistral 5 Nano? 

 Mistral 5 Flash is a 422.1B-parameter open-weight MoE model from Mistral AI that activates 24.1B parameters per token. Mistral 5 Nano is the smaller sibling, with 95.2B total and 6.7B active parameters. Both take text and image input and return text. Both support tool calling and 3 reasoning effort levels: low, high (default) and max. The model cards list 49 supported languages. 

 These are the first Mistral models jointly pretrained with NVIDIA through the Nemotron Coalition. Pretraining ran on NVIDIA’s DSX AI Factory Platform. Mistral handled post-training. 

 How does the NemoChonk architecture work? 

 Both models use 512 routed experts with top-10 routing plus 1 shared expert. Flash has 92 sublayers and Nano has 72. Mistral describes a “shortcut MoE” design with a GDP linear-attention hybrid. Multi-token prediction (MTP) was trained from scratch. Serving uses 3-token MTP speculative decoding. 

 The Flash model card gives training details. Flash saw 30T tokens in 2 phases: 21T, then 9T. Sequence length was 8,192 tokens. Training used the Muon optimizer in MXFP8 precision. The data mix was about 91.31% Mistral and 8.69% NVIDIA. Neither model starts from an earlier base checkpoint. 

 How do Mistral 5 Flash and Nano score on benchmarks? 

 Artificial Analysis scores Flash (max) at 40 and Nano (max) at 36. That places them 3rd and 5th among open-weight models. Flash is the highest-scoring open-weight model built outside China. DeepSeek V4.1 Flash 1214 scores 41 and Kimi K3.1 Pro scores 47. 

 Mistral’s own card reports Flash at 40.4 against 40.6 for DeepSeek V4.1 Flash 1214 . Flash leads on CritPt v2 Hard (53.5 vs 42.0) and GDP.pdf (27.0 vs 22.8). Nano posts 35.7, ahead of Inkling 2 Small (30.7) and Qwen4 35B A3B (24.7). 

 Security work is the standout. Flash scores 65 on the AA Cyber Index and Nano scores 64. Kimi K3.1 Pro also scores 64. 

 Cost per task is low. AA measured $0.48 per Intelligence Index task for Nano and $0.83 for Flash. DeepSeek V4.1 Flash 1214 costs $0.86. 

&&

 Where does Mistral 5 fall short? 

 Agentic coding is the clearest gap. Flash scores 44.4 on Terminal-Bench 4.1 against DeepSeek’s 53.0. On FrontierCode 2.0-AA, Flash scores 24.9 against DeepSeek’s 28.4. AA’s Coding Agent Index puts Flash at 43 and DeepSeek at 49. 

 Flash is also token-hungry. AA counted 17.4M tokens per coding task, versus 9.4M for Mistral Large 4. 

 Knowledge recall is weaker on Nano. It scores 19.7 on AA-Omniscience accuracy, versus 33.8 for Inkling 2 Small. Flash’s non-hallucination rate is 54.9, versus 77.4 for Amazon Ergo. 

 How can developers run Mistral 5 Nano and Flash? 

 The API names are mistral-5-flash and mistral-5-nano . Flash costs $0.21 input, $0.025 cached input and $0.60 output per 1M tokens. Nano costs half: $0.105, $0.0125 and $0.30. Both are on OpenRouter and in Mistral Vibe for paid users. 

 Weights are on Hugging Face. Mistral recommends its own vLLM fork for serving. The vllm serve command uses Mistral’s tokenizer, reasoning and tool-call parsers, with --max-model-len 1048576 . It exposes an OpenAI-compatible API on port 8000. Recommended sampling is temperature 1.0, top_p 1.0 and min_p 0.005. 

 Nano ships MXFP4 weights and runs on 1x H100 or 1x H200. Flash needs 8x H100, 4x H200, 2x B200 or 2x B300. Blackwell users should build from source for the SM100 FlashMLA kernels. 

 What does the Mistral 5 license allow? 

 The weights use the Mistral 5 Ecosystem Open-Weight License, a modified MIT license. Commercial and non-commercial use are allowed. Model-as-a-Service operators need a separate agreement. So do organizations with more than $1B in annual revenue. DeepSeek V4.1 Flash and GLM-5.3-Flash use plain MIT. 

 Mistral 5 vs closest open-weight competitors 

 Feature Mistral 5 Flash Mistral 5 Nano DeepSeek V4.1 Flash 1214 GLM-5.3-Flash Total params 422.1B 95.2B 552B 320B Active params 24.1B 6.7B 16B 18B Context 1M 1M 1M Not stated on card License Mistral 5 Ecosystem (modified MIT) Mistral 5 Ecosystem (modified MIT) MIT MIT Input Text, image Text, image Text, image Text, image Hardware 8x H100, 4x H200, 2x B200 or 2x B300 1x H100 or 1x H200 Not disclosed Not disclosed AA Intelligence Index 40 36 41 Not disclosed Coding Agent Index v2.1 43 31 49 36.8 (Mistral card) AA Cyber Index 65 64 56.8, 1017 ckpt (Mistral card) 49.9 (Mistral card) Price in / out per 1M $0.21 / $0.60 $0.105 / $0.30 $0.30 / $1.20 Not disclosed on card 

 Key Takeaways 

 Flash: 422B total, 24B active, AA score 40. 

 Nano: 95B total, 6.7B active, fits 1 H100. 

 Top open-weight AA Cyber Index score: 65. 

 Trails DeepSeek V4.1 Flash on Terminal-Bench 4.1: 44.4 vs 53.0. 

 Modified MIT: MaaS and $1B+ firms need a deal. 

 Check out the Mistral 5 announcement , the Flash model card , the Nano model card and the vLLM fork .. For background, see our earlier coverage of Lyria 3 . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Mistral AI Releases Mistral 5 Flash and Nano Open-Weight MoE Models appeared first on MarkTechPost .
