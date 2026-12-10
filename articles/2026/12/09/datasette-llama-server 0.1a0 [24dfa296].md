---
id: "24dfa296ca639314"
title: "datasette-llama-server 0.1a0"
url: "https://simonwillison.net/2026/Dec/9/datasette-llama-server"
link: "https://simonwillison.net/2026/Dec/9/datasette-llama-server"
source: "Simon Willison"
domain: "simonwillison.net"
source_type: "newsletter"
collector: "rss"
date: "2026-12-09T22:49:53Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Simon Willison"]
language: "en"
summary: "Release: datasette-llama-server 0.1a0 \n The llama-server binary from the llama.cpp project is a gem - it can serve any GGUF model from Hugging Face with an OpenAI-compatible API (both chat completion and responses variations) and a neat JavaScript UI as well. \n The server also provides HTTP API endpoints for loading new models and checking on the server status... which enabled this new Datasette…"
tags: ["datasette-agent", "llama-cpp", "llm", "datasette", "hugging-face"]
orgs: ["Hugging Face", "OpenAI", "Cohere"]
topics: ["models & research", "products & launches"]
content_source: "fulltext"
word_count: 150
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# datasette-llama-server 0.1a0

Simon Willison · Simon Willison · 2026-12-09

9th December 2026
The llama-server binary from the llama.cpp project is a gem - it can serve any GGUF model from Hugging Face with an OpenAI-compatible API (both chat completion and responses variations) and a neat JavaScript UI as well.
The server also provides HTTP API endpoints for loading new models and checking on the server status... which enabled this new Datasette plugin.
Install datasette-llama-server and Datasette gains a new page for managing a llama-server subprocess, including selecting which models are loading and even installing new ones from Hugging Face:
There's a full demo of the plugin in the latest Datasette Advent calendar video.
Recent articles
- dbshare.town publishes SQLite databases via AT Protocol and Bluesky - 9th December 2026
- A web app for running live transcription through Cohere Transcribe 2 - 7th December 2026
- Lenny's Podcast: Coding is solved—now what do we do? - 29th November 2026
