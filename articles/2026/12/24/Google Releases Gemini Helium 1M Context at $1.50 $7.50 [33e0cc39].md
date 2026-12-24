---
id: "33e0cc39564c10d5"
title: "Google Releases Gemini Helium: 1M Context at $1.50/$7.50"
url: "https://marktechpost.com/2026/12/23/google-gemini-helium-release"
link: "https://marktechpost.com/2026/12/23/google-gemini-helium-release"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-24T06:45:15Z"
published_date: "2026-12-24"
collected_at: "2026-12-24T13:03:37Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Last week, Google DeepMind released Gemini Helium . Gemini Helium is a fast, closed-weight multimodal model from Google for coding, subagents and high-volume work. It keeps Hydrogen’s $1.50/$7.50 pricing but scores 5 points higher on the Artificial Analysis Intelligence Index . For developers, the practical change is fewer output tokens for the same measured intelligence. You can check the…"
tags: ["Agentic AI", "AI Agents", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Google", "OpenAI", "Anthropic", "Hugging Face"]
topics: ["models & research", "agents & coding", "products & launches", "business & funding"]
content_source: "summary"
word_count: 918
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google Releases Gemini Helium: 1M Context at $1.50/$7.50

MarkTechPost · Asif Razzaq · 2026-12-24

Last week, Google DeepMind released Gemini Helium . Gemini Helium is a fast, closed-weight multimodal model from Google for coding, subagents and high-volume work. It keeps Hydrogen’s $1.50/$7.50 pricing but scores 5 points higher on the Artificial Analysis Intelligence Index . For developers, the practical change is fewer output tokens for the same measured intelligence. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 1,048,576-token context , shared by input, thinking and output. 

 Runs on: Google’s cloud only, through its API and apps. There are no downloadable weights , so no local GPU, laptop or quantized option. 

 Performance: 55 on AA Index v5.1 at xhigh thinking, up from 50 for Hydrogen. 

 Best score: 86.8% on GraphWalks at 256k to 1M tokens, versus 58.5% for Hydrogen. 

 Worst score: 9.1% on SWE-sweep (mini-SWE harness), though that still leads its 3 listed peers. 

 Best thing: Long-context retrieval improves sharply at an unchanged token price. 

 Worst thing: xhigh is verbose. It costs $3.80 per AA task , against $1.08 for GPT-6.1 Terra . 

 What is Gemini Helium? 

 Gemini Helium is a text-output model that accepts text, images, audio, video and documents . Its model card states that it is adapted from Gemini 4 Hydrogen . 

 How do Gemini Helium’s 5 thinking levels work? 

 Developers choose minimal, low, medium, high or xhigh . High is the default, and minimal is newly restored. More thinking raises scores, tokens and waiting time together. 

 Thinking level AA Index v5.1 Output tokens per task Minutes per task First answer token xhigh 55 166k 11.6 27.50 s high (default) 50 96.4k 7.0 16.15 s medium 40 44.3k 3.3 7.99 s low 25 13.9k 1.1 3.47 s minimal 21 10.8k 0.9 2.93 s 

 Source: Artificial Analysis , read Dec 23, 2026. Timing figures are live and will move. 

 Google claims Helium matches Hydrogen’s top score with over 40% fewer output tokens . Independent data agrees. Helium at high scores 50 using 96.4k tokens per task. Hydrogen needs xhigh and 169k tokens to reach 50. 

 How does Gemini Helium perform on benchmarks? 

 Helium leads its listed peers on 10 of the 11 rows in Google’s results table . The largest gain over Hydrogen is GraphWalks, up 28.3 points. 

 Not every score is Google’s own. Google’s methodology credits Artificial Analysis for the index and Zapier for AutomationBench. Google computed Helium’s SWE-sweep, Terminal-Bench 4.1, GraphWalks and Agents’ Last Exam results itself. 

 Subagents matter too. Helium reaches 18.9% on SWE-sweep using Antigravity CLI with parallel subagents. It scores 9.1% with the mini-SWE harness. Google positions Gemini 4 Neon as the planner, with Helium handling parallel lookups and implementation. 

 &&& 

 Gemini Helium vs Hydrogen, GPT-6.1 Terra and Claude Sonnet 5.5 

 Feature Gemini Helium Gemini 4 Hydrogen GPT-6.1 Terra Claude Sonnet 5.5 Parameters Not disclosed Not disclosed Not disclosed Not disclosed License Proprietary Proprietary Proprietary Proprietary Context window 1,048,576 1M 1,050,000 1M Input types Text, image, audio, video, documents Text, image, audio, video Text, image Text, image Hardware Hosted only Hosted only Hosted only Hosted only Input / output per 1M tokens $1.50 / $7.50 $1.50 / $7.50 $1.00 / $5.00 * $2.00 / $10.00 Cached input per 1M $0.075 $0.075 $0.05 $0.10 AA Index v5.1 55 50 47 52 AA cost per task, top effort $3.80 $3.61 $1.08 $12.25 AA output speed, top effort 238 tok/s 225 tok/s 63 tok/s 154 tok/s SWE-sweep (mini-SWE) 9.1% 5.3% 6.2% 6.1% Terminal-Bench 4.1 60.0% 59.7% 53.3% 63.9% AutomationBench v1.5 52% 44% 24% 35% GraphWalks, 256k to 1M 86.8% 58.5% 76.0% 77.9% HLE-Diamond 64.7% 58.8% 47.3% 53.3% 

 How much does Gemini Helium cost? 

 Standard pricing is $1.50 per million input tokens and $7.50 per million output tokens . Thinking tokens bill as output. Batch and Flex halve both rates. A free tier exists, but Google may use that data to improve its products. 

 Task cost tells a more mixed story. Artificial Analysis measures Helium at $3.80 per task on xhigh, slightly above Hydrogen’s $3.61. Google instead cites 17% lower median cost than Hydrogen on Agent Arena. Savings depend on the workload and thinking level. 

 How do developers migrate to Gemini Helium? 

 Helium is live in the Gemini API, Google AI Studio and Antigravity . It also reaches the Gemini app, Gemini for business and AI Mode for paid subscribers. The model ID is gemini-helium . Google’s migration guide flags several breaking changes: 

 Remove temperature , top_p and top_k . 

 Remove cached_content , because only implicit caching works. 

 Declare tools natively instead of prompting for raw JSON calls. 

 Expect PDFs to arrive as page images by default. 

 Key Takeaways 

 Helium scores 55 on AA Index v5.1 at Hydrogen’s token price. 

 Default thinking matches Hydrogen’s best score with about 43% fewer tokens. 

 GraphWalks jumps from 58.5% to 86.8%. 

 xhigh costs more per AA task than Hydrogen or GPT-6.1 Terra. 

 Test medium and high before paying for xhigh. 

 Check out the announcement , model card , evaluation methodology and developer guide for full details. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Google Releases Gemini Helium: 1M Context at $1.50/$7.50 appeared first on MarkTechPost .
