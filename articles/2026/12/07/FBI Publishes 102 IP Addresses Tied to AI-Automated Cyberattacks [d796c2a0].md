---
id: "d796c2a08631219e"
title: "FBI Publishes 102 IP Addresses Tied to AI-Automated Cyberattacks"
url: "https://unbiasedheadlines.com/article/fbi-publishes-102-ip-addresses-tied-to-ai-automated-cyberattacks-on-government"
link: "https://unbiasedheadlines.com/article/fbi-publishes-102-ip-addresses-tied-to-ai-automated-cyberattacks-on-government"
source: "Unbiased Headlines"
domain: "unbiasedheadlines.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-07T05:12:43Z"
published_date: "2026-12-07"
collected_at: "2026-12-07T13:04:59Z"
authors: ["nchaillan"]
language: "en"
summary: "Unbiased headlines. Facts, not spin.\nUnbiased Headlines is an independently owned news organization. We bring you the facts, not opinions, written fresh from 110+ named sources. Sources linked so you can verify it yourself.\nFBI Publishes 102 IP Addresses Tied to AI-Automated Cyberattacks on Government Targets\nThe FBI warned Saturday that hackers are using AI agents to run cyberattacks from first…"
tags: []
orgs: ["Microsoft", "EU", "US government", "China"]
topics: ["policy & regulation", "chips & infrastructure", "agents & coding", "models & research"]
content_source: "fulltext"
word_count: 945
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50791373"
score: 14
comments: 1
community: "Hacker News"
---

# FBI Publishes 102 IP Addresses Tied to AI-Automated Cyberattacks

Unbiased Headlines · nchaillan · 2026-12-07

Unbiased headlines. Facts, not spin.
Unbiased Headlines is an independently owned news organization. We bring you the facts, not opinions, written fresh from 110+ named sources. Sources linked so you can verify it yourself.
FBI Publishes 102 IP Addresses Tied to AI-Automated Cyberattacks on Government Targets
The FBI warned Saturday that hackers are using AI agents to run cyberattacks from first scan to data theft with minimal human involvement. Targets include government agencies, law enforcement and other critical infrastructure organizations worldwide.
"Since at least October 2026, malicious cyber actors have conducted SI-enabled campaigns targeting organizations globally across multiple critical infrastructure sectors, including government and law enforcement," the bureau said. "SI" is the FBI's label for AI, a term it adopted under a Trump administration executive order.
What the FBI put out
The public service announcement updates a Nov. 13 FBI threat overview of ARTEX, an open-source penetration testing framework that uses AI agents to automate attacks. The FBI says ARTEX is "one example of a broader shift toward SI-driven, largely automated cyberattacks."
The FBI previously linked ARTEX to the ConnectWise Cloud Backup supply-chain attack and to data breaches at South Korean financial institutions. In its November material, the bureau said ARTEX had been used since at least August 2026 against financial services, government, technology, defense, semiconductor, energy, healthcare, manufacturing, telecommunications and legal organizations.
The new notice lists 102 IP addresses tied to the activity. The FBI cautioned that cloud providers reassign addresses, so some may now belong to legitimate services. Defenders should check them against current data before blocking anything.
How the attacks look
The FBI says AI-driven intrusions tend to show faster decisions, rapid rewrites of failed requests and quick moves to newly discovered credentials. Signs include sudden bursts of traffic, automated reconnaissance, rapid-fire API calls, password spraying and accounts created within seconds of each other.
ARTEX-specific markers include the word "artex" in HTTP User-Agent strings (one example is "artex-auth-pentest") or in filenames. The FBI warned that attackers can swap those labels for friendly terms like "authorized" or "security-scan." They can also use the victim's own domain name to pass as an internal tool.
Infrastructure tied to the attackers held scripts for password spraying, automated browser login testing and probing of Microsoft authentication services, the FBI said.
The bureau also says attackers chain together small misconfigurations until they reach administrator control. It wants organizations to fix the weaknesses that open a path to sensitive data and critical systems first.
The FBI's recommendations
The core advice is to let machines respond to machines. The FBI wants basic containment, such as revoking stolen credentials and isolating affected systems, to run automatically, with staff reviewing afterward.
Other recommendations:
- Replace permanent machine credentials with short-lived, task-specific tokens.
- Adopt automated penetration testing, since periodic human-paced tests only measure resilience against human-paced attacks.
- Bar internal AI tools that read outside material, such as emails, invoices or support tickets, from making payments, changing records or altering settings without human approval. Attackers can plant hidden instructions in that material.
Victims should preserve logs and report to a local FBI field office or the Internet Crime Complaint Center. The FBI specifically asked for logs showing connections to AI model services, token consumption patterns and signs of multiple agents overwriting each other's work.
What the FBI has and hasn't tied to ARTEX
The notice names no victims and gives no count of incidents. It announces no arrests or charges and does not identify who is responsible. It also does not say which U.S. government or law enforcement agencies were hit.
Brett Leatherman, who runs operations at the FBI's Cyber Branch, said Thursday that the bureau had yet to directly blame ARTEX for an attack on critical infrastructure. He told Nextgov/FCW that activity the FBI sees on federal networks looks similar to what private security firms track.
Other threads point toward state-linked use. The New York Times reported that U.S. officials tie China-linked ARTEX users to recent CIA and FBI breaches. That is the Times' own sourcing, and the FBI notice does not confirm it. In Europe, CERT-EU found ARTEX in the European Commission attack disclosed in November.
The Cybersecurity and Infrastructure Security Agency said earlier this week that it has responded to "numerous" attacks involving automated AI tools across federal civilian agencies, state and local governments and critical infrastructure.
Some recent U.S. technology outages affected Microsoft platforms and systems at the Department of Agriculture and the National Security Agency. Officials attributed most of those disruptions to technical problems rather than cyberattacks, though the Agriculture Department did report a cybersecurity incident. No source has tied those outages to ARTEX.
Countershift
The warning lands alongside a separate FBI effort. Countershift is a 90-day, FBI-led campaign that runs through March 1 and involves all 55 FBI field offices. It is open to everyone from Fortune 100 companies to small businesses, utilities, banks, police departments and county governments.
"Countershift is a 90-day, FBI-led cyber defense and resilience campaign aiming to help organizations understand the changing cyber threat landscape and concrete steps they can take to prepare," FBI Director Kash Patel said, according to Axios. The campaign focuses on six areas of infrastructure vulnerability.
Most businesses deal with their local FBI office only after an attack. Countershift is an attempt to reverse that, and to cut a caseload the bureau says is growing.
Whether the 102 addresses and the advice to automate defenses reduce intrusions will depend on how many organizations act before March 1.
Sources used for this briefing
7 links from 7 independent newsrooms (syndicated copies of the same report count once)
These are the sources it draws on, linked so you can verify.
