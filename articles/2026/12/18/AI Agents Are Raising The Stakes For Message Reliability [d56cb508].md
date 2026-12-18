---
id: "d56cb508544fbf88"
title: "AI Agents Are Raising The Stakes For Message Reliability"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/18/ai-agents-are-raising-the-stakes-for-message-reliability"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/18/ai-agents-are-raising-the-stakes-for-message-reliability"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-18T11:00:00Z"
published_date: "2026-12-18"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Manas Chaudhari, Forbes Councils Member"]
language: "en"
summary: "Reliable messaging standards are essential to ensuring AI agents can take action without costly mistakes."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Meta", "Microsoft"]
topics: ["agents & coding"]
content_source: "fulltext"
word_count: 879
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6682b2eb4cfd376ff90984d3/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# AI Agents Are Raising The Stakes For Message Reliability

Forbes · Manas Chaudhari, Forbes Councils Member · 2026-12-18

Manas Chaudhari, Tech Lead for WhatsApp’s messaging infrastructure at Meta, building distributed systems that serve billions of users daily.
For years, my work has centered on making sure billions of messages arrive once, in order and with proof that they did so. The messaging industry spent a generation getting those guarantees right. AI agents are now being built on infrastructure that often skips them, even as companies give agents the authority to spend money, change records and complete transactions on their behalf.
The warning signs are already visible. In a November 2026 Gartner survey of 298 infrastructure and operations leaders, 95% reported at least one agent-related incident in the past 12 months, and only 15% had automatic circuit breakers in place. When software only talks, an unreliable message is an inconvenience. When software acts, it can become an unreliable decision.
Chat forgives what agents cannot.
Messages fail in four ways. They arrive twice, they never arrive, they arrive out of order, or the sender cannot tell whether they arrived at all. In a messaging app, the person on the other end quietly repairs most of these. People ignore duplicates, resend what went missing and reread a thread that landed out of sequence.
An agent has no such instincts. A duplicated message can become a duplicated booking or a second charge. A dropped one becomes work that never happens. A reordered pair can cancel an order before it is placed. The fourth case is the hardest: A request times out after the action may already have taken effect, and the agent must choose between repeating it and abandoning it without knowing which is safe.
The evidence is in.
A September 2026 preprint by a Microsoft researcher tested what agents do when they cannot tell whether an action went through across nine models and more than 25,000 simulated runs. When the confirmation was lost but the agent could check the outcome, leading models repeated the action only 0.5% of the time. When it could not check, they repeated it in up to 74% of runs. Worse, they reported success in 90% of the runs where they had acted twice.
This is the industry’s problem.
Agents increasingly work across company boundaries, calling tools and other agents that someone else operates. The rules for how messages are delivered therefore become a shared standard that both sides must agree on, and the shared standards are still thin.
The Agent2Agent (A2A) protocol specification makes detecting duplicate messages optional and warns that some notifications may arrive more than once. The Model Context Protocol’s July 2026 revision dropped automatic redelivery, so if a connection breaks mid-request, the request is lost and must be sent again as a new one. A tool can signal that it is safe to repeat only through an optional hint that clients are told not to trust unless it comes from a trusted server.
Each protocol leaves the hardest guarantees to implementers. When one company’s agent calls another company’s tool, it is often unclear which side is responsible for making sure each action happens exactly once. Customers rarely separate one vendor’s bug from the category it belongs to, and a handful of public double charges could set back trust in agent products across the market.
The protocols are catching up.
These gaps are not going unnoticed. The standards that agents rely on are evolving to close them. The IETF’s Idempotency-Key draft, in its ninth revision, divides the work cleanly: The client sends a unique key with each request, and the server detects repeats, returning the original result if the first attempt finished or a conflict error if it is still running.
MCP’s Tasks extension gives long-running work a tracking ID that an agent can check after a disconnect, so a timeout no longer has to end in a guess. The July 2026 MCP revision also documents how to carry W3C Trace Context, a standard way to tag each action with the agent that requested it.
A standard only helps once you adopt it.
None of these protections arrive automatically. An optional field that no one sends or a status check that no one calls protects no one. If you are shipping agents that take actions, I can tell you from my experience that most reliability problems are ownership problems in disguise, and adopting these standards means making three commitments explicit in your contracts.
The first is who catches duplicates. The agent labels every request it sends, and the receiving system recognizes a repeat and returns the original result instead of acting twice. The second is a way to check. When a request times out, the agent can ask whether the action happened instead of guessing. The third is a record of who asked, so every action traces back to the agent that took it and the person it acted for. 
Adopting a standard also means not settling for its minimum. Where a standard leaves a guarantee optional, treat it as required in your own contracts and push for it to become required in the standard. As agents move from pilots into payments, operations and customer service, where an unreliable message becomes a mistake made at machine speed, reliability will separate the agents companies experiment with from the agents they trust with their business.
