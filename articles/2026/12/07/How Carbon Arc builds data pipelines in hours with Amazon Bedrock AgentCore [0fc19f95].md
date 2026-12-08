---
id: "0fc19f959561cd4a"
title: "How Carbon Arc builds data pipelines in hours with Amazon Bedrock AgentCore"
url: "https://aws.amazon.com/blogs/machine-learning/how-carbon-arc-builds-data-pipelines-in-hours-with-amazon-bedrock-agentcore"
link: "https://aws.amazon.com/blogs/machine-learning/how-carbon-arc-builds-data-pipelines-in-hours-with-amazon-bedrock-agentcore"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-07T16:03:32Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Connor Moore"]
language: "en"
summary: "This post is co-written with Connor Moore and Shashank Ramachandran from Carbon Arc. \n Carbon Arc builds data infrastructure for the AI economy. We take in third-party data assets, such as transactions, app usage, clickstream, and regulatory filings. We map every record to a proprietary ontology of brands, companies, people in public roles (such as company executives and recording artists), and…"
tags: ["Amazon Bedrock", "Amazon Bedrock AgentCore", "Customer Solutions", "Intermediate (200)"]
orgs: ["Amazon", "Anthropic"]
topics: ["agents & coding", "models & research", "products & launches", "policy & regulation"]
content_source: "fulltext"
word_count: 1480
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# How Carbon Arc builds data pipelines in hours with Amazon Bedrock AgentCore

AWS Machine Learning Blog · Connor Moore · 2026-12-07

Artificial Intelligence
How Carbon Arc builds data pipelines in hours with Amazon Bedrock AgentCore
This post is co-written with Connor Moore and Shashank Ramachandran from Carbon Arc.
Carbon Arc builds data infrastructure for the AI economy. We take in third-party data assets, such as transactions, app usage, clickstream, and regulatory filings. We map every record to a proprietary ontology of brands, companies, people in public roles (such as company executives and recording artists), and locations. Each data asset reaches customers only after it clears our legal and compliance diligence and is built into a tested pipeline that cleans, maps, and publishes it. The speed of that build sets the pace of our business. Until 2026, engineers built every pipeline by hand, and a new data asset took a median of 59 days to reach clients. To speed that up, we built our agents on Amazon Bedrock AgentCore, a platform to build, connect, and optimize agents at scale, with any framework or model.
Today, those agents write and test the pipeline code in about two and a half hours, for roughly $23 in model costs, and our engineers review and approve the results. With a review process built for that pace, we have delivered a new data asset to clients in as little as four days. On our two most recent data assets, people wrote under 2 percent of the merged code.
In this post, we share the challenge we faced, how we use Amazon Bedrock AgentCore, the results so far, and lessons you can apply to your own agent workloads.
The challenge
Our planning goal was two to three new data assets per week. Building each pipeline by hand, we delivered 1–3 per quarter through Q1 2026, which limited how quickly new data reached our customers. Across 19 data assets, our engineers hand-wrote a median of about 2,050 lines of Apache Spark code each.
The build was hard to speed up because it depends on judgment. Each data asset moves through several stages, from raw vendor files to tables published for clients, and although every stage follows rules, no two data assets are identical. An engineer decides which record wins when a vendor sends one twice, which column is the business key, and which date field sets the reporting period. Experienced engineers answer from memory of earlier data assets, and newer engineers need to guess. Several engineers had also built their own agents for parts of the work, but those agents shared no infrastructure to deploy, observe, or govern them, and each run started from nothing.
How we use AgentCore
We built one agent platform, called MACARON, that our relevant workflows run through. A Slack message, a scheduled Apache Airflow task, a command-line call, or a GitHub workflow all start the same entry point on AgentCore runtime, a capability of Amazon Bedrock AgentCore. That entry point loads a skill, a configuration that declares what an agent can do, which tools it can use, how much it can spend, and the result it must return. Our agents use the Claude Agent SDK with Anthropic Claude models in Amazon Bedrock. AgentCore works with popular agent frameworks, so you can apply the same pattern with frameworks such as Strands Agents, LangGraph, or CrewAI.
We chose AgentCore for the parts of an agent platform we didn’t want to build or operate:
- The AgentCore runtime runs each session in its own isolated microVM for up to eight hours, so two pipeline builds do not share files or processes, and long builds don’t need custom infrastructure.
- AgentCore Gateway, a capability of Amazon Bedrock AgentCore, gives our agents one governed endpoint for the tools they use, GitHub for code and Linear for tickets.
- AgentCore Identity, a capability of Amazon Bedrock AgentCore, keeps the credentials for those tools in a token vault, and AgentCore Gateway adds them to each tool call, so the agents do not see them.
- AgentCore Observability, a capability of Amazon Bedrock AgentCore, sends traces and logs to Amazon CloudWatch, where our operations team already looks, and records the cost and duration of each run.
The following diagram shows the architecture. Entry points invoke the platform on AgentCore runtime. Skills call Claude in Amazon Bedrock, tools that reach our data on Amazon Simple Storage Service (Amazon S3) and Amazon EMR, and AgentCore Gateway for GitHub and Linear.
The ETL factory
Our main workload is the extract, transform, and load (ETL) factory. Its input is a data specification, a short document from an analyst that describes each table, how duplicates are resolved, and what ships to clients. Its output is the pipeline code, delivered as pull requests for a person to review. Code, not an agent, controls the order of work and every write to GitHub, and agents handle the judgment calls inside each step. The factory does not merge code or write production data, so a person reviews and merges every pull request.
Every pull request passes automated checks, an AI review, and a test on a sample of real data before a person sees it. A failure goes back to a repair agent. From September 4 to October 8, 2026, these checks caught 1,006 issues before human review, most of them errors in agent-generated code that the repair agent fixed. Before the factory handles a new vendor, we test it by rebuilding existing production data assets from their specifications alone and comparing the results with the known-good pipelines.
Every correction a person makes is also recorded in a long-term memory graph, so the next run starts with the lessons from earlier data assets instead of starting from nothing. We plan to move short-term conversational context for our Slack and data exploration workflows into AgentCore memory, a capability of Amazon Bedrock AgentCore.
Results
Our agent platform went live on August 21, 2026. The following table compares the hand-built process with pipelines built by the platform. These metrics reflect our implementation and our data, and the platform is young, so your results might vary.
Faster code generation moved the constraint to human review, which is why delivery still takes a median of 36 days end to end. When we prioritized review for a 2,240-column securities filings data asset, it reached clients four days after its data specification was finalized. Figure 2 shows where the time went.
        “Strategically, it’s important to align business and engineering objectives in a tight loop. By using this system, we allow analysts and engineers to make decisions on tradeoffs instead of implementation.”
