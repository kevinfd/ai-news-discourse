---
id: "93a42d284e0e958a"
title: "How InfluxDB takes physical AI to the cloud — and into the future"
url: "https://thenewstack.io/influxdata-ceo-evan-kaplan-interview"
link: "https://thenewstack.io/influxdata-ceo-evan-kaplan-interview"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-08T17:58:11Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Chris J. Preimesberger"]
language: "en"
summary: "Knowing what happened inside a piece of industrial equipment 30 minutes ago is useful. Knowing what is likely to happen 30 minutes from now is way more valuable, particularly if the equipment in question is an aircraft engine, an electrical grid, or a multimillion-dollar manufacturing system. \n\n That distinction is helping drive the evolution of InfluxData , the company behind the open-source…"
tags: ["AWS re:Invent", "Cloud Services", "Databases", "Podcast", "sponsor-influxdata", "sponsored-podcast", "Video"]
orgs: ["Amazon", "Microsoft", "Google", "Waymo"]
topics: ["chips & infrastructure", "agents & coding", "models & research", "robotics & autonomy"]
content_source: "summary"
word_count: 670
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# How InfluxDB takes physical AI to the cloud — and into the future

The New Stack · Chris J. Preimesberger · 2026-12-08

Knowing what happened inside a piece of industrial equipment 30 minutes ago is useful. Knowing what is likely to happen 30 minutes from now is way more valuable, particularly if the equipment in question is an aircraft engine, an electrical grid, or a multimillion-dollar manufacturing system. 

 That distinction is helping drive the evolution of InfluxData , the company behind the open-source time series database InfluxDB , as it expands its cloud footprint and brings AI-powered forecasting closer to the data developers already collect. 

 In a conversation last week with The New Stack Editor-in-Chief Nick Lucchesi at AWS re:Invent , CEO Evan Kaplan discussed the December 8 launch of InfluxDB 3 Cloud , an expanding partnership with Amazon Web Services , and the increasingly sophisticated data infrastructure requirements of physical AI. 

 A cloud of its own 

 InfluxDB 3 Cloud represents an important strategic step for InfluxData, Kaplan tells TNS. Although AWS already offers InfluxDB through its Amazon Timestream service, the new company-operated offering enables InfluxData to deliver its technology across hyperscalers using its own control plane, targeting Microsoft Azure and eventually Google Cloud . 

 Underneath the service is a columnar database architecture featuring native SQL support, unlimited cardinality, and an object storage foundation. The architecture is designed to improve long-term analytical query performance while retaining the high-speed capabilities that characterized earlier generations of InfluxDB, Kaplan says. 

 For developers, the proposition is straightforward: Spend less time operating databases and more time building applications that use them. 

 “The cloud stuff is we control the stack, so we can simplify all parts of it, and so it’s pretty efficient,” Kaplan says. 

 The offering complements rather than replaces Amazon Timestream for InfluxDB. Kaplan characterized the AWS relationship as unusually collaborative, noting that Amazon elected to partner with InfluxData rather than simply appropriate its open-source technology and build a competing service. 

 When dashboards start looking ahead 

 Perhaps the more intriguing development for developers is the announcement that AWS plans to bring Amazon’s Chronos-2 forecasting model to Timestream for InfluxDB. 

 Chronos-2 enables zero-shot time series forecasting , meaning developers can generate predictions from existing time series data without training a dedicated model for each dataset, Kaplan says. The integration could transform conventional operational dashboards from retrospective reporting tools into forward-looking decision-support systems, complete with forecasts and associated confidence levels. 

 “Imagine if you could look at a dashboard with a high confidence forecasting level, and you can see the conditions now are just fine, but the conditions in 32 minutes look like they could be pretty grim,” Kaplan says. 

 For developers building predictive maintenance applications, infrastructure monitoring systems or autonomous industrial agents, this capability could significantly lower the barrier to incorporating forecasting into operational workflows. After all, a dashboard that tells you a machine has failed is informative. One that gives you enough warning to prevent the failure might actually pay for itself. 

 The data infrastructure behind physical AI 

 Kaplan sees these developments as part of a larger transition from conventional internet of things (IoT) architectures to physical and industrial AI. 

 Customers are deploying more sensors, collecting measurements at increasingly granular intervals — sometimes at submillisecond frequencies — and expecting that information to be queryable almost immediately. 

 Higher-resolution data can help developers build more precise models of physical systems, supporting increasingly reliable autonomous decision-making. That matters enormously in robotics, aerospace, energy production and industrial manufacturing, where an AI hallucination could have consequences considerably more serious than an embarrassing chatbot response. 

 “There is an imperative across all economic sectors,” Kaplan says. 

 Generative AI, sophisticated forecasting models and agentic workflows are accelerating what Kaplan describes as the journey toward lights-out operations. 

 Watch the full interview on The New Stack’s YouTube channel for Kaplan’s perspective on the future of autonomous systems, why riding in a driverless Waymo changed his own thinking about AI, and how developers can help bring intelligence to the machinery that keeps the physical world running. 
 The post How InfluxDB takes physical AI to the cloud — and into the future appeared first on The New Stack .
