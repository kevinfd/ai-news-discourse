---
id: "8f0b39e840f153af"
title: "Privacy Violations in LLMs"
url: "https://schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html"
link: "https://schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html"
source: "Schneier on Security"
domain: "schneier.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-07T19:26:32Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["coryalthoff"]
language: "en"
summary: "Privacy Violations in LLMs\nTurns out LLMs regularly violate privacy:\nWe sent nearly two million AI prompts containing unique, trackable secrets to AI providers, then watched where those secrets surfaced. What we found revealed security breaches, prompt theft, and widespread failures to protect customer data.\nOver a five-month period from July through November 2026, we submitted approximately two…"
tags: []
orgs: ["China", "Amazon"]
topics: ["business & funding"]
content_source: "fulltext"
word_count: 225
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50799329"
score: 24
comments: 1
community: "Hacker News"
---

# Privacy Violations in LLMs

Schneier on Security · coryalthoff · 2026-12-07

Privacy Violations in LLMs
Turns out LLMs regularly violate privacy:
We sent nearly two million AI prompts containing unique, trackable secrets to AI providers, then watched where those secrets surfaced. What we found revealed security breaches, prompt theft, and widespread failures to protect customer data.
Over a five-month period from July through November 2026, we submitted approximately two million prompts containing unique URLs and canary token credentials to widely used AI services and monitored what happened after inference. Our investigation uncovered three significant findings:
- Evidence of provider compromises. We observed activity indicating that data from at least three AI providers was exposed. Our seeded test prompts were used in attempts to access our controlled test systems and canary AWS accounts.
- Unauthorized access to customer prompts by inference marketplace providers. Multiple resellers operating through an AI inference marketplace were able to view and retain customer prompts using standard logging capabilities, without exploiting a vulnerability or bypassing platform controls.
- Failures in privacy and data-handling practices. We observed multiple cases in which providers appeared not to honor customer privacy settings or published policies. Examples included prompts submitted to U.S.-based providers being transmitted to Chinese AI organizations, unique URLs being accessed months after a single inference request, and one seeded link ultimately appearing in an internal company chat in China.
Details at the link.
News article.
