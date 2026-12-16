---
id: "8d45b61b0d27f50c"
title: "Alibaba Open-Sources OpenGuardrail, an Evidence Gate for AI Agents"
url: "https://marktechpost.com/2026/12/15/alibaba-openguardrail-ai-agent-guardrails"
link: "https://marktechpost.com/2026/12/15/alibaba-openguardrail-ai-agent-guardrails"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-16T01:13:58Z"
published_date: "2026-12-16"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Michal Sutter"]
language: "en"
summary: "Alibaba has open-sourced OpenGuardrail , a self-hosted service that gates risky AI agent actions. Alibaba OpenGuardrail is an Apache 2.0 tool that turns submitted evidence into an ALLOW or DENY decision. Execution tools check that decision before they delete files, change databases or continue a rollout. Alibaba team states that it uses the tool internally to review the first batch of production…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "For Devs", "New Releases", "Staff", "Tech News", "Technology"]
orgs: ["Alibaba", "Amazon", "Anthropic", "Microsoft", "Nvidia", "Hugging Face", "Cursor"]
topics: ["agents & coding", "models & research", "policy & regulation", "products & launches"]
content_source: "summary"
word_count: 857
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Alibaba Open-Sources OpenGuardrail, an Evidence Gate for AI Agents

MarkTechPost · Michal Sutter · 2026-12-16

Alibaba has open-sourced OpenGuardrail , a self-hosted service that gates risky AI agent actions. Alibaba OpenGuardrail is an Apache 2.0 tool that turns submitted evidence into an ALLOW or DENY decision. Execution tools check that decision before they delete files, change databases or continue a rollout. Alibaba team states that it uses the tool internally to review the first batch of production rollouts. The public code is a development preview. 

 TL;DR 

 Size: It is a Go service, CLI and console. Each Spec holds 1 to 20 checks . 

 Runs on: Linux or macOS, amd64 or arm64 , with SQLite or PostgreSQL. No GPU requirement is documented. 

 Performance: Not disclosed. No latency or accuracy benchmark is published. 

 Best result: Only 1 of 3 verdicts (PASS) produces ALLOW. 

 Worst result: 1 service instance per database , and no check that evidence is true. 

 Best thing: Decisions bind to exact arguments, frozen policy and an expiry time. 

 Worst thing: It is an alpha preview without production support. 

 What is Alibaba OpenGuardrail? 

 OpenGuardrail is a policy, evidence and decision service for agents that operate real systems. It targets destructive MCP tool calls, database mutations and production rollouts . It does not filter prompts or model outputs. 

 How does OpenGuardrail work? 

 Each evaluation follows 4 steps : 

 Define the checks : A team publishes a YAML GuardrailSpec with pass, block and unknown criteria. 

 Create a Run : The server freezes the policy revision and the exact operation context. 

 Submit evidence : An agent or CI job submits a verdict and evidence for every check. 

 Enforce the decision : The execution tool verifies the Run, expiry and evidence, then applies its own permissions. 

 The logic fails closed. PASS maps to ALLOW, while BLOCKED and UNKNOWN map to DENY . An unfinished Run expires as UNKNOWN / DENY. 

 The bundled demo shows why that matters. Error rates look normal, and no alerts are active. However, logs reveal a failed write, and order-42 is paid but still pending . The agent reports BLOCKED, and OpenGuardrail records DENY. The demo uses synthetic data. 

 How does OpenGuardrail guard MCP tool calls? 

 The MCP proxy wraps a local stdio MCP server for clients such as Cursor, Claude Code and Cline. Ordinary calls pass through without contacting OpenGuardrail. Matching calls need an unexpired ALLOW bound to the exact tool and arguments. Changing any argument requires a new assessment. 

 A conservative SQL recognizer lets simple reads through. Writes, multiple statements and unknown function calls go to the gate. The example database Spec keeps a decision valid for 300 seconds. The default is 3,600 seconds. 

 One setting deserves attention. Unmatched tools pass through by default , so stricter teams should set defaultAction: deny . 

 How does OpenGuardrail compare with alternatives? 

 The main difference is the input. OpenGuardrail decides from submitted evidence, while its closest alternatives evaluate each call against a policy. 

 Feature Alibaba OpenGuardrail Microsoft Agent Governance Toolkit Amazon Bedrock AgentCore Policy NVIDIA NeMo Guardrails Status v0.1.0-alpha.1, development preview v5.0.0 Generally available since March 3, 2026 0.25.0, November 18, 2026 License Apache 2.0 MIT Managed AWS service Apache 2.0 Decision basis Check verdicts plus submitted evidence YAML, OPA or Cedar policy Cedar or Dogwood policy Local rules plus model-backed checks Outcomes ALLOW, DENY Allow, deny, require approval Allow, deny Block or modify content If no rule matches Pass through (configurable) Set by default_action Deny Not disclosed Where it runs Self-hosted Go service In the agent’s process AgentCore Gateway Python library or server Policy latency Not disclosed Under 0.1 ms (self-reported) Not disclosed Not disclosed Price Free, open source Free, open source $0.000025 per authorization request Free, open source 

 “Not disclosed” means the figure was not found in the official pages linked here, checked December 15, 2026. 

 How do you deploy OpenGuardrail? 

 Native binaries cover Linux and macOS on amd64 and arm64. They need no Go, Node.js or Python. The fastest model-free trial is the file cleanup demo, which needs Python 3.9+ and Go from source: 

 Copy Code Copied Use a different Browser git clone https://github.com/alibaba/open-guardrail.git
cd open-guardrail
python3 examples/cleanup-demo/demo.py 

 The MCP plugin is not in a tagged release yet . The project site installs it from main . A GitHub Actions gate with 3 release checks is also available. Jenkins and Argo Rollouts examples are synthetic. 

 Key Takeaways 

 OpenGuardrail gates agent actions, not model text. 

 Only PASS unlocks an action; BLOCKED and UNKNOWN both deny. 

 MCP approvals bind to exact arguments and expire. 

 The server does not verify that evidence is true. 

 No benchmarks yet, and 1 instance per database. 

 Check out the GitHub repo , documentation and project page . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Alibaba Open-Sources OpenGuardrail, an Evidence Gate for AI Agents appeared first on MarkTechPost .
