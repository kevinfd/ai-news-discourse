---
id: "bbbcd12c86c55073"
title: "AI Is Killing Find-And-Fix Security—What Do We Replace It With?"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/09/ai-is-killing-find-and-fix-security-what-do-we-replace-it-with"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/09/ai-is-killing-find-and-fix-security-what-do-we-replace-it-with"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-09T12:00:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Reuven Aronashvili, Forbes Councils Member"]
language: "en"
summary: "As AI speeds up how fast vulnerabilities are found and exploited, knowing which ones exist is no longer enough."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["IBM"]
topics: ["models & research", "policy & regulation", "safety & ethics", "agents & coding"]
content_source: "fulltext"
word_count: 1005
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/692094717987636c7ef03c4a/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# AI Is Killing Find-And-Fix Security—What Do We Replace It With?

Forbes · Reuven Aronashvili, Forbes Councils Member · 2026-12-09

Reuven (Rubi) Aronashvili, founder and CEO at CYE.
In speaking with security leaders, I’ve found that most security programs still run on a find-and-fix model: scan, score, open tickets, patch, repeat.
The volume teams face is breaking that model’s effectiveness, with a record 48,000-plus Common Vulnerabilities and Exposures (CVEs) published in 2025 and more than 100,000 already published in 2026.
AI is adding pressure at both ends. Attackers are using it to move faster, and IBM found that one in four malicious breaches was AI-enabled, up 56% in a year. Defenders, meanwhile, are getting slower, with Verizon research showing that the median time to fully resolve a vulnerability on CISA’s known-exploited list rose from 32 days to 43.
In every board meeting I attend, two cybersecurity questions reliably silence the room: “What would a breach actually cost us?” and “Are we safer than we were a month ago?” Most security teams can only answer with activity, such as tickets closed and patches applied, because they lack the context to know which vulnerabilities matter to the business.
As AI speeds up how fast vulnerabilities are found and exploited, knowing which ones exist is no longer enough. AI is starting to help defenders prepare fixes, but remediation still lags far behind discovery and exploitation.
Security leaders need to know which exposures could do the most damage to their business, use AI to act on those first and prove the business is safer as a result.
Severity scores can miss the unique business impact.
Most programs rank their work by the Common Vulnerability Scoring System (CVSS), rating each flaw from 0 to 10. It is a useful metric but ignores the infrastructure around the flaw and the fact that few scores ever become real attacks. Of the more than 100,000 new CVEs in 2026 so far, CISA added only 295 as of this writing to its catalog of flaws known to be exploited in the wild.
Severity also ignores what the business depends on. At a bank, a severity-first queue may well rank a 9.8 on the marketing intranet above a 6.5 on the payments platform, even though the payments flaw touches critical infrastructure. The business impact of the 6.5 being exploited is far greater than the inconvenience of the 9.8.
Scores also judge flaws one at a time, while attackers can chain several “medium” issues into a path to a critical asset, none of which would top the queue on its own. Many exposures, like overprivileged identities and open access points, involve no software flaw, so no severity score covers them. In industrial and operational environments, misconfigurations often matter more than any individual CVE.
The remediation cycle can’t keep up.
The gap is widest where defenders use AI least. IBM found that more than half of organizations use AI agents for threat detection and containment, but only 18% apply them to vulnerability management, leaving known exposures open as exploit windows shrink. Verizon found organizations fully remediated only 26% of the vulnerabilities on CISA’s known-exploited list.
The process for turning findings into action was also built for a slower era, relying on point-in-time assessments while environments change daily. By the team these risks are fully resolved, the environment has often shifted and attackers have had weeks to act.
Rather than rethink strategy, many companies spend more. Sixty-four percent of organizations said they plan to increase security spending after a breach, according to IBM’s research. That may close the gaps just exposed, but it says little about whether the business is safer overall. CFOs shouldn’t ask “Did we buy more security?” but “How much did each piece of the growing security budget reduce our exposure?”
The cycle must move from periodic snapshots to a continuous loop in which teams find an exposure, understand its impact, decide whether to remediate, mitigate or accept and verify that choice.
The shift toward context is already underway.
In June 2026, CISA issued a directive requiring federal civilian agencies to weigh whether an asset is publicly exposed, whether the flaw is known to be exploited or can be exploited automatically and whether it gives an attacker partial or total control.
It binds only federal agencies, but it signals where enterprise programs are headed. As I see it, five building blocks make the shift practical, and AI agents can now carry much of the mapping and tracking that once made them too slow:
• A Living Map Of What The Business Can’t Afford To Lose: Know which systems carry revenue, run operations or hold regulated data, who owns them and how they connect. For enterprises with many subsidiaries, the map needs one overarching view of exposure while letting each unit see its own.
• Exploitability In Your Own Environment: Look past the score to the real paths an attacker could take to a critical asset, including chains of “medium” or “low” issues.
• Translation Into Business Impact: Express exposure as financial loss, operational disruption and regulatory consequence and model what an investment would change before committing budget.
• A Defensible Decision For Every Critical Exposure: Record whether each will be mitigated, remediated or accepted, and why.
• Continuous Validation: Confirm that fixes closed the path, and track exposure as the environment changes.
Together, these tie every decision to a business asset and a measurable change in exposure. I should note that my company builds exposure management software, but I believe these strategies apply regardless of which tools you use.
Security That Understands The Business
For years, security has measured success by activity. A business-centered model tracks how much risk has gone down, through exposure of critical assets over time, attack paths closed and verified and time from finding to fix, giving security, finance and the board shared evidence.
Prioritizing by business impact sends the budget to whatever reduces risk most before an incident forces the choice. It also puts the systems the business can’t afford to lose first.
Organizations that tie exposure to business impact can move at attacker speed and still defend their choices.
