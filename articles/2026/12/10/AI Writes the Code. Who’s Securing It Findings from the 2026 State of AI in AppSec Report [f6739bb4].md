---
id: "f6739bb477d509c1"
title: "AI Writes the Code. Who’s Securing It? Findings from the 2026 State of AI in AppSec Report"
url: "https://marktechpost.com/2026/12/10/mend-io-2026-state-of-ai-in-appsec-report"
link: "https://marktechpost.com/2026/12/10/mend-io-2026-state-of-ai-in-appsec-report"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-10T15:32:23Z"
published_date: "2026-12-10"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "AI coding assistants and agents now produce a large share of production code. For most teams, that shift moved faster than the security process around it. A new survey-based report from Mend.io puts numbers on the gap. \n\n The 2026 State of AI in AppSec report surveyed 500 security practitioners responsible for software development. All were full-time employees at manager level or above. Sago ran…"
tags: ["AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Promote", "Security", "Software Engineering", "Sponsored", "Staff", "Tech News"]
orgs: []
topics: ["agents & coding", "policy & regulation", "products & launches", "models & research"]
content_source: "summary"
word_count: 1147
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# AI Writes the Code. Who’s Securing It? Findings from the 2026 State of AI in AppSec Report

MarkTechPost · Asif Razzaq · 2026-12-10

AI coding assistants and agents now produce a large share of production code. For most teams, that shift moved faster than the security process around it. A new survey-based report from Mend.io puts numbers on the gap. 

 The 2026 State of AI in AppSec report surveyed 500 security practitioners responsible for software development. All were full-time employees at manager level or above. Sago ran the panel, and responses came in between September 30 and October 4, 2026. 

 The key takeaway: 70% of organizations say AI writes or substantially modifies at least a quarter of their production code. For 32%, it is half or more. And 77% say their developers use AI assistants or coding agents. 

 Key takeaways 

 84% ship more code since adopting AI tools, and 77% also see more security findings. 

 83% say they close findings better, yet 50% report a larger backlog than a year ago. 

 Heavy AI adopters clear findings faster: 71% close at least half their findings within 90 days, vs. 28% of light adopters. 

 AppSec owns AI feature security at 12% of organizations, and AI policy at 5%. 

 Only 28% use tools to find shadow AI, and 20% say their controls are easy to bypass. 

 1. The productivity gains are real, and so is the security bill 

 Respondents were asked what changed since their organization adopted AI tools. The answers split cleanly into gains and costs. 

 Since adopting AI tools Share of respondents Higher code production 84% More frequent releases 72% More security findings 77% More applications to maintain 77% More dependencies 68% Heavier remediation workload 59% 

 The pattern is simple. More code means more attack surface. Each new service brings packages, transitive dependencies and configuration that someone has to scan and patch. 

 Teams are hiring to keep up. 69% saw security or AppSec headcount rise, and 60% saw engineering headcount rise. 

 2. Backlogs are growing despite better remediation 

 83% say their ability to close findings has improved. Tooling, automation and AI-assisted fixes are doing real work. 

 But 50% say unresolved findings grew over the past 12 months. Only 24% say their backlog shrank. 

 Both things can be true at once. Remediation capacity is rising, but intake is rising faster. A team can close more findings every quarter and still fall behind. 

 Speed on critical issues separates the two groups. Among organizations that shrank their backlog, Organizations that shrank their backlog fix 44% of critical vulnerabilities within 24 hours. Those whose backlog grew fix 24%. 

 3. Heavy AI adopters clear findings faster 

 The report splits respondents into leaders and laggards. For leaders, AI writes or substantially modifies at least half of production code. For laggards, AI accounts for less than a quarter. 

 Leaders close the loop faster. 71% of leaders close at least half their security findings within 90 days. Only 28% of laggards do the same. In the report’s measure, a finding counts if it is closed, waived or formally accepted. 

 Leaders also carry more exposure: 

 40% let AI generate code without human approval, vs. 19% of laggards. 

 60% investigated a confirmed incident partly tied to attacker use of AI, vs. 28% of laggards. 

 46% saw security headcount rise, vs. 17% of laggards. 

 One reading of the data: heavy adoption forces operational maturity. Teams shipping mostly AI-written code cannot rely on manual triage. The volume pushes them toward process, staff and automation. 

 4. Who owns AI security? 

 AppSec teams hold primary responsibility for securing AI features at only 12% of organizations. For AI policy and governance, the figure drops to 5%. 

 Central technology teams lead instead. They own AI feature security at 52% of organizations and AI policy at 40%. When an AI system leaks data or takes an unsafe action, 35% assign it mainly to central technology teams. Just 8% assign it to AppSec. 

 For AI and ML engineers, this has practical effects. Decisions on models, providers, tool permissions and agent autonomy often happen without the vulnerability management team. Security review then arrives late in the cycle. 

 There is also a perception gap inside organizations. Upper management is more confident than the managers below them: 

 Measure Upper management Managers Involved in application and product security decisions 83% 65% Dedicated AI/LLM security scanner 55% 40% Written AI policy 60% 48% AI controls are complete and current 66% 53% 

 5. Governance gaps 

 On paper, most organizations have the basics. 56% have a written AI policy, and 55% have an AI incident response plan. 51% have a formal approval process. 

 Enforcement is weaker. 62% say a technical control can block unapproved AI features. But 20% say those controls are easy to bypass, and 13% have advisory controls that warn but don’t block. 

 Visibility is the larger gap. Only 28% use tools to discover shadow AI assets, and only 32% can produce an audit record. Meanwhile, 26% say non-professional developers build apps, automations or AI agents. 

 Release decisions show the same weakness. Consider a critical vulnerability that cannot be fixed before release: 

 31% apply compensating controls. 

 22% delay or block the release. 

 21% formally accept the risk. 

 25% have no defined response, or defer the issue informally. 

 External pressure is the main driver of governance work. 64% cite federal or state AI or privacy laws, 48% cite sector regulation and 48% cite customer contracts. Only 41% cite internal policy alone. 

 6. Five priorities for securing AI-assisted development 

 The report closes with 5 recommendations. Here is what each means in practice: 

 Measure risk disposition, not scanning activity: Track how findings get resolved. Use a 90-day benchmark for routine findings, and much shorter deadlines for exploitable, internet-facing ones. 

 Give AppSec a seat at the table: Involve security before models, providers and agent permissions are set. 

 Find your shadow AI assets: Keep a living inventory of AI assets, with an owner and a risk level for each. 

 Make controls enforceable and auditable: Enforce least-privilege tool access, and keep durable records. 

 Budget for growth: Plan for more tooling, automation and practitioner capacity. 

 Securing both the code layer and the AI layer 

 AI-assisted development creates two kinds of risk. The code layer holds AI-written source, open source packages and containers. The AI layer holds the models, system prompts, agents and MCP servers inside the application. 

 Mend.io, which produced the report, covers both layers. Mend AppSec provides SAST, SCA and container scanning for the code layer. Mend AI adds an AI-BOM, shadow AI discovery, red teaming and runtime guardrails for AI components. 

 Read the full report 

 The full report includes the complete data on workload, remediation, ownership and governance. It also has the full leader vs. laggard breakdown. 

 Download the 2026 State of AI in AppSec report 

 Thanks to the Mend.io team for the thought leadership / resources for this article. This article is sponsored . 
 The post AI Writes the Code. Who’s Securing It? Findings from the 2026 State of AI in AppSec Report appeared first on MarkTechPost .
