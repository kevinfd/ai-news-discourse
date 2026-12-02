---
id: "fc5a1ca58460ee97"
title: "Google tried to wall off its coding agent, Antigravity. Developers had other plans."
url: "https://thenewstack.io/google-antigravity-orchestration-terms"
link: "https://thenewstack.io/google-antigravity-orchestration-terms"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-01T20:58:30Z"
published_date: "2026-12-01"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "Google has revised its Antigravity terms of service after developers pushed back against restrictions on third-party agent orchestration. \n\n Developers can now run Antigravity as a subagent within another harness , although using Gemini directly in their own agent loops still requires separate API access. \n\n Among those who criticized Google’s original policy was Letta CEO Charles Packer , who…"
tags: ["AI Agents", "AI Strategy", "Developer tools"]
orgs: ["Google", "Anthropic"]
topics: ["agents & coding", "products & launches", "policy & regulation"]
content_source: "summary"
word_count: 692
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google tried to wall off its coding agent, Antigravity. Developers had other plans.

The New Stack · Amanda Caswell · 2026-12-01

Google has revised its Antigravity terms of service after developers pushed back against restrictions on third-party agent orchestration. 

 Developers can now run Antigravity as a subagent within another harness , although using Gemini directly in their own agent loops still requires separate API access. 

 Among those who criticized Google’s original policy was Letta CEO Charles Packer , who pointed to the emergence of “meta-harnesses” that coordinate coding agents from multiple providers . 

 What the revised terms allow 

 Google’s previous terms left developers uncertain whether dispatching tasks to its official coding agent from another harness violated the terms, even when they were not circumventing authentication or usage limits. 

 Packer criticized the restrictions on X , shortly after Google’s November 18 launch of Gemini 4 Neon . 

 “Humans are moving further up the stack — explicitly banning A2A is a crazy choice right as the ‘meta-harness’ concept is just taking off.” 

 “Humans are moving further up the stack — explicitly banning A2A is a crazy choice right as the ‘meta-harness’ concept is just taking off,” Packer writes. 

 While Packer refers to A2A, the integrations at issue include the Agent Client Protocol (ACP), and programmatic invocation of Antigravity through its CLI. 

 The New Stack reached out to Packer for his assessment of the revised terms but has not received a response. 

 Google draws the new lines 

 Google Antigravity lead Varun Mohan says the company revised its terms in response to developer feedback. 

 Developers can now invoke Antigravity through ACP or its headless CLI without modifying Google’s runtime. 

 Developers can now invoke Antigravity through ACP or its headless CLI without modifying Google’s runtime. The company still prohibits the use of Antigravity credentials outside its official runtime, inference proxying, and subscription pooling across users. 

 Google’s updated FAQ directs developers running their own Gemini-powered agent loops to obtain API access through Google AI Studio or Gemini Enterprise Agent Platform. Violations can result in the suspension of Antigravity access rather than the developer’s entire Google account, and developers can appeal that decision. 

 Google CEO Sundar Pichai responded to Mohan’s announcement , saying he had met with the Antigravity team to prioritize improvements to account security, internal processes, and customer support. 

 Orchestrating agents across providers 

 In March, Letta co-founder and CTO Sarah Wooders described how she uses Letta Code to orchestrate Claude Code and Codex as subagents. Her primary agent retains knowledge of her preferences, codebase, and previous decisions while delegating individual assignments to agents operating with isolated context. 

 Wooders sends implementation plans to subagents for review without sharing the conversations that produced them. Letta Code can also pick up previous conversations with its subagents if she has follow-up questions. 

 T3 Code integrates Google’s official Antigravity ACP agent alongside Claude, Codex, and other coding agents, and the revision resolved a concrete snag for it. On November 25, T3 Code developer Julius said on X that the team had been asked to remove Antigravity usage-limit reporting because it violated Google’s terms and had asked Google to expose the information through ACP so it could restore the feature. 

 “Huge! T3 Code’s multi-harness capabilities are now blessed in the Antigravity TOS.” 

 After the update, CEO Theo Browne wrote , “Huge! T3 Code’s multi-harness capabilities are now blessed in the Antigravity TOS,” and Google DeepMind’s Patrick Toulme confirmed that its delegate_task functionality should now be permitted. 

 Subscription rules shape the stack 

 Asked on X whether invoking Antigravity from T3 Code with a Google subscription would consume the user’s existing quota or incur separate API charges, Browne responds , “Quota!” 

 Google’s Antigravity plans provide usage quotas based on subscription tier. On Tuesday, Mohan announced a Gemini quota reset for all Antigravity users. Last week, Mohan reported that caching and harness optimizations had increased effective Neon usage under the subscription by nearly 75% over five days. 

 Anthropic has similar rules for Claude Code. Third-party platforms operating under Anthropic’s commercial terms can run the unmodified Claude Code binary and let users authenticate with their own subscriptions but cannot handle those credentials on users’ behalf . 
 The post Google tried to wall off its coding agent, Antigravity. Developers had other plans. appeared first on The New Stack .