— Connor Moore, Head of Platform Engineering at Carbon Arc
Our engineers now spend their time on the data specification, on reviewing pull requests, and on the work the platform freed them for, such as new data partnerships.
AgentCore itself is a small part of the cost, about $117 a month in AgentCore charges in September 2026. AgentCore runtime bills per second, so a session waiting on an Apache Spark job costs little, and prompt caching keeps a multi-hour run in the tens of dollars of model spend.
Lessons learned
The following lessons apply to most teams putting agents into production.
- Plan for review to become the bottleneck – Faster generation moves the constraint to people. Size pull requests for reviewers and treat review capacity as part of the design.
- Let code count and let agents reason – Use deterministic code for work that can be counted or checked, and agents for judgment calls. Whenever an agent owned orchestration, we lost the ability to explain why a run did what it did.
- Turn every human correction into reusable knowledge – Recording only human-confirmed fixes makes the memory more reliable, and each new data asset benefits from the ones before it.
Conclusion
Carbon Arc used AgentCore to turn pipeline onboarding from weeks of hand-written code into a single automated run of about two and a half hours, for roughly $23 in model costs. This process allows us to deliver new data to clients in as little as four days. Code generation is no longer what limits us, and shortening review cycles is our next step toward our goal of 2–3 new data assets per week. AgentCore gave us the platform pieces we didn’t want to build or operate, including an isolated, long-running runtime, governed tool access, a credential vault, and telemetry in Amazon CloudWatch, for about $117 a month.
To build your own agentic workflows, start with the Amazon Bedrock AgentCore Developer Guide and the Amazon Bedrock AgentCore samples GitHub repo, and read Building an Agentic AI Platform on Amazon Bedrock AgentCore.
Nothing in this article is a guarantee of any result or outcome. Carbon Arc has no obligation to use any specific methodology referenced in the future. The content and opinions in this post are those of the third-party author and AWS is not responsible for the content or accuracy of this post.
