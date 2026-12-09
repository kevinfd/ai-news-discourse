---
id: "5f2a21e9819a681e"
title: "Show HN: Minimail – A Gmail client for multiple accounts and AI agents"
url: "https://github.com/riseandignite/minimail"
link: "https://github.com/riseandignite/minimail"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-08T12:47:36Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["nick_wolf"]
language: "en"
summary: "I have multiple Gmail accounts and got tired of Spark upselling me AI features. So I decided to build my own email client. It runs locally, uses my Claude Code subscription and connects to Claude/Codex when I need them. It's free and open source. How I use it: 1. All my Gmail accounts sit in one inbox 2. From time to time I ask Claude or Codex to read, draft or send something over MCP 3. Claude…"
tags: []
orgs: ["Anthropic"]
topics: ["agents & coding", "products & launches", "models & research", "search & media"]
content_source: "fulltext"
word_count: 528
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50807502"
score: 46
comments: 26
community: "Hacker News"
---

# Show HN: Minimail – A Gmail client for multiple accounts and AI agents

GitHub · nick_wolf · 2026-12-08

a minimal mail client for several gmail accounts, and a foundation for the one you actually want.
- one keyboard-driven inbox for all your gmail accounts. ⌘ k finds any
command by name, x selects threads to archive or snooze together, and z undoes the last change, then the one before.
- reply to everyone on a thread, forward with attachments, drafts that save to gmail as you type, and ten seconds to undo a send.
- snooze a thread, or have one you sent come back if nobody replies. it returns while minimail is running, or the next time it starts.
- summaries, reply drafts, tags and grammar fixes from claude, with no api key.
- the mac app counts unread conversations in the dock and notifies you of new ones, not of newsletters or receipts. this needs tagging on.
- claude code, codex and other agents can search and read your mail, send it, or leave drafts for you to check and send.
- mail opens as plain text, and senders can't see that you opened it.
- unsubscribe from a newsletter in one click, or open subscriptions (⌘ k)
to see every sender from the last six months and leave the ones you pick
at once. it remembers who you left, and flags anyone still writing after.
- runs on your mac. no minimail server, account or analytics.
bun installbun run demo
open http://localhost:8787. invented mail, nothing connected.
two ways to run it on your mail. both need bun, share
~/.minimail, and should not run at the same time.
mac app. its own window, keeps running when you close it, can start at login.
bun run app
builds Minimail.app into /Applications and opens it. run it again after
pulling changes. the first build adds ~/.hutch/bin to your PATH in
~/.zshrc. settings › mac app can open it in your browser instead of the
window.
browser. no build, nothing installed. runs while the terminal does.
bun start
open the link it prints. the link works once; after that, http://127.0.0.1:8787 opens it until the server stops.
either way, settings walks you through connecting gmail. minimail asks google
for one permission, gmail.modify.
- summaries, reply drafts (⌘ j), grammar fixes (⌘ ;) and tags run through claude -p on your mac, so there is no api key. run claude once to sign in.
a grammar fix sends only what you wrote, not the thread or a forwarded
message, and undo fix puts your text back.
- settings › agents lets claude code, codex and other mcp clients search, read and send your mail. it shows the line to paste.
mail opens as plain text, the sender's pictures stay unloaded, links and lookalike domains are checked, and the server answers only on your mac. see SECURITY.md, including what is not covered yet.
server/mailbox.ts   what a mail source must do. gmail.ts and demo.ts implement it
server/claude.ts    every prompt, and how the model is fenced in
server/mcp.ts       the tools agents get
src/store.ts        all interface state, one reducer
src/styles.css      the whole look
desktop/main.ts     the mac app
bun dev reloads as you edit. AGENTS.md says how to work on it.
mit. see LICENSE.
