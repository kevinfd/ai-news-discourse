---
id: "b89c3cf1b2e0a2c6"
title: "When AI Agents Can Attack In Minutes, Defenders Must Assume Breach"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/09/when-ai-agents-can-attack-in-minutes-defenders-must-assume-breach"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/09/when-ai-agents-can-attack-in-minutes-defenders-must-assume-breach"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-09T11:15:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Eric Fourrier, Forbes Councils Member"]
language: "en"
summary: "When an attack can unfold in five minutes, some of the most important defensive decisions are the ones you made long before it began.​​"
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Microsoft", "Google"]
topics: ["agents & coding", "models & research", "robotics & autonomy"]
content_source: "fulltext"
word_count: 806
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6ad11c73361376cea1b3be6b/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# When AI Agents Can Attack In Minutes, Defenders Must Assume Breach

Forbes · Eric Fourrier, Forbes Councils Member · 2026-12-09

Eric Fourrier is the CEO of GitGuardian, a secrets visibility and intelligence platform for enterprises.
This November, Microsoft documented a particularly concerning example of autonomous AI in cyberattacks.
Threat actors were using ARTEX, an offensive AI framework, to carry out attacks at machine speed. And by machine speed, I mean that, in one case, an agent went from searching public GitHub for exposed credentials to exfiltrating information from Azure Key Vault in just five minutes.
That’s the danger of exposed credentials; if they’re still valid, they give an agent access it can immediately use.
What’s particularly noteworthy is how little offensive security knowledge these attacks required. Attackers have used automation for years, but agents like these can do more than follow predefined instructions. They can adapt to what they find and pursue new opportunities without someone directing every step.
For defenders, the window to respond is getting smaller. By the time someone investigates an incident, an agent may already be several steps further into the network. Stopping attacks at the point of entry can’t be the whole strategy. Organizations need to assume some will get through and be prepared to contain the damage.
AI is changing the economics of cyberattacks.
Attackers can now do a lot more with a lot less. They’ve used automation to scan thousands of systems for years, but investigating leads, troubleshooting failed attempts and finding other ways still took time and expertise. Now, agents can handle much of that work, allowing attackers to pursue more opportunities with the same resources.
Google’s threat researchers documented exactly that earlier this year. An attacker used AI tooling to build and execute a campaign that harvested thousands of third-party credentials in under six hours. The framework handled scanning, troubleshooting and IP rotation with minimal human intervention.
And attackers have plenty to work with. Organizations have spent years accumulating security debt, including exposed credentials that still provide access to critical systems. In 2025 alone, research from GitGuardian, where I serve as CEO, identified 28.65 million new exposed secrets on public GitHub, a 34% increase over the previous year. Of the credentials we confirmed valid in 2022, 64% were still active four years later. AI agents are making that debt easier to exploit, and the bill is coming due.
Your credentials don’t always leak where you’re looking.
Much of that exposure is hiding in places companies wouldn’t think to look. Through GitGuardian’s Enterprise Good Samaritan program, we’ve traced exposed credentials back to companies with no obvious connection to the repositories where they were found.
A credential that grants access to your systems could be sitting in a contractor’s personal repository or an abandoned project, and your security team has no way of knowing. A leaked credential’s blast radius is defined by what it unlocks, not by where it surfaced.
And the problem isn’t limited to public repositories. Our research found that internal repositories are six times more likely to contain hardcoded secrets than public ones.
That’s the reality for security leaders. Even with strong controls over the systems you manage, you can’t be certain you’ve accounted for every credential that provides access to them. If an attacker finds one first, your defenses need to account for what happens next: how far that access can take them and what stands in their way.
Assume breach means designing for compromise.
This brings us back to a familiar principle: Assume breach.
Finding and revoking exposed credentials is critical, but you can’t catch them all. What does that mean when an autonomous agent can act faster than your security team can investigate?
For starters, a compromised credential shouldn’t give an attacker free rein across your systems. That means limiting permissions, using short-lived credentials wherever possible and segmenting sensitive systems so access to one doesn’t open the door to others. This is especially important for machine identities with extensive permissions across systems. Those limits need to be in place before an attack starts; you may not have time to impose them once an agent is inside.
We also need to rethink how we measure our defenses. Detection speed matters, but how long does containment take? If a credential is compromised, who can revoke it? How quickly? And how do you know the access is gone? Security leaders should know the answers before they need to.
Finally, defenders need to take a page out of attackers’ playbooks. AI and automation can connect suspicious activity across systems, investigate threats and act faster. But if every response requires someone to review an alert and approve the next step, attackers may already be several moves ahead. That means setting clear rules for restricting access automatically, and testing whether they work during an incident.
When an attack can unfold in five minutes, some of the most important defensive decisions are the ones you made long before it began.
