---
id: "1d5347e76d90dfb7"
title: "Show HN: Cekura – Benchmarking emotional intelligence in voice AI"
url: "https://news.ycombinator.com/item?id=50840628"
link: "https://news.ycombinator.com/item?id=50840628"
source: "Hacker News"
domain: "news.ycombinator.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-10T16:47:56Z"
published_date: "2026-12-10"
collected_at: "2026-12-11T13:04:39Z"
authors: ["atarus"]
language: "en"
summary: "Hi HN, I am Tarush, CEO of Cekura and we are working on voice AI benchmarks. We have been running evals for leading voice AI teams for the last 2 years and when we looked through our customer notes - which model to use was the biggest question. So we released benchmarks - https://benchmarks.cekura.ai for voice AI. Today we are launching the most exciting addition to that - an Emotional…"
tags: []
orgs: ["Google"]
topics: ["agents & coding", "models & research"]
content_source: "post"
word_count: 648
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50840628"
score: 77
comments: 41
community: "Hacker News"
---

# Show HN: Cekura – Benchmarking emotional intelligence in voice AI

Hacker News · atarus · 2026-12-10

Hi HN, I am Tarush, CEO of Cekura and we are working on voice AI benchmarks. We have been running evals for leading voice AI teams for the last 2 years and when we looked through our customer notes - which model to use was the biggest question. So we released benchmarks - https://benchmarks.cekura.ai for voice AI. Today we are launching the most exciting addition to that - an Emotional Intelligence benchmark (CK-EQ). When trying to categorise what people really care about from their voice AI systems it can be safely concluded to: * Task Completion - Does the voice agent complete the task it's designed for. Tau-Voice is the first and arguably the most popular one here. We have CK-Task ( https://benchmarks.cekura.ai/speech-to-speech/real-calls ) measuring this and we improve upon tau by using real recordings instead of synthetic. * Naturalness/EQ - How human is their agent while completing these tasks. CK-EQ is designed specifically to measure this. We put leading voice models under stressful scenarios executed by real callers (no simulations for this). We then get human annotators to judge the conversations on a rubric designed to measure Emotional Intelligence of these models. And the results turned out as exciting as the process of building this bench. CK-EQ Methodology: * We started with a standard prompt and tools for all 7 speech agents - one for each industry - financial services support, healthcare support, sales representative and personal assistant. In the prompt we place instructions on how to respond based on the emotion the agent is detecting - so if happy give a cheerful response, if sad reply sympathetically and so on. This is instrumental later when we try to judge if the Speech Agent actually understood the emotion. * Paid US English speakers spoke with the voice agents following a written script and acted each emotion live. Every call was checked for realism by native speakers. * Paid native speakers then judged the results for these questions: - Did the agent pick up the feeling? - Compared with the agents regular voice, did it’s voice change too much, too little or just right? - On control calls, did it show emotion the moment did not call for? *We benchmarks 7 voice agents on 20 scenarios each across 4 industries. We had 280 conversations in total completed by 23 callers. Some interesting insights: * Voice agents understood emotions 100% of the time when the emotions were apparent from words. When conveyed through tone alone, that dropped to 2%. A man calls his bank to cancel his late wife's card. He never says she died, his voice just breaks on her name. ElevenLabs Agents said "I'm sorry". That was the only emotionally intelligent response from all models. Most of the others went straight to "Would you like a replacement card sent for Dana?" * When the tester's emotion is detected correctly, every model still makes too little change in how they respond except elevenlabs which makes too much change. Alex calls to cancel his Rome trip saying "My wife passed away last month." Gemini elatedly said: "I am incredibly sorry for your loss", then "I can still go over the offer with you if you'd like." And these are just a couple of examples. It really shows that while AI agents might be outstanding at solving tasks by using complex tools, often faster and more accurate than humans - they’re nowhere close at understanding and responding to emotions. Results and full methodology here - https://benchmarks.cekura.ai/speech-to-speech/eq . We have put together an explainer video for the same - https://youtu.be/_F-8uDQINMo . Our goal is to push the frontier for voice AI. We build these benchmarks in partnership with leading voice labs and voice AI teams. Excited to see what the community thinks of this benchmark. Also please drop a note on what other benchmarks you would like to see in voice.*
