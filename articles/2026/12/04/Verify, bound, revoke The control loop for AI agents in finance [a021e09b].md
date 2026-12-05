---
id: "a021e09b87b0616c"
title: "Verify, bound, revoke: The control loop for AI agents in finance"
url: "https://techcrunch.com/contributor-content/verify-bound-revoke-the-control-loop-for-ai-agents-in-finance"
link: "https://techcrunch.com/contributor-content/verify-bound-revoke-the-control-loop-for-ai-agents-in-finance"
source: "TechCrunch"
domain: "techcrunch.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-04T14:26:00Z"
published_date: "2026-12-04"
collected_at: "2026-12-05T13:03:50Z"
authors: ["Lauren Jaeger"]
language: "en"
summary: "Google’s Agent Payments Protocol came out in September 2025 with more than 60 organizations behind it. Its big idea is that an agent’s authority should be written down as a mandate, a tamper-proof, ..."
tags: []
orgs: ["Google"]
topics: ["agents & coding", "models & research", "policy & regulation", "safety & ethics"]
content_source: "fulltext"
word_count: 1070
paywalled: false
image: "http://www.bing.com/th?id=ONUT.RhbqYUtDDnwxwtqvIWn00A&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Verify, bound, revoke: The control loop for AI agents in finance

TechCrunch · Lauren Jaeger · 2026-12-04

Google’s Agent Payments Protocol came out in September 2025 with more than 60 organizations behind it. Its big idea is that an agent’s authority should be written down as a mandate, a tamper-proof, cryptographically signed contract showing what the user really asked for.
Most people building in this space already accept that agents need some kind of credentials. The argument now is over what those credentials should say, and who gets to check them.
Three verbs, three controls
Saying verify, bound and revoke takes a second. Wiring it into a payments system is slower going. Somebody has to pick what gets recorded, where it’s checked and who’s answerable when it fails.
Verifying is basically a bouncer’s job. Is this agent who it says it is, and is it still on the list? Bounding is about writing the mandate down as hard limits, the sort a machine enforces without argument.
And revoking? That’s the hard one. You have to be able to stop the agent quickly, and it has to stay stopped.
Google ran into some of those same worries with AP2. The protocol goes after authorization (proof that the user gave the agent authority for a specific purchase), authenticity, and accountability for when fraud occurs. It handles cards, stablecoins and real-time bank transfers.
Crypto has its own tricks here. Wallet permissions can be written straight into code. And x402, an open standard, is meant to tuck payment requests into ordinary web traffic by reusing HTTP’s 402 “Payment Required” status code.
“When software can investigate, decide and move money, we need to be able to say with confidence which agent acted, on whose authority, and who remains accountable. Know Your Agent isn’t about giving software legal personality; it’s about preserving accountability as autonomy scales. Autonomy should never outrun our ability to verify, bound and, where necessary, revoke it,” says Steven McWhirter, Global Head of Policy at Binance.
An engineer reading that line would ask one thing. Does each verb turn into a check that runs before the money moves? If a payment request has to be authorised and settled in code, there’s a natural place to put that check. Without one, the agent goes ahead and the institution hears about it later.
Credentials an AI trading agent should carry
Binance’s Know Your Agent policy paper gets fairly specific. Start with identity. The agent should have one of its own, tied back to whoever built or deployed it, to the legal entity on the hook, to its software or model version and to its authentication credentials. That identity links to the person or firm it works for.
Next up, the mandate. What can it do, which data can it touch, which tools can it pick up? The paper wants all of that set on a least-privilege basis, and it often draws a hard line between suggesting a trade and placing one.
If the agent delegates to sub-agents, they can end up stuck inside the same mandate. The credential carries status information too, which is what lets an institution suspend or revoke the agent and go back over what it did.
Bundle that up and you’ve got the paper’s minimum KYA record. Identity, principal, deployer. How much authority, and for how long. Whether it can delegate. Its current status, and the context it’s running in.
As volumes grow, the paper argues, the record ought to be machine-readable and, where it makes sense, cryptographically verifiable, so one institution checks it the same way another would.
The real test comes at a consequential action, through what the paper calls point-of-action verification. Are the credentials still good? Does this action fit today’s mandate? Is anything on the approval, risk or revocation side standing in the way?
With a trading bot, watch two fields in particular, how long its authority lasts and what its status is right now. A strategy someone signed off last month might not be signed off today.
Agentic AI in crypto trading
The paper splits a trade into three steps, and the first is the agent’s guess at what the user wants, turned into a proposed transaction. The authors call that the intent and orchestration layer and admit it’s probabilistic and adaptive.
Only then does the control layer step in, and this one is deterministic and rules-based. It looks at identity, mandate, spending limits, counterparty restrictions and any approvals the trade needs. If everything checks out, the trade settles, and that settlement is final and binding.
What if the proposal fails the control check? Then it’s usually rejected or escalated, rather than fully executed.
Crypto can bake those limits natively. A programmable wallet can hold an agent to certain assets, approved addresses, transaction values or time windows, and call a human when needed. Old obligations shouldn’t disappear, either. Sanctions screening and the Travel Rule would apply to transactions an agent starts, same as they do for people.
The logic is modest. Assume the decision layer will get things wrong now and then, and make the control layer the part nobody can talk their way around. Bear in mind it’s a proposed architecture, and real versions will vary.
Still, industry work is heading in the same direction, with Google, Coinbase, the Ethereum Foundation and MetaMask extending AP2 to agent-based crypto payments through x402. Strip it all back and one rule is left: no execution without authorisation.
Credentials before capability
What will decide whether any accountability framework works?
Whether its safeguards really run as code at the point of action. Guidelines on paper can’t supervise software that’s acting around the clock, but a system that checks who the agent is, keeps it inside its limits and shuts it off on demand can.
Verify it, bound it, and keep the off switch handy.
Investing involves risk and your investment may lose value. Past performance gives no indication of future results. These statements do not constitute and cannot replace investment advice.
The information provided in this article is for general informational and educational purposes only. It is not intended as financial or professional advice. Readers should not rely solely on the content of this article and are encouraged to seek professional advice tailored to their specific circumstances. We disclaim any liability for any loss or damage arising directly or indirectly from the use of, or reliance on, the information presented.
The TechCrunch editorial team was not involved in the creation of this article. Ad presented by APG.
