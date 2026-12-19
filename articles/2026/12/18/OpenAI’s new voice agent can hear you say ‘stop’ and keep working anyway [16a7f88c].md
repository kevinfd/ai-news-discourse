---
id: "16a7f88c432703a2"
title: "OpenAI’s new voice agent can hear you say ‘stop’ and keep working anyway"
url: "https://thenewstack.io/openai-gpt-live-video"
link: "https://thenewstack.io/openai-gpt-live-video"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-18T18:10:53Z"
published_date: "2026-12-18"
collected_at: "2026-12-19T13:03:05Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "By the time you finish correcting an AI voice agent, it may have already written the wrong information to your database. \n\n On Friday, OpenAI released GPT-Live-1.2 , extending its full-duplex audio architecture to streaming video and letting agents respond to changing visual information while delegating tasks to a backend model. \n\n According to the company, interrupting the assistant doesn’t…"
tags: ["AI Agents", "AI Engineering", "AI Models"]
orgs: ["OpenAI", "Google"]
topics: ["agents & coding", "models & research"]
content_source: "summary"
word_count: 597
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# OpenAI’s new voice agent can hear you say ‘stop’ and keep working anyway

The New Stack · Amanda Caswell · 2026-12-18

By the time you finish correcting an AI voice agent, it may have already written the wrong information to your database. 

 On Friday, OpenAI released GPT-Live-1.2 , extending its full-duplex audio architecture to streaming video and letting agents respond to changing visual information while delegating tasks to a backend model. 

 According to the company, interrupting the assistant doesn’t necessarily interrupt the work it’s performing. Developers remain responsible for determining whether an operation should continue or be canceled, even as OpenAI makes its agents even more capable of acting mid-conversation. 

 The release comes just days after OpenAI introduced Skydive, extending the company’s push to make ChatGPT Voice a hands-free way to drive the desktop . 

 Live video and 40 voices 

 With GPT-Live-1.2, applications can now stream microphone audio and video over the same WebRTC connection. A new speech_eagerness parameter gives developers control over how quickly the model interjects during a conversation. 

 With GPT-Live-1.2, applications can now stream microphone audio and video over the same WebRTC connection. 

 OpenAI also added 10 new voices across Turkish, Mandarin, Spanish, Korean, Egyptian Arabic, and Indian English, which now brings the total number of voices available through the API to 40. 

 When interruptions outrun the backend 

 OpenAI retains the separation between conversational inference and backend execution it introduced with the GPT-Live-1 API in September , which lets GPT-Live continue a conversation while another model handles reasoning and tool calls. 

 When creating a session , teams choose between OpenAI’s managed Responses delegation and their own agent harness, including one running a third-party model. Switching between the two requires starting a new session. The ability to bring a third-party model is something ElevenLabs recently traded away to manage the entire agent harness . 

 Under either configuration, the application remains responsible for canceling pending operations and handling any necessary rollbacks. A spoken correction that arrives after a database write has committed could require a compensating transaction even if GPT-Live immediately acknowledges the interruption. 

 HubSpot successfully delegated 79 of 80 spoken CRM requests to its existing Breeze AI agent during testing with GPT-Live-1.2, according to software engineer Mehmet Aydar . 

 “a significant leap from what we saw with GPT-Live-1.1.” 

 Sable gave its AI employee, Aidan, a virtual clicker to coordinate browser actions during live calls. In OpenAI’s announcement, Sable technical staff member Bridget Ma said Aidan timed those actions correctly 94% of the time in early testing, describing the result as “a significant leap from what we saw with GPT-Live-1.1.” 

 Neither company disclosed how often its agent successfully canceled or reversed an operation following a spoken correction. 

 Benchmarks on background speech 

 On Full-Duplex-Bench 1.5, GPT-Live-1.2 scored 94% on side conversations and background speech, up from 60% for GPT-Live-1.1. Google’s Gemini Live Duplex 1 scored 81% in OpenAI’s testing. 

 GPT-Live-1.2 Quip scored just 18.5%, despite both configurations using GPT-6.3 Astra for backend reasoning. 

 The same two models scored within a percentage point of each other on interruptions and brief verbal acknowledgments, at 95.5% and 94.9%, respectively. 

 What live video costs 

 At OpenAI’s current rates , GPT-Live-1.2 costs $0.05 per minute for audio and $0.07 with video enabled. OpenAI bills by the second and charges separately for backend inference and tool usage. 

 GPT-Live-1.2 costs $0.05 per minute for audio and $0.07 with video enabled. 

 While GPT-Live-1.2 scored 95.5% on a benchmark measuring interruptions and brief verbal acknowledgments, the announcement does not offer any comparable data regarding how often a spoken correction successfully stops an operation already underway. 
 The post OpenAI’s new voice agent can hear you say ‘stop’ and keep working anyway appeared first on The New Stack .
