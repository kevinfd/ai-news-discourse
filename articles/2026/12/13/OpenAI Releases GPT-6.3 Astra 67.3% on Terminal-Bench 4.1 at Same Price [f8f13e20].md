---
id: "f8f13e20f00058b9"
title: "OpenAI Releases GPT-6.3 Astra: 67.3% on Terminal-Bench 4.1 at Same Price"
url: "https://marktechpost.com/2026/12/12/openai-gpt-6-3-astra-release"
link: "https://marktechpost.com/2026/12/12/openai-gpt-6-3-astra-release"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-13T03:17:46Z"
published_date: "2026-12-13"
collected_at: "2026-12-13T13:04:28Z"
authors: ["Michal Sutter"]
language: "en"
summary: "OpenAI has released GPT-6.3 Astra , its new flagship model for coding, visual design and professional work. GPT-6.3 Astra is a closed-weights model from OpenAI that succeeds GPT-6.2 Astra at the same API price. It ships in ChatGPT, Codex and the API as gpt-6.3-astra . The main change to notice for developers is persistent reasoning. This mode lets the model work on one problem for up to 24…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning", "Python"]
orgs: ["OpenAI", "Anthropic", "Google", "Hugging Face"]
topics: ["models & research", "agents & coding", "health & science", "products & launches"]
content_source: "summary"
word_count: 953
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# OpenAI Releases GPT-6.3 Astra: 67.3% on Terminal-Bench 4.1 at Same Price

MarkTechPost · Michal Sutter · 2026-12-13

OpenAI has released GPT-6.3 Astra , its new flagship model for coding, visual design and professional work. GPT-6.3 Astra is a closed-weights model from OpenAI that succeeds GPT-6.2 Astra at the same API price. It ships in ChatGPT, Codex and the API as gpt-6.3-astra . The main change to notice for developers is persistent reasoning. This mode lets the model work on one problem for up to 24 hours. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 1,050,000-token context window (922K max input, 128K max output). 

 Runs on: OpenAI’s cloud only (ChatGPT, Codex, API). Closed weights, so no self-hosting and no quantized variants. 

 Performance: Leads 7 of 9 rows in OpenAI’s table vs Opus 5.5, Fable 5.2 and Gemini 4 Neon. 

 Best: 89.6% on Vals Code Migration v1.1 (Fable 5.2: 85.8%). 

 Worst: Trails Fable 5.2 on AA Intelligence Index (64.0 vs 64.8) and FrontierCode-AA 2.0 (48.4% vs 48.8%). 

 What is GPT-6.3 Astra? 

 GPT-6.3 Astra is OpenAI’s flagship model for coding, visual design and professional work. The API model page lists text, image and audio input with text output. The knowledge cutoff is May 18, 2026. Reasoning effort has 5 levels, from low to max . 

 How does persistent reasoning work? 

 Persistent mode gives Astra more time on a single task than even max effort allows. OpenAI’s developer guide states that the model questions its own assumptions. It uses what it learns from each attempt to improve the next. It can work for up to 24 hours on hard coding, science and gaming problems. You omit the reasoning effort parameter when you use it. It is available in Codex settings and the Responses API. 

 OpenAI reports 2 results for this mode. On math research problems, persistent mode scored 78.5% versus 67.3% at max effort. On KernelGen 1P, it scored 76.5% versus 60.8%. 

 What else changed: audio, video and speed 

 Astra processes audio directly as tokens, not through transcripts. For video, it encodes frames together to use fewer tokens. It can revisit short segments at a higher frame rate. OpenAI says API standard and fast modes are served 25% faster. On frontend work, raters preferred it over GPT-6.2 Astra in nearly 4 of 5 comparisons. That test covered 855 website prompts. 

 How does GPT-6.3 Astra perform on benchmarks? 

 OpenAI compared Astra with Claude Opus 5.5, Claude Fable 5.2 and Gemini 4 Neon. It reports both score and cost per task. All figures below are self-reported by OpenAI. 

 Terminal-Bench 4.1: 67.3% at $4.40 per task. Opus 5.5 and Fable 5.2 both scored 65.8%. 

 Terminal-Bench-Science 0.1: 78.9%, ahead of Fable 5.2 at 74.6%. 

 Vals Code Migration v1.1: 89.6%, ahead of Fable 5.2 at 85.8%. 

 Harvey Legal Agent Benchmark-AA v1.1: 17.5%, versus 7.2% for Fable 5.2. 

 Data Science (internal): 51.0%, versus 45.7% for Gemini 4 Neon. 

 Astra loses 2 rows. Fable 5.2 leads the AA Intelligence Index v5.0.2 (64.8 vs 64.0). It also leads FrontierCode-AA 2.0 (48.8% vs 48.4%). 

 Cost is the stronger story. Astra’s Terminal-Bench 4.1 run cost $4.40 per task. Fable 5.2 cost $49.98. OpenAI calls this one-tenth; the table math is closer to one-eleventh. 

&

 How much does it cost and where is it available? 

 API pricing is unchanged from GPT-6.2 Astra. It costs $8 input, $0.40 cached input and $40 output per 1M tokens. Above 272,000 input tokens, long-context rates apply to the whole request. Those rates are $16 input, $0.80 cached input and $60 output. Batch costs half the standard rate. Fast mode costs double. 

 In ChatGPT and Codex, Astra reaches Plus, Pro, Business, Edu and Enterprise users. Plus, Pro and Business get 3x the usage of GPT-6.2 Astra on the same plan. The API supports Chat Completions, Responses and Batch. Realtime, Assistants and fine-tuning are not supported. Audio and video understanding also reach the Responses API and Agents API. 

 GPT-6.3 Astra vs closest competitors 

 Feature GPT-6.3 Astra Claude Fable 5.2 Claude Opus 5.5 Gemini 4 Neon Developer OpenAI Anthropic Anthropic Google Released Dec 11, 2026 ( Pydantic AI ) Nov 9, 2026 Sep 22, 2026 ( Anthropic ) Nov 18, 2026 Parameters Not disclosed Not disclosed Not disclosed Not disclosed Context window 1.05M 1M ( docs ) 1M ( docs ) 1M Max output 128K 128K ( docs ) 128K ( docs ) Not disclosed Weights Closed Closed Closed Closed API price, input / output per 1M $8 / $40 $8 / $40 $4 / $20 $3 / $15 Terminal-Bench 4.1 ( OpenAI-reported ) 67.3% 65.8% 65.8% 61.2% (Google: 65.2%) Terminal-Bench-Science 0.1 78.9% (OpenAI) 74.6% (Anthropic, OpenAI) 63.3% (OpenAI); 58.7% (Anthropic) 70.5% (Google, OpenAI) Vals Index v2.3 ( OpenAI-reported ) 71.7% 70.4% 68.6% 69.8% Cost per task, Terminal-Bench 4.1 ( OpenAI-reported ) $4.40 $49.98 $14.30 $5.82 

 Key Takeaways 

 GPT-6.3 Astra keeps $8/$40 pricing with a 1.05M-token context window. 

 Persistent mode runs up to 24 hours per problem in Codex and the Responses API. 

 OpenAI reports 67.3% on Terminal-Bench 4.1 at $4.40 per task. 

 Fable 5.2 still edges it on AA Intelligence Index and FrontierCode-AA. 

 Inputs above 272K tokens trigger long-context pricing on the whole request. 

 Check out the official announcement , the API model page and the GPT-6.3 developer guide . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post OpenAI Releases GPT-6.3 Astra: 67.3% on Terminal-Bench 4.1 at Same Price appeared first on MarkTechPost .
