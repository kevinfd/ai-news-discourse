---
id: "ebacc5aff535fb1f"
title: "A web app for running live transcription through Cohere Transcribe 2"
url: "https://simonwillison.net/2026/Dec/7/transcribe-2"
link: "https://simonwillison.net/2026/Dec/7/transcribe-2"
source: "Simon Willison"
domain: "simonwillison.net"
source_type: "newsletter"
collector: "rss"
date: "2026-12-07T21:46:56Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Simon Willison"]
language: "en"
summary: "Cohere released their new Transcribe 2 family of speech-to-text models this morning - two models, one full-sized and one \"nano\" variant, both under the Apache 2.0 license. I had Claude Opus 5.5 help build a web app for exercising the models which upgrades them to handle live transcription. \n The new models score well on the Hugging Face OpenASR leaderboard . The full model is 4.32GB while the…"
tags: ["projects", "youtube", "ai", "generative-ai", "llms", "cohere", "vibe-coding", "claude-code", "speech-to-text"]
orgs: ["Anthropic", "Cohere", "Hugging Face"]
topics: ["products & launches", "models & research"]
content_source: "fulltext"
word_count: 333
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# A web app for running live transcription through Cohere Transcribe 2

Simon Willison · Simon Willison · 2026-12-07

A web app for running live transcription through Cohere Transcribe 2
7th December 2026
Cohere released their new Transcribe 2 family of speech-to-text models this morning—two models, one full-sized and one “nano” variant, both under the Apache 2.0 license. I had Claude Opus 5.5 help build a web app for exercising the models which upgrades them to handle live transcription.
The new models score well on the Hugging Face OpenASR leaderboard. The full model is 4.32GB while the Nano model is just 933MB. Cohere are running a live demo here.
I read about the new models on my phone this morning, and since I have Claude Code Remote Control configured I kicked off a remote session on my MacBook Pro to have Claude install the model and figure out how to run it.
After some iteration—almost all of it through my phone, previewing the app via Tailscale—I had something that worked really well.
The code is at simonw/cohere-transcribe-ui. The app lets you upload audio, or record from a microphone to transcribe audio against either of the two models (or both of them at once).
The best feature is the live transcription mode, which displays results directly as you talk.
Live transcription isn’t supported directly by the models, but Claude Opus 5.5 figured out we could detect small pauses in the audio and process everything from the starting point to that pause, then continually re-process the clip as it grows longer up to a cap of 20 seconds.
Here’s a video demo showing that in action. The UI occasionally has to replace a word—“ocean” becoming “oceonography” for example—when the extended audio clip reveals that the original guess was incorrect.
More recent articles
- Lenny's Podcast: Coding is solved—now what do we do? - 29th November 2026
- Code-driven AI illustrations are more useful than images from dedicated image models - 28th November 2026
- Three LLM inflection points in twelve months - 24th November 2026
- Ladybird's first alpha release - 23rd November 2026
