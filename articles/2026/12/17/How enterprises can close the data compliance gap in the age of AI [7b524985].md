---
id: "7b524985e48d2667"
title: "How enterprises can close the data compliance gap in the age of AI"
url: "https://thenewstack.io/data-masking-compliance-exceptions"
link: "https://thenewstack.io/data-masking-compliance-exceptions"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-17T19:50:04Z"
published_date: "2026-12-17"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Brian Muskoff"]
language: "en"
summary: "Most large enterprises aren’t short on data privacy policy. They have formal mandates, established compliance programs, and leaders who understand what’s at stake. Yet while 99% of organizations have a data masking mandate for non-production environments, 84% still allow compliance exceptions, and many have experienced breaches or audit failures. \n\n The cause doesn’t appear to be a lack of…"
tags: ["Compliance", "Data", "Security", "sponsor-perforce", "sponsored-post-contributed"]
orgs: ["EU"]
topics: ["policy & regulation", "models & research", "products & launches", "business & funding"]
content_source: "summary"
word_count: 1356
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# How enterprises can close the data compliance gap in the age of AI

The New Stack · Brian Muskoff · 2026-12-17

Most large enterprises aren’t short on data privacy policy. They have formal mandates, established compliance programs, and leaders who understand what’s at stake. Yet while 99% of organizations have a data masking mandate for non-production environments, 84% still allow compliance exceptions, and many have experienced breaches or audit failures. 

 The cause doesn’t appear to be a lack of awareness or intent. It’s a gap between what policies require and what happens as data moves through real workflows, and that gap is widening as data spreads across more environments and teams. It’s only going to get worse in 2027 as more organizations expand their use of AI in software development and testing.  

 The good news is that the gap is fixable. Organizations that close it make protected data as fast and realistic as the real thing, and they automate enforcement, so it scales with the data.  

 Let’s look at where policy breaks down and four practices that help. 

 Having a policy isn’t the same as applying it 

 By “non-production,” we mean the development, testing, staging, analytics, and AI/ML environments where teams work with production-like data. In Perforce Delphix’s 2026 State of Data Compliance and Security Report , from a survey of 518 enterprise leaders, every organization said it holds regulated data in these environments. PCI DSS (60%) and GDPR (41%) lead the list, followed by CCPA (26%), LGPD (21%), and the EU AI Act (14%). Many organizations answer to several at once. 

 The rules exist, and the obligations are understood. The harder challenge is making sure protections are applied consistently across real-world workflows, where deadlines, tooling, and data needs vary from team to team. 

 Leaders see the risk clearly, and many have already felt it 

 As organizations scale development, analytics, and AI initiatives, they create more copies of sensitive data in non-production environments. These environments often mirror production systems, but they’re typically accessed by more people and governed by fewer controls. Every additional copy widens the exposure footprint. 

 Leaders recognize this. In the survey, 84% said they’re concerned about the expanded exposure footprint in non-production environments. They’re also concerned about what could follow: 77% worry about data breaches and theft, and 74% about audit issues or failures. 

 Those worries reflect real experience. 43% of respondents have had audit failures in non-production, and 34% have had breaches or theft. 

 Awareness, then, isn’t the missing piece. Leaders understand the risk, have mandates in place, and are worried about the consequences, yet outcomes still don’t follow. 

 In 2027, that gap gets harder to live with. As data volumes and the speed of development keep climbing, inconsistencies that are manageable today will become next year’s audit findings and exposures. 

 Where policy gives way: compliance exceptions 

 The sharpest tension sits between two numbers: 99% with mandates, 84% allowing exceptions. 

 Exceptions are rarely carelessness. They tend to be rational decisions made under delivery pressure. When a team needs data to reproduce a defect or validate a release, and protected data is slow to arrive or doesn’t behave like the real thing, the easiest path is to ask for an exception. 

 Exceptions are rarely carelessness. They tend to be rational decisions made under delivery pressure. 

 Respondents’ stated barriers explain why. The top reasons organizations don’t protect all sensitive data in non-production were concerns about data quality (24%) and the effort involved (23%). Leaders worry that protecting data will make it less realistic and undermine testing and analytics, and they see it as a heavy lift across many systems. Downstream data consumers push back for the same reasons, and that pushback often turns a firm mandate into a negotiated exception. 

 Organizations can respond by tightening rules and adding approvals… or they can ask why exceptions are so attractive and remove the barriers. 

 “Organizations can respond by tightening rules and adding approvals… or they can ask why exceptions are so attractive and remove the barriers.” 

 Scale is making the problem harder 

 Sensitive data in non-production is growing: 57% of respondents said volumes increased over the past year. They pointed to increased use of non-production environments (31%) and greater use of data for decision-making (30%). 

 More environments mean more copies of data, and each copy is another place a policy has to hold. More teams mean more people with access. Faster release cycles and analytics initiatives raise demand for realistic, production-like data, which makes the quality concerns above more pressing. 

 A manual, review-heavy approach can work with a handful of environments and a predictable cadence. It strains as copies multiply and refresh cycles accelerate. Every added environment is another opportunity for inconsistency, and inconsistency is where exceptions, audit findings, and exposure come from. 

 AI amplifies the gap 

 AI is an accelerant here. The numbers mirror the broader pattern almost exactly. Among respondents, 86% have a data privacy mandate for AI, ML, and analytics workflows, and 98% are confident they can protect sensitive data in AI workflows. Yet 68% are concerned about data leaks in AI/ML development, and 62% about theft or breach of model training data. More than half also worry about unauthorized access (53%) and re-identification of personal data (51%). 

 AI increases demand for data, adds new places data lives, and, with agentic development, raises the speed and autonomy of data access. Once personal data is inside a model, organizations have limited control over what happens to it, so consistent protection upstream matters more. 

 AI is exposing long-standing gaps in how protections get applied, not creating them. 

 But the weaknesses were there before. AI is exposing long-standing gaps in how protections get applied, not creating them. 

 From intention to execution 

 If the problem were a lack of policy, the fix would be more policy. The research suggests organizations should instead ask whether protections are able to be applied consistently and whether data can be accessed by downstream teams quickly enough.  

 The cost of inconsistent data protection will only grow as we move into 2027, so the time to close that gap is now. 

 A few questions can help: 

 How often are exceptions granted, where, and why? Treat them as data on where the program is under strain. 

 Is trusted data as easy to get as original data? When compliant data is slow or degraded, people route around it. 

 Does enforcement scale with the data? Controls that depend on manual steps weaken as environments, copies, and automated consumers multiply. 

 Four practices that close the gap 

 Closing the gap involves making the compliant path the easy path, so teams have no reason to go around it. These practices follow from the barriers respondents described: 

 Find sensitive data automatically. Manual inventories miss data and add to the effort that 23% of respondents cited as a barrier. Automated discovery that profiles environments for sensitive data gives protection a complete starting point. 

 Mask in ways that keep data realistic. Data quality was the top barrier (24%), and the fear is justified when masking breaks relationships between records. Masking that preserves referential integrity across databases keeps test and analytics results trustworthy, which takes away the main argument for compliance exceptions. 

 Enable self-service delivery of compliant data. If compliant data takes too long to get, people will keep asking for exceptions. Automate masking and delivery so a protected copy is available on demand, on the same timeline as development and analytics. 

 Prove data stays protected everywhere it goes, including AI. Data lives across legacy databases, cloud platforms, and analytics systems, and protected copies get cloned into new sandboxes and pipelines. Follow sensitive data downstream, flag exposure the moment it appears, and capture evidence that masking actually changed the data, not just that the job ran. Extend the same controls upstream of AI/ML and agentic workflows, where little can be undone once data enters a model. 

 The next phase of data privacy compliance is about closing the distance between intention and execution as data usage scales across traditional and AI-driven workflows. Most organizations already know what they need to protect. The work ahead is making sure it stays protected when it matters. 
 The post How enterprises can close the data compliance gap in the age of AI appeared first on The New Stack .
