---
id: "91b3eb0864a8af80"
title: "OpenCode 2.7 changes what AI agents can do even when shell access is blocked"
url: "https://thenewstack.io/opencode-code-mode-api"
link: "https://thenewstack.io/opencode-code-mode-api"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-29T17:26:10Z"
published_date: "2026-12-29"
collected_at: "2026-12-30T13:03:40Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "Anomaly is the company behind an open source AI coding agent called OpenCode, which introduced on Tuesday, a new permission that lets AI agents call OpenCode’s own API even when developers have disabled shell access. \n\n The permission they are calling, opencode_api, shipped with OpenCode 2.7.0 and governs which API endpoints an agent can access through scripts it writes and executes in…"
tags: ["AI Agents", "API Management", "Developer tools"]
orgs: []
topics: ["agents & coding", "jobs & society", "models & research", "products & launches"]
content_source: "summary"
word_count: 606
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# OpenCode 2.7 changes what AI agents can do even when shell access is blocked

The New Stack · Amanda Caswell · 2026-12-29

Anomaly is the company behind an open source AI coding agent called OpenCode, which introduced on Tuesday, a new permission that lets AI agents call OpenCode’s own API even when developers have disabled shell access. 

 The permission they are calling, opencode_api, shipped with OpenCode 2.7.0 and governs which API endpoints an agent can access through scripts it writes and executes in OpenCode’s Code Mode. For example, an agent with shell access disabled can still cancel a background job or even disconnect an MCP server. This, however, depends on how its API permissions are configured. 

 …an agent with shell access disabled can still cancel a background job or even disconnect an MCP server. 

 For example, an agent with shell access disabled can still cancel a background job or even disconnect an MCP server. In the release notes, OpenCode’s maintainers suggest users add on an opencode_api rule to existing configurations that restrict shell access. 

 Users could also run custom agents with limited permissions, depending. 

 How OpenCode’s new API permissions work 

 Code Mode is the result of OpenCode’s architecture overhaul from version 2.0. Code Mode now lets models write and run scripts that combine many operations in a single tool call. In OpenCode 2.7, those scripts can use JavaScript’s fetch() function to call OpenCode’s own API through an internal opencode:// URL. The API exposes a defined set of endpoints for tasks which could include checking running jobs, retrieving MCP resources, and the management of MCP connections. 

 The company also retired the standalone webfetch tool so scripts now use fetch() for external web requests, which are still governed by the webfetch permission. Requests to OpenCode’s internal API use the new opencode_api permission. 

 Anomaly disables API access by default for its built-in Plan agent, which developers use to explore a codebase and plan changes before implementation. 

 Developers can set rules by HTTP method and endpoint. A rule can allow GET /api/session so an agent can list existing sessions while denying POST /api/session to prevent it from creating new ones. A blanket rule denying all permissions also blocks internal API calls. Anomaly disables API access by default for its built-in Plan agent, which developers use to explore a codebase and plan changes before implementation. 

 Subagents now wait for background jobs 

 The release also addresses a coordination issue that could leave a parent agent unaware of the outcome of work it had delegated. 

 A subagent given the task to modify code and run a test suite, for example, used to be able to launch the tests in the background and report back to its parent agent before the results were in. 

 With version 2.7, subagents wait for background jobs to finish by default, before reporting back. Developers can make exceptions for long-running processes, such as development servers, by setting persistent: true . 

 Known as compaction checkpoints, now those summaries include a record of active subagents along with background jobs. 

 The company, in addition, changed how OpenCode tracks unfinished work within a lengthy coding session as it approaches the model’s context limit and the tool summarizes earlier interactions to make room for new ones. Known as compaction checkpoints, now those summaries include a record of active subagents along with background jobs. This lets the model identify outstanding work when it resumes with the condensed conversation. 

 Both changes were available previously behind experimental feature flags, but the company removed in version 2.7. The release does not address those flags in existing configurations, even when developers have explicitly set them to false . 

 The post OpenCode 2.7 changes what AI agents can do even when shell access is blocked appeared first on The New Stack .
