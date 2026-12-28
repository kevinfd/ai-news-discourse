---
id: "ff3fa31e9add8906"
title: "Events, Not Endpoints: The Architecture Behind AI Coexistence In Banking"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/28/events-not-endpoints-the-architecture-behind-ai-coexistence-in-banking"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/28/events-not-endpoints-the-architecture-behind-ai-coexistence-in-banking"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-28T12:00:00Z"
published_date: "2026-12-28"
collected_at: "2026-12-28T13:04:42Z"
authors: ["Naveen Jayaram, Forbes Councils Member"]
language: "en"
summary: "How does an AI agent act without destabilizing or creating new integration tangles?"
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: []
topics: ["agents & coding", "models & research", "products & launches", "safety & ethics"]
content_source: "fulltext"
word_count: 1021
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6ac5018eb89f912a2efac3f8/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Events, Not Endpoints: The Architecture Behind AI Coexistence In Banking

Forbes · Naveen Jayaram, Forbes Councils Member · 2026-12-28

Naveen Jayaram is a Senior Technology Leader at UniCredit driving global product and technology innovation.
Many bank leaders have decided where AI belongs in their organization, but the harder part is connecting it to the broader infrastructure.
In an earlier article, I proposed that banks can gain more by layering AI on top of existing systems than by attempting multiyear core replacements. That article covered four architectural mandates as part of a coexistence stack: event-driven architecture (EDA), the Model Context Protocol (MCP), human-in-the-loop failsafes and an emergency kill switch.
Once a bank commits to that coexistence stack, a practical question follows: How does an agent know something needs attention, pull the right data and act without destabilizing or creating new integration tangles?
The cleanest answer pairs EDA to handle when work happens with MCP to standardize how AI reaches tools and data.
Why Events Matter More Than Endpoints
APIs are built for request and response. They suit immediate, deterministic lookups, like checking a live balance, and remain essential there.
Trouble starts when agents call the core directly, as this adds maintenance overhead and an unpredictable load on systems sized for steady traffic. Worse, agents only learn something that needs attention by polling repeatedly, wasting compute on empty checks.
EDA flips that dynamic. A system announces a fact—an alert raised or a document received—and any consumer reacts independently. An investigation agent, audit log and analytics pipeline can all listen without changing the source system, which suits AI workloads in three ways:
• Loose Coupling: In an EDA model, a new AI consumer subscribes to a topic, leaving upstream legacy systems untouched.
• Room To Think: Agentic workflows take seconds or minutes. With EDA, nothing holds an open connection while a model reasons. The agent publishes its result once finished.
• Buffering And Replay: The broker absorbs spikes and, with history retained, lets failed consumers catch up or new models test against real past traffic.
EDA isn’t free, as ordering, duplicates and schema governance take deliberate engineering. Still, the rule is clear: Use APIs for answers now and events to announce enterprise change.
How MCP Plugs Into The Event Backbone
When introducing AI agents to a legacy Anti-Money Laundering (AML) rules engine, the engine still triggers the alert while agents gather context and draft summaries before a human opens the file.
Pairing EDA with MCP can make that handoff safe and repeatable, without custom glue code or vendor lock-in. In practice, the flow takes four steps:
1. A legacy system publishes a lightweight event, like an AML alert carrying only an alert ID and customer reference.
2. An agent picks up the event as its trigger.
3. The agent calls MCP servers for context: transaction history, customer profile, prior cases and policies.
4. When ready to act, the MCP server validates the output and publishes a new event—like a drafted case summary—rather than writing to the core.
Two choices can help keep this safe.
Light events keep sensitive data out of message streams, fetching it on demand under strict access controls.
Routing AI actions back through the backbone ensures they pass the same audit trail, policy checks and kill switch as any change.
Events log what happened and when; MCP logs what the agent did, forming the evidence trail that supervisors expect.
Routing Events To Domain-Specific Models
Once work moves as events, routing it to the right specialist in the coexistence stack becomes more straightforward.
AML alerts go to a financial-crime model, messy trade documents to a document-understanding model and complaints to a conduct-aware model, starting with deterministic rules on event type, business line or jurisdiction. Those same streams support continuous improvement without adding production load.
No matter which model is used, however, the same guardrails should apply from the start: Mask personal data before event data is used to train or evaluate any model, backed by a documented legal basis, privacy review and model-risk validation.
Bringing API-Only Legacy Systems Along
Core platforms and older vendor applications rarely emit events, so events need to be built around them:
• Native Messaging: Tap the message queues many mainframes already use.
• Change Data Capture: Publish changes from the database transaction log, with DBA sign-off.
• Polling Adapters: Where contracts block database access, poll the API (ideally a read replica) and publish changes.
• Gateway Events: Emit an event when a transaction succeeds, not when first requested.
A translation layer turns raw table changes and legacy codes into clean business events, stopping quirks from leaking downstream.
MCP covers the other direction. Thin MCP servers wrap those same legacy APIs, translating modern tool calls into older protocols and cryptic error codes into messages agents can reason about. Keep them read-only by default, rate-limited to protect the core and place writes behind human approval. 
A Kill Switch With Deterministic Rollback
The final mandate from my earlier article is a reliable kill switch. Since agents never write directly to a system of record, stopping AI means halting the event flow, not shutting down servers. That happens in three stages:
• Cutting Off New Work: A control flag at the event gateway is checked before any agent runs. Tripping it halts AI traffic, for one domain or across the bank, and reroutes events to manual queues. Business continues manually.
• Handling Work In Flight: Agent outputs stay as draft events until approved. Uncommitted drafts are discarded, and triggering events replay from the last offset to human teams, with idempotency keys preventing duplicates.
• Reversing Committed Actions: Every committed change carries a correlation ID linking it to its trigger, paired with a compensating event. Irreversible actions, like a customer letter or settled payment, stay behind human approval.
Putting It Together
APIs answer questions. Events tell the enterprise something has changed. MCP gives AI a governed way to act on that change.
Banks combining all three bring intelligence to legacy systems without disturbing the deterministic logic keeping them safe. The core stays reliable, agents stay accountable and every decision becomes a chance to improve.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
