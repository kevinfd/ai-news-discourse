---
id: "0de48534437ccfbe"
title: "Prime Intellect Releases INTELLECT-4, a 284B Open-Weight Agent Model"
url: "https://marktechpost.com/2026/12/20/prime-intellect-intellect-4-release"
link: "https://marktechpost.com/2026/12/20/prime-intellect-intellect-4-release"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-21T04:24:45Z"
published_date: "2026-12-21"
collected_at: "2026-12-21T13:04:54Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Prime Intellect has released INTELLECT-4 , a 284B-parameter open-weight model for long-running agents. INTELLECT-4 is a Mixture-of-Experts model from Prime Intellect that activates 13B parameters per token. It was trained natively as a recursive language model (RLM), so it acts by writing Python. Weights ship under an MIT license . For developers, the training framework, environments library and…"
tags: ["Agentic AI", "AI Agents", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "For Devs", "Generative AI", "Harness", "Language Model", "Large Language Model"]
orgs: ["DeepSeek", "Anthropic", "Hugging Face"]
topics: ["models & research", "agents & coding", "chips & infrastructure", "products & launches"]
content_source: "summary"
word_count: 939
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Prime Intellect Releases INTELLECT-4, a 284B Open-Weight Agent Model

MarkTechPost · Asif Razzaq · 2026-12-21

Prime Intellect has released INTELLECT-4 , a 284B-parameter open-weight model for long-running agents. INTELLECT-4 is a Mixture-of-Experts model from Prime Intellect that activates 13B parameters per token. It was trained natively as a recursive language model (RLM), so it acts by writing Python. Weights ship under an MIT license . For developers, the training framework, environments library and agent harness are open too. 

 TL;DR 

 Size: 284B total, 13B active parameters , 1M-token context, text only. 

 Runs on: 4x B200, B300, GB200 or H200, or 8x H100 . Weights take 296 GB in MXFP8. An unofficial NVFP4 build targets 2 GPUs. 

 Performance: Ranks first on 7 of 14 suites among 6 open models, including 1 tie. Scores are self-reported. 

 Best score: 64.3% on APEX-Agents 1.1 , which is 8.1 points ahead of second place. 

 Worst score: 58.0% on DeepSWE 1.1 , which is 14.1 points behind Inkling 2 Small. 

 Best thing: Strong knowledge-work agent scores at $0.10 input and $0.40 output per 1M tokens. 

 Worst thing: Newer DeepSeek models are missing from the comparison, and they score higher on coding. 

 How does INTELLECT-4 work as a recursive language model? 

 INTELLECT-4 treats Python as its main interface. In Prime Agent , it sees only 2 native tools : ipython and wait . Every other tool is a Python function inside a persistent kernel. 

 That design changes 3 things: 

 Tool calls happen in code. The model can loop, filter and store results as variables. 

 Sub-agents are delegated. All agents in a rollout share 4 slots for model calls. 

 Context is compacted. Work continues past the context window, under a shared 10M-token budget. 

 How was INTELLECT-4 trained? 

 INTELLECT-4 was post-trained from DeepSeek-V4-Flash-Base . Prime Intellect did not pre-train a new base model. 

 Supervised fine-tuning: 5.2M sequences generated in-house. 

 Reinforcement learning: About 21,400 tasks and more than 5M rollouts. 

 Compute: 1,130 RL steps over 9.5 days on 456 B200 GPUs. 

 During RL, DeepSWE pass@1 rose from 38.0% to 56.6% at max effort. Low effort ended above the starting max score, using 33% fewer tokens. 

&&&

 How does INTELLECT-4 perform on benchmarks? 

 INTELLECT-4 is strongest on knowledge work and mixed on coding. It averages 62.0% on knowledge work and 43.2% on coding . Inkling 2 Small averages 45.8% on coding, and GLM-5.3 Flash averages 45.0%. 

 Against DeepSeek-V4-Flash-0731 , which shares its base, it wins 13 of 14 suites. The exception is Terminal-Bench 2.1, at 81.0 versus 82.7. 

 Prime Intellect also estimates theoretical inference cost per episode . INTELLECT-4 scores 0.84 overall, versus 1.62 for Inkling 2 Small. GLM-5.3 Flash is cheaper on knowledge work, at 0.36 versus 0.40. These figures use token counts and active parameters, not billed prices. 

 How much does the harness matter? 

 The harness matters a lot. Prime Intellect ran identical INTELLECT-4 weights in 3 harnesses on a Terminal-Bench subset: 

 Prime Agent: 71.6% at $0.067 per episode. 

 Claude Code: 66.7% at $0.192 per episode. 

 Pi: 63.0% at $0.054 per episode. 

 That test suggests lower scores outside Prime Agent, the harness it was trained in. 

 INTELLECT-4 vs DeepSeek, GLM-5.3 Flash and Inkling 2 Small 

 Feature INTELLECT-4 DeepSeek-V4-Flash-0731 DeepSeek-V4.1-Flash GLM-5.3-Flash Inkling 2 Small Total / active parameters 284B / 13B 284B / 13B 552B / 16B (8B in prefill) 320B / 18B 594B / 17B Context 1M 1M 1M 1M 1M Input Text Text Text, image Text, image, video, file Text, image License MIT MIT MIT MIT Apache 2.0 Example hardware 4x B200 or H200, or 8x H100 4x GB300 node Not disclosed on model card Not disclosed on model card 2x B300 or 4x H200 (NVFP4) DeepSWE 1.1 58.0 54.4 77.0 (1017) 63.4 (Z.ai) , 63.7 (Prime Intellect) 72.1 Terminal-Bench 2.1 81.0 82.7 90.6 84.3 81.3 (Prime Intellect) APEX-Agents 1.1 64.3 55.3 (Prime Intellect) Not disclosed 52.8 (Prime Intellect) 56.2 (Prime Intellect) API price per 1M tokens (in / out) $0.10 / $0.40 Retired on DeepSeek’s API $0.15 / $0.60 off-peak $0.15 / $0.50 From $0.15 / $0.50 

 How can developers run INTELLECT-4? 

 There are 3 routes: 

 Prime Agent: Free, but free-tier traces are collected to train INTELLECT-4.1. Avoid it for private code. 

 API: Prime Inference or OpenRouter , which currently lists 1 provider. 

 Self-hosting: vLLM nightly , until version 0.37.0 ships. 

 Self-hosting needs the intellect4 tokenizer mode and parsers. The model has no Jinja chat template . 

 Key Takeaways 

 INTELLECT-4 is a 284B MIT-licensed MoE with 13B active parameters. 

 It leads its 6-model table on APEX-Agents 1.1, at 64.3%. 

 It trails Inkling 2 Small by 14.1 points on DeepSWE 1.1. 

 The harness alone moves Terminal-Bench results by up to 8.6 points. 

 Free usage in Prime Agent trades away your traces. 

 FAQ 

 Is INTELLECT-4 open source? The weights use an MIT license. The prime-rl, verifiers and Prime Agent code is also open. 

 What hardware does INTELLECT-4 need? It needs 4 GPUs with at least 141 GB each, or 8 H100 GPUs. 

 How much does INTELLECT-4 cost? OpenRouter lists $0.10 per 1M input tokens and $0.40 per 1M output tokens. 

 Check out the technical report , the model card and the prime-rl repo . For background, see our earlier coverage of Lyria 3 . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Prime Intellect Releases INTELLECT-4, a 284B Open-Weight Agent Model appeared first on MarkTechPost .
