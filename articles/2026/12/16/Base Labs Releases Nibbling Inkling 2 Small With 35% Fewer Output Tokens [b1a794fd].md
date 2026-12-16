---
id: "b1a794fd983eadc3"
title: "Base Labs Releases Nibbling: Inkling 2 Small With 35% Fewer Output Tokens"
url: "https://marktechpost.com/2026/12/15/base-labs-nibbling-inkling-2-small-post-trained-model"
link: "https://marktechpost.com/2026/12/15/base-labs-nibbling-inkling-2-small-post-trained-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-16T02:12:42Z"
published_date: "2026-12-16"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Base Labs, the research arm of Baseten, has released Nibbling . The model is a post-trained version of Thinking Machines’ Inkling 2 Small . The goal is efficiency, not a new accuracy record. On 15 public benchmarks it never trained on, Nibbling scores 44.5 against 45.0 for its base model. It does so with 65% of the output tokens. \n\n TL;DR \n\n Size: 594B total, 17B active . Trained at up to…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Language Model", "Large Language Model", "Machine Learning", "New Releases"]
orgs: ["Thinking Machines", "DeepSeek", "Hugging Face"]
topics: ["models & research", "jobs & society", "agents & coding", "products & launches"]
content_source: "summary"
word_count: 774
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Base Labs Releases Nibbling: Inkling 2 Small With 35% Fewer Output Tokens

MarkTechPost · Asif Razzaq · 2026-12-16

Base Labs, the research arm of Baseten, has released Nibbling . The model is a post-trained version of Thinking Machines’ Inkling 2 Small . The goal is efficiency, not a new accuracy record. On 15 public benchmarks it never trained on, Nibbling scores 44.5 against 45.0 for its base model. It does so with 65% of the output tokens. 

 TL;DR 

 Size: 594B total, 17B active . Trained at up to 262,144 tokens of context. 

 Runs on: No minimum listed. The base model needs 500GB+ of VRAM , such as 4 H200 GPUs. 

 Performance: 44.5 against 45.0 for its base on 15 unseen benchmarks, using 65% of the output tokens. 

 Best: BrokenArXiv, up 5.3 points to 64.1 . 

 Worst: SWE-Atlas RF, down 5.4 points to 44.6 . 

 What is Nibbling? 

 Nibbling is a multimodal reasoning model from Base Labs that gives Inkling 2 Small shorter outputs. The base is a 594B-parameter mixture-of-experts model with 17B active parameters. Developers choose low, medium, high or xhigh reasoning effort per request. 

 How does Nibbling work? 

 Training ran in 2 stages, both described in the technical report . 

 Stage 1: This has 3 teachers. Base Labs trained 3 copies of Inkling 2 Small with GRPO, a reinforcement learning method. One learned software engineering, one knowledge work, and one scientific and visual reasoning. A linear length penalty made long outputs cost reward. 

 Stage 2: This has 1 student. Multi-teacher on-policy distillation (MOPD) merged them. The student writes its own attempt, and the matching teacher scores each token. Tokens the teacher finds more likely than the student does receive a positive advantage. The teacher only supplies log-probabilities for the student’s own tokens. 

 The student came out within 1 point of its teachers at high effort, 74.0 against 74.7. Each run used up to 400 B200 chips . 

 Why did Base Labs reject 89% of its coding tasks? 

 Most open coding tasks failed the audit. Base Labs reviewed 13,698 software tasks and kept 1,568 , or 11.4%. Its audit findings include LLM judges open to prompt injection and graders that accepted “ok” as an answer. 

 The team also built 6 environments, including causal graph discovery, parametric CAD and block counting. Difficulty was tuned so the base model succeeds 20% to 50% of the time . 

 &&&

 How does Nibbling perform on benchmarks? 

 Efficiency transferred to new tasks, but accuracy gains mostly did not. All numbers are self-reported, with 1 attempt per task . 

 On held-out tasks from its training environments, Nibbling scores 74.0 against 62.0 at high effort. It averages 18.5K output tokens against 30.7K. At low effort it reaches 69.3 with 8.0K tokens. Inkling 2 Small at xhigh gets 61.3 with 43.4K. 

 On the 15 unseen benchmarks, the lead disappears. Nibbling improves on 5 and drops on 10 at high effort, per Table 3 : 

 Gains: BrokenArXiv rises from 58.8 to 64.1, and GDP.pdf v2 from 17.0 to 21.0. 

 Near ties: SWE-bench Pro slips from 60.1 to 59.0, using 34K tokens instead of 53K. 

 Losses: SWE-Atlas RF falls from 50.0 to 44.6, and ZeroBench from 41.0 to 38.2. 

 How does Nibbling compare with other open models? 

 Metrics Nibbling Inkling 2 Small DeepSeek-V4.1-Flash MiniMax-M3.1-Flash Total parameters 594B 594B 552B backbone About 428B Active parameters 17B (base model) 17B 8B prefill, 16B decode 23B Context Trained up to 262,144 tokens Up to 1M Up to 1M Up to 1M Input Text, image Text, image Text, image Text, image, video License Baseten Non-Commercial Research Apache 2.0 MIT MiniMax Community Hardware listed on card Not disclosed 500GB+ VRAM (NVFP4) Not disclosed Not disclosed Terminal-Bench 4.0 18.2, high effort 16.7, high effort, Base Labs run 31.2, max effort 38.1, Codex harness 

 Key Takeaways 

 Nibbling scores 44.5 against 45.0 on 15 unseen benchmarks, with 35% fewer output tokens. 

 3 specialist teachers were distilled into 1 student with MOPD. 

 Only 11.4% of audited software tasks were good enough to keep. 

 Coding accuracy slipped, with SWE-Atlas RF down 5.4 points. 

 Weights are gated and non-commercial, while Inkling 2 Small stays Apache 2.0. 

 Check out the technical report , the model card and the environments dataset . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Base Labs Releases Nibbling: Inkling 2 Small With 35% Fewer Output Tokens appeared first on MarkTechPost .
