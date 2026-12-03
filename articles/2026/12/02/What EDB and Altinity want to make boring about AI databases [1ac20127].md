---
id: "1ac20127879c1a0a"
title: "What EDB and Altinity want to make boring about AI databases"
url: "https://thenewstack.io/edb-altinity-postgres-clickhouse-kubecon"
link: "https://thenewstack.io/edb-altinity-postgres-clickhouse-kubecon"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-02T17:25:00Z"
published_date: "2026-12-02"
collected_at: "2026-12-03T13:06:55Z"
authors: ["Chris J. Preimesberger"]
language: "en"
summary: "An AI agent can help a developer build a dashboard in an afternoon. The database behind it still has to answer the query, enforce access rules, and be there tomorrow. That’s the kind of boring task developers can get behind, especially when they’re on call. \n\n Robert Hodges , former CEO of Altinity and now Enterprise Database’s (EDB) senior vice president for real-time analytics, spoke with The…"
tags: ["AI", "AI Agents", "Databases", "Kubernetes", "Podcast", "sponsor-enterprisedb", "Sponsored", "sponsored-podcast", "Video"]
orgs: []
topics: ["agents & coding", "products & launches", "models & research", "business & funding"]
content_source: "summary"
word_count: 642
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# What EDB and Altinity want to make boring about AI databases

The New Stack · Chris J. Preimesberger · 2026-12-02

An AI agent can help a developer build a dashboard in an afternoon. The database behind it still has to answer the query, enforce access rules, and be there tomorrow. That’s the kind of boring task developers can get behind, especially when they’re on call. 

 Robert Hodges , former CEO of Altinity and now Enterprise Database’s (EDB) senior vice president for real-time analytics, spoke with The New Stack’s Frederic Lardinois at the recent KubeCon + CloudNativeCon in Salt Lake City. EDB architect Todd Willey joined him. EDB’s acquisition of Altinity had closed eight days earlier in November, putting a longtime Postgres company and a specialist in ClickHouse support and cloud services under the same roof. 

 The pairing lets developers think about two familiar jobs together. Postgres can handle the transactions that keep an application running. ClickHouse can answer analytical questions across large volumes of data, including the events that the application generates. 

 “Boring for them (agents), fun for us.” 

 As agents begin to query those systems directly, Willey and Hodges see an opportunity to govern access across both while letting each engine do the work it’s suited for. 

 “Boring for them (agents), fun for us,” Hodges told TNS about the common procedure of building and maintaining a dashboard. 

 Two database engines, one familiar platform 

 For Willey, the attraction of running Postgres on Kubernetes starts with the time between having an idea and having a database to try it on. 

 “I’m creating databases kind of as needed without a lot of pre-planning upfront,” Willey said.  

 CloudNativePG , the Kubernetes operator for Postgres, lets teams offer that capability as a service so every application developer doesn’t have to figure out how to operate a database. 

 In our interview, Willey discusses the project’s move to CNCF incubation and EDB’s announcement of Klio , an open-source backup tool designed to bring a near-zero recovery point objective to the operator. The goal is to minimize how much recent data a team might lose when it has to restore a database. 

 Hodges tells a parallel story: Altinity began building its open-source ClickHouse operator in 2019 after a financial services customer asked for Kubernetes support. Altinity later used the operator in its own cloud. For developers and platform teams, that shared Kubernetes approach becomes quite important when a workload moves between clouds — or when sensitive data must stay inside a customer’s network. 

 The work behind a predictable upgrade 

 A database that agents can reach is only as useful as the controls around it. Willey also speaks on the importance of bringing multiple engines and access methods under common governance, so teams can tell where data came from, who is allowed to use it, and why. 

 Hodges sees an upside for users who can ask an agent to query source data and build a dashboard without first becoming SQL specialists. Someone still has to decide which data that agent can see. 

 The duo also get into the less glamorous work of delivering security fixes. For enterprise teams, a fast patch release is only one part of the job. They also need to know how to roll out the update safely and how to roll it back if something breaks. Hodges says Altinity spent years investing in the build system it leaned on when vulnerability reports surged. 

 “To move fast takes a really, really long time.” 

 “To move fast takes a really, really long time,” Hodges said, with that irony not lost on him. 

 Watch the full interview on The New Stack’s YouTube channel to hear how Altinity learned to run ClickHouse on Kubernetes, what Willey and Hodges want to bring together across the two database ecosystems, and why the rise of agent-built applications makes predictable database operations more valuable. 
 The post What EDB and Altinity want to make boring about AI databases appeared first on The New Stack .
