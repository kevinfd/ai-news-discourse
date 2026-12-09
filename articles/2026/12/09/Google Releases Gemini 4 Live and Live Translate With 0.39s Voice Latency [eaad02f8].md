---
id: "eaad02f8fbfadf80"
title: "Google Releases Gemini 4 Live and Live Translate With 0.39s Voice Latency"
url: "https://marktechpost.com/2026/12/09/google-gemini-4-live-and-live-translate-release"
link: "https://marktechpost.com/2026/12/09/google-gemini-4-live-and-live-translate-release"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-09T11:34:21Z"
published_date: "2026-12-09"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Michal Sutter"]
language: "en"
summary: "Google DeepMind released Gemini 4 Live and Gemini 4 Live Translate . Gemini 4 Live is a real-time voice model that listens, watches and speaks in one streaming session. Google says it reaches first audio in 0.39 seconds, over 3x faster than Gemini 3.8 Live. Gemini 4 Live Translate is its sibling for speech-to-speech translation across 70+ languages. Both ship on the Gemini Live API at unchanged…"
tags: ["Agentic AI", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "For Devs", "Harness", "New Releases", "Python", "Staff", "Tech News", "Technology"]
orgs: ["Google", "xAI", "OpenAI", "Hugging Face"]
topics: ["models & research", "products & launches", "chips & infrastructure", "agents & coding"]
content_source: "summary"
word_count: 952
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google Releases Gemini 4 Live and Live Translate With 0.39s Voice Latency

MarkTechPost · Michal Sutter · 2026-12-09

Google DeepMind released Gemini 4 Live and Gemini 4 Live Translate . Gemini 4 Live is a real-time voice model that listens, watches and speaks in one streaming session. Google says it reaches first audio in 0.39 seconds, over 3x faster than Gemini 3.8 Live. Gemini 4 Live Translate is its sibling for speech-to-speech translation across 70+ languages. Both ship on the Gemini Live API at unchanged token prices . 

 TL;DR 

 Size: 128K input context (131,072 tokens) and 64K output ( model page ). 

 Runs on: Google’s cloud only, over a WebSocket. No open weights. Clients can be phones, browsers, headphones or smart glasses. 

 Performance: 84.7 on the Artificial Analysis Speech to Speech Index , 4th overall. 

 Best: 0.39s time to first audio, the fastest among models scoring above 80 on that index. 

 Worst: 75.0% on Artificial Analysis τ-Voice, behind Phonic 1.1 (High) at 82.8%. 

 What is Gemini 4 Live? 

 Gemini 4 Live ( gemini-4-live ) is Google’s unified real-time audio model. It takes audio, images, video and text, and returns audio and text. The model card says it is based on Gemini 3 Pro, with extended capabilities from Gemini 4 Hydrogen. It replaces Gemini 3.8 Live and Gemini 3.8 Live Extended Thinking. 

 Gemini 4 Live Translate ( gemini-4-live-translate ) takes audio only. Both models share the 128K context window. 

 How does Gemini 4 Live work? 

 The release notes describe one endpoint with two modes: 

 Fast default: omit thinking_level or set MINIMAL . This is the path to the over 3x faster first audio. 

 Deeper reasoning: set LOW , MEDIUM or HIGH for multi-step tasks and asynchronous tool use. 

 Deeper levels require NON_BLOCKING function declarations. When a tool call runs in the background, the model acknowledges the user and keeps talking. 

 Other additions, per the model page : 

 Proactive Video: the model watches a camera or screen feed and speaks when the scene changes. It is off by default. 

 Voices: over 2,000 preset voices. Custom voice replication is limited to Tier 3 projects. 

 Mid-session updates: send_context_update swaps the system instruction or tools without reconnecting. 

 Audio goes in as 16-bit PCM at 16kHz and comes out at 24kHz ( Live API docs ). Every output stream carries a SynthID watermark. 

 How fast is Gemini 4 Live Translate? 

 Google team states that the initial translation wait fell from over 3 seconds to under 2 seconds. The release notes list 70+ languages and 4,900+ language pairs. Automatic echo reduction stops the model from re-translating its own output on speakers. 

 Google’s charts cover 1,500 speech segments across 12 language pairs. Chart readings show start offset dropping from 3.20s to 1.83s. S2S AutoMQM quality rose from 0.54 to 0.64. But word-level lag (S2S YAAL) grew from 4.00s to 4.81s. Translation starts sooner, yet each word arrives slightly later. 

 How does Gemini 4 Live perform on benchmarks? 

 Google reports 79.6% on Tau Voice v2 at high thinking, up from 65.1% for Gemini 3.8 Live. That is a self-reported figure. 

 Artificial Analysis measured the High configuration independently: 

 Speech to Speech Index: 84.7 

 Big Bench Audio: 98.3% 

 τ-Voice: 75.0% 

 Time to first audio: 0.39s, versus 1.18s for Gemini 3.8 Live 

 Note the gap. Google says 79.6% on Tau Voice v2, while Artificial Analysis reports 75.0% on its τ-Voice harness. 

 How does Gemini 4 Live compare with GPT-Live-1, Grok Voice 3.0 and Phonic 1.1? 

 Benchmark rows come from the Artificial Analysis leaderboard , read December 6, 2026. Prices come from each vendor. 

 Feature Gemini 4 Live (High) GPT-Live-1 (Astra, medium) Grok Voice 3.0 Phonic 1.1 (High) Developer Google DeepMind OpenAI SpaceXAI (xAI) Phonic Parameters Not disclosed Not disclosed Not disclosed Not disclosed Context 128K in / 64K out Not disclosed Not disclosed Not disclosed Input modalities Audio, video, image, text Audio, text Audio, text Audio License Proprietary API Proprietary API Proprietary API Proprietary API S2S Index 84.7 83.3 85.5 90.1 Big Bench Audio 98.3% 90.1% 98.5% 99.5% τ-Voice 75.0% 74.5% 71.6% 82.8% Time to first audio 0.39s 1.34s 0.81s 0.80s Price $0.005/min in, $0.018/min out $0.05/min plus backend model $0.08/min $0.07/min (Starter) 

 How much does Gemini 4 Live cost and where is it available? 

 Paid-tier pricing per 1M tokens, from Google’s model page : 

 Audio: $3.00 input ($0.005/min), $12.00 output ($0.018/min) 

 Text: $0.75 input, $4.50 output, thinking tokens included 

 Image and video: $1.00 input ($0.002/min) 

 The free tier costs nothing, but Google may use that data to improve its products. Google’s pricing page lists Live Translate at $3.50 input and $21.00 output per 1M audio tokens. 

 Gemini 4 Live is rolling out in the Gemini app, Search Live and intelligent eyewear. Developers get it in Antigravity, AI Studio and the Live API. Live Translate runs in Google Translate on Android and iOS, and in Google Meet for eligible subscribers. 

 Key Takeaways 

 Gemini 4 Live reaches first audio in 0.39s, down from 1.18s. 

 1 endpoint handles fast replies and deeper reasoning via thinking_level . 

 Artificial Analysis puts it 4th at 84.7, behind Phonic 1.1. 

 Prices are unchanged at $0.005/min in and $0.018/min out. 

 Live Translate starts in 1.83s, but word lag rose to 4.81s. 

 Check out the Google announcement , the model card and the Live API docs . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Google Releases Gemini 4 Live and Live Translate With 0.39s Voice Latency appeared first on MarkTechPost .
