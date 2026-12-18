---
id: "296cbff213e97098"
title: "Show HN: Whiteboard (YC W26) – code review for the 10k-line PR"
url: "https://whiteboard.build"
link: "https://whiteboard.build"
source: "Whiteboard"
domain: "whiteboard.build"
source_type: "community"
collector: "hackernews"
date: "2026-12-17T19:35:30Z"
published_date: "2026-12-17"
collected_at: "2026-12-18T13:03:16Z"
authors: ["sidharthkmenon"]
language: "en"
summary: "Hello, we're the co-founders of Whiteboard, a tool which turns pull requests into visually rich, interactive RFCs. It's similar to internal code review tools at Anthropic [1]. Each Whiteboard starts with videos and diagrams focusing on software architecture. You can click each diagram to zoom down to the actual line-by-line diff, like you might do on a map. Since it's quite a visual tool, our…"
tags: []
orgs: ["Anthropic"]
topics: ["agents & coding", "products & launches", "models & research"]
content_source: "fulltext"
word_count: 327
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50941287"
score: 54
comments: 21
community: "Hacker News"
---

# Show HN: Whiteboard (YC W26) – code review for the 10k-line PR

Whiteboard · sidharthkmenon · 2026-12-17

whiteboard(1)[beta] code review for the 10,000-line PR
Whiteboard turns pull requests into visual, interactive RFCs. Click a diagram to zoom down to the diff, like on a map.
FEATURES
Hover to preview
- Start with videos and architecture diagrams. Click to view the code underneath.
- Read the agent traces behind a pull request. Requirements and design decisions link to their evidence, like the prompt you gave.
- Comment on a diagram, page or line of code, then approve. Tag @devbot for an answer. Install the GitHub App to sync threads with the pull request.
- 
                  Uses our AST-based diff library written in Rust. Unchanged code folds away. Filter the diff to one part of the change, and jump to definitions.
HOW IT WORKS
                Your agent pushes its traces and evidence alongside the code,
                with the wb CLI or MCP. Then watch it sketch the
                walkthrough, or have our hosted agent build it.
              
Every diagram must link to the code underneath. Every claim about a requirement or decision must link to its source.
USE IT TO
- 
                  Connect user impact to code
                  Scrub through a video of your app and follow the code paths, from frontend to backend.
- 
                  Review work from anyone
                  See what a change from an FDE or PM does before you read its diff.
- 
                  Keep up with your codebase
                  Use boards as living documentation, or as a digest of everything that changed since you last looked.
GET STARTED
Sign in with GitHub. Connect the GitHub App, or use your own token if your team isn’t on Whiteboard yet.
PRICING
Always free for open source and for organizations with fewer than 5 people. Team is free until January 31, then $20 per user per month. See pricing
COMING SOON
We’ll open Whiteboard’s source code after security hardening. Self-hosting is in alpha.
Interested? Get in touch
SEE ALSO
- 
                  docs.whiteboard.build
                  Read the docs.
- 
                  github.com/devdotfast/whiteboard
                  Whiteboard Desktop, open source.
- 
                  discord.gg/wYvd2cpMQg
                  Talk to us.
