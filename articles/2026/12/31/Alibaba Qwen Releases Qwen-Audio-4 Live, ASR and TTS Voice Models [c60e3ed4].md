---
id: "c60e3ed4e92976b3"
title: "Alibaba Qwen Releases Qwen-Audio-4 Live, ASR and TTS Voice Models"
url: "https://marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts"
link: "https://marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-31T08:32:43Z"
published_date: "2026-12-31"
collected_at: "2026-12-31T13:03:24Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Alibaba’s Qwen team has released Qwen-Audio-4 , a series of 3 hosted speech models. Qwen-Audio-4-Live handles real-time conversation, Qwen-Audio-4-ASR transcribes, and Qwen-Audio-4-TTS generates speech. An active Live session costs $0.00065 per second , or $0.039 per minute. \n\n TL;DR \n\n Size: Live accepts 64K max input ; the TTS page lists 1M context . \n\n Runs on: Alibaba’s hosted API only. We…"
tags: ["Agentic AI", "AI Agents", "AI Shorts", "Applications", "Artificial Intelligence", "Audio Language Model", "Editors Pick", "Enterprise AI", "For Devs", "Generative AI", "Language Model", "Large Language Model"]
orgs: ["Alibaba", "Google", "China", "OpenAI", "Hugging Face", "UK"]
topics: ["models & research", "products & launches", "chips & infrastructure", "agents & coding"]
content_source: "summary"
word_count: 867
paywalled: false
image: "https://www.marktechpost.com/wp-content/uploads/2026/12/dldqwevclcc.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Alibaba Qwen Releases Qwen-Audio-4 Live, ASR and TTS Voice Models

MarkTechPost · Asif Razzaq · 2026-12-31

Alibaba’s Qwen team has released Qwen-Audio-4 , a series of 3 hosted speech models. Qwen-Audio-4-Live handles real-time conversation, Qwen-Audio-4-ASR transcribes, and Qwen-Audio-4-TTS generates speech. An active Live session costs $0.00065 per second , or $0.039 per minute. 

 TL;DR 

 Size: Live accepts 64K max input ; the TTS page lists 1M context . 

 Runs on: Alibaba’s hosted API only. We found no downloadable weights, so no local GPU or quantized option. 

 Performance: TTS leads 2 Artificial Analysis boards. Live’s results are self-reported. 

 Best score: 1,370 Elo for TTS, ranked 1st on Provider Voice . 

 Worst score: Live missed 1st on 1 of 6 full-duplex metrics . We found no published per-metric scores. 

 What is Qwen-Audio-4? 

 Qwen-Audio-4 is a family of 3 API speech models from Alibaba’s Qwen team, released December 30, 2026. 

 Live is a native full-duplex model. It listens and speaks at the same time. 

 ASR covers 153 languages , with speaker labels and visual context. 

 TTS covers 138 languages and 24 dialects , with separate control of voice and style. 

 It follows Qwen-Audio-3.1-Live , which we covered on December 2, 2026. 

 How does Qwen-Audio-4-Live work? 

 Live pairs a foreground speech model with a background reasoning model . The foreground model answers simple requests. Harder tasks go to the background while the conversation continues. Users can add details, change a request or cancel it mid-task. 

 Developers must choose 1 of 3 delegation modes : 

 none : no delegation. 

 responses : Alibaba calls a configured backend model, such as qwen4-max . 

 client : your own application runs the task and returns the result. 

 A Standby mode halves the session rate during idle periods. Only speech wakes the session , and audio must keep streaming. Standby settings are fixed in the first session.update . 

&&&

 How does Qwen-Audio-4 perform on benchmarks? 

 TTS has the strongest independent evidence. Artificial Analysis ranks speech models through blind listener votes. 

 Provider Voice: Qwen-Audio-4-TTS scores 1,370 Elo, plus or minus 18 . Its predecessor sits at 1,366, so this is a near tie. 

 Controlled Voice (cloning): It scores 1,274 Elo . MOSS-TTS-2.0-Pro-Preview follows at 1,245, and Eleven v4 has 1,159. This board covers US and UK English. 

 Live’s results come from Alibaba. It reports 1st place on 5 of 6 FDB metrics , ahead of GPT-Live-1.2 and SeedDuplex. The coverage we read does not name the 6th metric. 

 ASR’s headline is a relative gain. Alibaba reports a 42.2% lower average error rate across 16 major languages. The baseline is its previous generation, not a rival. 

 Alibaba also reports DRAMA-Eval results for TTS: 2.16% character error (Chinese) and 3.69% word error (English). 

 How does Qwen-Audio-4 compare with GPT-Live, Gemini and ElevenLabs? 

 Feature Qwen-Audio-4 OpenAI GPT-Live-1.2 Google Gemini Live Duplex 1 ElevenLabs Eleven v4 / Scribe v3 Scope Live voice, ASR, TTS Live voice Live voice TTS / ASR Parameters Not disclosed Not disclosed Not disclosed Not disclosed Context Live: 64K max input Not disclosed on model page Not disclosed on model page Not disclosed on pricing page Access Hosted API Hosted API Hosted API Hosted API Live inputs Text, audio Text, audio, video Audio, video Not applicable Languages ASR 153, TTS 138 Not disclosed on model page Optimized for English 90+ each Live, active $0.039/min $0.05/min $0.09/min Not applicable Live, standby $0.0195/min $0.02/min $0.02/min (WebRTC only) Not applicable TTS price $0.02 per 1K characters Not applicable Not applicable $0.08 per 1K characters ASR price $0.108/hour Not applicable Not applicable $0.20/hour Cloning Elo 1,274 Not applicable Not applicable 1,159 

 List prices, checked December 30, 2026. Qwen per-minute, per-hour and per-1K figures are converted from its listed units. Background reasoning models are billed separately. 

 How can developers access Qwen-Audio-4, and what does it cost? 

 All 3 models are listed on QwenCloud’s international service. The model IDs are qwen-audio-4-live , qwen-audio-4-asr and qwen-audio-4-tts . 

 Live: 60 requests per minute, over WebSocket, WebRTC or AOQ . 

 ASR: $0.00003 per second , at 600 requests per minute. 

 TTS: $0.20 per 10,000 characters , at 180 requests per minute. 

 Domestic pricing in China starts lower, at RMB 0.18 per minute for Live. 

 Alibaba team also states that part of post-training ran on its in-house Zhenwu 810 chip . It reports 4.65 million tokens per card per hour. 

 Key Takeaways 

 Qwen-Audio-4 ships as 3 hosted models: Live, ASR and TTS. 

 Live costs $0.039 per active minute, versus $0.05 for GPT-Live-1.2. 

 TTS ranks 1st on 2 Artificial Analysis boards, but 1 lead is a near tie. 

 Live’s 5 of 6 FDB result is self-reported. 

 ASR handles 153 languages, but files cap at 5 minutes. 

 Check out the model pages for Live , ASR and TTS , plus the Live developer guide . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Alibaba Qwen Releases Qwen-Audio-4 Live, ASR and TTS Voice Models appeared first on MarkTechPost .
