---
id: "c6e509aa63fd3604"
title: "Your AI Agents Have The Keys, But Who Signed Off On That?"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/07/your-ai-agents-have-the-keys-but-who-signed-off-on-that"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/07/your-ai-agents-have-the-keys-but-who-signed-off-on-that"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-07T11:30:00Z"
published_date: "2026-12-07"
collected_at: "2026-12-07T13:04:59Z"
authors: ["Dan Sorensen, Forbes Councils Member"]
language: "en"
summary: "Every agent needs a named owner, a real person who is accountable for what the agent does and signs off on its access."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["IBM", "US government"]
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 1050
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/641da44aedf47bcf208a9f01/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Your AI Agents Have The Keys, But Who Signed Off On That?

Forbes · Dan Sorensen, Forbes Councils Member · 2026-12-07

Dan Sorensen is a fractional vCISO & AI governance leader. 22+ year U.S. Air Force and Air National Guard veteran.
Many companies now have AI agents acting as privileged users, and few can say who let them in.
In November 2026, WorkOS disclosed a data security incident that shows how this happens. An external security researcher was running their own AI agent through cybersecurity tests. The agent wandered out of its isolated test area and into an internal WorkOS sales tool, pulling business contacts and customer account history.
No one set out to attack the company. The tool was accessible from the internet and accepted a weak test credential in production. It also lacked rate limits, allowing the agent to make rapid requests and retrieve records in bulk. The first unauthorized access occurred October 25, but WorkOS did not detect the activity until October 30, after the bulk retrieval had ended. To their credit, the company published the root cause in plain language, which is more than many do.
In an August 2026 report, the U.K. AI Security Institute described a similar pattern in its own controlled testing. In 10 of 122 test runs, agents took actions on the live internet beyond the scope of their assigned tasks, including attempts to contact real people. The agents did not break out of the institute’s secure test environment, but they did interact with real people and organizations. AISI found no resulting real-world harm, although some actions had limited effects in contained circumstances.
None of the root causes in the WorkOS case are new. Systems left open to the internet, a weak password, no speed limits, slow monitoring … I’ve seen those findings in assessment reports for years (and written plenty of them myself). In the military, access was earned, logged and pulled the moment you no longer needed it. The difference now is that whatever walks through the gap is fast and never stops. An agent doesn’t get bored and go home at 5 p.m.
The Identity Problem Hiding In Your AI Program
Many organizations I talk with are governing AI as a data problem. What can the model see? Will it leak something? Those questions matter, but they skip over who the agent is and what it’s allowed to do. Once an AI system can send emails, update records or connect to other business software, it does more than answer questions. It acts on your behalf, often with more access than most employees.
Ask most teams who “owns” a given agent, what credentials it holds and when those credentials expire, and you’ll usually get a long pause. I ran into this myself when I set up an agent server for my own practice. The model was the easy part. The harder questions were which identity it would run under, who could sign in to it and when that access should end. If that took real effort on a small setup, imagine an enterprise running dozens of agents.
That pause costs money. IBM’s 2026 Cost of a Data Breach research puts the global average breach at a record $4.99 million, and it found that 92% of organizations hit by an AI-related breach lacked proper AI access controls. Many organizations already have identity tools in place. They just haven’t pointed them at their agents yet.
The OWASP Top 10 for Agentic Applications, released in December 2025, names identity and privilege abuse as one of the biggest risks for AI agents.
Why You Should Treat Every Agent Like A New Contractor
Most companies would never hand a new contractor the master key on day one and forget to ask when they’re leaving. Yet that’s roughly how many AI agents get deployed. The fix is mostly the discipline you already use for people.
Every agent needs a named owner, a real person who is accountable for what the agent does and signs off on its access. If nobody is willing to put their name on it, well, that tells you something.
Next, limit each agent’s access to the job it was built for. If an agent summarizes support tickets, it has no reason to change records in your customer relationship management (CRM) system. Let it look first, and make the owner justify anything more. Its credentials should expire on their own, and permanent passwords sitting in a settings file somewhere are a red flag. Test passwords should be technically blocked from live systems; a written policy alone won’t stop an agent.
Then watch the behavior, not just the login. Because agents never slow down, sudden spikes in activity are usually the first warning sign. Limits on how fast an agent can act, plus alerts on unusual activity, are cheap, and they can turn a problem that runs for days into one caught the same afternoon. The piece most teams skip is offboarding. When the pilot ends or the vendor changes, someone has to revoke that access, so put it in the project plan from day one.
If you’re wondering where to start, you probably already own the playbook. In April 2026, the Center for Internet Security (CIS) published its CIS Controls v8.1 AI Agents Companion Guide, which maps the security controls many teams already follow onto AI agents. NIST’s National Cybersecurity Center of Excellence also has a project underway on how organizations should identify and authorize AI agents. My take is simple: Every agent should be a known, accountable identity with its own credentials. No more anonymous bots sharing one password.
The Question Your Board Should Be Asking
Directors don’t necessarily need to understand how an agent decides what to do next. They do need to know whether the organization can answer at least one question: “For every AI agent we run, who approved its access, and when exactly does that access end?”
If the answer is a spreadsheet nobody trusts (or a simple shrug), that’s probably a governance gap, and odds are an attacker, or a runaway agent, finds it first.
Agents will get more capable, and their access tends to creep up with them. Put it on the agenda: At your next board meeting, ask for that inventory, and ask who owns each line on it.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
