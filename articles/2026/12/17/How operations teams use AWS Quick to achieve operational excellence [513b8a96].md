---
id: "513b8a967fa29782"
title: "How operations teams use AWS Quick to achieve operational excellence"
url: "https://aws.amazon.com/blogs/machine-learning/how-operations-teams-use-aws-quick-to-achieve-operational-excellence"
link: "https://aws.amazon.com/blogs/machine-learning/how-operations-teams-use-aws-quick-to-achieve-operational-excellence"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-17T18:12:48Z"
published_date: "2026-12-17"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Michael Griffiths"]
language: "en"
summary: "In operations, teams manage data across multiple disconnected systems. Equipment performance lives in one dashboard, delivery metrics in another, compliance records in a third. Straightforward questions from leadership take days to answer because someone has to pull the data from each source and assemble it by hand. Teams have an abundance of information but no single place to access it. \n In…"
tags: ["AWS Quick", "Intermediate (200)", "Thought Leadership"]
orgs: ["Amazon", "Microsoft"]
topics: ["agents & coding"]
content_source: "fulltext"
word_count: 1225
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# How operations teams use AWS Quick to achieve operational excellence

AWS Machine Learning Blog · Michael Griffiths · 2026-12-17

Artificial Intelligence
How operations teams use AWS Quick to achieve operational excellence
In operations, teams manage data across multiple disconnected systems. Equipment performance lives in one dashboard, delivery metrics in another, compliance records in a third. Straightforward questions from leadership take days to answer because someone has to pull the data from each source and assemble it by hand. Teams have an abundance of information but no single place to access it.
In this post, we describe how AWS Quick helps operations teams achieve operational excellence in three areas. Quick automates the multi-step work between systems, including threshold monitoring and alerting. It assembles and delivers operational reports on a schedule. It also answers questions from your team’s collective knowledge in natural language.
The following video shows how an Amazon supply chain team uses flows, agents, and knowledge spaces to automate its daily operations.
Automate the work that slows you down
Most operational delays happen in the handoffs between systems. This section shows how automated flows take over those handoffs, including the monitoring that triggers them.
The challenge: More time on process than on progress
Operations managers spend much of their time on approval workflows, exception handling, and cross-team coordination. Rush orders, supplier delays, shift handovers, and compliance escalations each involve multiple systems, people, and steps. The core workflow moves slowly because someone has to bridge each gap between tools by hand.
The solution: Automated flows that handle the steps between systems
With AWS Quick Flows, you can define multi-step processes in natural language. For example, you can ask Quick to extract equipment performance metrics daily, flag threshold violations, and alert the operations team. Quick builds a step-by-step workflow that runs on a schedule or on demand.
Flows connect your dashboards, ticketing systems, email, Slack, and knowledge bases into one sequence. When a metric crosses a threshold, Quick can create a ServiceNow ticket and route it to the right team. When a shift ends, Quick can compile handover notes from several sources before the next team starts.
One internal Amazon facility operations team uses a flow like this to monitor sorter equipment, and estimates that it saves the team about 10 hours each week. An internal Amazon supply chain team built 10 flows for speed tracking, flash reports, and metric extraction. The team reports that these flows replaced 15–20 hours of manual work each week.
Operational reporting in minutes, not hours
Reporting is where disconnected data costs operations teams the most time. This section shows how Quick assembles and delivers the reports leadership relies on.
The challenge: Reports that arrive too late to matter
Program managers can spend several hours each week pulling numbers from multiple systems, adding context from historical documents, and formatting the results for leadership. The data sits across AWS Quick Sight dashboards, databases, and documents with no unified view. By the time the report lands, the numbers are stale and the opportunity to course-correct has passed.
The solution: Reports that assemble and deliver themselves
Quick pulls metrics from your dashboards and accounts for external factors such as weather and regional holidays. It then identifies what caused a deviation and formats a structured executive summary with tables, trend lines, root cause analysis, and recommended actions.
Ask: “What drove the drop in on-time delivery this week?” Quick draws on Quick Sight, operational logs, and supporting documents to pinpoint the specific issue. To make the report repeatable, configure a flow to compile and distribute it daily or weekly, so insights arrive before the meeting starts.
Internal Amazon teams use this approach for Weekly Business Reviews. Their flow extracts site-level metrics, identifies the 10 lowest-performing sites, and adds on-ground remarks from Microsoft SharePoint. The teams estimate that it saves about 100 hours of manual compilation each week across the organization.
The following video shows how to configure a flow that queries a dashboard daily, formats the results into a report, and sends it by email after a human approval step.
Expert answers in seconds, not days
When something breaks, the answer usually exists somewhere in your organization. This section shows how Quick makes that knowledge available on demand.
The challenge: Knowledge scattered across too many places
Equipment failures and compliance questions demand immediate answers. The information that resolves them is spread across maintenance logs, standard operating procedures (SOPs), troubleshooting guides, event histories, and training material in different systems. Aderant found that its engineers spent 30–45 minutes per task searching across systems. Much of the remaining knowledge is undocumented and sits with a few specialists who aren’t always available.
The solution: Ask once, get the full picture
Quick Spaces bring your datasets, dashboards, policies, SOPs, and reference guides into one curated hub. Attach a Quick Chat Agent to that space, and your team can ask questions about your entire operation in natural language.
Ask: “What’s causing the pressure drop in line 3?” Quick searches your maintenance logs, equipment manuals, and event history to return troubleshooting steps grounded in your operational context. Junior team members get the same institutional knowledge as veterans. They can also draft escalation email messages, create tickets, or update records from the same conversation.
Customer spotlight: Aderant
Aderant is a global legal technology company. Its 38-person Cloud Engineering team supports more than 200 daily tickets with round-the-clock global coverage. The team deployed Quick to automate monitoring and knowledge retrieval, with the following results:
- 90% faster cross-system search, from 30–45 minutes to 3–5 minutes.
- 95% adoption across the engineering team.
- Client history research in 2–3 minutes, down from 2–4 hours.
- 3x documentation output, with the article backlog cut from more than 40 items to fewer than 10.
- 60–70% faster root cause analysis.
How Quick works for operations teams
The following video shows how operations teams use Quick to monitor equipment metrics, create tickets automatically when anomalies appear, and get troubleshooting guidance in one place.
Integrations with your operations tools
Quick integrates with ServiceNow, Jira, PagerDuty, Slack, Microsoft Teams, and Outlook, among others. It also connects to AWS data services, including Quick Sight, Amazon Simple Storage Service (Amazon S3), Amazon Relational Database Service (Amazon RDS), Amazon Redshift, AWS Lake Formation, and Amazon Athena. You can add other systems through Model Context Protocol (MCP) and OpenAPI as your needs evolve.
Custom agents for operations workflows
You can build agents tailored to your equipment, processes, and performance benchmarks. For example, an Operations Advisor agent can combine live key performance indicator (KPI) data, compliance documentation, and troubleshooting guidance in one conversation.
Security and compliance built on AWS
Your data stays in your environment. Quick runs on the same AWS security and compliance infrastructure that your workloads already use. Quick doesn’t use queries or answers to train external models, and role-based access controls limit each user to the data they are authorized to see.
From execution to strategy
You already have enough dashboards. What you’re missing is a way to make them work as one. Operational excellence starts when automation handles the repetitive work, reporting delivers itself on schedule, and knowledge is available the moment it’s needed. Quick connects the tools you already have so your team spends less time assembling data and more time acting on it.
Get started with Quick for your operations team today.
Explore Quick for Operations | Get started using Quick | See how Amazon and customers are using Quick
