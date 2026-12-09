---
id: "ea42761fd10143af"
title: "Earshot: speech to text that stays on your device"
url: "https://simonwillison.net/2026/Dec/8/earshot"
link: "https://simonwillison.net/2026/Dec/8/earshot"
source: "Simon Willison"
domain: "simonwillison.net"
source_type: "newsletter"
collector: "rss"
date: "2026-12-08T22:38:00Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Simon Willison"]
language: "en"
summary: "Earshot: speech to text that stays on your device \nI wrote about Cohere Transcript 2 Nano yesterday, and how I was able to get it working for real time transcription on my Mac. That model is still 933MB though, so too big to comfortably run in WebAssembly in a browser... \n ... or so I thought. Robert Wittams used Opus 5.5 to help port the model to ONNX and quantiz it to 4 bits, reducing it in…"
tags: ["ai", "webassembly", "generative-ai", "llms", "claude", "cohere", "coding-agents", "speech-to-text"]
orgs: ["Cohere", "Hugging Face"]
topics: ["models & research"]
content_source: "fulltext"
word_count: 182
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Earshot: speech to text that stays on your device

Simon Willison · Simon Willison · 2026-12-08

8th December 2026 - Link Blog
Earshot: speech to text that stays on your device (via) I wrote about Cohere Transcript 2 Nano yesterday, and how I was able to get it working for real time transcription on my Mac. That model is still 933MB though, so too big to comfortably run in WebAssembly in a browser...
... or so I thought. Robert Wittams used Opus 5.5 to help port the model to ONNX and quantiz it to 4 bits, reducing it in size to ~290 MB. They he got it working in a browser - here's the Hugging Face Spaces demo, which loaded and successfully ran real time transcription through the model in Mobile Safari on my iPhone!
Recent articles
- dbshare.town publishes SQLite databases via AT Protocol and Bluesky - 9th December 2026
- A web app for running live transcription through Cohere Transcribe 2 - 7th December 2026
- Lenny's Podcast: Coding is solved—now what do we do? - 29th November 2026
- Code-driven AI illustrations are more useful than images from dedicated image models - 28th November 2026
