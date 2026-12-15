---
id: "be4b9f71343ef52b"
title: "OpenAI Skydive Brings Real-Time Voice Computer Use to ChatGPT on Mac"
url: "https://marktechpost.com/2026/12/15/openai-skydive-brings-real-time-voice-computer-use-to-chatgpt-on-mac"
link: "https://marktechpost.com/2026/12/15/openai-skydive-brings-real-time-voice-computer-use-to-chatgpt-on-mac"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-15T11:01:02Z"
published_date: "2026-12-15"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Michal Sutter"]
language: "en"
summary: "OpenAI has released Skydive , a new interface in the ChatGPT desktop app for macOS. OpenAI Skydive lets ChatGPT watch your screen and operate your Mac while you speak or type. It replaces screenshot loops with a live video feed of the desktop. For developers, it is a bet that latency, not accuracy, is what holds computer-use agents back. \n\n TL;DR \n\n Size: Skydive is a product interface. It runs…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Language Model", "Large Language Model", "Machine Learning", "New Releases"]
orgs: ["OpenAI", "Anthropic", "UK", "Hugging Face"]
topics: ["models & research", "products & launches", "agents & coding", "safety & ethics"]
content_source: "summary"
word_count: 944
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# OpenAI Skydive Brings Real-Time Voice Computer Use to ChatGPT on Mac

MarkTechPost · Michal Sutter · 2026-12-15

OpenAI has released Skydive , a new interface in the ChatGPT desktop app for macOS. OpenAI Skydive lets ChatGPT watch your screen and operate your Mac while you speak or type. It replaces screenshot loops with a live video feed of the desktop. For developers, it is a bet that latency, not accuracy, is what holds computer-use agents back. 

 TL;DR 

 Size: Skydive is a product interface. It runs on the GPT-6 family, with computer use credited to GPT-6.1 Terra . 

 Runs on: Any Mac with the latest ChatGPT desktop app. Inference runs in OpenAI’s cloud. Needs screen, mouse, keyboard and (for voice) microphone access. Windows is “soon”. 

 Performance: “Similar” OSWorld 2.1 accuracy to existing computer use, at about 2 minutes per task, not 11. 

 Best: 26x faster action speed (Fastest tier) versus existing computer use on GPT-6.1 Terra. 

 Worst: No exact accuracy score. The Fastest tier allows Pro 500 users 2.7 hours weekly. 

 What is OpenAI Skydive? 

 Skydive is an OpenAI computer-use mode that turns spoken or typed instructions into actions on your Mac. You start it from the Skydive icon in the ChatGPT sidebar, the Dock or a keyboard shortcut. You watch it work and can redirect it mid-task. 

 The product traces back to Sky. OpenAI acquired Software Applications Incorporated , the maker of Sky, in October 2025. 

 How does Skydive work? 

 OpenAI describes 3 architectural changes versus existing ChatGPT computer use : 

 Live video, not screenshots: the model sees a continuous feed of the whole desktop. 

 Native audio: voice streams straight into the model as audio tokens. You can mix voice and text in one session. 

 Early start: Skydive begins the first step while you are still describing the task. 

 It can also draw overlays, such as circles marking where to click. 

 How fast is Skydive? The benchmarks 

 OpenAI reports 3 speed figures, and they measure different things: 

 Over 10x faster than ChatGPT’s existing computer use. The headline claim. 

 17x faster action speed on the Default tier and 26x faster on the Fastest tier. The baseline is GPT-6.1 Terra on the Fast tier in existing computer use. 

 OSWorld 2.1 task time fell from about 11 minutes to about 2 minutes, described as “over 5x faster”. 

 Action speed means the time between seeing new information and clicking. OpenAI team states that OSWorld 2.1 accuracy stayed “similar” but publishes no score. The reported median human time is 1.6 hours per task. 

 For context, InfoWorld reported GPT-6.1 Terra at 74.2% on OSWorld 2.1 at max effort. That is a model score, not a Skydive score. TechCrunch reports the Fastest mode can click 300 times per minute. 

 &
 -->

 Who can use Skydive, and what are the limits? 

 Skydive started rolling out on December 14, 2026. It reaches Pro users outside the European Economic Area, the UK and Switzerland, and Business Premium users globally. It is macOS-only. 

 There is no separate price. Skydive draws from existing ChatGPT and Codex limits while it acts or listens. If your whole allowance went to Skydive, you would get: 

 Plan Weekly Skydive time Pro 100 5 hours Pro 200 10 hours Pro 500 (Default) 25 hours Pro 500 (Fastest) 2.7 hours Business Premium 5 hours 

 Only Pro 500 users can pick the Fastest tier, which OpenAI says costs more. 

 How does Skydive handle safety and privacy? 

 Real-time safeguards check what Skydive is about to say or do, and can stop an action first. 

 It pauses for a few seconds before sending a message or permanently deleting files. 

 Moving your mouse takes back control. You can also press Escape twice or click stop. 

 Screen images, video and microphone audio are not saved. 

 A transcript, screen summary and action record are kept only if safety checks flag a concern. 

 How does Skydive compare to other computer-use agents? 

 Feature OpenAI Skydive ChatGPT computer use Codex computer use Claude computer use Vendor OpenAI OpenAI OpenAI Anthropic Screen input Live video feed Repeated screenshots ( SiliconANGLE ) Not disclosed Screenshots Voice as model input Yes, audio tokens Not disclosed Not disclosed Not disclosed Background operation No, works on your live desktop Not disclosed Yes, own cursors (since April 2026) Yes, background windows on macOS 15+ Platforms macOS (Windows “soon”) macOS desktop app Mac macOS and Windows Model GPT-6.1 Terra GPT-6.1 Terra baseline Not disclosed Claude models Model OSWorld score 74.2% (GPT-6.1 Terra, OSWorld 2.1, InfoWorld ) 74.2% (same model) Not disclosed 81.8% partial credit (Claude Opus 5.5, Anthropic self-reported ) Avg OSWorld 2.1 task time About 2 min About 11 min Not disclosed Not disclosed Plans Pro (not EEA/UK/CH), Business Premium Not disclosed Not disclosed Pro, Max, Ultra (beta); Team, Enterprise (beta) 

 Model scores are self-reported and use different harnesses, so treat them as rough context. 

 Key Takeaways 

 Skydive streams live desktop video and native audio into the model. 

 Action speed is 17x (Default) to 26x (Fastest) over existing computer use. 

 OSWorld 2.1 tasks average about 2 minutes, down from 11. 

 No exact accuracy score is published. 

 Mac-only, for Pro (outside EEA/UK/CH) and Business Premium. 

 Check out the OpenAI’s Skydive announcement , the launch post on X and the developer community thread . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post OpenAI Skydive Brings Real-Time Voice Computer Use to ChatGPT on Mac appeared first on MarkTechPost .
