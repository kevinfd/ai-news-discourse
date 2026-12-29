---
id: "b21333ec0de91609"
title: "Claude Code’s creator asked AI to prevent 90% of past bugs. It got to 40% overnight."
url: "https://thenewstack.io/claude-generated-ci-checks"
link: "https://thenewstack.io/claude-generated-ci-checks"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-28T22:18:29Z"
published_date: "2026-12-28"
collected_at: "2026-12-29T13:03:43Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "Claude Code creator Boris Cherny prompted Claude to review a project’s entire bug history and to write CI checks that would have prevented 90% of past bugs and regressions. The prompt, which Cherny shared on X Friday, shows how he told the agent to favor simple solutions like type checks and lint rules to remain effective even  as the codebase evolved. \n\n “Claude struggles to hit 90%, but on the…"
tags: ["AI"]
orgs: ["Anthropic", "OpenAI"]
topics: ["agents & coding"]
content_source: "summary"
word_count: 563
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Claude Code’s creator asked AI to prevent 90% of past bugs. It got to 40% overnight.

The New Stack · Amanda Caswell · 2026-12-28

Claude Code creator Boris Cherny prompted Claude to review a project’s entire bug history and to write CI checks that would have prevented 90% of past bugs and regressions. The prompt, which Cherny shared on X Friday, shows how he told the agent to favor simple solutions like type checks and lint rules to remain effective even  as the codebase evolved. 

 “Claude struggles to hit 90%, but on the Claude Code codebase it hit like 30-40% pretty easily after working overnight.” 

 “Claude struggles to hit 90%, but on the Claude Code codebase it hit like 30-40% pretty easily after working overnight,” Cherny writes. 

 Cherny did not specify how many bugs Claude reviewed, nor did he share  how the results were measured, or if Anthropic has adopted any of the checks in its current CI pipeline. 

 AI writes, CI enforces 

 Earlier this year, Anthropic launched a multi-agent code review tool for Claude Code that dispatches multiple agents to hunt  for bugs in pull requests before a human reviewer stepped in. 

 Cherny’s approach could decrease the cost of checking for recurring errors… 

 Cherny’s approach could decrease the cost of checking for recurring errors, since a lint rule written by Claude can run against every subsequent pull request through an existing CI pipeline – and without incurring additional inference costs. 

 Engineering teams have been writing custom rules for years to prevent previously reported bugs from resurfacing. Back in 2020, for instance,  engineers at r2c, the company behind the open source static analysis tool Semgrep, found that enabling more detailed logging in SQLAlchemy, exposed sensitive data in application logs. 

 A fix from 2020 

 An r2c engineer wrote a Semgrep rule that flagged database columns with names containing terms such as token, key or secret if they used SQLAlchemy’s standard string type. The warning directed developers to use a custom type that masked sensitive values in logs. 

 The company incorporated the rule into its existing CI pipeline, which ran Semgrep on every merge request via GitHub Actions. 

 Claude was responsible for identifying which past regressions could have been prevented through similar checks and writing the rules to catch them. 

 In Cherny’s case, Claude was responsible for identifying which past regressions could have been prevented through similar checks and writing the rules to catch them. 

 OpenAI goes a step further 

 Engineers at OpenAI  have gone a step further by embedding instructions for coding agents directly into lint error messages. 

 In a February engineering blog post , OpenAI described how a team building an internal application with Codex used custom linters and structural tests to control dependencies between architectural layers, enforce structured logging and standardize naming conventions for schemas and types. 

 The team embedded instructions for correcting violations directly into the linters’ error messages, allowing Codex to address them before submitting a pull request. 

 By codifying those requirements in the repository, the team could enforce the same architectural constraints across coding sessions without having to specify them in each agent’s prompt. 

 Holding up against new code 

 However, Cherny’s estimate is based on bugs Claude already had access to, so it does remain unclear exactly how often the generated checks would catch similar regressions in new code or even how frequently they would flag legitimate changes. 

 The post Claude Code’s creator asked AI to prevent 90% of past bugs. It got to 40% overnight. appeared first on The New Stack .
