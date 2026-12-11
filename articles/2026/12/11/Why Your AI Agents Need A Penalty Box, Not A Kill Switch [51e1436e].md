---
id: "51e1436e42e74641"
title: "Why Your AI Agents Need A Penalty Box, Not A Kill Switch"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/11/why-your-ai-agents-need-a-penalty-box-not-a-kill-switch"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/11/why-your-ai-agents-need-a-penalty-box-not-a-kill-switch"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-11T13:00:00Z"
published_date: "2026-12-11"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Brian Contos, Forbes Councils Member"]
language: "en"
summary: "If an agent is running on a person’s session, benching the identity benches the person, too."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Salesforce", "Google", "Microsoft", "Amazon"]
topics: ["agents & coding", "policy & regulation"]
content_source: "fulltext"
word_count: 832
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b1aceb298611ad77f120b2b/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Why Your AI Agents Need A Penalty Box, Not A Kill Switch

Forbes · Brian Contos, Forbes Councils Member · 2026-12-11

Brian Contos is the Field CISO at Mitiga with 30+ years of experience building successful companies and evangelizing cybersecurity.
Trip someone in an NHL game and you sit for two minutes. Your team plays short-handed, the game keeps moving, and when the clock runs out, you skate back on. The rulebook’s official name for it is the “penalty bench,” which tells you how unglamorous the most useful control in the sport really is.
Nobody ends the game over a tripping call.
This fall, the security industry started selling the kill switch. Several large security and SaaS vendors shipped one for AI agents, and a bipartisan House bill introduced in July, the AI Kill Switch Act, would require developers of the most powerful AI systems to maintain the ability to throttle, suspend or shut them down. I am glad the switches exist. Every arena needs an emergency stop.
In my view, though, a button is only as good as the decisions around it, and most enterprises have not made those decisions yet.
The Better Switches Act Like A Penalty Box
To be fair to the vendors, the better designs are smarter than the name. Some can stop a single agent and leave the rest of the fleet running. The House bill itself describes a graduated response, from slowing a system down to a full shutdown. The tooling is moving toward proportion; most operating models have not caught up.
You Have To Know Who Committed The Penalty
Agents do not carry their own badges. They act through identities someone else issued: a service account, an OAuth grant, an API token or an employee’s own session. When an agent goes wrong, or someone hijacks one, the attacker may not need to break in at all. They can simply use the access the agent already has.
That makes attribution the first containment problem. If an agent is running on a person’s session, benching the identity benches the person, too. The smallest effective stop is usually the specific grant or session the agent used, and you can only find it if you can see what the agent did across your cloud, SaaS and identity systems. A configuration review tells you what the agent was allowed to do. Its behavior, correlated with identity and session telemetry, helps you identify which credential to pull.
In multi-agent setups, one identity may serve several agents, and disabling it can interrupt workflows that have nothing to do with the incident.
The Door Takes Longer To Close Than You Think
A hockey penalty runs on a clock everyone in the building can see, which is more than you can say for most revocations. In May, researchers at Aikido Security tested the revocation behavior of Google API keys. Across 10 trials, deleted keys continued authenticating for nearly 23 minutes in the longest observed case. Revocation behavior varies across credential types and platforms. AWS, Microsoft and Google all document delays between certain access changes and their enforcement.
An agent working at machine speed can do a great deal in 23 minutes. Measure your revocation latency per platform the way you would measure any other control, and pair slow revocations with something faster, such as ending the session or blocking the network path while the revocation catches up.
Write The Penalty Table Before The Game
In August 2025, attackers used stolen OAuth tokens from Salesloft’s Drift chat integration to pull data out of Salesforce customer environments. Salesloft and Salesforce revoked every active Drift token on August 20. Eight days later, Salesforce disabled all integrations between Salesforce and Salesloft technologies. Salesforce re-enabled its Salesloft integrations on September 7, with Drift remaining disabled “until further notice.”
With what they knew at the time, that was probably the right call, and it shows what containment looks like when the only settings are on and off: One compromised integration took a vendor’s entire connection to a core business system offline for more than a week.
Proportional containment lets a business say yes to more agents. Decide these before anything goes wrong:
Which Offense Earns Which Penalty
Revoke one grant for unauthorized data access. Quarantine one identity when its privileges drift beyond approved boundaries. Roll back an unauthorized production change made by an agent. Reserve the full stop for the moment you cannot establish what is happening.
Who Can Blow The Whistle
Name the people who can act at 2 a.m. on a Saturday without convening a committee, and what each of them may do alone.
How The Player Comes Back
Every stop needs a tested path back, whether that means restoring access, validating the agent’s state or replaying the work the agent dropped. If you have never run a stop and a restore against a test agent, your first one will be live.
The kill switch is for the night the arena catches fire. Every other night, stop the player, not the game.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
