---
id: "179fb5bdb6d3031e"
title: "The Unlearn Button: Why Enterprise AI Needs A Sense Of Time"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/29/the-unlearn-button-why-enterprise-ai-needs-a-sense-of-time"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/29/the-unlearn-button-why-enterprise-ai-needs-a-sense-of-time"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-29T11:45:00Z"
published_date: "2026-12-29"
collected_at: "2026-12-29T13:03:43Z"
authors: ["Bruno Billy, Forbes Councils Member"]
language: "en"
summary: "A company can give an agent every version of every policy and still leave it guessing about which one to follow."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: []
topics: ["agents & coding", "policy & regulation"]
content_source: "fulltext"
word_count: 835
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b32a8c9fc98852adfa70f07/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# The Unlearn Button: Why Enterprise AI Needs A Sense Of Time

Forbes · Bruno Billy, Forbes Councils Member · 2026-12-29

Bruno Billy, President & CEO of APGAR North America, advises organizations on the operational reality of data and enterprise transformation.
It’s December 23, and you’re preparing one invoice for two service visits for the same customer. The first work order was completed on November 30, and the second on December 14. In order to know what you charge, you need to know which terms applied to each visit. You pull up the service agreements and amendments. You see that the latest amendment changed the fee per visit and lets you bill separately for replacement parts for work performed after December 1.
You prepare an invoice using the original fee for the November visit and the new fee for the December visit, with replacement parts billed separately. Now imagine asking an AI agent to prepare that invoice.
One of the main reasons organizations are investing in AI agents is scale. Think about a service business with hundreds of contracts, thousands of amendments, tens of thousands of invoices and hundreds of thousands of work orders.
The interaction of what and when is across much of our work with customers, from reporting hierarchies in HR to supplier agreements in the supply chain. It’s especially prevalent in finance and accounting. For example, if a cost center moves to a different division in July, where should the June expenses show up? It depends on whether finance reports under the hierarchy in place in June or restates under today’s structure.
Finance and accounting teams have been dealing with this problem for years. Could we apply the same principles to determine what context we give AI agents?
Giving AI A Sense Of Time
Finance and accounting teams handle changes like the July reorganization through effective dating. They record when a business event, rule or relationship applies so they can select the version in effect on a given date. For the cost center, that means recording when the old reporting relationship ended and when the new one began. Finance can then use the June hierarchy to report June expenses, even after the reorganization.
Effective dating is very common in financial master data management (MDM) use cases. Teams may maintain one hierarchy for management reporting and another for statutory reporting, and each can change on its own schedule. Which version finance uses depends on the purpose of the report and the period it covers.
In our service maintenance agreement example, effective dating would work the same way. The “what” is the billing terms. Under the original agreement, the visit fee includes replacement parts. Under the amendment, the fee changes and parts are billed separately.
The “when” has two pieces. December 1 is the cutoff, and the date the work was performed is the date the agent compares with that cutoff. The November visit uses the original terms, and the December visit uses the amended terms. Both appear on the same invoice.
Effective dating turns the choice of billing terms into a repeatable lookup. For the same customer and service date, the lookup returns the same terms every time. The agent uses those terms to evaluate the work order, reducing the risk that it applies the wrong version of the agreement.
Just-In-Time Context For AI Workflows
As we move from experimenting with individual agents to building workflows, effective dating lets us decide what information the agent receives at each step. Think of it as just-in-time context. Before the agent drafts an invoice, the workflow looks up the billing terms for each work order. Given the same agreement, service date and contract records, it returns the same clauses every time. That removes one decision the model would otherwise have to make. If the workflow can’t establish which terms apply, it sends the work order to a person for review.
That also gives you two things you can test independently. Did the lookup return the original clause for the November visit and the amended clause for December? Did the agent use those clauses to bill the visits correctly?
As AI agents take on more operational work, enterprises will have to make explicit some of the judgments people make routinely. Which policy applies to this case? Which agreement governs this transaction? Which reporting structure should we use for this period?
People learn to answer those questions through experience. An agent needs those distinctions built into the context it receives.
Effective dating is one way to do that. But time is only one dimension of applicability. The entities involved, the business relationships and the purpose of the decision matter just as much.
A company can give an agent every version of every policy and still leave it guessing about which one to follow.
Perhaps enterprise AI doesn’t need to forget what it once knew. It needs to know when to stop relying on it, and that’s the difference between giving AI access to enterprise knowledge and governing how it uses that knowledge.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
