---
id: "82621b6b317e970c"
title: "Perplexity caught an autonomous AI hacker trying to steal tokens"
url: "https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens"
link: "https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens"
source: "TechCrunch"
domain: "techcrunch.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-02T19:29:16Z"
published_date: "2026-12-02"
collected_at: "2026-12-03T13:06:55Z"
authors: ["Russell Brandom"]
language: "en"
summary: "The cyberattack targeting Perplexity was carried out using an open source harness called Cairn, similar to the widely used Artex hacking tool."
tags: ["AI", "cybersecurity", "In Brief", "Perplexity"]
orgs: ["Perplexity", "Amazon"]
topics: ["models & research"]
content_source: "fulltext"
word_count: 215
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Perplexity caught an autonomous AI hacker trying to steal tokens

TechCrunch · Russell Brandom · 2026-12-02

For the first week of November, Perplexity fended off a relentless AI-powered cyberattack, according to a detailed postmortem published by the company on Wednesday.
In broad strokes, it’s a familiar story: The attacker spent a few days quietly gathering credentials, then started spamming Perplexity servers with attempts at privilege escalation, trying to gain enough access to hijack the company’s Amazon Bedrock account.
The interesting wrinkle is that Perplexity was able to locate one of the command-and-control servers directing the attack, which had been left publicly exposed to the internet, so the company ended up with a remarkably comprehensive view of the campaign. The attack was carried out using an open source harness called Cairn, similar to the Artex harness that has been causing so many problems in recent weeks.
At least two other companies were targeted in a similar way; neither is named in the report, referred to only as “Company A” and “Company B.” In each case, the goal was to compromise accounts that could access frontier models.
Perplexity was able to successfully fend off the attack, but the report still makes for quite a read. It’s a reminder of just how bewildering an AI-powered attack can be — and how much chaos security officers have been dealing with over the past couple months.
