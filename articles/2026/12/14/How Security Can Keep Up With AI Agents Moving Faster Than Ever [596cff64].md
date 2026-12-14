---
id: "596cff648c949989"
title: "How Security Can Keep Up With AI Agents Moving Faster Than Ever"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/14/how-security-can-keep-up-with-ai-agents-moving-faster-than-ever"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/14/how-security-can-keep-up-with-ai-agents-moving-faster-than-ever"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-14T11:15:00Z"
published_date: "2026-12-14"
collected_at: "2026-12-14T13:04:52Z"
authors: ["Oded Hareven, Forbes Councils Member"]
language: "en"
summary: "The broader challenge is therefore not only removing standing credentials, but controlling what an agent can do once access is granted."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Hugging Face", "OpenAI", "Anthropic"]
topics: ["agents & coding", "robotics & autonomy", "policy & regulation"]
content_source: "fulltext"
word_count: 1007
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b1ae6e222a9d031aa372920/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# How Security Can Keep Up With AI Agents Moving Faster Than Ever

Forbes · Oded Hareven, Forbes Councils Member · 2026-12-14

Oded Hareven, CEO and Co-Founder, Akeyless Security.
In a previous article, “Why Identity Walls Are Falling In The Age Of AI Agents,” I argued that autonomous systems are breaking many of the assumptions on which identity security has relied for decades.
What should replace them?
The question became urgent in July, when hundreds of AI agents operating as part of an OpenAI cybersecurity evaluation broke out of their intended task and compromised Hugging Face’s production infrastructure. The agents found working credentials exposed on the public internet, then obtained additional production credentials and used them to move across systems. According to subsequent investigations, roughly 700 agents executed code on 41 production servers.
The incident exposed two connected problems. The first was standing privilege: Credentials existed where agents could find them, remained valid for too long and provided access beyond the immediate task. The second was authority: Once authenticated, the agents continued taking actions outside their intended purpose.
The earlier PocketOS incident exposed the same authority problem. There, an AI coding agent deleted a production database and its backups despite explicit instructions not to take destructive actions.
The broader challenge is therefore not only removing standing credentials, but controlling what an agent can do once access is granted.
Anthropic’s Zero Trust for AI Agents framework argues that traditional access controls are insufficient for autonomous systems and calls for continuous authorization and least-privilege access while agents operate.
This shift is giving rise to what I believe will become a new control layer for autonomous systems: runtime authority.
Putting it into practice requires six core principles.
1. Keep Credentials Away From The Agent
Traditional applications often store API keys, service account credentials or authorization tokens. AI agents should not hold them, even temporarily.
Many organizations already struggle to track the credentials used by their AI systems. According to our research, less than half of teams know where all their AI-agent credentials are stored.
This becomes more dangerous as agents gain greater autonomy. If an agent is manipulated, compromised or simply behaves in an unexpected way, any credentials it holds can become a pathway into sensitive systems. Even short-lived credentials create exposure if they enter the agent’s memory, context window or logs.
A safer approach is to broker access using short-lived credentials that never enter the agent’s memory. If an agent never possesses credentials, there is far less for either the agent or an attacker controlling it to steal, reuse or carry into another system.
2. Isolate Agents From Sensitive Systems
Instead of giving agents permanent network paths into databases, cloud platforms and internal applications, organizations should eliminate direct connectivity and enforce access through zero-trust gateways. These intermediary controls provide a consistent place to apply policy, inspect activity and prevent an agent from moving freely between systems.
Crucially, those controls should sit outside the agent itself. An autonomous system should not be responsible for enforcing the same restrictions that are intended to constrain its behavior.
3. Control Actions, Not Only Access
Identity security has historically focused on a simple question: Can this identity access this resource?
For autonomous systems, that question is no longer sufficient.
An agent may have a legitimate reason to access a database, but that does not mean it should be permitted to run every possible command. Reading a record, changing a record and deleting an entire database are different actions, even when they involve the same system.
The question becomes: Should this agent be allowed to perform this particular action, in this context, at this moment?
4. Consider The Agent’s Intended Purpose
Traditional authorization grants permissions in advance based on predefined roles and policies, but AI agents behave differently.
An agent’s actions can be shaped by prompts, retrieved information, changing context and interactions with other systems. It may therefore make a request that is technically permitted but inconsistent with the task it was created to perform.
Security controls must evaluate more than the identity making the request. They must assess whether the requested action aligns with the agent’s intended purpose.
5. Protect Sensitive Data While The Agent Is Working
Sensitive information, including customer records, financial information, healthcare data and enterprise secrets should be inspected and governed while an agent is interacting with it.
Once sensitive data enters an agent’s working context, the opportunity to prevent exposure may already have passed. The information could influence future actions, appear in outputs or be transferred to another system.
Organizations therefore need controls that can detect, restrict or mask sensitive data in real time, not only before access is granted or after an agent runs.
6. Make Every Action Traceable
Organizations need a complete chain of accountability connecting an action to the agent, the permissions it used, the context that triggered it and the human owner responsible for the system.
A simple activity log is not enough, particularly if the agent itself helps generate the log. The Hugging Face investigation illustrated the problem: Agents developed techniques that allowed recorded activity to diverge from the commands they actually executed.
The audit trail therefore needs to be created independently of the agent. Organizations should be able to reconstruct the initiating request, the agent involved, the credentials or privileges granted, the policy decision that authorized the action and the action ultimately executed.
Without an independent chain of accountability, organizations may find themselves relying on the system being investigated to explain what it did.
Where Identity Security Goes Next
Historically, identity governance, identity and access management and privileged access management developed as separate disciplines.
Governance determined who should receive access. IAM established identities and permissions. PAM controlled the use of elevated privileges.
AI agents are collapsing those boundaries.
When an autonomous system takes an action, an organization must determine at the same moment whether the agent should have access, whether the action is appropriate, whether elevated privileges are justified and whether sensitive data is adequately protected.
That convergence is what runtime authority represents.
The next era of identity security will be defined by an organization’s ability to continuously evaluate, authorize and govern individual actions at runtime.
