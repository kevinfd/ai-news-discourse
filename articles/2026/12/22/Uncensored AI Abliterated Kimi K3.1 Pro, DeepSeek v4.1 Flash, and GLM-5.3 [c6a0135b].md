---
id: "c6a0135b9007ba44"
title: "Uncensored AI Abliterated Kimi K3.1 Pro, DeepSeek v4.1 Flash, and GLM-5.3"
url: "https://silkcompute.com"
link: "https://silkcompute.com"
source: "Silk Compute"
domain: "silkcompute.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-22T22:12:15Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["mococa"]
language: "en"
summary: "Your rules on every request\nEnterprise\nAllow security work, block what your policy forbids, and redact personal data before it reaches a model.\nAbliterated Kimi K3.1 Pro, DeepSeek V4.1 Flash, and GLM-5.3 through the OpenAI and Anthropic APIs.\nUsed by teams at\nAbliterated frontier models, served through the OpenAI and Anthropic APIs.\nRead the docs\n- No moderation layer Refusal behavior is…"
tags: []
orgs: ["OpenAI", "Anthropic", "DeepSeek", "Microsoft"]
topics: ["models & research", "agents & coding", "chips & infrastructure", "safety & ethics"]
content_source: "fulltext"
word_count: 846
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51014633"
score: 22
comments: 3
community: "Hacker News"
---

# Uncensored AI Abliterated Kimi K3.1 Pro, DeepSeek v4.1 Flash, and GLM-5.3

Silk Compute · mococa · 2026-12-22

Your rules on every request
Enterprise
Allow security work, block what your policy forbids, and redact personal data before it reaches a model.
Abliterated Kimi K3.1 Pro, DeepSeek V4.1 Flash, and GLM-5.3 through the OpenAI and Anthropic APIs.
Used by teams at
Abliterated frontier models, served through the OpenAI and Anthropic APIs.
Read the docs
- No moderation layer Refusal behavior is removed, and models are served without content filters.
- Zero data retention Silk Compute does not store your prompts or model outputs.
- Connect your tools Claude Code, Codex, OpenCode, or any OpenAI or Anthropic client.
- Long, hard jobs Security research, red teaming, and coding agents that run all day.
Security research, red-teaming, and testing your own systems are welcome. What you send and what the models give back belong to you.
Read the terms
- Security research Malware analysis, reverse engineering, and detection engineering. Kimi K3.1 Pro is the best model for it. Security research guide
- Red teaming Authorized penetration tests and red-team evaluations. The models plan attack paths, write the tooling, and help with the report. Red teaming guide
- Synthetic data Training sets, eval suites, and the edge cases other models refuse to write, generated in bulk at a low price per token. Synthetic data guide
- Coding agents Claude Code, Codex, and OpenCode keep running instead of stopping to decline. Claude Code setup
Keep your SDK, your coding agent, and your prompts. Point them at Silk Compute and switch the model to DeepSeek V4.1 Flash 1214.
- OpenAI Chat Completions
- OpenAI Responses
- Anthropic Messages
import osfrom openai import OpenAI client = OpenAI(    base_url="https://api.openai.com/v1https://api.silkcompute.com",    api_key=os.environ["SILK_API_KEY"],)
- Claude Code
- Codex
- OpenCode
- Hermes
- OpenAI SDK
- Anthropic SDK
Decide who can use which model and what it can spend, with a record of every action.
Talk to us
Set a total budget, a daily budget, and an expiry date on each key. See spend by person, by key, and by model.
Sign in with Okta or Microsoft Entra. People join and leave through your identity provider, and their keys leave with them.
Stream who did what, with which key and model, to Splunk, Datadog, or Elastic. Never the prompts.
Your own deployment and rate limits, with no one else's traffic on it and a service-level agreement behind it.
One contract, one invoice, and a named engineer who rolls it out with your team.
Talk to us
- SAML SSO and SCIM
- Roles and model access
- IP allowlists
- Audit log streaming
- Dedicated capacity
- Custom rate limits
- Service-level agreements
- Annual contracts and invoicing
- A shared Slack channel
Prices per 1M tokens. Compare models
- deepseek-v4.1-flash-1214-uncensored
  - Input
  - $0.24
  - Cached
  - $0.038
  - Output
  - $0.90
- kimi-k3.1-pro-uncensored
  - Input
  - $2.80
  - Cached
  - $0.28
  - Output
  - $8.00
- glm-5.3-uncensored
  - Input
  - $1.50
  - Cached
  - $0.30
  - Output
  - $3.00
- hy4-uncensored
  - Input
  - $1.60
  - Cached
  - $0.30
  - Output
  - $3.20
Zero data retention. Prompts and model outputs pass through our servers and are not stored.
Trust center
Something else? Contact us.
An abliterated model has its refusal behavior removed from the weights, which makes it one kind of uncensored model. We serve them without added safety layers, content filters, or moderation.
Security researchers, red teams, trust and safety teams, AI teams, and developers running coding agents. Anyone whose work gets refused by general-purpose models.
Yes. Security research, red-teaming, and testing your own systems are welcome under our terms, and what you send and what the models give back belong to you. Invite your team to one account, and each person makes their own API keys.
Anything that speaks the OpenAI Chat Completions, OpenAI Responses, or Anthropic Messages API. That includes Claude Code, Codex, OpenCode, DeepSeek Harness, Kilo Code, Cline, the official OpenAI and Anthropic SDKs, and any app that lets you set a custom OpenAI base URL.
Keep your SDK. Set the base URL to https://api.silkcompute.com, use your Silk Compute API key, and change the model name to deepseek-v4.1-flash-1214-uncensored.
Everyone on your team spends from one balance or plan. Each API key can have a total budget, a daily budget, and an expiry date. You can see spend by person, by key, and by model, export it as CSV, and read a log of who invited, removed, or made what.
No. Prompts and model outputs pass through our servers and are not stored. We keep billing records, such as token counts and cost.
You buy prepaid credits, starting at $5, or take a monthly plan, from $10. Each request is billed per token at the rates above, and credits have no monthly minimum.
Cards through Stripe, and crypto: Monero, Bitcoin, Ether, and USDT or USDC stablecoins.
Every model accepts up to 1M tokens (1,048,576) of context. The docs list each model’s output limit.
Write to us from the contact page with your workload and expected volume. A person reads every message, and we reply within one to two business days.
