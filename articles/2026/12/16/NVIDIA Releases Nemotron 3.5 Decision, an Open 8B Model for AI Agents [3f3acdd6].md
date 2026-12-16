---
id: "3f3acdd6f1cf03cd"
title: "NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents"
url: "https://marktechpost.com/2026/12/16/nvidia-nemotron-3-5-decision-open-8b-model"
link: "https://marktechpost.com/2026/12/16/nvidia-nemotron-3-5-decision-open-8b-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-16T11:04:07Z"
published_date: "2026-12-16"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "NVIDIA has released Nemotron 3.5 Decision , an open 8B decision model for AI agents. It reads evidence, a question and your list of options. It returns a probability for each option and writes no text. Agents constantly decide which tool to call, whether an action is safe and when to escalate. \n\n TL;DR \n\n Size: 8.49B parameters , dense, with up to 131,072 input tokens per read. \n\n Runs on: 1…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Context Engineering", "Decision Models", "Editors Pick", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Nvidia", "Hugging Face", "Perplexity"]
topics: ["models & research", "chips & infrastructure", "agents & coding", "products & launches"]
content_source: "summary"
word_count: 930
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents

MarkTechPost · Asif Razzaq · 2026-12-16

NVIDIA has released Nemotron 3.5 Decision , an open 8B decision model for AI agents. It reads evidence, a question and your list of options. It returns a probability for each option and writes no text. Agents constantly decide which tool to call, whether an action is safe and when to escalate. 

 TL;DR 

 Size: 8.49B parameters , dense, with up to 131,072 input tokens per read. 

 Runs on: 1 NVIDIA GPU. NVFP4 needs Blackwell and about 7.09 GB for weights . BF16 needs Ampere or newer and about 17 GB . 

 Performance: 66 on the Artificial Analysis Decision Index , tied for #1 among open-weights decision models under 10B. 

 Best score: 95 on When2Call , the index’s tool-calling test. 

 Worst score: 48 on HLE-MultiChoice , with 0% accuracy. 

 Best thing: Open weights with fast, bounded decisions on your own GPU. 

 What is Nemotron 3.5 Decision? 

 Nemotron 3.5 Decision is a decision model from NVIDIA that scores options you define. It is NVIDIA’s first model of this type . It supports 3 question types: a choice, a yes/no and a score on an ordered rubric. Each question takes up to 256 options , and each request takes up to 512 questions. 

 NVIDIA groups the use cases as secure, route and triage . Examples include prompt-injection checks, model selection and ticket sorting. 

 How does Nemotron 3.5 Decision work? 

 The model fills every answer slot in 1 forward pass, under a custom attention mask . It starts from Nemotron-Labs-Diffusion-8B , NVIDIA’s diffusion language model, which builds on Ministral 3. NVIDIA then trained it on more than 19 million decision rows . 

 Developers pick between 2 read modes : 

 Accurate mode (default): The model reads the evidence again for each question. Evidence and question attend to each other. 

 Fast mode: The model reads the evidence once for all questions. The evidence cannot see the questions, so accuracy can drop. 

 The model card calls these accuracy mode and throughput mode. 

 &&&

 How does it score on benchmarks? 

 Nemotron 3.5 Decision scores 66 on the Artificial Analysis index, level with Elephant 9B and Jev 1.14. It beats Perplexity’s Decider Flash v1.3, at 64. It averaged 98 ms per task, against a median of 206 ms. Elephant 9B at 70 ms and Jev 1.14 at 92 ms were faster . 

 The Hugging Face Decision Index is less kind. Nemotron’s Full score is 56.53 on edition 0.4.1. Jev 1.14 has 60.24 on the same edition . Elephant 9B reports 62.65 on edition 0.4 . 

 NVIDIA also cites a median of about 18 ms per decision on 1 RTX PRO 6000. It calls that the fastest result among 5B to 10B models on that board. The 98 ms figure times a hosted endpoint, so the numbers are not comparable. 

 Both leaderboards tested NVFP4 in throughput mode . The model card gives no index score for the default accurate mode. 

 Nemotron 3.5 Decision vs Elephant 9B, Decider Flash and Jev 

 Metrics Nemotron 3.5 Decision Elephant 9B Decider Flash v1.3 Jev 1.14 Developer NVIDIA Base Labs (Baseten) Perplexity TypeSafe AI Size 8.49B 9B 4B class (Qwen3.5-4B base) Not disclosed Context 131,072 per read 16,384 32,768 default 64K per request, 32K per question Input Text, JSON Text, images Text, images Text, images License OpenMDW 1.1 MIT and Apache 2.0 Apache 2.0 Proprietary Weights in memory About 7.09 GB NVFP4 , about 17 GB BF16 Not disclosed (1 CUDA GPU) About 8.5 GiB BF16 Not disclosed AA Decision Index v2.1 66 66 64 66 AA time per task 98 ms 70 ms Not disclosed 92 ms HF Decision Index, Full 56.53 (0.4.1) 62.65 (0.4) Not disclosed 60.24 (0.4.1) Price per 1M input tokens $0.042 (DeepInfra) $0.035 (Baseten) $0.01 $0.042 

 ‘Not disclosed’ means the developer’s own page, or the index page we checked, gives no figure. AA = Artificial Analysis. Checked December 16, 2026. 

 How can developers run it? 

 Weights are on Hugging Face under OpenMDW 1.1, and commercial use is allowed. The model runs on vLLM, SGLang, llama.cpp and NVIDIA NIM . This vLLM command comes from the model card: 

 Copy Code Copied Use a different Browser docker run --rm --gpus all --shm-size=1g -p 127.0.0.1:8000:8000 \
 vllm/vllm-openai:nemotron-3.5-decision-8b \
 nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4 \
 --host 0.0.0.0 --port 8000 \
 --max-model-len 32768 --max-num-batched-tokens 32768 

 DeepInfra hosts it at $0.042 per 1M input tokens . NVIDIA lists a free endpoint on its API catalog. 

 Fine-tuning starts from the BF16 weights. NVIDIA’s LoRA recipe peaks at about 18 GiB on 1 GPU. Docusign reports document-classification F1 rising from about 66% to 82% after a short LoRA run. 

 Key Takeaways 

 1 forward pass, a probability per option, 0 generated text. 

 Ties for #1 under 10B on Artificial Analysis, with a score of 66. 

 Trails Jev 1.14 on the Hugging Face Decision Index, 56.53 to 60.24. 

 NVFP4 weights take about 7.09 GB but need a Blackwell GPU. 

 Test both read modes and set your own thresholds before routing on confidence. 

 Check out the technical blog , NVFP4 model card , BF16 model card , cookbooks and fine-tuning recipes . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents appeared first on MarkTechPost .
