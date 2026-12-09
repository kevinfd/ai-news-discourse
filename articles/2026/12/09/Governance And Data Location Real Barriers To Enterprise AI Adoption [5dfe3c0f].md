---
id: "5dfe3c0f07276069"
title: "Governance And Data Location: Real Barriers To Enterprise AI Adoption"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/09/governance-and-data-location-real-barriers-to-enterprise-ai-adoption"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/09/governance-and-data-location-real-barriers-to-enterprise-ai-adoption"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-09T12:45:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Bill Bruno, Forbes Councils Member"]
language: "en"
summary: "Many companies describe this as an AI adoption problem. More often, it is an AI approval problem: The model, use case and data are ready, but the control structure is not."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["IBM"]
topics: ["models & research", "policy & regulation", "agents & coding", "safety & ethics"]
content_source: "fulltext"
word_count: 969
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b18055fe63a4e2d6533b795/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Governance And Data Location: Real Barriers To Enterprise AI Adoption

Forbes · Bill Bruno, Forbes Councils Member · 2026-12-09

Bill Bruno is CEO of Celebrus.
Enterprise AI isn’t a capability problem. Leading models can summarize documents, write code, analyze customer behavior and increasingly take action. The harder question is whether an enterprise can let them do so with sensitive business and customer data.
A prospective customer once brought a group of data analysts to a call to poke holes in our AI offering. I spent much of my early career as an analyst, so I welcomed the scrutiny. Their questions got to a concern I share. The model can only work with the data it’s given, and vendors often leave it to the customer to figure out what to send.
A team can handpick the records it uses in a demo. Once employees start working with live customer data, someone has to decide which records the AI can access, how it will establish whose records they are and where it can process the information. Those decisions can stall a promising pilot.
The AI Approval Gap
AI adoption often looks further along than it is because experimentation is easy to count. Production use is different. In ISACA’s 2026 survey of more than 3,400 digital trust professionals, 90% believed employees were using AI in their organizations, yet only 38% said their organization had a formal, comprehensive AI policy. Just 22% said AI return on investment had met or exceeded expectations.
Employees can use a public AI tool in seconds. An enterprise cannot responsibly connect it to customer records, transaction histories or health information without defined rules for access, purpose, retention and accountability.
Many companies describe this as an AI adoption problem. More often, it is an AI approval problem: The model, use case and data are ready, but the control structure that allows them to meet safely is not.
Data Location Is An Architectural Decision
Data residency can sound like a narrow compliance requirement: Keep European data in Europe, or regulated records within an approved jurisdiction. In practice, enterprise AI makes the issue much broader.
Leaders need to know where data lives at every stage—not only in the system of record but also in prompts, embeddings, caches, responses and logs. A database may remain in an approved region while an AI service processes a query elsewhere. The original record never moved, but sensitive information still may have crossed a boundary.
IBM’s 2026 study of 1,000 senior executives found that 68% considered meeting data residency and sovereignty requirements across geographies challenging. It also found that 71% said switching their primary AI vendor or model would be difficult, while 91% did not fully understand their AI dependencies across vendors, models and infrastructure.
Data location is therefore a matter of strategic control. If an organization cannot explain where information is processed or change models without rebuilding its architecture, procurement language will not solve the dependency.
Governance Must Travel With The Data
Traditional governance often happens at the perimeter: Approve a platform, sign a contract and assume the controls will hold. AI requires governance at the moment of use.
Permission should reflect the person, the use case and the data involved. A customer-service assistant may be allowed to summarize recent interactions but not infer a medical condition. A fraud model may analyze behavioral signals for risk but not reuse them for marketing. An agent may recommend a payment action but require a person to approve the transaction.
Consent and purpose must constrain what AI can retrieve and do with an answer. The same applies to identity. If activity is fragmented across anonymous browsing, authenticated sessions and service channels, AI may act confidently on an incomplete or incorrect customer picture.
Governance therefore requires role-based access, purpose-based permissions, validated queries, traceable outputs and a record showing what the system knew and why it acted. Higher-risk or irreversible actions need tighter human oversight.
Bring AI To The Data
The familiar pattern of copying data into another platform becomes harder to defend as AI reaches deeper into regulated and commercially sensitive information.
I’d start by asking whether the AI system can get what it needs from the environment where the data is already governed. An approved model can request the information it needs for a particular task, and the enterprise can check that request against its access rules before releasing anything. The team still needs to verify where the model processes the information it receives and what it retains.
The model can change; the control plane should not. I’d keep access rules and audit records under the enterprise’s control so they can carry over when the company changes models. A new model still needs to be evaluated for the job. But if switching providers means rebuilding the rules for who can see customer data, the company has made a governance decision that will outlast the model it chose.
From Pilot To Production
I expect the gap between a successful pilot and a durable AI program to widen as companies give AI permission to act. I’d start with a decision the business can easily reverse, such as changing the order of offers on a website. If an agent proposes moving money or changing someone’s access to a service, I’d keep a person responsible for approving the action.
For the first deployment, trace the data from the initial request through to the answer and any action the system takes. Decide what the agent should do when the customer’s identity is uncertain or the data is incomplete, and make sure someone can revoke access if the system gets it wrong. Document those decisions so the next team knows which controls it can reuse. A pilot has done its job when the business can use what it learned to get the next application into production.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
