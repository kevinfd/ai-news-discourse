---
id: "0540a5a853985027"
title: "CrowdGPT – A Collaboratively Trained AI"
url: "https://crowdgpt.net"
link: "https://crowdgpt.net"
source: "crowdgpt.net"
domain: "crowdgpt.net"
source_type: "community"
collector: "hackernews"
date: "2026-11-30T19:48:01Z"
published_date: "2026-11-30"
collected_at: "2026-12-01T13:06:57Z"
authors: ["Vxtzq"]
language: "en"
summary: "1. Assignment\nWhen your device connects, the server gives it one 10MB slice of the public CrowdGPT dataset and the latest model weights. The dataset is open and curated; weights come from HuggingFace and the slice streams in over HTTP Range requests.\n2. Local training\nYour GPU trains on that curated data, then keeps only the difference: the \"delta\", between the original weights and the new ones.…"
tags: []
orgs: ["Hugging Face"]
topics: ["models & research"]
content_source: "fulltext"
word_count: 121
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50705136"
score: 511
comments: 195
community: "Hacker News"
---

# CrowdGPT – A Collaboratively Trained AI

crowdgpt.net · Vxtzq · 2026-11-30

1. Assignment
When your device connects, the server gives it one 10MB slice of the public CrowdGPT dataset and the latest model weights. The dataset is open and curated; weights come from HuggingFace and the slice streams in over HTTP Range requests.
2. Local training
Your GPU trains on that curated data, then keeps only the difference: the "delta", between the original weights and the new ones. Nothing personal on your computer is read.
3. Validation
The client compresses the delta and sends it back. The server validates it and rejects it if:
4. Aggregation
Valid deltas are averaged into the global model on a fixed schedule; every new version is published to HuggingFace so anyone can test or audit it.
