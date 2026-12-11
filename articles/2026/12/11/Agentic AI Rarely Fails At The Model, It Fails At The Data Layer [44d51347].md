---
id: "44d513473fb1db95"
title: "Agentic AI Rarely Fails At The Model, It Fails At The Data Layer"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/11/agentic-ai-rarely-fails-at-the-model-it-fails-at-the-data-layer"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/11/agentic-ai-rarely-fails-at-the-model-it-fails-at-the-data-layer"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-11T11:00:00Z"
published_date: "2026-12-11"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Devendra Rajput, Forbes Councils Member"]
language: "en"
summary: "If you can't answer that in one query, the agent isn't ready for production."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Oracle"]
topics: ["agents & coding", "models & research", "robotics & autonomy"]
content_source: "fulltext"
word_count: 1007
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6a187db495be28af1d5307b6/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Agentic AI Rarely Fails At The Model, It Fails At The Data Layer

Forbes · Devendra Rajput, Forbes Councils Member · 2026-12-11

Devendra Rajput, Technical Architect Manager at Accenture.
In mid-2025, Gartner said it expects more than 40% of agentic AI projects to be canceled by the end of 2027. The reasons it gives are escalating costs, unclear business value and inadequate risk controls. Read that list twice. “The model wasn’t accurate enough” isn’t there.
Model maturity is part of the story. Gartner’s own analysts say today’s models still struggle to pursue complex goals over time. But after two decades of running mission-critical Oracle estates, I’ve come to a blunter viewpoint: for most enterprises, the model is no longer the hard part. The hard part is everything underneath it. Whether an agent survives the jump from demo to production depends mostly on whether the data it touches was ever built to be read, reasoned over and acted on by something that isn’t a person.
The numbers point the same way. In a 2024 Gartner survey of 1,203 data management leaders, 63% of organizations said they either lack or aren’t sure they have the right data management practices for AI, and that was before agents entered the picture. In May 2026, Gartner went further, predicting that by 2027, 40% of enterprises will demote or decommission autonomous agents because of governance gaps discovered only after production incidents.
Three Ways Agents Break At The Data Layer
Three foundational data-layer weaknesses that can undermine an agent:
1. Access Inherited, Not Designed
In many pilots, the agent connects with credentials borrowed from a developer or an application’s connection pool, or through a shared service account that carries no trace of the end user behind each request. It has no identity of its own, no scoped permissions and no audit trail that separates its actions from a human’s. That works until something goes wrong. Then the question “What did the agent touch?” becomes a forensic project across logs that were never meant to answer it. If you can’t answer that in one query, the agent isn’t ready for production.
2. Meaning Left Implicit
Every enterprise database carries tribal knowledge. A status code that means “closed” in one region and “pending review” in another. A column everyone knows to ignore. A blank field that an analyst reads as “not applicable” rather than “zero.” People paper over these gaps without thinking. An agent can’t. It grounds its answer in the wrong record and presents it with complete confidence.
Gartner predicts that organizations prioritizing semantics in AI-ready data could improve agentic AI accuracy by up to 80% and cut costs by up to 60% by 2027. Whatever you think of forecasts, the direction is hard to argue with. Context is cheaper to fix once in the data than a thousand times in prompts.
3. Governance Treated As A Switch
Shiva Varma said organizations are treating agent governance as binary, “either locked down or fully trusted, and that is the root cause of failure.”
The database angle makes this sharper. Oracle’s documentation for its Deep Data Security capability notes that autonomous agents can bypass application-level access rules entirely through direct SQL. For years, many of us put business rules in application code because the application was the only door into the database. Agents, especially those connecting through Model Context Protocol (MCP) servers, open new doors. If row-level access, masking and revocation live only in application code, an agent can route around them. They have to be enforced at the data boundary itself.
What An Agent-Ready Data Architecture Looks Like
There is no single product here. It’s a set of layers, and most enterprises already own pieces of them.
Open, Portable Storage
For analytical data, open table formats such as Apache Iceberg keep data readable across engines and clouds, so your agent strategy isn’t tied to one vendor’s runtime.
A Semantic Layer
Write business meaning down: definitions, relationships, ownership and freshness expectations. If a metric has three definitions across the company, pick one before an agent picks for you.
Governed Access Through MCP
Expose curated data products, not raw production schemas. Give each agent its own identity, propagate the end user’s identity where you can and enforce what that identity may see at the data boundary, either in the database itself or in an externalized policy layer that every tool call must pass through. MCP is an interface, not a governance model. Scope each server tightly to a defined set of agents, tools and data, and have it refuse anything outside that scope.
Observability End To End
Lineage, query logging and audit across every hop, from prompt to tool call to SQL statement. When an auditor asks why the agent made a decision, you need an answer that doesn’t start with “we think.”
Controls Proportional To Autonomy
A read-only agent that summarizes data needs lighter controls than one that writes records or changes configurations. Gartner’s framework grades agents from “observe” up to “act autonomously,” and your controls should step up with them.
Where To Start
If you’re an architect or data leader being asked to get agents into production, resist the urge to start with model selection. Start with an inventory:
• Which data sources will the agent read, and which will it write?
• Does each agent have its own identity, or is it borrowing someone else’s?
• Could a new hire interpret these schemas without asking a colleague? If not, neither can an agent.
• Where are access rules enforced today: only in the application, or at the data boundary where an agent can’t route around them?
• Can you revoke an agent’s access in minutes and prove what it did afterward?
Those five questions will tell you more about your odds of success than any model benchmark.
The organizations that get agentic AI into production won’t be the ones with the cleverest prompts. They’ll be the ones that did the unglamorous work of making their data legible to machines. So audit your data for machine accessibility before you buy another model. If human tribal knowledge is required to interpret a schema, an agent will get it wrong.
