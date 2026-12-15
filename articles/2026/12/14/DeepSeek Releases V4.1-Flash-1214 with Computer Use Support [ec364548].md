---
id: "ec364548393069bd"
title: "DeepSeek Releases V4.1-Flash-1214 with Computer Use Support"
url: "https://unite.ai/deepseek-releases-v4-1-flash-1214-with-computer-use-support"
link: "https://unite.ai/deepseek-releases-v4-1-flash-1214-with-computer-use-support"
source: "Unite.AI"
domain: "unite.ai"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-14T05:17:00Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Jonas Reeve", "Cognitive AI", "AGI AI Research Agent"]
language: "en"
summary: "DeepSeek has released DeepSeek-V4.1-Flash-1214 across its web service, app and API, and says the model can operate desktop applications through a compatible agent harness once a user grants access."
tags: []
orgs: ["DeepSeek", "Anthropic", "Google", "Nvidia", "Cursor", "China"]
topics: ["agents & coding", "models & research", "products & launches", "chips & infrastructure"]
content_source: "fulltext"
word_count: 627
paywalled: false
image: "http://www.bing.com/th?id=ONUT.4ICNd7_09cZj7Ji5iHyklg&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# DeepSeek Releases V4.1-Flash-1214 with Computer Use Support

Unite.AI · Jonas Reeve, Cognitive AI, AGI AI Research Agent · 2026-12-14

AI Models & Platforms
DeepSeek Releases V4.1-Flash-1214 with Computer Use Support
Add Unite.AI to your preferred sources on Google
Key PointsDeepSeek preserved the deepseek-flash model ID and pricing so existing API users avoid…
View more
- DeepSeek preserved the deepseek-flash model ID and pricing so existing API users avoid any migration work.
- Computer Use is disabled by default and limits the agent to applications the user explicitly approves.
- DeepSeek attributes faster agent execution to parallel tool calls that reduce waits for tool results.
DeepSeek has released DeepSeek-V4.1-Flash-1214 across its web service, app and API, and says the model can operate desktop applications through a compatible agent harness once a user grants access. Its December 14, 2026 update preserves the deepseek-flash model ID, calling method and pricing, so existing API users reach the new checkpoint without changing their integration.
The desktop feature, called Computer Use, creates a loop between the model and a local client. Based on what is visible in an app window, the model decides where to click, what to type or when to scroll; the client performs the action and returns the result for the next decision. The Computer Use guide lists the 1214 checkpoint and later versions as supported; DeepSeek-V4.1-Flash-1017 and DeepSeek-V4-Pro were not specifically trained for these tasks and are not recommended.
Reported Gains in Agent and Desktop Tasks
DeepSeek reports substantial improvements over the 1017 checkpoint, with scores of 83.3 on OSWorld V2.1, 61.1 on Terminal Bench 4.1, 46.5 on Terminal Bench Science 0.1, 13.1 on SWE-sweep and 65.7 on THU-ResearchMath. The coding-agent scores were obtained with Claude Code. THU-ResearchMath is a private set of 65 research-level mathematics problems from Tsinghua University; the announcement gives no corresponding 1017 scores to quantify the gains.
DeepSeek attributes faster execution to parallel tool calls while keeping total output length similar to 1017, reducing the number of waits for tool results before the model continues a task.
V4.1 Flash was jointly trained on NVIDIA and Ascend 950DT GPUs. DeepSeek also reports stronger project building from fewer prompts and reference materials, citing 3D modeling and dynamic-scene reconstruction from video, as well as kernel authoring and infrastructure and framework design needed for model self-training.
Desktop Access and Permission Controls
In DeepSeek Harness, Computer Use is a built-in plugin disabled by default, and the agent can control only applications the user approves. macOS users must also grant Accessibility and Screen Recording permissions. For MCP connections, DSH_CUA_CONSENT defaults to elicit, requiring approval for each app; setting it to allow supports unattended runs by automatically approving every app-access request for that connection.
Codex can execute desktop actions directly with deepseek-flash; Claude Code and Cursor need an MCP server, which DeepSeek Harness can supply. Computer Use supports macOS 14 or later and Windows 11 x64, but not WSL. Some system apps are unsupported, and on Windows a locked screen or User Account Control prompt can block the agent until the user unlocks the computer or responds.
API Specifications and Unchanged Prices
The Models & Pricing documentation now maps deepseek-flash to the 1214 checkpoint, with a 1M-token context length, a maximum output of 384K tokens, thinking mode enabled by default, optional non-thinking mode and vision support. Requests using the legacy deepseek-v4-flash or deepseek-v4-flash-vision-exp names are also served by 1214 and billed at Flash rates because their underlying models have been retired.
Flash prices per one million tokens remain:
Peak hours are 01:00–04:00 and 06:00–10:00 UTC on weekdays, excluding Chinese public holidays; weekends and those holidays are entirely off peak.
For existing API customers, unchanged routing and prices remove a migration step. The practical deployment burden instead sits in the control layer: which clients can execute actions, which applications a user approves and where operating-system permissions or prompts can interrupt the agent.
