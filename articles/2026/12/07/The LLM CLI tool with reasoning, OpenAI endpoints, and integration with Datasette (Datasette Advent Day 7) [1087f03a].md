---
id: "1087f03a13c94f0a"
title: "The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)"
url: "https://simonwillison.net/2026/Dec/7/llm"
link: "https://simonwillison.net/2026/Dec/7/llm"
source: "Simon Willison"
domain: "simonwillison.net"
source_type: "newsletter"
collector: "rss"
date: "2026-12-07T23:57:32Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Simon Willison"]
language: "en"
summary: "The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7) \nI've expanded the scope of my advent calendar series to include other projects in the wider Datasette ecosystem, so today's video is about LLM . \n I demonstrate the two biggest features to land in LLM this year, both from LLM 0.32 in August . \n The first is reasoning support: LLM can now…"
tags: ["youtube", "ai", "datasette", "openai", "generative-ai", "llms", "llm", "datasette-agent"]
orgs: ["OpenAI", "Alibaba", "Cohere"]
topics: ["models & research"]
content_source: "fulltext"
word_count: 259
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)

Simon Willison · Simon Willison · 2026-12-07

7th December 2026 - Link Blog
The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7). I've expanded the scope of my advent calendar series to include other projects in the wider Datasette ecosystem, so today's video is about LLM.
I demonstrate the two biggest features to land in LLM this year, both from LLM 0.32 in August.
The first is reasoning support: LLM can now display reasoning tokens from models as grey text on standard error, and those get logged and made available via the Python API as well.
The second is the llm openai endpoint command, which can be. used to run prompts against any OpenAI-compatible API endpoint in a single command. Thanks to uvx you don't even need to install LLM first. Here's the command I use in the video to have Qwen 4 35B-A3B running locally via llama-server describe a photograph I took of some pelicans:
uvx llm openai endpoint http://localhost:8080/v1 \
  --model Qwen4-35B-A3B \
  'describe this photo' -a pelicans.jpg --responses
The video also includes a demo of a feature I added to datasette-llm today: an interface for managing with models are available within LLM for which purposes.
Recent articles
- A web app for running live transcription through Cohere Transcribe 2 - 7th December 2026
- Lenny's Podcast: Coding is solved—now what do we do? - 29th November 2026
- Code-driven AI illustrations are more useful than images from dedicated image models - 28th November 2026
- Three LLM inflection points in twelve months - 24th November 2026
