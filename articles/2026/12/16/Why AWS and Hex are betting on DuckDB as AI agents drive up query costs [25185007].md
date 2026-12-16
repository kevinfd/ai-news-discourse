---
id: "25185007032923fc"
title: "Why AWS and Hex are betting on DuckDB as AI agents drive up query costs"
url: "https://thenewstack.io/hex-duckdb-agentic-analytics"
link: "https://thenewstack.io/hex-duckdb-agentic-analytics"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-16T00:00:40Z"
published_date: "2026-12-16"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Chris J. Preimesberger"]
language: "en"
summary: "Humans have traditionally provided a natural governor on the cost of data analytics: They can type only so many queries in an afternoon. Artificial intelligence agents have no such limitation, which is wonderful for productivity but potentially disastrous for a company’s data warehouse budget. \n\n For Hex , a San Francisco-based AI analytics platform founded in 2020, the solution involves a…"
tags: ["AI Agents", "AWS re:Invent", "Data", "Databases", "Podcast", "sponsor-amazon-web-services-aws", "Sponsored", "Video"]
orgs: ["Amazon"]
topics: ["agents & coding", "models & research"]
content_source: "summary"
word_count: 650
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Why AWS and Hex are betting on DuckDB as AI agents drive up query costs

The New Stack · Chris J. Preimesberger · 2026-12-16

Humans have traditionally provided a natural governor on the cost of data analytics: They can type only so many queries in an afternoon. Artificial intelligence agents have no such limitation, which is wonderful for productivity but potentially disastrous for a company’s data warehouse budget. 

 For Hex , a San Francisco-based AI analytics platform founded in 2020, the solution involves a fundamental architectural overhaul and a particularly powerful open-source database that happens to be named after a waterfowl. 

 In a conversation with The New Stack Editor-in-Chief Nick Lucchesi this month at AWS re:Invent in Las Vegas, Hex CEO and co-founder Barry McCardel discusses how DuckDB has become foundational to his company’s technology, why AWS’s adoption of the database matters, and how developers can benefit from a new generation of agent-native analytics infrastructure. 

 Rebuilding Hex for an agentic world 

 Earlier this year, McCardel and his engineering team asked themselves a question that probably makes most software company investors uncomfortable: What would they build if they were starting from scratch? 

 The answer was Hex 4.0 , now in public beta, a substantial architectural departure from its predecessor. Rather than continuing to integrate AI capabilities into an existing proprietary data model, Hex rebuilt its platform around code-defined projects. “Everything in Hex now is fully code-defined,” McCardel says. 

 The significance for developers is considerable. AI agents are particularly proficient at manipulating code and working with established software engineering tools. By adopting Git-backed version control, Hex can more readily support branching, version comparisons, and merge conflict resolution without recreating those capabilities from scratch. 

 An agent can even check out an external repository, modify a dbt semantic model, and submit a pull request. Developers can use familiar tools and workflows instead of learning an entirely new set of proprietary interfaces. 

 DuckDB: The little database doing big work 

 McCardel and his co-founders previously worked at Palantir , where large-scale analytical processing involved managing complex distributed Apache Spark infrastructure. 

 Discovering DuckDB challenged their assumptions about how much infrastructure was necessary to achieve impressive analytical performance. 

 “That single-node performance for OLAP was amazing and unlike anything we had ever seen,” McCardel said. 

 Today, DuckDB powers millions of operations daily within Hex, primarily as an in-memory processing and caching layer. 

 When a user or agent executes a substantial data warehouse query, Hex caches the results in Amazon S3. Subsequent queries against that result set can be processed using DuckDB rather than repeatedly accessing the warehouse. 

 This becomes particularly valuable when multiple AI agents explore datasets, test hypotheses and generate additional queries. Hex currently doesn’t even charge customers for those cached queries, McCardel said. 

 AWS’s announcement of a preview of DuckDB support in Amazon Athena further validates this architectural approach. Developers working within the AWS ecosystem could benefit from more economical analytical processing directly against data stored in S3 , potentially reducing infrastructure complexity and dependence on expensive warehouse computing. 

 Reducing the cost of intelligence 

 McCardel sees additional opportunities emerging from combining DuckDB, Apache Iceberg open table formats, and commodity object storage. 

 Querying data directly in S3, rather than relying exclusively on traditional warehouse infrastructure, could substantially change how developers design analytical applications. 

 “We think it’s both the queries and the tokens that sort of feed into the cost of intelligence, and we’re trying really hard to drive both of them down,” McCardel says. 

 Cost efficiency, however, is only part of the equation. Hex also emphasizes governed data access, reviewable analytical artifacts, and transparent data lineage to ensure that AI-generated answers remain trustworthy. 

 Watch the full interview on The New Stack’s YouTube channel to hear McCardel discuss DuckDB’s aptly named Quack protocol, the possibilities of database branching for parallel AI agents and why some long-established assumptions about enterprise data architecture may soon be heading south for the winter. 
 The post Why AWS and Hex are betting on DuckDB as AI agents drive up query costs appeared first on The New Stack .
