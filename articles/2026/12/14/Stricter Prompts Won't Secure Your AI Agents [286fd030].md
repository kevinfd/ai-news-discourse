---
id: "286fd0308e2a6ee0"
title: "Stricter Prompts Won't Secure Your AI Agents"
url: "https://informationweek.com/cybersecurity/stricter-prompts-won-t-secure-your-ai-agents"
link: "https://informationweek.com/cybersecurity/stricter-prompts-won-t-secure-your-ai-agents"
source: "InformationWeek"
domain: "informationweek.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-14T02:31:00Z"
published_date: "2026-12-14"
collected_at: "2026-12-14T13:04:52Z"
authors: []
language: "en"
summary: "A prompt can't limit what an AI agent can reach. Fix the identity gaps cyber criminals already use, and the agent loses them too."
tags: []
orgs: ["Oracle"]
topics: ["agents & coding", "policy & regulation", "chips & infrastructure"]
content_source: "fulltext"
word_count: 787
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Stricter Prompts Won't Secure Your AI Agents

InformationWeek · 2026-12-14

Stricter Prompts Won't Secure Your AI Agents
A prompt can't limit what an AI agent can reach. Fix the identity gaps cyber criminals already use, and the agent loses them too.
December 14, 2026
Sponsored by Delinea
A stricter system prompt won't stop an AI agent from using access you already gave it.
Once access exists, the AI agent uses every permission it holds, with no understanding that an exception was meant for someone else.
The cheapest and fastest way into most environments is a valid login, and AI agents use valid logins at machine speed. That makes AI agent security an identity problem.
Your AI agents inherit your misconfigurations
In a Delinea’s 2026 Identity Security Report, Fall Edition, 87% of IT leaders said an AI tool or agent accessed sensitive data beyond its intended scope in the past year. Gaps like these are easy for an AI agent to use:
- an identity provider policy nobody tightened
- a multi-factor authentication (MFA) exception granted for one account and one task
- a cloud permission meant to be temporary that never got narrowed
- a SaaS integration connected two years ago that still has a token and no owner
A person who inherits an exception usually knows it's an exception. An AI agent can’t tell the difference.
Take the PocketOS incident. The agent encountered a credential mismatch in the staging environment and, using a broadly scoped API token, executed a curl command to delete the production volume. It had found that token in an unrelated file. The token had been created for routine command-line work, and PocketOS did not realize it could also reach production. The production database and its volume-level backups were gone in 9 seconds. An agent blocked from finishing its task at its assigned privilege level will look for another way, and any credential left reachable becomes fair game.
Confidence runs ahead of visibility
Delinea’s 2026 Identity Security Report, Spring Edition. found that 82% of organizations say they are very confident in their ability to discover non-human identities (NHIs), but only 30% validate NHI and AI agent usage in real time.
That gap costs more with AI agents. A broad role is usually safe in human hands, since nobody wants the HR conversation that follows abusing it. An AI agent has no such instinct and uses the full reach of a credential to finish the task.
Four fixes that don't depend on AI agents behaving
- Run posture checks across your identity provider, cloud and SaaS. Start where cyber criminals do, with what's already misconfigured, and narrow the exceptions that outlived their reason.
- Give every AI agent an owner. A service account needs a named person who can explain why it exists. Every AI agent needs a human sponsor, whose rights cap what the agent can do and who gets the call when something goes wrong.
- Cut standing access where the damage would be highest. Give an AI agent the access one task needs, remove it when the task ends and begin with your most sensitive systems.
- Check the action, not only the login. Tell an AI agent's actions apart from its user's, apply tighter policy to it and end the session when its behavior drifts from baseline.
None of these fixes are new, and most teams already know them. An AI agent just raises the cost of leaving them undone.
Where prompts fit, and where to start
A prompt can tell an AI agent to avoid production. A check on the action itself decides whether a command runs against production. Only one of those holds when the model misreads the instruction.
Prompts still have a job: they shape intent and cut down on mistakes. Don't count them as a control or as audit evidence. The control is what an AI agent is allowed to do with the access it holds, so start there.
Begin on developer workstations and AI agent hosts. Find the saved keys and passwords and remove them. Then route access to your critical systems through a broker that injects short-lived credentials, so in a brokered session no person or AI agent holds the credential itself. With that in place, you can say “yes” to the next agent.
About the Author:
Pierre Mouallem is Chief Information Security Officer at Delinea. He has more than 20 years of experience in cybersecurity and technology, building, scaling and maturing enterprise-wide security programs. Most recently, he served as Deputy CISO at SailPoint. Earlier, he held leadership roles at Lenovo and Oracle, where he built highly rated cybersecurity and product security programs. Pierre has worked as a leader, architect, engineer, researcher and instructor, and he regularly advises customers on their top security concerns.
