---
id: "f6390e55ec7353df"
title: "Your AI Agents Work Alone—But Can They Work Together?"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/09/your-ai-agents-work-alone-but-can-they-work-together"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/09/your-ai-agents-work-alone-but-can-they-work-together"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-09T12:30:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Margarita Simonova, Forbes Councils Member"]
language: "en"
summary: "A company can validate every agent separately and still miss the failures that happen when they work together."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: []
topics: ["agents & coding", "policy & regulation"]
content_source: "fulltext"
word_count: 937
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b18043967db7669b2a534dd/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Your AI Agents Work Alone—But Can They Work Together?

Forbes · Margarita Simonova, Forbes Councils Member · 2026-12-09

Margarita Simonova is the founder of ILoveMyQA.com.
A customer asks an online retailer to exchange a damaged jacket for a smaller size. The support agent confirms the request. A second agent checks the return policy, and a third processes the transaction. The customer receives a refund instead of an exchange.
According to the system, everything worked. Each agent completed the task it was given, and none reported an error. But the customer’s instruction changed somewhere between the first conversation and the final action.
This is what makes multi-agent systems difficult to test. A company can validate every agent separately and still miss the failures that happen when they work together. Those failures are not always obvious software defects. Sometimes the system simply does the wrong thing very efficiently.
The Handoff Is Part Of The Product
An agent rarely passes everything it knows to the next one. It may summarize a conversation, select a few fields or translate a request into a shorter instruction. That is useful, but it also creates room for meaning to change.
In the jacket example, “exchange for a smaller size, no refund” might become “return approved.” The next agent never sees the restriction, so issuing a refund seems reasonable. Another common problem is confusing eligibility with authorization: An agent verifies that a customer qualifies for a refund, and the next one assumes the customer asked for it.
QA should test these transitions as carefully as any API integration. Start by defining a handoff contract: what information each step must preserve. For an exchange, that may include the original customer intent, item, requested size, approval status and any restrictions on payment. Then test what happens when one of those details is missing, contradictory or rewritten.
The important check is not whether the receiving agent understands the message. It is whether the message still represents the customer’s request. If a required detail disappears, the workflow should ask for clarification or stop, not invent an answer.
Test What Happens Between A Decision And An Action
Not all handoff problems involve missing words. Some involve timing. One agent checks that an item is available. Another takes payment after the inventory has changed. Both may be acting on information that was correct when they received it.
The same issue appears when a payment request times out. Did it fail, or did the charge succeed while the confirmation was lost? An agent that automatically retries could charge the customer twice.
These are familiar integration problems, but agents add another complication: They can choose a different next step each time. QA cannot rely only on a scripted happy path.
I would build a small set of deliberate failure scenarios around the most important workflows. Delay an inventory response. Remove a mandatory field. Return conflicting prices. Interrupt a payment after submission. For each case, define the acceptable behavior before running the test: Recheck availability, seek confirmation, stop the transaction or verify the first payment before retrying.
That gives teams something concrete to measure. An agent that recovers creatively but breaks a business rule has not passed.
Follow The Decision, Not Just The Conversation
When a workflow fails, a transcript saying “task completed” is almost useless. QA needs to see which information each agent received, what it passed along, which external systems it called and what actually changed.
A practical starting point is a shared request identifier that follows the workflow from the customer message to the final transaction. Record significant handoffs, decisions, time stamps and actions, with sensitive information protected. A tester investigating the jacket exchange should be able to identify the precise moment “exchange” became “return” and whether any agent was allowed to issue a refund at all.
This evidence is valuable beyond debugging. It lets teams turn actual incidents into regression scenarios. If a production failure exposed a missing approval check, that check should be tested every time the workflow or its agents change.
Make The Business Outcome The Pass Criterion
For a conventional feature, we may verify that a button submits a form. In a multi-agent workflow, we also need to verify that the combined decisions satisfy the original request.
I would test at three levels: each agent’s assigned task, the information exchanged between agents and the final business outcome. That last level needs an independent check. The agents’ own success messages cannot be the only evidence that they succeeded.
For the exchange example, success means the correct replacement is arranged, the customer’s no-refund instruction is respected and the order records reflect what happened. It does not mean that the return, policy and payment agents each reported success.
Before launch, QA leaders should ask a few direct questions: Which customer instructions must never be dropped? What happens if agents disagree? Which actions can be retried safely? Who approves refunds, payments or account changes? Can we trace an unexpected result back to the decision that caused it?
Those answers should determine what gets tested and monitored. I would pay particular attention to duplicate transactions, incorrect changes to customer accounts, failed handoffs and cases that have to be reopened by support. These are more meaningful signals than the number of agent tasks completed.
Multi-agent systems can make complicated processes easier for customers. But complexity does not disappear when agents take over; much of it moves into the connections between them.
The customer does not care which agent made the mistake. They asked the company to do something specific. QA’s job is to make sure that instruction survives all the way to the result.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
