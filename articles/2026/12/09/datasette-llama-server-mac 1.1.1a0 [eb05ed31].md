---
id: "eb05ed311a74e114"
title: "datasette-llama-server-mac 1.1.1a0"
url: "https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac"
link: "https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac"
source: "Simon Willison"
domain: "simonwillison.net"
source_type: "newsletter"
collector: "rss"
date: "2026-12-09T22:58:54Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Simon Willison"]
language: "en"
summary: "Release: datasette-llama-server-mac 1.1.1a0 \n A cheeky little plugin that bundles the latest complied macOS binary of llama-server from llama.cpp - I built this so I could include this uvx one-liner in my demo video and have it start a working Datasette + Datasette Agent + llama-server combination with a single command: \n uvx --with datasette-llama-server-mac \\\n --with datasette-apps --with…"
tags: ["llama-cpp", "datasette", "uv"]
orgs: ["Apple", "Cohere"]
topics: ["agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 165
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# datasette-llama-server-mac 1.1.1a0

Simon Willison · Simon Willison · 2026-12-09

9th December 2026
    
      Release
    
    datasette-llama-server-mac 1.1.1a0
    — llama-server Apple Silicon packaged for Datasette Agent
  
A cheeky little plugin that bundles the latest complied macOS binary of llama-server from llama.cpp - I built this so I could include this uvx one-liner in my demo video and have it start a working Datasette + Datasette Agent + llama-server combination with a single command:
uvx --with datasette-llama-server-mac \
  --with datasette-apps --with datasette-agent \
  datasette --root --internal internal.db
Running that command on a Mac should bring up a Datasette server that runs the bundled llama-server binary and provides a UI for installing and running local models.
Recent articles
- dbshare.town publishes SQLite databases via AT Protocol and Bluesky - 9th December 2026
- A web app for running live transcription through Cohere Transcribe 2 - 7th December 2026
- Lenny's Podcast: Coding is solved—now what do we do? - 29th November 2026
- Code-driven AI illustrations are more useful than images from dedicated image models - 28th November 2026
