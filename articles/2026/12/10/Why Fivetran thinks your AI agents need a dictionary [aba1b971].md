---
id: "aba1b971d1c07234"
title: "Why Fivetran thinks your AI agents need a dictionary"
url: "https://thenewstack.io/anjan-kundavaram-fivetran-interview"
link: "https://thenewstack.io/anjan-kundavaram-fivetran-interview"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-10T19:04:38Z"
published_date: "2026-12-10"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Chris J. Preimesberger"]
language: "en"
summary: "An AI agent can generate a beautiful business dashboard in about 10 seconds. Whether the numbers on that dashboard bear any resemblance to financial reality is another matter entirely. \n\n That distinction is at the heart of the strategy behind the combination of Fivetran and dbt Labs , two established players in the modern data stack that are now positioning themselves as foundational…"
tags: ["AI Agents", "AI Infrastructure", "Data", "Podcast", "sponsor-fivetran", "sponsored-post", "Video"]
orgs: ["Amazon"]
topics: ["agents & coding", "business & funding"]
content_source: "summary"
word_count: 732
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Why Fivetran thinks your AI agents need a dictionary

The New Stack · Chris J. Preimesberger · 2026-12-10

An AI agent can generate a beautiful business dashboard in about 10 seconds. Whether the numbers on that dashboard bear any resemblance to financial reality is another matter entirely. 

 That distinction is at the heart of the strategy behind the combination of Fivetran and dbt Labs , two established players in the modern data stack that are now positioning themselves as foundational infrastructure providers for the agentic AI era. 

 Fivetran and dbt Labs completed an all-stock merger on June 1 to build an open data infrastructure layer for analytics and AI agents, with the combined company aligning under the Fivetran name in November 2026.  

 In a conversation with The New Stack Editor-in-Chief Nick Lucchesi last week at AWS re:Invent in Las Vegas, Anjan Kundavaram , chief product officer of the combined company, explains how bringing data movement, transformation, and semantic modeling together can help developers deliver reliable business intelligence and AI applications without sending their infrastructure budgets into orbit. 

 Semantic modeling defines what data means in plain business or real-world terms, serving as a translation layer between raw database tables and the people, reports, or AI tools querying them.  

 Bringing the modern data stack together 

 Fivetran and dbt Labs were complementary technologies long before their merger. According to Kundavaram, the companies already shared nearly 3,000 paying customers. 

 Fivetran automates data extraction and loading from disparate applications and databases, while dbt handles the transformation, modeling, and organization of that information into usable business data. “I call them the OGs of the modern data stack,” Kundavaram says. 

 For organizations such as Zendesk , which uses dbt, the combined technologies offer an architectural foundation for turning operational information into actionable intelligence. Developers could bring customer support interactions, sales records, product usage metrics and other business information together, then transform that data into consistent, reusable models for reporting and AI applications. 

 The combined company’s vision also incorporates Apache Iceberg as an independent storage layer, enabling developers to work with multiple compute engines, including Snowflake , Databricks and DuckDB , without necessarily committing their entire data architecture to one vendor. 

 Teaching AI agents to speak the same language 

 One of the more consequential challenges facing enterprise AI developers is ensuring that agents understand business terminology consistently. 

 Revenue, for example, might mean something different to a salesperson, a product manager, and a finance executive. Now imagine hundreds of AI agents independently interpreting those definitions. 

 “Think of the semantic layer as the dictionary for your data.” 

 Kundavaram advocates establishing a curated semantic layer that gives agents authoritative business definitions and directs them to the right data sources. “Think of the semantic layer as the dictionary for your data,” Kundavaram said. 

 The company is developing enhancements to MetricFlow , its semantic layer technology, to accommodate agentic workloads across fragmented data infrastructure. The financial implications are substantial. Kundavaram recounted a conversation with a Fortune 500 data executive whose serving-layer costs had tripled after introducing AI agents to only a handful of business units. 

 A well-designed semantic layer, Kundavaram said, can cut data-related LLM bills by half or more by eliminating unnecessary exploration and letting developers use less expensive models where appropriate. 

 Not every database query, as he humorously observes, requires the computational equivalent of “driving a Lamborghini to the grocery store.” 

 From writing pipelines to managing AI agents 

 Perhaps the most provocative part of the conversation concerned the evolving responsibilities of data engineers themselves. 

 Kundavaram envisions background agents increasingly handling pipeline development, dashboard creation, and routine engineering tasks originating in project management systems such as Jira and Notion. 

 “Every engineer or every data person is in charge of their little factory.” 

 Human engineers, meanwhile, will spend more time gathering business context, defining requirements, and developing evaluations, or evals, that systematically test whether agents produce accurate results. “Every engineer or every data person is in charge of their little factory,” Kundavaram said. 

 Rather than diminishing the importance of data engineering, this evolution could make data teams considerably more strategic to enterprise decision-making. 

 Watch the full interview on The New Stack’s YouTube channel to hear Kundavaram discuss the economics of agentic AI, the importance of open data infrastructure and why tomorrow’s most productive data engineers may spend considerably less time writing code and considerably more time making sure their AI colleagues know what they’re doing. 
 The post Why Fivetran thinks your AI agents need a dictionary appeared first on The New Stack .
