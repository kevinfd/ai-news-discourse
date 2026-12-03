---
id: "d3d27223964cefe9"
title: "Alibaba Qwen Releases Qwen-Audio-3.1-Live, a Full-Duplex Voice Model That Talks While Agents Work"
url: "https://marktechpost.com/2026/12/02/alibaba-qwen-audio-3-1-live-full-duplex-speech-model"
link: "https://marktechpost.com/2026/12/02/alibaba-qwen-audio-3-1-live-full-duplex-speech-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-02T13:42:13Z"
published_date: "2026-12-02"
collected_at: "2026-12-03T13:06:55Z"
authors: ["Michal Sutter"]
language: "en"
summary: "Alibaba’s Qwen team has released Qwen-Audio-3.1-Live , a full-duplex speech model for live calls and task work. Qwen-Audio-3.1-Live is a hosted voice service that listens, speaks and hands work to a backend model at once. According to the launch post on X , it supports custom backend models and existing business agent systems. You can check the deployment options and specs here through our…"
tags: ["Agentic AI", "AI Shorts", "Applications", "Artificial Intelligence", "Audio Language Model", "Editors Pick", "Generative AI", "Harness", "Language Model", "New Releases", "Staff", "Tech News"]
orgs: ["Alibaba", "China", "OpenAI", "xAI", "Hugging Face"]
topics: ["models & research", "agents & coding", "products & launches", "chips & infrastructure"]
content_source: "summary"
word_count: 888
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Alibaba Qwen Releases Qwen-Audio-3.1-Live, a Full-Duplex Voice Model That Talks While Agents Work

MarkTechPost · Michal Sutter · 2026-12-02

Alibaba’s Qwen team has released Qwen-Audio-3.1-Live , a full-duplex speech model for live calls and task work. Qwen-Audio-3.1-Live is a hosted voice service that listens, speaks and hands work to a backend model at once. According to the launch post on X , it supports custom backend models and existing business agent systems. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 64K max input per session config. 

 Runs on: Alibaba’s cloud only (Singapore and Beijing). No weights. Your side needs a WebSocket client and 16 kHz PCM audio. 

 Performance: Strong self-reported duplex scores, but no latency figures and no independent evals yet. 

 Best: 92.1 Tool F1 on FDB-V3 (self-reported). 

 Worst: 58.0 pass@1 on FDB-V3, so about 4 in 10 tasks miss on the first try. 

 What is Qwen-Audio-3.1-Live? 

 Qwen-Audio-3.1-Live is a real-time, full-duplex voice service on QwenCloud and Alibaba Cloud Model Studio . It accepts text and audio and returns text and audio. The API ID is qwen-audio-3.1-live . 

 The design splits work into 2 layers. A foreground voice model handles intent, replies and turn-taking. A configurable background model handles complex reasoning, task planning and tool calls. The assistant keeps talking while background tasks run, then folds in progress and results. 

 How does the interleaved dual-stream architecture work? 

 Qwen calls the design an interleaved dual-stream architecture. Stream A encodes the user’s audio. Stream S records the model’s own state: speaking, continuing or silent. Both streams advance on 1 shared timeline, in the order A1, S1, A2, S2. Each new audio chunk is read with the prior A and S history. So the model jointly learns what to say and when to say it. 

 Per Qwen team, the model corrects barge-ins and false stops as new audio arrives. It can follow up on details the user just mentioned. Interpretation, shadowing and voice adjustments run alongside incoming speech. Reasoning and tool calls continue without pauses. 

 What is the real-time task harness? 

 The harness ties speech, a backend model or custom agent, tools, context and task management together. It handles asynchronous task management, context bridging and audio link optimization. Users can add conditions, change requests or cancel tasks mid-flight. 

 The developer guide lists 2 delegation modes: 

 Responses mode: QwenCloud calls a backend model you name, with optional instructions and tools. Examples use qwen4-max . 

 Client mode: your app runs the task in its own agent or workflow. Results go back for the voice model to speak. 

 Frontend function calling works in both modes. The docs set qwen-audio-4.0-realtime-preview as the foreground session.model . 

 How does Qwen-Audio-3.1-Live perform on benchmarks? 

 All scores below are self-reported by Alibaba . 

 FDB-V3: 58.0 pass@1 and 92.1 Tool F1. 

 Smooth turn handover rate: 0.9916. 

 Continuing after a user backchannel: 0.9694. 

 Average across 10 duplex sub-capability tests: 83.65. 

 FDB v1.5 user interruption response rate: 94.5% . 

 Latency is missing from every source. The earlier Qwen-Audio-3.1-Realtime paper reported smooth turn-taking latency of 1.921 s, up from 1.539 s in 3.0. 

&&

 How much does it cost and where does it run? 

 Price: $0.00071 per second in Singapore, or $2.56 per hour. Beijing is $0.000471 per second . 

 Billing: session time, including silence and idle time, with a 3-second minimum. Backend tokens bill separately. 

 Limits: 64K max input, 100,000 TPM, 60 RPM, 5 concurrent WebSocket connections. 

 Audio: 16 kHz, 16-bit mono PCM in. 24 kHz mono PCM out. 

 Transport: WebSocket alone, or WebSocket with WebRTC or AOQ. 

 Regions: ap-southeast-1 and cn-beijing . 

 That works out to about $0.043 per minute. OpenAI’s GPT-Live-1 costs $0.05 per active minute. 

 How does it compare with GPT-Live-1 and xAI? 

 Feature Qwen-Audio-3.1-Live Qwen-Audio-3.1-Realtime-Plus OpenAI GPT-Live-1 xAI Speech to Speech API Design Voice front end + backend model or agent Single full-duplex speech model Voice layer + backend model Speech-to-speech API Parameters Not disclosed Not disclosed Not disclosed Not disclosed License Proprietary, hosted API Proprietary, hosted API Proprietary, hosted API Proprietary, hosted API Context / max input 64K max input 256K context Not disclosed Not disclosed Price $0.00071/s ($2.56/hr) $6.40 audio in, $24 audio out per 1M tokens $0.05/min active, $0.02/min standby $0.08/min ($4.80/hr) Background delegation Yes, Client and Responses modes No Yes, backend Responses Not disclosed Built-in web search No Yes Not listed Yes Concurrency 5 WebSocket connections Not disclosed 50 to 500 sessions by tier 10 sessions per team Headline benchmark FDB-V3 pass@1 58.0 (self-reported) τ-Voice 82.0 (paper) Full Duplex Bench +30 pts vs GPT-Realtime-2.1 Not disclosed 

 Key Takeaways 

 Full-duplex voice front end, separate backend reasoner or agent. 

 Interleaved A and S streams learn what to say and when. 

 Self-reported 58.0 pass@1 and 92.1 Tool F1 on FDB-V3. 

 $0.00071 per second, about 15% below GPT-Live-1’s active rate. 

 Check out the QwenCloud model page , developer guide and Alibaba Cloud docs . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Alibaba Qwen Releases Qwen-Audio-3.1-Live, a Full-Duplex Voice Model That Talks While Agents Work appeared first on MarkTechPost .
