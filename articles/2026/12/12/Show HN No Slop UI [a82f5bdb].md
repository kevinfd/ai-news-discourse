---
id: "a82f5bdb68e98c5e"
title: "Show HN: No Slop UI"
url: "https://no-slop-ui.dev"
link: "https://no-slop-ui.dev"
source: "No Slop UI"
domain: "no-slop-ui.dev"
source_type: "community"
collector: "hackernews"
date: "2026-12-12T12:34:40Z"
published_date: "2026-12-12"
collected_at: "2026-12-13T13:04:28Z"
authors: ["LeoStehlik"]
language: "en"
summary: "My frustration with sloppy UIs done by (mostly) by ai agents I use, but also by myself because I'm anything but a great UI designer, led me to create this skill. What it does exactly you can see in the slider example before/after we've built to showcase the capabilities. I'd appreciate a comment or feedback what you think of this. Cheers! Leo."
tags: []
orgs: ["Anthropic"]
topics: ["agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 364
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50865101"
score: 182
comments: 123
community: "Hacker News"
---

# Show HN: No Slop UI

No Slop UI · LeoStehlik · 2026-12-12

I’ve outsourced my nagging.
“Put the owner next to the release. Keep the filters. Show me the phone version.”
I kept asking my coding agents for the same fixes, so I wrote a skill for Claude Code and Codex.
Find the blocked release and its owner
At 1280 × 800 the cards show three complete releases. The one you need is fifth. The table fits all eight. On a phone, tap a row to read the review note.
What Hacker News caught →
Why I wrote the skill
I want to spend my time deciding how the app should work. Once I’ve explained that a failed request and an empty list need different messages, I’d like my next agent to know that too.
The instructions work on a first draft or an existing screen. These examples include my edits. The blind comparison shows what two skills produced in a single pass.
Try the prompt
Which release is blocked, who owns it and what’s holding it up? Show me how to find out in the current UI. Keep what works, including the filters. Make the smallest change that puts the answer in view on desktop. On a phone, keep the owner and status together and let me tap for details. Show me both versions with the same data at 1280 × 800 and 390 × 820.
How I’d review a screen with Claude Code or Codex →
How we compare
I gave two skills the same shift planner. Try finding the shift that needs cover before you reveal which skill produced each layout.
Compare No Slop UI and Taste Skill →
Install No Slop UI
Read the instructions or use the review checklist.
Codex, Claude Code and other skills.sh agents
Requires Node.js 22.20 or newer. Run in your project directory.
npx skills@1.10.1 add https://github.com/LeoStehlik/no-slop-ui --skill no-slop-ui
View on skills.sh
OpenClaw
openclaw skills install @leostehlik/no-slop-ui
View on ClawHub
Where I’ve used it
I use WrenLore to share project notes with my agents. In the editor I want the page I’m writing to get most of the space. On a mining dashboard I want to see the numbers straight away.
Read the design notes on GitHub →
