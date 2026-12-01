---
id: "ee4e4a501898b33f"
title: "Meet Claude-BugHunter: An Open-Source Bug Bounty Skill Bundle for Claude Code"
url: "https://marktechpost.com/2026/11/30/elementalsoul-claude-bughunter-bug-bounty-skills-claude-code"
link: "https://marktechpost.com/2026/11/30/elementalsoul-claude-bughunter-bug-bounty-skills-claude-code"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-01T06:15:49Z"
published_date: "2026-12-01"
collected_at: "2026-12-01T13:06:57Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "An Indian cyber security engineer Sachin Sharma (ElementalSoul) has open-sourced Claude-BugHunter , a Claude Code skill bundle for bug bounty and external red-team work. The Claude-BugHunter Claude Code skill bundle ships 85 skills and 16 slash commands at version 2.1.0. Its core hunt-* skills are distilled from 681 disclosed-report patterns across 24 vulnerability classes. It replaces one giant…"
tags: ["Agentic AI", "AI Agents", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "For Devs", "Guardrail", "Harness", "New Releases", "Open Source", "Security"]
orgs: ["Anthropic", "Google", "Hugging Face"]
topics: ["agents & coding", "models & research", "products & launches"]
content_source: "summary"
word_count: 877
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Meet Claude-BugHunter: An Open-Source Bug Bounty Skill Bundle for Claude Code

MarkTechPost · Asif Razzaq · 2026-12-01

An Indian cyber security engineer Sachin Sharma (ElementalSoul) has open-sourced Claude-BugHunter , a Claude Code skill bundle for bug bounty and external red-team work. The Claude-BugHunter Claude Code skill bundle ships 85 skills and 16 slash commands at version 2.1.0. Its core hunt-* skills are distilled from 681 disclosed-report patterns across 24 vulnerability classes. It replaces one giant ‘security prompt’ with topic-triggered skills, scope checks and a validation gate. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 85 skills, 16 slash commands, 58 hunt-* skills, 681 report patterns (433 individually cited reports). 

 Runs on: Any laptop running Claude Code, OpenCode, Codex CLI, Hermes Agent or Google AntiGravity. The cbh CLI needs Python 3.9+. Burp Suite and Docker are optional. 

 Performance: Only 1 small public eval so far (3 OWASP Juice Shop challenges, Claude Opus 4.8). 

 Best: 3/3 challenges solved (100%) with skills on. 

 What is Claude-BugHunter? 

 Claude-BugHunter is an Agent Skills bundle that makes a coding agent follow a bug hunter’s workflow. Skills load automatically by topic. You describe the target in plain English and the relevant skill activates. 

 The GitHub repo stacks 4 layers : 

 Think: bb-methodology and redteam-mindset set the workflow and operator discipline. 

 Hunt webapps: 58 hunt-* skills with detection patterns, payloads, bypass tables and chain templates. 

 Hit the perimeter: enterprise chains for M365/Entra, Okta, vCenter, SharePoint, SSL-VPN appliances and cloud IAM. 

 Ship it: triage, reporting and evidence hygiene, including PII redaction. 

 How does the 6-phase workflow work? 

 The architecture doc maps skills to 6 phases: Scope, Recon, Hunt, Validate, Capture and Report. The workflow is non-linear, so you can enter mid-engagement. 

 Before submission, triage-validation runs a 7-Question Gate . Q1 asks whether an attacker can use the bug right now, step by step. One wrong answer kills the finding. The gate also checks scope and known-invalid bug classes. 

 A deterministic engine/ handles orchestration. Its scope checks run in code, not model judgment, and fail closed on ambiguity. The cbh CLI runs recon, classify, triage and report steps outside Claude Code. That suits CI and scheduled runs. 

 Integrations include a Burp Suite MCP server and a HackerOne MCP for duplicate search and program scope. HackerOne credentials are optional. 

 What is inside the skill catalog? 

 Category Skills Examples Hunt (web app vuln classes) 58 XSS, SQLi, SSRF, IDOR, SSTI, XXE, CORS Enterprise platform 10 M365/Entra, Okta, vCenter, enterprise VPN Reporting and validation 7 triage-validation, evidence-hygiene, report-writing Recon and OSINT 5 web2-recon, offensive-osint, recon-scope-triage Methodology and mindset 5 bb-methodology, bug-bounty, redteam-mindset 

 The newest addition, regression-hunting , diffs a fresh recon manifest against the last snapshot. Per the changelog , it flags new assets, tech drift and status-code flips like 403 to 200. 

 &&&

 How well does it perform? 

 The repo ships a skills-on versus skills-off eval baseline . The model was held constant at Claude Opus 4.8. The target was OWASP Juice Shop, with 3 challenges. 

 Condition Solved Median turns Median cost Skills off 3/3 2 $0.178 Skills on 3/3 3 $0.254 

 The developer call this a ceiling effect. Juice Shop is memorized, so the skills added overhead rather than value. A harder PortSwigger Academy tier exists in the harness, with 9 standard and 6 hard labs configured. Its results are not yet published. 

 How does it compare? 

 Metrics Claude-BugHunter claude-bug-bounty Trail of Bits Skills SecSkills Focus Bug bounty, external red team Bug bounty, recon to report Code audit, smart contracts, verification Offense, defense (DFIR, SOC) Size 85 skills, 16 commands 33 commands, 9 agents 43 plugins listed Not disclosed Validation gate 7-Question Gate 7-Question Gate Not disclosed Not disclosed Harnesses Claude Code, OpenCode, Codex CLI, Hermes, AntiGravity Claude Code, Codex, OpenCode, AntiGravity, CLI Claude Code, Codex Claude Code License MIT code, CC BY 4.0 content MIT CC BY-SA 4.0 MIT 

 Claude-BugHunter vendors 8 skills from claude-bug-bounty, so the 2 share the 7-Question Gate. 

 How do you install it? 

 The recommended path is the Claude Code plugin marketplace: 

 Copy Code Copied Use a different Browser /plugin marketplace add elementalsouls/Claude-BugHunter
/plugin install claude-bughunter@elementalsouls 

 A copy install ( bash scripts/install.sh or pwsh ./scripts/install.ps1 ) also adds the hunt engagement scaffolder. The --all flag copies skills into every detected harness. Slash commands and the /hunt engine stay Claude Code only. Code is MIT, while skill content is CC BY 4.0 . 

 Key Takeaways 

 85 skills and 16 commands bring bug bounty methodology to Claude Code. 

 58 hunt skills come from 681 disclosed HackerOne report patterns. 

 Scope checks run in deterministic code and fail closed. 

 The only eval shows 3/3 solves either way, with higher cost on. 

 External surface only, and for authorized targets only. 

 Check out the GitHub repo , docs site , architecture and eval baseline . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Meet Claude-BugHunter: An Open-Source Bug Bounty Skill Bundle for Claude Code appeared first on MarkTechPost .
