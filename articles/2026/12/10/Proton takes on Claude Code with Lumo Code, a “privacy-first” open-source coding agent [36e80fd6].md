---
id: "36e80fd692010bb2"
title: "Proton takes on Claude Code with Lumo Code, a “privacy-first” open-source coding agent"
url: "https://thenewstack.io/proton-lumo-code-privacy"
link: "https://thenewstack.io/proton-lumo-code-privacy"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-10T11:00:00Z"
published_date: "2026-12-10"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Paul Sawers"]
language: "en"
summary: "If there’s one thing the software development realm doesn’t lack, it’s AI coding agents. From Anthropic’s Claude Code and OpenAI’s Codex to open-source alternatives such as OpenCode , Cline , and Kilo Code , developers are spoiled for choice when it comes to delegating coding tasks to AI. \n\n But that hasn’t deterred Proton , the Swiss company behind myriad privacy-focused services spanning…"
tags: ["AI", "AI Agents", "Developer tools", "Open Source"]
orgs: ["Anthropic", "OpenAI", "Google", "EU", "China"]
topics: ["agents & coding", "models & research", "products & launches", "chips & infrastructure"]
content_source: "summary"
word_count: 1543
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Proton takes on Claude Code with Lumo Code, a “privacy-first” open-source coding agent

The New Stack · Paul Sawers · 2026-12-10

