---
id: "0049547963520e0d"
title: "Hydrolix wants to give AI security agents a longer, searchable memory"
url: "https://thenewstack.io/hydrolix-searchable-security-data"
link: "https://thenewstack.io/hydrolix-searchable-security-data"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-17T19:25:40Z"
published_date: "2026-12-17"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Chris J. Preimesberger"]
language: "en"
summary: "Cybersecurity adversaries have never been particularly considerate about working hours. Now, armed with artificial intelligence, they’re operating at unprecedented speed, while some of the security professionals charged with stopping them are still waiting for archived log files to become available. \n\n That disparity represents a fundamental infrastructure problem for enterprise security…"
tags: ["AI Agents", "AWS re:Invent", "Data", "Security", "Podcast", "sponsor-hydrolix", "Sponsored", "sponsored-podcast", "Video"]
orgs: ["Amazon"]
topics: ["agents & coding", "search & media"]
content_source: "summary"
word_count: 698
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Hydrolix wants to give AI security agents a longer, searchable memory

The New Stack · Chris J. Preimesberger · 2026-12-17

Cybersecurity adversaries have never been particularly considerate about working hours. Now, armed with artificial intelligence, they’re operating at unprecedented speed, while some of the security professionals charged with stopping them are still waiting for archived log files to become available. 

 That disparity represents a fundamental infrastructure problem for enterprise security operations, and it is one Hydrolix is working to solve. 

 In a conversation with The New Stack Editor-in-Chief Nick Lucchesi this month at AWS re:Invent 2026 in Las Vegas, Matteo Rebeschini , field chief information security officer (CISO) at Hydrolix, discusses how making enormous volumes of historical security data readily searchable can help organizations defend themselves more effectively without overwhelming their infrastructure budgets. 

 Hydrolix, which helps organizations such as Navy Federal Credit Union store and search large volumes of logs, addresses a particularly frustrating challenge for security operations center (SOC) teams: balancing comprehensive visibility, data retention requirements, and operational costs. 

 Making security data a time machine 

 When a security analyst receives an alert about a suspicious login, the alert itself is merely the beginning of an investigation. Determining whether an account has been compromised requires context. Has this behavior occurred before? When did a suspicious process first appear? Is a container communicating with an unfamiliar endpoint? 

 Answering those questions requires historical evidence, preferably without waiting hours or days for archived data to be restored. “The historical data from an organization, in a way, is the evidence layer,” Rebeschini said. 

 Hydrolix isn’t intended to replace existing security information and event management (SIEM) platforms . Instead, it provides a complementary data layer that uses high compression and object storage, such as Amazon S3 , to make retaining and searching large volumes of telemetry more economical. 

 Organizations can offload high-volume data sources, including Kubernetes and content delivery network (CDN) logs, or use Hydrolix as a searchable historical data tier. Through federated queries, analysts using platforms such as Splunk can continue working with familiar query languages while accessing data stored in Hydrolix without rehydrating archived records. 

 For CISOs, that means potentially expanding security coverage and satisfying retention requirements without proportionally increasing infrastructure expenditures. 

 Giving AI agents the evidence they need 

 Rebeschini sees considerable opportunity for AI agents to assume many of the repetitive responsibilities traditionally assigned to tier-one security analysts, including alert enrichment, historical searches and preliminary investigations. 

 Rather than requiring analysts to manually assemble evidence from multiple sources, agents could present a more developed picture of a potential incident, letting security professionals focus on higher-level analysis and response decisions. 

 “Agents don’t get tired at 3 a.m.,” Rebeschini said. They do, however, need access to sufficient historical data. 

 Consider an organizational process that legitimately runs once every seven months. An agent with access to only six months of historical records might incorrectly identify that activity as anomalous. More comprehensive retention provides agents with a richer understanding of normal behavior, potentially improving detection accuracy and reducing unnecessary investigations. 

 Rebeschini also cautions that agents accessing sensitive enterprise data require appropriate monitoring, security controls, and audit trails. Giving an autonomous agent extensive privileges without oversight is hardly an improvement over giving an inexperienced employee root access and hoping for the best. 

 Addressing the economics of agentic security 

 AI agents can generate considerably more queries than human analysts, introducing another economic challenge for security infrastructure providers. Hydrolix is developing a capability it calls query intelligence , designed to optimize agent-generated queries, reduce token consumption, and minimize unnecessary exchanges between agents and underlying data systems. The objective is to make AI-powered security investigations economically sustainable as organizations move beyond experimentation and into widespread production deployments. 

 “How can we make that cheaper for our customers?” Rebeschini says. 

 Looking ahead, he anticipates security interfaces will increasingly serve decision-makers responsible for approving containment and remediation actions, rather than analysts manually performing every investigative step. 

 Watch the full interview on The New Stack’s YouTube channel to hear Rebeschini discuss the economics of agentic security operations, the limitations of conventional threat detection, and why an organization’s ability to defend its future may increasingly depend on how efficiently it can search its past. 
 The post Hydrolix wants to give AI security agents a longer, searchable memory appeared first on The New Stack .
