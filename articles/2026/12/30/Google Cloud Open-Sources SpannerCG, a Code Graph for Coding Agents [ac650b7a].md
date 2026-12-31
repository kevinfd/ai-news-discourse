---
id: "ac650b7ac5cd287c"
title: "Google Cloud Open-Sources SpannerCG, a Code Graph for Coding Agents"
url: "https://marktechpost.com/2026/12/30/google-cloud-spannercg-code-graph-ai-coding-agents"
link: "https://marktechpost.com/2026/12/30/google-cloud-spannercg-code-graph-ai-coding-agents"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-30T18:15:29Z"
published_date: "2026-12-30"
collected_at: "2026-12-31T13:03:24Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Google Cloud has open-sourced SpannerCG , a code graph that AI coding agents query instead of searching files. It targets a real cost for developers. Google team states that agents often spend 40% to 60% of their turns and tokens just finding code. It reports up to 50% fewer tokens in its own tests. Early outside tests are far more mixed. \n\n TL;DR \n\n Size: Version 0.1.19, with 34 languages…"
tags: ["Agentic AI", "AI Agents", "AI Infrastructure", "AI Shorts", "Applications", "Editors Pick", "Enterprise AI", "For Devs", "Language Model", "Large Language Model", "Machine Learning", "Model Context Protocol (MCP)"]
orgs: ["Google", "Anthropic", "Hugging Face"]
topics: ["agents & coding", "chips & infrastructure", "models & research", "products & launches"]
content_source: "summary"
word_count: 969
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google Cloud Open-Sources SpannerCG, a Code Graph for Coding Agents

MarkTechPost · Asif Razzaq · 2026-12-30

Google Cloud has open-sourced SpannerCG , a code graph that AI coding agents query instead of searching files. It targets a real cost for developers. Google team states that agents often spend 40% to 60% of their turns and tokens just finding code. It reports up to 50% fewer tokens in its own tests. Early outside tests are far more mixed. 

 TL;DR 

 Size: Version 0.1.19, with 34 languages listed . It is a tool, so it has no parameters or context length. 

 Runs on: Node.js 22.16+ for the CLI. The graph runs on Spanner Enterprise, or Spanner Omni in Docker (4 vCPUs, 16 GB RAM suggested). 

 Performance: Fewer tool calls in most tests, but token savings vary by task. 

 Best: Up to 65% fewer tool calls (Google, self-reported). 

 Worst: 79% more tokens on 1 Django question in an outside test. 

 What is SpannerCG? 

 SpannerCG is an open-source code-graph indexer and Model Context Protocol (MCP) tool from Google Cloud. It stores symbols, calls and references in Spanner , Google’s distributed database. One team indexes each repo, and every engineer’s agent reads the same graph. 

 It is not built from zero. SpannerCG is derived from CodeGraph , an MIT-licensed local tool by Colby Mchenry. CodeGraph keeps its index in SQLite on one machine. SpannerCG moves that idea to a shared database. 

 How does SpannerCG work? 

 The platform team runs census , index and sync . Census picks the files. Index builds and publishes the graph. Sync then sends only changed files, usually from CI. 

 In the Spanner schema , symbols are nodes and references are edges. A caller search becomes a graph traversal. 

 By default, references resolve by best-effort name matching . Teams can add a SCIP file from their build for compiler-verified references. In one outside test on Django , resolved references rose from 59% to 97%. 

 Agents mainly use one tool, spannercg_explore . It returns relevant source, call paths and dependents. It can also answer about repos the engineer never cloned. 

 &&

 Does SpannerCG really cut token costs? 

 Sometimes. Google reports up to 50% fewer tokens and up to 65% fewer tool calls . Those figures come from internal A/B tests on open-source repositories. The post names no repos, models or run counts. It also says savings vary by codebase, language, reasoning effort and agent harness. 

 Three independent tests used version 0.1.19 on local setups, not a shared Spanner instance: 

 Max Nardit ran 72 Claude Code sessions on 6 tasks with Sonnet 5.5. Median tool calls fell on 5 tasks. Total tokens fell on 1, by 52%. A Django question used 79% more tokens. 

 Rumen Dimov measured 11.2% fewer tokens in Antigravity on a 78-file Python repo. Claude Code used 11.9% more on a 140-file app. 

 TadadakCode saw tool calls drop from 17 to 8 on one call-chain question. Tokens still rose from 232K to 250K. 

 These tests are small. They do not cover the case Google targets, which is many repos on one shared graph. They do show that fewer tool calls and fewer tokens are different things. 

 How does SpannerCG compare with CodeGraph, GitNexus and Serena? 

 Feature SpannerCG CodeGraph GitNexus Serena What it is Shared code graph Local code graph Local code graph Symbol search and editing toolkit License MIT MIT PolyForm Noncommercial 1.0.0 GPL-3.0-or-later (SolidLSP: MIT) Storage Spanner or Spanner Omni Local SQLite LadybugDB, embedded Uses language servers or a JetBrains plugin Shared team graph Yes, 1 instance Not disclosed Enterprise offering Not disclosed Query other repos Yes, without cloning Yes, if indexed locally Yes, repository groups Yes, external projects Languages 34 listed 20 in native kernel, more by fallback 18 listed, plus R (experimental) 40+ Self-reported token savings Up to 50% 62% average, 7 repos Not disclosed Not disclosed Self-reported tool call savings Up to 65% 88% average, 7 repos Not disclosed Not disclosed Extra infrastructure Spanner Enterprise, or Docker for Omni None Node.js 22.18+ Language servers Price Code free; shared Spanner from $1.23 per node-hour Free Free for noncommercial use Free; JetBrains plugin is paid 

 Self-reported figures use different repos, models and questions, so they are not directly comparable. 

 How do you deploy SpannerCG, and what does it cost? 

 The code is free under the MIT license . Plugins exist for Antigravity, Claude Code and Codex . Other MCP agents can use the CLI: 

 Copy Code Copied Use a different Browser npm install -g @google-cloud/spannercg
gcloud auth application-default login
spannercg connect

 The shared version needs a Spanner Enterprise instance , which autoscales between 1 and 3 nodes by default. Enterprise compute lists at $1.23 per node-hour in Iowa. That is about $898 for a 730-hour month on 1 node, before storage. 

 Individuals can test it on Spanner Omni. Google’s post mentions 90 days. The Omni documentation says a single server with 4 vCPUs or fewer does not expire. It is free for non-production use only. 

 Key Takeaways 

 SpannerCG gives a whole team 1 shared code graph over MCP. 

 Google claims up to 50% fewer tokens and 65% fewer tool calls. 

 One outside test cut tokens on only 1 of 6 tasks. 

 The shared setup needs Spanner Enterprise, from $1.23 per node-hour. 

 Keep source storage off unless you need it. 

 Check out the Google Cloud post , the GitHub repo and the codelab . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Google Cloud Open-Sources SpannerCG, a Code Graph for Coding Agents appeared first on MarkTechPost .