If there’s one thing the software development realm doesn’t lack, it’s AI coding agents. From Anthropic’s Claude Code and OpenAI’s Codex to open-source alternatives such as OpenCode , Cline , and Kilo Code , developers are spoiled for choice when it comes to delegating coding tasks to AI. 

 But that hasn’t deterred Proton , the Swiss company behind myriad privacy-focused services spanning email, VPNs, cloud storage and document editing, from entering the fray. 

 Today, Proton formally launches Lumo Code , an open-source coding agent designed to help developers build software with AI while protecting their proprietary code and intellectual property. Alongside this, the company is launching an API that enables developers to integrate its broader AI service into their own applications. 

 Lumo Code builds on Lumo , a “privacy-first” AI assistant that Proton launched in July 2025 , and more recently brought to the desktop with dedicated apps for Windows, macOS and Linux. 

 A privacy play 

 Founded out of Geneva back in 2014, Proton has spent much of the intervening decade assembling a suite of privacy-focused alternatives to Big Tech’s products, many of which compete directly with Google’s. Starting with its encrypted email service Proton Mail , the company has expanded its portfolio to include Proton Calendar , Proton Drive , Proton VPN , and Proton Pass , among other services. Its business model revolves around a combination of free and paid tiers, with subscriptions available for individual products or the broader suite. 

 Two years ago, Proton transitioned to a nonprofit foundation structure , with the newly established Proton Foundation becoming the principal shareholder in Proton AG. 

 Arguably the biggest departure from its traditional productivity software suite came last year with Lumo, a general-purpose AI assistant akin to ChatGPT or Google’s Gemini, capable of answering questions, summarizing documents, conducting research, and generating content. Its main selling point is that, according to Proton, the company neither logs users’ conversations nor uses their data to train AI models. 

 Proton’s Lumo assistant on desktop 

 In many ways, Lumo Code is a natural extension of that proposition. By default, the coding agent uses Proton’s Lumo 2.0 Max model , with inference taking place on the company’s own infrastructure in Switzerland and the EU. 

 “A very strong model for agentic coding.” 

 Eamonn Maguire , director of engineering, AI and ML at Proton, confirms that Lumo Max is built on GLM-5.3 , the open-weight model from Chinese AI company Zhipu AI ( Z.ai ) — a “very strong model for agentic coding,” he tells The New Stack . 

 As The New Stack reported back in August , GLM-5.3 uses the same base model as its predecessor, GLM-5.2, with significant gains in coding performance attributed entirely to more extensive post-training on complex software engineering tasks. 

 Asked what modifications Proton has made to the underlying model, Maguire points to improvements in inference speed. 

 “Minor optimisations have been made to make the model faster,” Maguire says. 

 Available for Windows, macOS and Linux, Lumo Code is a terminal-based coding agent that can investigate bugs, implement features, update dependencies and run tests. Developers can determine how much autonomy the agent has, ranging from a read-only planning mode to one that allows it to make edits without seeking approval for each action. A built-in code review interface lets developers inspect changes on a file-by-file basis, comment on individual lines and request revisions. 

 Building an interactive map with Lumo Code 

 Much of this will be familiar to anyone who has used an AI coding agent before, though Proton’s pitch centers on what happens to the data generated during a development session. This can encompass everything from proprietary source code and unreleased product features to API keys and customer information. 

 “Everything on the servers is ephemeral.” 

 When using Proton’s own models, requests are encrypted on the developer’s machine and decrypted immediately before inference on Proton’s GPU servers. Maguire says the company imposes strict controls on who can access those servers, with encryption extending to data stored in RAM. Proton also says it maintains no inference logs and doesn’t use customer data for model training, as detailed in its Lumo security model . 

 “Everything on the servers is ephemeral,” Maguire says. 

 There is, however, a window during inference when user data exists in plaintext on Proton’s servers. Asked whether Proton personnel could technically access that data during processing, and whether the company uses confidential computing technologies to prevent this, Maguire points to the company’s server access controls and data disposal practices. 

 “Lumo decrypts requests on Proton-controlled servers for the time it takes to generate a response,” Maguire says. “We have strict guardrails in place while the servers are serving traffic that monitor the environment for unauthorized access. Once the response is generated, the server discards the plaintext request.” 

 Developers who choose to synchronize their coding sessions across devices through their Proton account also benefit from zero-access encryption, meaning Proton itself cannot read the stored sessions. 

 Beyond Proton’s models 

 Lumo Code, which Proton is releasing under the GPLv3 open-source license, also supports models from third-party providers such as Anthropic and OpenAI, as well as locally hosted models through Ollama and LM Studio. In the latter scenario, Maguire confirms that developers can run the coding agent entirely offline, without communicating with Proton’s servers at all. 

 While requests sent to external model providers are subject to their respective data policies, Proton has developed an optional “privacy mode” that masks potentially sensitive information before it leaves the developer’s machine. This works by substituting email addresses, phone numbers, credit card numbers, API keys and other user-defined terms with placeholders, before restoring the original information in the model’s response. 

 Masking sensitive information in Lumo Code 

 Lumo Code also supports the Model Context Protocol (MCP), allowing developers to connect the agent to external services such as GitHub, Jira, Slack and Sentry. 

 A developer could, for instance, ask Lumo Code to investigate a Jira ticket concerning failed uploads of files larger than 5 MB. The agent can retrieve the ticket through Atlassian’s MCP server, trace the problem through the codebase, and identify a rounding error in the TypeScript code responsible for splitting files into chunks. 

 Investigating a bug report from Jira 

 Another notable feature is what Proton calls Hunting, which extends the coding agent’s remit to proactively identifying problems such as application errors, failed CI runs, and customer support tickets. It can group related reports, investigate their underlying causes and notify developers of its findings through Slack, email, or desktop notifications. 

 When configured to do so, Hunting can also prepare fixes in a separate checkout, run tests and open draft merge requests on GitLab for human review. Hunting is included in the GPLv3 release and runs on infrastructure of the developer’s choosing. 

 Hunting for bugs 

 Access and pricing 

 Lumo Code itself is free to use, with developers able to bring their own API key from a supported provider or connect to a locally hosted model. Maguire also confirms that developers can use Lumo Code without creating a Proton account, albeit with some usage limitations. 

 Alongside Lumo Code, Proton is launching an OpenAI-compatible API, meaning developers can integrate Lumo into existing applications by changing the base URL, API key, and model name. The API supports streaming, multi-turn conversations, image inputs, and tool calling, with a dedicated dashboard for managing API keys and monitoring token usage. 

 As part of today’s launch, Proton is overhauling Lumo’s consumer subscriptions. Alongside its free tier, the company is introducing three paid plans: Basic, Plus, and Ultra, starting at $9.99, $19.99, and $39.99 per month, respectively. Existing Lumo Plus subscribers will retain their current pricing. 

 Lumo subscription plans 

 The Lumo API is available through Ultra, which includes $50 in monthly API credits, as well as Proton Visionary, Lumo Professional, and Proton Workspace Premium subscriptions. Subscribers can purchase additional credits starting at $20, with Lumo Code requests made using a Lumo API key drawing from the same credit balance. 

 API usage is charged per million tokens, with different rates for Lumo Lite and Lumo Max across input, cached input, and output tokens. 

 Lumo API pricing per million tokens 

 Included credits expire at the end of each monthly billing cycle, while purchased credits are valid for 12 months. As with Lumo’s other services, Proton says data submitted through the API is never used to train AI models. 

 “Privacy is what separates us.” 

 For all the functionality Proton has packed into Lumo Code, there’s no escaping the fact that it’s playing catch-up in a market where established players such as Claude Code and Codex are already deeply integrated into developers’ everyday tools. While Maguire says Proton has benchmarked Lumo Code against Claude Code to ensure comparable performance, the company hasn’t disclosed the results. 

 “We’ll share more detailed results in due course,” Maguire says. 

 However, Maguire says the company sees its approach to handling sensitive information as its chief competitive advantage in what is an increasingly crowded coding agent market. 

 “First and foremost, privacy is what separates us,” Maguire says. “There are plenty of capable open-source coding agents out there, but we are the only ones building privacy into the core, not as a bolt-on.” 
 The post Proton takes on Claude Code with Lumo Code, a “privacy-first” open-source coding agent appeared first on The New Stack .
