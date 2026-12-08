---
id: "e711cec09e53d112"
title: "Ask HN: Is there a real need for agentic transactions?"
url: "https://news.ycombinator.com/item?id=50796130"
link: "https://news.ycombinator.com/item?id=50796130"
source: "Hacker News"
domain: "news.ycombinator.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-07T15:10:53Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["dzikimarian"]
language: "en"
summary: "I'm involved in fintech. A ton of companies makes marketing stunts in line of: \"Our agent fully autonomously bought flip-flops on Amazon!\". Mastercard designs \"Agent Pay\" [1], which is fundamentally signed json passed with authorization to confirm agent transacted within limits assigned by user, while acting on it's own. Google and OpenAI tried with their protocols (ACP/AP2). Yet I find this…"
tags: []
orgs: ["Amazon", "OpenAI", "Google"]
topics: ["agents & coding"]
content_source: "post"
word_count: 234
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50796130"
score: 18
comments: 21
community: "Hacker News"
---

# Ask HN: Is there a real need for agentic transactions?

Hacker News · dzikimarian · 2026-12-07

I'm involved in fintech. A ton of companies makes marketing stunts in line of: "Our agent fully autonomously bought flip-flops on Amazon!". Mastercard designs "Agent Pay" [1], which is fundamentally signed json passed with authorization to confirm agent transacted within limits assigned by user, while acting on it's own. Google and OpenAI tried with their protocols (ACP/AP2). Yet I find this performative more than practical. IMO all of use cases largely fall within two buckets: 1. Agent is useful to find good offer, setup cart & checkout, but in the end I'm OK with confirming payment manually and feel no need to cut out this step - to little gain. Perhaps payment widget can be embedded within chat UI, but that's it. 2. Agent is operating within closed market - eg. sets up extra resource on AWS. Payment here is solved and largely decoupled from action itself. No need for universal payment method. This existed before AI used by deterministic algorithms and remains unchanged with agents only augmenting the process. I see couple minor cases like "keep me stocked with X" or "buy Y when it goes on sale", but they seem too marginal to ever gain mainstream traction. Do you think there's realistic use case, where agents freely browse shops and make unattended transactions on behalf of the users or is it just a wave of marketing stunts that goes nowhere? [1] https://developer.mastercard.com/mastercard-checkout-solutions/documentation/use-cases/agent-pay/
