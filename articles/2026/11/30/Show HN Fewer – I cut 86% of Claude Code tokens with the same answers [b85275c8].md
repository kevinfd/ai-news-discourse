---
id: "b85275c8a0b71bff"
title: "Show HN: Fewer – I cut 86% of Claude Code tokens with the same answers"
url: "https://github.com/hazemdawahi/fewer"
link: "https://github.com/hazemdawahi/fewer"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-11-30T16:23:46Z"
published_date: "2026-11-30"
collected_at: "2026-12-01T13:06:57Z"
authors: ["hazemdawahi"]
language: "en"
summary: "You signed in with another tab or window. Reload to refresh your session.You signed out in another tab or window. Reload to refresh your session.You switched accounts on another tab or window. Reload to refresh your session.Dismiss alert\nFewer makes Claude Code use 86% fewer tokens, with the same answers. Your Claude usage lasts\nlonger. It's free.\nHow it works\nBenchmark\n9 tasks, run 12 times…"
tags: []
orgs: ["Anthropic"]
topics: ["products & launches"]
content_source: "fulltext"
word_count: 226
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50701867"
score: 10
comments: 0
community: "Hacker News"
---

# Show HN: Fewer – I cut 86% of Claude Code tokens with the same answers

GitHub · hazemdawahi · 2026-11-30

You signed in with another tab or window. Reload to refresh your session.You signed out in another tab or window. Reload to refresh your session.You switched accounts on another tab or window. Reload to refresh your session.Dismiss alert
Fewer makes Claude Code use 86% fewer tokens, with the same answers. Your Claude usage lasts
longer. It's free.
How it works
Benchmark
9 tasks, run 12 times each with and without Fewer, on GitHub's clean Linux and Windows machines
(Claude Code 2.1.332, Opus 5.5). Every answer was right both ways. Each round: 87–93% fewer
tokens, and 84% less in dollars.
It shows every change it will make, then asks you once. Then open a new Claude Code chat.
Or paste this into Claude Code:
Install Fewer for me: curl -fsSL https://github.com/hazemdawahi/fewer/releases/latest/download/install.sh | sh -s -- --yes
Or add Fewer's Claude Code plugin in a chat: /plugin marketplace add hazemdawahi/fewer, then
/plugin install fewer@fewer. It shows what Fewer saved in one line above the prompt, and
/fewer-install installs Fewer after asking you (plugin/README.md).
Update:fewer update · Remove:fewer uninstall
Use
Use Claude Code as usual, in any project: it uses Fewer by itself. These are for you:
In a Claude Code chat: /fewer-tokens, /fewer-memory, /fewer-off, /fewer-on.
When you switch tasks, type /clear: Fewer carries over where you were, and the new chat costs
far less than a long one.
