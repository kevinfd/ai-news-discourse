---
id: "819f28e69b8a52d5"
title: "Joint statement from OpenAI and Anthropic on recent advances in cryptography"
url: "https://openai.com/index/joint-statement-recent-advances-cryptography"
link: "https://openai.com/index/joint-statement-recent-advances-cryptography"
source: "OpenAI"
domain: "openai.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-05T09:00:00Z"
published_date: "2026-12-05"
collected_at: "2026-12-06T13:03:45Z"
authors: ["kuberwastaken"]
language: "en"
summary: "OpenAI and Anthropic report weaknesses in some cryptography used online and support faster adoption of NIST’s post-quantum standards, which are unaffected."
tags: ["Security"]
orgs: ["Anthropic", "OpenAI", "US government"]
topics: ["policy & regulation", "models & research"]
content_source: "fulltext"
word_count: 337
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50775658"
score: 90
comments: 3
community: "Hacker News"
---

# Joint statement from OpenAI and Anthropic on recent advances in cryptography

OpenAI · kuberwastaken · 2026-12-05

Joint statement from OpenAI and Anthropic on recent advances in cryptography
In recent months, while testing unreleased models, researchers at OpenAI and Anthropic separately found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed. These findings do not affect NIST’s post-quantum standards and they aren’t an immediate threat to the public.
We promptly reported these weaknesses to the US government and have been working closely with them since then, including close consultation on what to disclose and when, while emphasizing the need to move responsibly and quickly. The government referred to these discoveries in its December 2 announcement(opens in a new window).
We strongly support the government’s call(opens in a new window) to speed up the move to post-quantum cryptography—the new standards rely on different math principles that do not share the same weaknesses. These weaknesses are also unrelated to Anthropic’s recent papers on lattice cryptography(opens in a new window).
AI is advancing quickly, and American labs are not the only research labs. We and everyone else can address these challenges by taking the steps the NSA has laid out. OpenAI and Anthropic are aggressively bringing forward the migration of our own systems from several years out to the first half of 2027 with critical systems finishing migration earlier.
We test our models’ cryptographic capabilities to learn what they can do before we release them, and because finding weaknesses early gives defenders time to act. This is best practice in cryptography: systems earn trust by surviving repeated attempts to break them. As the Turing Award-winning cryptographer Shafi Goldwasser wrote this week(opens in a new window), slowing legitimate research will not prevent adversaries from making similar discoveries. We have restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines. Both companies are also increasing safeguards around our commercial and internal models to prevent them from helping to develop new attacks on widely used cryptography.
