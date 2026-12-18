---
id: "0b0e3345c2275dc3"
title: "Perplexity Releases Hydra 1 Flash, a 321B Open-Weight Research Model"
url: "https://marktechpost.com/2026/12/17/perplexity-releases-hydra-1-flash-a-321b-open-weight-research-model"
link: "https://marktechpost.com/2026/12/17/perplexity-releases-hydra-1-flash-a-321b-open-weight-research-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-17T14:14:33Z"
published_date: "2026-12-17"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Perplexity has released Perplexity Hydra 1 Flash, an open-weight model for web research. It can work alone or as a team of agents sharing the same weights. For developers, the draw is cost: Vals AI measured $0.09 per legal research task . \n\n TL;DR \n\n Size: 321B total parameters, 8 of 288 experts active per token, 1M-token context . \n\n Runs on: multi-GPU servers (about 328 GB in FP8), or the…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Perplexity", "OpenAI", "Anthropic", "Nvidia", "Hugging Face"]
topics: ["models & research", "agents & coding", "chips & infrastructure", "products & launches"]
content_source: "summary"
word_count: 895
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Perplexity Releases Hydra 1 Flash, a 321B Open-Weight Research Model

MarkTechPost · Asif Razzaq · 2026-12-17

Perplexity has released Perplexity Hydra 1 Flash, an open-weight model for web research. It can work alone or as a team of agents sharing the same weights. For developers, the draw is cost: Vals AI measured $0.09 per legal research task . 

 TL;DR 

 Size: 321B total parameters, 8 of 288 experts active per token, 1M-token context . 

 Runs on: multi-GPU servers (about 328 GB in FP8), or the Perplexity API. Official minimum hardware: not disclosed. 

 Performance: strong, low-cost web research, with scores rising as agents are added. 

 Best score: 55.77% on Legal Research Bench v2, up 8.17 points on its base model. 

 Worst score: 63.52% on Finance Agent v2.1, only 23rd of 54 models. 

 What is Perplexity Hydra 1 Flash? 

 Hydra 1 Flash is a 321B mixture-of-experts research model from Perplexity, built on Z.ai’s GLM-5.3-Flash . Perplexity froze the base and trained rank-32 LoRA adapters with reinforcement learning only. The published weights have those adapters merged in. 

 The final run used 1,000 NVIDIA GB300 GPUs for about 5 days . It covered about 212B trained tokens and up to 12,000 live-web sandboxes. 

 How does multi-agent RL work in Hydra? 

 Each agent, called a peer, writes short programs that search, fetch and filter pages. Peers share a workspace and message each other asynchronously. Peer 0 splits the work and submits the final answer. 

 3 design choices matter most: 

 No fixed answer key: graders check claims against the cited pages . 

 Priced effort: rewards subtract web-tool cost and modeled latency at low and high effort. 

 Unscripted teamwork: messages between agents received no direct supervision . 

 Training never used more than 4 peers. Teams of 8 and 16 were tested zero-shot. 

 How does Hydra 1 Flash perform on benchmarks? 

 Independent results : Vals AI ran a single Hydra agent at high effort, using its own harness. 

 Legal Research Bench v2 : 55.77%, against 47.60% for the base model. Average time fell from 48m13s to 4m41s. 

 Finance Agent v2.1 : 63.52%, against 60.59% for the base model. 

 Perplexity calls Hydra the top open-weight model on the legal test. The margin is thin. GLM 5.3 scores 55.29% , well inside Hydra’s ±3.45 point error range. 

 Self-reported results : WANDR is Perplexity’s own benchmark for wide, evidence-heavy research. Hydra used 99 of its tasks . 

 At high effort, 1 agent scores 65.5% and 4 agents score 80.6% . 

 Modeled latency drops from 97 to 69.3 minutes. 

 16 agents reach 87.3%, at $5.58 per task against $0.95 for 1 agent. 

 A single Hydra agent matches Claude Opus 5.5 at under a fifth of its cost. GPT-6.2 Sol still has the highest single-agent score. 

 How does it compare with GLM-5.3-Flash, Claude Opus 5.5 and GPT-6.2 Sol? 

 Feature Hydra 1 Flash GLM-5.3-Flash (base) Claude Opus 5.5 GPT-6.2 Sol Developer Perplexity Z.ai Anthropic OpenAI Total parameters 321B 320B (321B in file metadata) Not disclosed Not disclosed Active parameters Not disclosed (8 of 288 experts) 18B Not disclosed Not disclosed Context window 1M 1M 1M 1.05M License MIT (weights), Apache 2.0 (harness) MIT Proprietary Proprietary Input modality Text only , per Vals AI Text, image, video, file Text, image Text, image Minimum hardware Not disclosed (about 328 GB FP8 weights) Not disclosed Hosted only Hosted only API price per 1M tokens (input / output) $0.15 / $0.50 $0.15 / $0.50 (Perplexity API) $4 / $20 $2 / $10 Legal Research Bench v2 55.77% 47.60% 57.21% 43.27% Legal cost / time per task $0.09 / 4m41s $0.23 / 48m13s $23.45 / 1h48m $3.71 / 1h08m Finance Agent v2.1 63.52% 60.59% 67.85% 58.91% Finance cost per task $0.06 $0.07 $8.91 $2.06 

 Benchmark scores, costs and times come from Vals AI and were checked on December 17, 2026. 

 How can developers run Hydra 1 Flash? 

 Hosted: the Hydra CLI runs on macOS or Linux and needs Rust 1.95 or later. A Perplexity API key covers inference and web search. 

 Copy Code Copied Use a different Browser cargo install --locked --git https://github.com/perplexityai/hydra.git hydra-harness
hydra chat --model perplexity/hydra-1-flash --peers 4 --allow-shell 

 The --allow-shell flag gives agents your own permissions. Perplexity recommends a Docker sandbox . 

 Self-hosted: the FP8 files total about 328 GB . That rules out 24 GB consumer cards and a single 80 GB H100. Perplexity names vLLM and SGLang as serving options but lists no minimum hardware. Built-in web retrieval still needs a Perplexity key . 

 Key Takeaways 

 Hydra 1 Flash is a 321B MIT-licensed research model built on GLM-5.3-Flash. 

 It scores 55.77% on Legal Research Bench v2 at $0.09 per task. 

 4 agents lift WANDR from 65.5% to 80.6% at high effort. 

 Its open-weight legal lead over GLM 5.3 is only 0.48 points. 

 Self-hosting means about 328 GB of weights before any context memory. 

 Check out the technical report , model card and GitHub repo . For background, see our earlier coverage of Lyria 3 . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Perplexity Releases Hydra 1 Flash, a 321B Open-Weight Research Model appeared first on MarkTechPost .
