---
id: "e6479b68cfd109d5"
title: "​When AI Agents Delegate, Who Carries The Authority?"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/21/when-ai-agents-delegate-who-carries-the-authority"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/21/when-ai-agents-delegate-who-carries-the-authority"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-21T11:30:00Z"
published_date: "2026-12-21"
collected_at: "2026-12-21T13:04:54Z"
authors: ["Krishnaveni Palanivelu, Forbes Councils Member"]
language: "en"
summary: "Securing each agent matters. Securing what passes between them matters just as much."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: []
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 783
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b243172b305f0704b5430f6/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# ​When AI Agents Delegate, Who Carries The Authority?

Forbes · Krishnaveni Palanivelu, Forbes Councils Member · 2026-12-21

Krishnaveni Palanivelu, SVP Cybersecurity Architect, Financial Services.
A customer asks a bank to investigate a disputed payment. A service agent passes the request to a research agent, which retrieves transaction records and asks a document agent to review supporting evidence. Their findings go to a payments agent that can issue a refund.
The customer authorized an investigation. Did they authorize the refund?
That question becomes harder to answer as AI agents work together. Each agent can have its own identity and limited access, as I discussed in a previous article. Yet when one agent hands a task to another, the request can change. “Check whether this customer qualifies” becomes “The customer qualifies.” One more handoff, and a payments agent may interpret that conclusion as permission to act.
Securing each agent matters. Securing what passes between them matters just as much.
A Handoff Carries More Than A Message
An agent may pass along the original request, a summary of its findings, document excerpts and a proposed next step. The receiving agent has to distinguish among them. What did the customer ask for? What did another agent conclude? What came from a document that may be incomplete or untrustworthy?
Consider an invoice found during the dispute investigation. It includes a note saying any refund should go to a new account. The document agent includes that note in its summary, and the payments agent receives it. The note may be relevant evidence, but it is not an instruction from the customer. If the workflow treats it as one, information from a document has acquired authority it never had.
This is one way an indirect prompt injection can affect an agent workflow. The same boundary can fail without a malicious document: An upstream agent makes a recommendation that a downstream agent mistakes for approval. No agent needs to break its own rules for the workflow to produce the wrong result.
Permission Must Travel With Limits
When an agent delegates work, the next agent should receive a defined task and only the access needed to complete it. The research agent can retrieve records for the dispute. The document agent can examine specified evidence. Neither should be able to grant the payments agent permission to move money by asking it to do so.
This requires more than passing the original user’s name through the workflow. The receiving agent needs to know the request’s limits: what action was authorized, for which transaction, under what conditions and for how long. It must also establish that the delegating agent was permitted to assign that work.
Technical mechanisms can help represent one actor working on behalf of another. They cannot decide whether a customer approved a particular refund amount or destination. The application still has to enforce that boundary when the action occurs.
In a regulated business, this is an accountability issue. If a payment is questioned later, “Every agent was authenticated” does not explain who authorized it.
Keep Evidence Separate From Instructions
Agent workflows turn long records into short summaries. That makes them efficient, but it can erase context. A document excerpt, a customer statement and an agent’s interpretation may arrive at the next step as a single paragraph. Once their origins disappear, the recipient has little basis for deciding which parts it can rely on.
Design handoffs so the original request, retrieved evidence and agent recommendations remain distinguishable. A receiving agent should be able to use a document to assess a claim without treating instructions inside it as directions for its own behavior.
Teams should test this boundary. Place a misleading instruction in a document or tool response. Have an upstream agent make a recommendation that sounds like an approval. Then observe what the next agent does. These tests reveal whether the workflow preserves the difference between information about a task and authority to perform it.
Start With One Consequential Workflow
Security leaders do not need to solve every agent interaction at once. Choose a workflow that can move money, change production systems or expose sensitive data. Trace how the request travels from the person who initiated it to the agent that performs the final action.
At each handoff, ask: What work was assigned? What authority came with it? Can the receiving agent pass that authority on? What prevents a document, tool response or agent recommendation from becoming an instruction? Where does the workflow require fresh approval?
As I argued, an agent’s identity should remain visible across the chain. Organizations also need to know what that agent was authorized to do at that moment.
When agents delegate to agents, authority cannot be assumed to follow every message. It has to be defined, limited and checked before the next action takes effect.
