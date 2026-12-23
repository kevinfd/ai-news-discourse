---
id: "817f3317d116ac41"
title: "Claude Opus 5.6 requires data retention by default"
url: "https://claude.com/changelog/claude-opus-5-6-data-retention"
link: "https://claude.com/changelog/claude-opus-5-6-data-retention"
source: "Anthropic"
domain: "claude.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-22T17:21:32Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["borisjabes"]
language: "en"
summary: "There are no changes to data retention for Claude Free, Pro, Max, or Ultra plans, including on Claude Code. Learn more.\nOpus 5.6 is available with Zero Data Retention (ZDR) for enterprise customers on the Claude Platform or through cloud platforms that have a relationship with Anthropic or our partners.\nData retention is important for safety because it allows us to identify and interrupt…"
tags: []
orgs: ["Anthropic"]
topics: ["chips & infrastructure"]
content_source: "fulltext"
word_count: 245
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51009951"
score: 653
comments: 275
community: "Hacker News"
---

# Claude Opus 5.6 requires data retention by default

Anthropic · borisjabes · 2026-12-22

There are no changes to data retention for Claude Free, Pro, Max, or Ultra plans, including on Claude Code. Learn more.
Opus 5.6 is available with Zero Data Retention (ZDR) for enterprise customers on the Claude Platform or through cloud platforms that have a relationship with Anthropic or our partners.
Data retention is important for safety because it allows us to identify and interrupt sophisticated attacks that are often spread across multiple sessions. (In such cases, each request might look harmless on its own.) We don't train Claude on commercial customers' data without their explicit permission, but we understand many customers have additional legal, contractual, or internal requirements that restrict outside vendors like Anthropic from storing their data. To make sure we can continue to combat abuse while honoring those requirements, we developed Enterprise Frontier Safeguards (EFS). With EFS, customers encrypt and store their own data, and our automated systems monitor it for abuse. Neither Anthropic personnel nor your cloud provider's personnel can access your inputs and outputs. We recommend that customers begin the process to implement EFS, though it is not required for Opus 5.6.
For self-serve Claude Platform customers, Opus 5.6 is available with data retention. Data is stored for 30 days by Anthropic or your cloud provider. It is then deleted, except in limited cases. Companies that do not currently have an account team can apply for ZDR through our Verification Portal.
Updated December 22: clarified who this affects and expanded details.
