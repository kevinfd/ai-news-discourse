---
id: "12177d694df0134d"
title: "Cloudflare Releases Clef 2, an Open-Weight Decision Model on Workers AI"
url: "https://marktechpost.com/2026/12/12/cloudflare-clef-2-decision-model-workers-ai"
link: "https://marktechpost.com/2026/12/12/cloudflare-clef-2-decision-model-workers-ai"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-13T02:41:28Z"
published_date: "2026-12-13"
collected_at: "2026-12-13T13:04:28Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Cloudflare has released Clef 2 , the second generation of its open-weight decision models. The Cloudflare Clef 2 decision model is live on Workers AI as @cf/cloudflare/clef-2 . It ships under Apache 2.0 with weights on Hugging Face . Developers get typed answers their code can branch on, with better accuracy than the first Clef. You can check the deployment options and specs here through our…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Context Engineering", "Decision Models", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model"]
orgs: ["Hugging Face", "OpenAI", "Perplexity", "Amazon"]
topics: ["models & research", "jobs & society", "products & launches", "business & funding"]
content_source: "summary"
word_count: 952
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Cloudflare Releases Clef 2, an Open-Weight Decision Model on Workers AI

MarkTechPost · Asif Razzaq · 2026-12-13

Cloudflare has released Clef 2 , the second generation of its open-weight decision models. The Cloudflare Clef 2 decision model is live on Workers AI as @cf/cloudflare/clef-2 . It ships under Apache 2.0 with weights on Hugging Face . Developers get typed answers their code can branch on, with better accuracy than the first Clef. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 57B total parameters per the Hugging Face listing ; active count not disclosed. 65,536-token context on Workers AI . 

 Runs on: Cloudflare-hosted Workers AI, or your own CUDA GPU via Transformers or vLLM. VRAM needs not disclosed; community quantizations exist. 

 Performance: Tops 9 of 12 decision benchmarks against 6 models in Cloudflare’s own table. 

 Best: PhishNChips accuracy of 99.8, versus 98.1 for Baseten Bison 1. 

 Worst: ToolRet nDCG@10 of 65.3, behind Bison 1 (72.9) and the first Clef (69.1). 

 What is Clef 2? 

 Clef 2 is a multimodal decision model from Cloudflare that returns probabilities instead of generated text. You send a state (text, JSON or images) and typed questions. The model scores every allowed option for every question in 1 pass. 

 Question types are noul (yes/no), choice and score . A request holds up to 64 questions. The format matches Clef, which Cloudflare launched in October as Jev-API compatible. 

 How does Clef 2 work? 

 Cloudflare Clef 2 runs on a new mixture-of-experts “Qwen4” backbone. This includes Qwen4-35B-A3B in BF16, including its vision encoder. A joint schema head scores options for all questions together. 

 That design skips token-by-token generation. Output tokens are therefore free. The first Clef sat on a frozen Qwen3.8-27B with low-rank adapters. 

 Images are the biggest input change. Clef 2 accepts up to 32 images per request, up from 4. For a separate answer per image, the limit is 12. Each image costs at most 1,024 tokens. Audio and video go to Clef-omni instead. 

 How does Clef 2 score on benchmarks? 

 All scores below come from Cloudflare’s changelog. They are self-reported, and no independent run is cited yet. 

 Clef 2 leads 9 of the 12 benchmarks in its main table. The largest margins are on classification and reasoning: 

 MMLU-Pro: 91.0, versus 82.1 for TypeSafe Jev 1.14. 

 Amazon ESCI macro-F1: 72.9, versus 63.0 for Bison 1. 

 When2Call: 96.7, up from 72.5 on the first Clef. 

 MuSR: 94.9, versus 89.1 for Bison 1. 

 On Cloudflare’s 0 to 100 Decision Score, Clef 2 posts 60.1 on HLE. OpenAI GPT-6 Luna (Decisions) scores 42.6 there. 

&&

 Where does Clef 2 fall short? 

 It does not win everywhere. Bison 1 leads ToolRet (72.9) and the home appliances task (100.0). Clef 2 scores 87.5 on home appliances, behind Clef-flash at 97.7. 

 On BRIGHT, Perplexity Decider v1.3 leads at 48.9. Clef 2 posts 47.2, just under the first Clef. 

 On TypeSafe workflow evals , Clef 2 trails Jev on customer service, 74.5 to 78.3. It leads the other 3 workflows. 

 Price is the other trade-off. Clef 2 lists at $0.24 per million input tokens. Jev 1.14 lists at $0.042 . Bison 1 lists at $0.10 . 

 How fast is Clef 2? 

 Cloudflare team reports about 100 ms on a typical request. Speedups over Clef grow with input length. Median latency on PhishNChips fell from 201 ms to 109 ms. On ToolRet, it fell from 1,802 ms to 677 ms, a 2.7x gain. 

 How do you deploy Clef 2? 

 Clef 2 runs on Workers AI through the env.AI.run() binding or REST at /ai/run . AI Gateway works with both endpoints. 

 Migration from Clef is 2 edits. Change the model ID to @cf/cloudflare/clef-2 and the selector to clef-2 . Question types, limits and response format stay the same. 

 Self-hosting is possible with the open weights. The Hugging Face card shows Transformers and vllm serve "Cloudflare/clef-2" . Docker Model Runner is listed too. 

 Pricing is unchanged from Clef: $0.24 per million input tokens , with output free. Media inputs bill at the input rate. 

 How does Clef 2 compare? 

 Feature Clef 2 Clef Baseten Bison 1 TypeSafe Jev 1.14 Perplexity Decider v1.3 Size 57B total ( HF listing ) Built on Qwen3.8-27B 31B Not disclosed Not disclosed Active params Not disclosed Not disclosed Not disclosed Not disclosed Not disclosed Backbone Qwen4-35B-A3B MoE Qwen3.8-27B Gemma 4 31B Not disclosed Not disclosed Context 65,536 64K 131,072 65.5K 262,144 Weights / license Open, Apache 2.0 Open, Apache 2.0 Open on Hugging Face Closed, hosted API Open, Apache Inputs Text, JSON, up to 32 images Text, JSON, up to 4 images Text, images Text Text, images Input price / 1M tokens $0.24 $0.24 $0.10 $0.042 $0.02 BFCL case exact* 99.4 98.5 98.1 96.4 97.8 ToolRet nDCG@10* 65.3 69.1 72.9 65.1 67.6 MMLU-Pro* 91.0 66.0 74.9 82.1 72.2 PhishNChips* 99.8 79.4 98.1 83.8 82.4 

 *Benchmark rows: Cloudflare’s changelog , self-reported. 

 Key Takeaways 

 Clef 2 tops 9 of 12 decision benchmarks in Cloudflare’s table. 

 Images per request jump from 4 to 32. 

 Long-input latency drops up to 2.7x versus Clef. 

 Apache 2.0 weights; $0.24 per million input tokens, output free. 

 Weak spots: ToolRet, home appliances, and price versus rivals. 

 Check out the changelog , model card and Workers AI docs . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Cloudflare Releases Clef 2, an Open-Weight Decision Model on Workers AI appeared first on MarkTechPost .
