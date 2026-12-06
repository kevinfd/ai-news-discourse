---
id: "a388511cbc444454"
title: "datasette-llm 0.2a0"
url: "https://simonwillison.net/2026/Dec/5/datasette-llm"
link: "https://simonwillison.net/2026/Dec/5/datasette-llm"
source: "Simon Willison"
domain: "simonwillison.net"
source_type: "newsletter"
collector: "rss"
date: "2026-12-05T23:12:52Z"
published_date: "2026-12-05"
collected_at: "2026-12-06T13:03:45Z"
authors: ["Simon Willison"]
language: "en"
summary: "Release: datasette-llm 0.2a0 \n Installing Datasette Agent always pulls in the datasette-llm dependency, which itself pulls in LLM . \n datasette-llm now adds a datasette llm sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this: \n datasette llm keys set openai\n# Paste key here\n \n Previously you needed to use LLM…"
tags: ["llm", "datasette", "generative-ai", "datasette-agent", "ai", "llms"]
orgs: []
topics: ["agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 141
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# datasette-llm 0.2a0

Simon Willison · Simon Willison · 2026-12-05

5th December 2026
Installing Datasette Agent always pulls in the datasette-llm dependency, which itself pulls in LLM.
datasette-llm now adds a datasette llm sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this:
datasette llm keys set openai
# Paste key here
Previously you needed to use LLM directly, but if you had installed Datasette using Homebrew or uv tool install datasette followed by the plugin then LLM would not be on your $PATH.
Recent articles
- Lenny's Podcast: Coding is solved—now what do we do? - 29th November 2026
- Code-driven AI illustrations are more useful than images from dedicated image models - 28th November 2026
- Three LLM inflection points in twelve months - 24th November 2026
- Ladybird's first alpha release - 23rd November 2026
