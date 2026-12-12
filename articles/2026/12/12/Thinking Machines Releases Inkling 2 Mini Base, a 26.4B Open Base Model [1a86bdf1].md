---
id: "1a86bdf1f24f37f4"
title: "Thinking Machines Releases Inkling 2 Mini Base, a 26.4B Open Base Model"
url: "https://marktechpost.com/2026/12/11/thinking-machines-inkling-2-mini-base"
link: "https://marktechpost.com/2026/12/11/thinking-machines-inkling-2-mini-base"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-12T00:56:45Z"
published_date: "2026-12-12"
collected_at: "2026-12-12T13:04:23Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Thinking Machines Lab has released Inkling 2 Mini Base , the pretrained checkpoint behind its Inkling 2 Mini model. Inkling 2 Mini Base is a 26.4B-parameter looped Mixture-of-Experts model with open weights under Apache 2.0. It is available on Hugging Face and on Tinker for sampling and LoRA fine-tuning. You can check the deployment options and specs here through our GPULeaderboard.com chrome…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Hugging Face", "Thinking Machines", "Nvidia"]
topics: ["models & research", "products & launches", "chips & infrastructure", "safety & ethics"]
content_source: "summary"
word_count: 897
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Thinking Machines Releases Inkling 2 Mini Base, a 26.4B Open Base Model

MarkTechPost · Asif Razzaq · 2026-12-12

Thinking Machines Lab has released Inkling 2 Mini Base , the pretrained checkpoint behind its Inkling 2 Mini model. Inkling 2 Mini Base is a 26.4B-parameter looped Mixture-of-Experts model with open weights under Apache 2.0. It is available on Hugging Face and on Tinker for sampling and LoRA fine-tuning. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 26.4B total parameters. 3.4B active per loop pass, 5.4B per token across 3 passes. 512K-token training window. 

 Runs on: Tested on 1x NVIDIA DGX Spark. 32GB+ VRAM recommended. About 20GB checkpoint in mixed NVFP4 and MXFP8. 

 Best: The post-trained Inkling 2 Mini built from it reports 79.2% on SWE-bench Verified (bash only). 

 What is Inkling 2 Mini Base? 

 Inkling 2 Mini Base is the output of pretraining only. It comes before SFT, midtraining and reinforcement learning. It takes raw text with no chat template and predicts plausible next tokens. Thinking Machines team states that it behaves more like autocomplete than a chatbot. 

 The release shows 3 samples for “What is the capital of France?” One guesses country names. Another writes a multiple-choice quiz. A third produces web-style filler with a byline. The post-trained Inkling 2 Mini simply answers “Paris.” 

 How does the looped MoE architecture work? 

 It is a 24-layer decoder-only transformer with sparse MoE feed-forward layers. Each token goes to 8 of 128 experts per layer. Attention mixes local and global layers. 

 The middle 12 layers run 3 times with shared weights. That yields 48 layer applications per token from 24 layers of weights. One loop pass activates 3.4B parameters. Each extra pass adds about 1.0B, so the default 3 passes reach 5.4B. A vision transformer projects images into the same hidden space as text. Inputs are text and images. Output is text only. 

 Pruning and healing 

 After initial pretraining, the team pruned two-thirds of the experts. A healing phase then distilled the lost capacity from a larger internal base model. The released checkpoint is the end of healing. Its token distribution therefore partly reflects the teacher, not only the pretraining data. The research team reports that outputs stay varied across repeated samples rather than collapsing. 

 Why release a base model? 

 Fine-tuning a post-trained assistant inherits its persona and response format. That blocks custom characters and hides what post-training itself does. Thinking Machines lists 3 research directions: 

 Custom characters and non-assistant personas , building on Open Character Training . 

 Midtraining and post-training science : SFT recipes, RL algorithms and Model Spec Midtraining . 

 Base-model exploration : branching generation in the style of janus’s Loom . 

 How do you run Inkling 2 Mini Base? 

 The checkpoint is about 20GB in mixed NVFP4 and MXFP8. The model card lists 1x NVIDIA DGX Spark as supported hardware. Other GPUs work, with 32GB or more of VRAM recommended. Supported frameworks are SGLang, vLLM and Hugging Face Transformers. 

 The Hugging Face model card gives a 1-line vLLM command: vllm serve "thinkingmachines/Inkling-2-Mini-Base" . Tinker offers raw completion sampling via /v1/completions and LoRA fine-tuning. The Tinker Cookbook includes base-model fine-tuning recipes. The announcement gives no Tinker pricing. 

 Inkling 2 Mini Base benchmarks: what is published? 

 None. The model card says no standalone benchmark suite exists for this checkpoint. It points to the Inkling 2 Mini card for post-trained evaluations. That model reports 79.2% on SWE-bench Verified (bash only) and 71.6% on Terminal Bench v2.1. Those scores describe the post-trained chat model, not the base. 

 How does it compare with other open base models? 

 Feature Inkling 2 Mini Base ( model card ) Qwen3-30B-A3B-Base Nemotron 3 Nano 30B-A3B Base Gemma 4 26B A4B (base) Total params 26.4B 30.5B 31.6B ( tech report ) 25.2B ( card ) Active params 3.4B per pass, 5.4B with 3 loops 3.3B 3.2B (3.6B with embeddings) 3.8B Architecture Looped MoE, 24 layers (middle 12 run 3x) MoE, 48 layers Hybrid Mamba-Transformer MoE MoE, 30 layers Experts routed 8 of 128 8 of 128 6 of 128 ( paper ) 8 of 128, plus 1 shared Context 512K training window 32,768 Up to 1M (256K default config) 256K Modality Text + image in, text out Text Text Text + image in, text out License Apache 2.0 Apache 2.0 NVIDIA Nemotron Open Model License Apache 2.0 Pretraining tokens Not disclosed 36T About 25T Not disclosed Checkpoint / precision About 20GB, mixed NVFP4 + MXFP8 Not disclosed BF16 Not disclosed Tested hardware 1x DGX Spark, 32GB+ VRAM advised Not disclosed H100-80GB, A100 Not disclosed 

&&

 Key Takeaways 

 26.4B looped MoE, 5.4B active per token, Apache 2.0. 

 Pure pretraining checkpoint: no chat template, no safety tuning. 

 About 20GB; tested on 1x DGX Spark, 32GB+ VRAM advised. 

 No base benchmarks published; Tinker supports LoRA fine-tuning. 

 Built for character, post-training and alignment research. 

 Check out the announcement , model card and weights on Hugging Face . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Thinking Machines Releases Inkling 2 Mini Base, a 26.4B Open Base Model appeared first on MarkTechPost .
