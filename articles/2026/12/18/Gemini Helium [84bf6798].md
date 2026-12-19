---
id: "84bf6798836c418d"
title: "Gemini Helium"
url: "https://docs.cloud.google.com/gemini/platform/models/gemini/helium"
link: "https://docs.cloud.google.com/gemini/platform/models/gemini/helium"
source: "Google Cloud Documentation"
domain: "docs.cloud.google.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-18T16:24:46Z"
published_date: "2026-12-18"
collected_at: "2026-12-19T13:03:05Z"
authors: ["elsewhen"]
language: "en"
summary: "Gemini Helium\nStay organized with collections\nSave and categorize content based on your preferences.\nGemini Helium (gemini-helium) is a Gemini\nmodel combining best-in-class intelligence with speed and efficiency for\nhigh-volume coding, document analysis, mixed-length video processing, and\nparallel subagent workflows. At the default thinking level, it matches\nGemini Hydrogen's top intelligence…"
tags: []
orgs: ["Google", "Microsoft"]
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 251
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50953462"
score: 90
comments: 22
community: "Hacker News"
---

# Gemini Helium

Google Cloud Documentation · elsewhen · 2026-12-18

Gemini Helium
Stay organized with collections
Save and categorize content based on your preferences.
Gemini Helium (gemini-helium) is a Gemini
model combining best-in-class intelligence with speed and efficiency for
high-volume coding, document analysis, mixed-length video processing, and
parallel subagent workflows. At the default thinking level, it matches
Gemini Hydrogen's top intelligence score while using over 40% fewer
output tokens. For long or complex tasks, you can run it as a worker subagent
under Gemini Neon or Gemini Carbon.
Five thinking levels: Choose from thinking levels
MINIMAL (for low-latency, high-volume calls), LOW, MEDIUM, HIGH
(default), and XHIGH. Setting thinking_budget returns an HTTP 400
(INVALID_ARGUMENT) error.
AUTO video processing by default: Process short clips in single-pass
STATIC mode and long videos using multi-turn AGENTIC sampling on
GenerateContent and the
Interactions API, or override
individual video parts with STATIC or AGENTIC.
Unified token limit and long decodes: Use a combined 1,048,576-token
window for input, thinking, and output tokens. Extend output beyond the
65,536-token single-segment limit up to 1,048,576 tokens minus input tokens
using
long decodes.
Office and OpenDocument file inputs: Pass Microsoft Office (.docx,
.dotx, .doc, .pptx, .ppt, .xlsx, .xls) and OpenDocument
(.odt, .odp, .ods) files inline, from Cloud Storage URIs
(gs://), or inside multimodal FunctionResponse parts.
Implicit context caching: Receive an automatic 95% read discount on
shared prompt prefixes of 4,096 tokens or more, with durable caching
enabled by default. Explicit context caching
isn't supported.
[[["Easy to understand","easyToUnderstand","thumb-up"],["Solved my problem","solvedMyProblem","thumb-up"],["Other","otherUp","thumb-up"]],[["Hard to understand","hardToUnderstand","thumb-down"],["Incorrect information or sample code","incorrectInformationOrSampleCode","thumb-down"],["Missing the information/samples I need","missingTheInformationSamplesINeed","thumb-down"],["Other","otherDown","thumb-down"]],["Last updated 2026-12-18 UTC."],[],[]]
