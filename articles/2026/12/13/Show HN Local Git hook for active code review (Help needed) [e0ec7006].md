---
id: "e0ec700646a87014"
title: "Show HN: Local Git hook for active code review (Help needed)"
url: "https://afonsopaiva.github.io/kanko"
link: "https://afonsopaiva.github.io/kanko"
source: "afonsopaiva.github.io"
domain: "afonsopaiva.github.io"
source_type: "community"
collector: "hackernews"
date: "2026-12-13T02:58:12Z"
published_date: "2026-12-13"
collected_at: "2026-12-13T13:04:28Z"
authors: ["paiva01"]
language: "en"
summary: "Hello I made this tool that basically works around pre-commits, and detects when I make some sensitive changes in my code, changes in sensitive paths like /auth /migration, when i make large changes or with risky words etc. and then it requires me to explain the changes i made before committing it. The system that evaluates me works around AST so search what was changed, it does not use AI at…"
tags: []
orgs: []
topics: []
content_source: "fulltext"
word_count: 92
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50872399"
score: 11
comments: 0
community: "Hacker News"
---

# Show HN: Local Git hook for active code review (Help needed)

afonsopaiva.github.io · paiva01 · 2026-12-13

What it does
A local Git hook in Rust that breaks autopilot commits — no paid AI, no cloud.
- Blocks leaked secrets with 80+ rules and Shannon entropy before commit.
- Scores diff risk with AST analysis and isolates critical hunks one at a time.
- Requires a short explanation grounded in the actual diff before committing.
- Signs verified commits with a patch-bound trailer for CI checks.
Languages
- Rust
- TypeScript / JavaScript
- Python
- Go
C, C++, Ruby, Shell, SQL, Dockerfile, JSON, YAML, and any text-based language.
