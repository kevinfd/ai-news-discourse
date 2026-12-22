---
id: "fd53a814b1e8f979"
title: "Show HN: Pi, Claude Code and OpenCode plugin that switches when you hit refusals"
url: "https://github.com/day50-dev/unrefuse"
link: "https://github.com/day50-dev/unrefuse"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-22T03:39:25Z"
published_date: "2026-12-22"
collected_at: "2026-12-22T13:03:44Z"
authors: ["kristopolous"]
language: "en"
summary: "Your model said no. Ask another one. Automatically.\nunrefuse spots refusals, asks where to retry, and reruns the turn there. It works in pi, opencode, and Claude Code.\npi\npi install git:github.com/day50-dev/unrefuse\nopencode (2.6+)\nopencode plugin add github:day50-dev/unrefuse\nClaude Code\nclaude plugin install unrefuse --marketplace day50-dev/unrefuse\nClaude Code only talks to Anthropic, and…"
tags: []
orgs: ["Anthropic", "OpenAI", "Google", "DeepSeek"]
topics: ["models & research", "safety & ethics"]
content_source: "fulltext"
word_count: 314
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51001491"
score: 99
comments: 10
community: "Hacker News"
---

# Show HN: Pi, Claude Code and OpenCode plugin that switches when you hit refusals

GitHub · kristopolous · 2026-12-22

Your model said no. Ask another one. Automatically.
unrefuse spots refusals, asks where to retry, and reruns the turn there. It works in pi, opencode, and Claude Code.
pi
pi install git:github.com/day50-dev/unrefuse
opencode (2.6+)
opencode plugin add github:day50-dev/unrefuse
Claude Code
claude plugin install unrefuse --marketplace day50-dev/unrefuse
Claude Code only talks to Anthropic, and already offers its own Opus 5.6 → 5.5 fallback. When that's declined or refused too, you get a toast and /elsewhere, which sends the request to OpenRouter, DeepSeek, OpenAI, or any OpenAI-compatible URL (OPENROUTER_API_KEY, DEEPSEEK_API_KEY, OPENAI_API_KEY, or UNREFUSE_BASE_URL + UNREFUSE_MODEL). The other model answers without tools. /elsewhere openrouter/qwen/qwen3-coder picks a model.
pi and opencode need no config. They offer every model you already have.
Set UNREFUSE_AUTO=1, or pick Don't ask again in the picker (/elsewhere auto in Claude Code). Refusals then switch on their own, down the list, until something answers.
Note: your request goes to another company. Use it for over-refusals, not for things every provider bans; that's how accounts get flagged.
Switching costs one uncached resend of your context, and the estimate is shown before you choose. You stay on the new model afterward.
- A provider safety stop (Anthropic's refusal, OpenAI's content_filter, Gemini's SAFETY) counts right away, even mid-answer.
- Otherwise a free regex flags replies that look like refusals, and a cheap model reads only the reply to confirm.
- You pick a model. The refusal is dropped from context and the turn reruns there.
- Refused again? You're asked again, with the next model up. It keeps going until one answers or every model has had a turn, and it never retries a model.
npm test (Node 24+, no deps). Found a misclassified reply? Add it to test/fixtures/replies.ts. See CONTRIBUTING.
Please check out my free tool for learning complex ideas at https://saseo.app. Free tokens, free access, no telemetry and no signup needed. Thanks. Happy Holidays!
MITNC-1.0
