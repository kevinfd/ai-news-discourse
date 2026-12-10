---
id: "5ca8352b758bace4"
title: "Meta AI Releases Muse Ember 1.1: 30% Cheaper Small Model Built for Agent Subtasks"
url: "https://marktechpost.com/2026/12/09/meta-muse-ember-1-1-release"
link: "https://marktechpost.com/2026/12/09/meta-muse-ember-1-1-release"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-09T12:11:22Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Meta just released Muse Ember 1.1 . It updates Muse Ember 1.0 , the smallest model in Meta’s Muse family. Muse Ember 1.1 is a proprietary multimodal reasoning model from Meta, built for repeated agent tasks. Meta says it scores higher on agent, coding and multimodal tests at roughly half the cost per task. List pricing drops 30% to $0.07 per million input tokens. The long-prompt surcharge from…"
tags: ["Agentic AI", "AI Agents", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Meta", "Anthropic", "OpenAI", "Hugging Face"]
topics: ["models & research", "agents & coding", "products & launches", "business & funding"]
content_source: "summary"
word_count: 909
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Meta AI Releases Muse Ember 1.1: 30% Cheaper Small Model Built for Agent Subtasks

MarkTechPost · Asif Razzaq · 2026-12-09

Meta just released Muse Ember 1.1 . It updates Muse Ember 1.0 , the smallest model in Meta’s Muse family. Muse Ember 1.1 is a proprietary multimodal reasoning model from Meta, built for repeated agent tasks. Meta says it scores higher on agent, coding and multimodal tests at roughly half the cost per task. List pricing drops 30% to $0.07 per million input tokens. The long-prompt surcharge from version 1.0 is gone. 

 TL;DR 

 Size: Parameter count not disclosed. 1M-token context, up to 512K output tokens. 

 Runs on: Meta’s hosted API only. No open weights, so no local GPU, laptop or phone deployment. 

 Performance: Leads Claude Haiku 5.5 and GPT-6 Luna on 11 of 12 rows in Meta’s table. 

 Best: 54.0 on Terminal-Bench 4.1-AA, versus 33.3 for Claude Haiku 5.5. 

 Worst: 29.7 on FrontierCode 2.0.1-AA, behind Claude Haiku 5.5 at 34.9. 

 What is Muse Ember 1.1? 

 Muse Ember 1.1 is the second version of Meta’s smallest Muse model. It ships four weeks after Ember 1.0. The API model ID is muse-ember-1.1 . It is available on the Meta Model API and in Muse Code. 

 The context window is 1M tokens. Meta team states that the model accepts text, images, audio and video. Weights and parameter count are not public. 

 How does Muse Ember 1.1 work as a subagent? 

 Meta positions Ember 1.1 as a worker, not a planner. In its release post , Meta team states that it works best as a subagent. A larger model like Muse Wonder handles planning. Ember then takes on the repeated tasks. 

 In practice that means tool calls, coding subtasks, routing, extraction and long-document parsing. These are high-volume calls where per-token cost dominates the bill. 

 Muse Ember 1.1 benchmarks: where does it lead? 

 All scores below are at max reasoning effort, from Meta’s published table. Rows marked AA were run by Artificial Analysis. 

 Artificial Analysis Intelligence Index v5.0.2: 41, up from 36 on Ember 1.0. Claude Haiku 5.5 scores 37 and GPT-6 Luna 28. 

 Terminal-Bench 4.1-AA: 54.0, versus 41.9 (Ember 1.0), 33.3 (Haiku 5.5) and 12.6 (Luna). 

 AutomationBench-AA: 42.2, versus 13.9 for Haiku 5.5 and 20.2 for Luna. 

 Coding Agent Index-AA: 46, versus 30 for Haiku 5.5 and 26 for Luna. 

 OSWorld 2.1: 75.7 with partial credit and 39.1 on binary pass rate. 

 Vals Index: 61.7, versus 57.0 for Haiku 5.5. 

 On cost, Artificial Analysis puts Ember 1.1 at $0.0773 per index task . Ember 1.0 cost $0.136, Haiku 5.5 $0.411 and Luna $0.152. AA also measured 368 output tokens per second and 8.99 seconds to first answer token. 

&&

 Where does Muse Ember 1.1 fall short? 

 Claude Haiku 5.5 still leads on FrontierCode 2.0.1-AA, 34.9 versus 29.7. OSWorld 2.1 drops from 75.7 to 39.1 under strict binary grading. Several rows, including Agents’ Last Exam and OSWorld 2.1, are not from an outside lab. 

 Factual reliability also slipped. On AA-Omniscience, Artificial Analysis reports a 75.83% non-hallucination rate, so about 24.2% of answers hallucinate. i10x reports Ember 1.0 at 17.4%. The model answers more questions instead of declining. Ember 1.1 also uses about 95.9K output tokens per index task, per AA. 

 How much does Muse Ember 1.1 cost? 

 Item Muse Ember 1.1 Muse Ember 1.0 Input per 1M tokens $0.07 $0.10 Cached input per 1M $0.002 $0.004 Output per 1M tokens $0.35 $0.50 Prompts over 200K tokens Same rate $0.30 / $1.50 

 Sources: Meta pricing page , VentureBeat . 

 Ember 1.1 is free on the Model API until 11:59 p.m. PT on December 15, 2026. Rate limits during that period are 150 requests per minute and 3M tokens per minute. 

 Muse Ember 1.1 vs Claude Haiku 5.5 vs GPT-6 Luna 

 Feature Muse Ember 1.1 Muse Ember 1.0 Claude Haiku 5.5 GPT-6 Luna Developer Meta Meta Anthropic OpenAI Parameters Not disclosed Not disclosed Not disclosed Not disclosed Context window 1M 1,048,576 1M 1,050,000 Max output 512K 524,288 128K 128K Weights Closed Closed Closed Closed Input / output per 1M $0.07 / $0.35 $0.10 / $0.50 $0.10 / $0.50 $0.10 / $0.50 Long-prompt rate None $0.30 / $1.50 over 200K $0.50 / $2.50 over 100K $0.20 / $0.75 over 272K AA Intelligence Index v5.0.2 41 36 37 28 AA cost per task $0.077 $0.136 $0.411 $0.152 Terminal-Bench 4.1-AA 54.0 41.9 33.3 12.6 FrontierCode 2.0.1-AA 29.7 27.0 34.9 25.2 OSWorld 2.1 (binary) 39.1 33.8 27.8 17.0 

 Benchmark rows come from Meta’s published table (self-reported, with AA rows run by Artificial Analysis). Cost per task comes from VentureBeat’s AA figures . Ember 1.0 context comes from MindStudio’s listing of Meta’s docs. 

 Key Takeaways 

 Muse Ember 1.1 scores 41 on Artificial Analysis, up from 36. 

 List price falls 30% to $0.07 input and $0.35 output. 

 No long-prompt surcharge at any context length. 

 Haiku 5.5 still wins FrontierCode, 34.9 versus 29.7. 

 Hallucination rate rose to about 24% on AA-Omniscience. 

 Check out the launch post , Meta research blog , pricing docs and Artificial Analysis results . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Meta AI Releases Muse Ember 1.1: 30% Cheaper Small Model Built for Agent Subtasks appeared first on MarkTechPost .
