---
id: "7e7b805281156561"
title: "Google, Microsoft, and Nvidia already use Velox to speed up data processing. Now, Meta’s handing it to the Linux Foundation."
url: "https://thenewstack.io/meta-velox-linux-foundation"
link: "https://thenewstack.io/meta-velox-linux-foundation"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-08T12:27:27Z"
published_date: "2026-12-08"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Paul Sawers"]
language: "en"
summary: "A slew of technology companies are throwing their weight behind a new foundation that aims to create a vendor-neutral home for a popular open-source project designed to help developers build faster and more efficient data management systems. \n\n Velox , as the project is called, is the handiwork of Meta, which developed the execution engine internally to improve the performance and…"
tags: ["AI", "AI Infrastructure", "Data", "Open Source"]
orgs: ["Meta", "Microsoft", "Google", "Nvidia", "IBM"]
topics: ["models & research", "agents & coding", "chips & infrastructure"]
content_source: "summary"
word_count: 897
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google, Microsoft, and Nvidia already use Velox to speed up data processing. Now, Meta’s handing it to the Linux Foundation.

The New Stack · Paul Sawers · 2026-12-08

A slew of technology companies are throwing their weight behind a new foundation that aims to create a vendor-neutral home for a popular open-source project designed to help developers build faster and more efficient data management systems. 

 Velox , as the project is called, is the handiwork of Meta, which developed the execution engine internally to improve the performance and interoperability of its data management systems before open-sourcing it in 2022 . 

 Now, Meta has handed the project over to the Linux Foundation, which plans to establish a standalone Velox Foundation backed by Microsoft, Google, Nvidia, Uber, and IBM, among others. Pedro Pedreira , software lead at Meta who heads up the Velox project, took to LinkedIn on Monday to reflect on how the project’s success ultimately led to this moment. 

 “The best outcome for an open-source project is when it outgrows the company that created it,” Pedreira writes . “Today, Velox reached that moment.” 

 “The best outcome for an open-source project is when it outgrows the company that created it.” 

 Central to Velox is the notion that different data management systems can share the same underlying processing components, allowing developers to adapt their systems to emerging computational demands without having to rebuild the same technology. And that’s why Pedreira believes the project stands to benefit from a broader pool of engineering expertise. 

 “In an AI era that demands modular, rapidly evolving data systems, giving Velox a neutral home ensures the community can drive shared innovation for decades to come,” Pedreira adds. 

 AI agents change query demands 

 Written in C++, Velox is essentially a library of components that developers can incorporate into existing data systems to handle computationally intensive operations such as filtering, joining, sorting, and aggregating data. By processing data in batches, and exploiting modern processor architectures, Velox promises to improve query performance while reducing the amount of computing resources required. 

 One reason for bringing Velox under independent governance now is the proliferation of AI agents, which can autonomously interrogate enterprise data and issue multiple queries in pursuit of a single task. This has implications for both the performance, and operating costs, of the underlying data infrastructure. 

 Mike Dolan , senior vice president of legal and strategic programs at the Linux Foundation, says that agentic workloads “look very different from human-driven analytics,” insofar as agents generate considerably more queries, often simultaneously, as they explore both structured and unstructured data. Dolan sees an advantage in having the companies confronting these technical challenges tackle them collectively. 

 “That puts a premium on engines that can scale elastically, keep per-query cost and latency low, and adopt new hardware acceleration and data formats without forcing teams to rewrite pipelines,” Dolan tells The New Stack . “Open source has no defined end state, and that is a strength in our opinion.” 

 Finding common ground 

 The companies supporting the new foundation already have considerable commercial interests in Velox. Nvidia’s involvement includes Velox-cuDF , a module that enables Velox users to offload data processing tasks to GPUs . Elsewhere, Google uses the technology in its Lightning Engine for Spark , while Microsoft incorporates it into the native execution engine in Microsoft Fabric . 

 As The New Stack reported back in September , Microsoft is increasingly positioning Fabric as the data underpinning enterprise AI agents, giving them access to everything from historical business metrics to live operational data. 

 In a statement accompanying the Velox Foundation announcement, Arun Ulag , Microsoft’s executive vice president for Azure Data, alluded to the merits of pooling engineering resources around technology that serves a common purpose across the industry. 

 “Open source works best when the hardest problems are solved once and shared by everyone. Velox does that for data processing.” 

 “Open source works best when the hardest problems are solved once and shared by everyone,” Ulag notes. “Velox does that for data processing.” 

 For companies building commercial products on Velox, there is also the question of protecting their long-term engineering investments. 

 “While most of Velox’s component maintainers already work outside of Meta, the Linux Foundation’s neutral governance will ensure that technical strategy and architectural decisions happen entirely in the open,” Dolan says. “That neutrality provides the long-term assurance that the project will never be made proprietary, which is the final catalyst needed to enable deeper, broader engineering investments across the entire industry.” 

 Of course, the foundation will also have to accommodate the priorities of companies that compete with one another across cloud computing, data analytics, and AI infrastructure. Dolan argues that the different technical problems these companies encounter in their own businesses could ultimately benefit everyone using Velox. 

 “Commercial interests can be a catalyst of open source innovation.” 

 “Commercial interests can be a catalyst of open source innovation,” Dolan says. “Each organization has distinct production demands that shape their development priorities. However, that variation can help broaden the project’s scope and accelerate shared advancements. At the same time, neutral governance ensures the technical roadmap stays community-driven rather than skewed toward any single vendor.” 

 While the Linux Foundation has already accepted Meta’s contribution of Velox, it has yet to specify a timeline for setting up the Velox Foundation , which will also house other projects from the wider Velox ecosystem over time. 
 The post Google, Microsoft, and Nvidia already use Velox to speed up data processing. Now, Meta’s handing it to the Linux Foundation. appeared first on The New Stack .
