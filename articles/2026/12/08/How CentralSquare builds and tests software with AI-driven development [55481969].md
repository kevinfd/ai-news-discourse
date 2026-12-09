---
id: "554819691c69c960"
title: "How CentralSquare builds and tests software with AI-driven development"
url: "https://aws.amazon.com/blogs/machine-learning/how-centralsquare-builds-and-tests-software-with-ai-driven-development"
link: "https://aws.amazon.com/blogs/machine-learning/how-centralsquare-builds-and-tests-software-with-ai-driven-development"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-08T19:52:51Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Bill Screen"]
language: "en"
summary: "When a support request reaches a CentralSquare Technologies developer, it often arrives as a screenshot, a truncated stack trace, or a work item with partial acceptance criteria. Before any code changes, the developer must trace that request to the right requirement, code path, and test. Local governments depend on these codebases for public safety and public administration. \n Independent…"
tags: ["Amazon Bedrock", "Customer Solutions", "Intermediate (200)"]
orgs: ["Amazon", "Anthropic"]
topics: ["agents & coding", "models & research", "policy & regulation", "safety & ethics"]
content_source: "fulltext"
word_count: 1458
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# How CentralSquare builds and tests software with AI-driven development

AWS Machine Learning Blog · Bill Screen · 2026-12-08

Artificial Intelligence
How CentralSquare builds and tests software with AI-driven development
When a support request reaches a CentralSquare Technologies developer, it often arrives as a screenshot, a truncated stack trace, or a work item with partial acceptance criteria. Before any code changes, the developer must trace that request to the right requirement, code path, and test. Local governments depend on these codebases for public safety and public administration.
Independent software vendors (ISVs) we work with that serve government customers tend to recognize that pattern. This post covers the practices CentralSquare’s engineering teams used to bring AI into that work, including where those practices did not fit. You can evaluate them for your own development workflows.
Between March and June 2026, Amazon Web Services (AWS) and CentralSquare ran five in-person, hands-on workshops. In those workshops, CentralSquare’s engineering teams applied the AI-Driven Development Lifecycle (AI-DLC) to real work: support requests, test-coverage gaps, framework upgrades, data migrations, and net-new features.
        “The AWS workshops gave us the fundamentals and a vision for how AI-DLC could change the way we work, and we turned them into our own infrastructure: an AI harness, agent orchestration, and a shared skills library that our teams build on every day. That’s why we’ve really taken off. Our developers haven’t been replaced by AI. They’ve been elevated above it, directing and multiplying AI rather than the other way around.”
— Brian Kronengold, vice president of software development and AI, CentralSquare Technologies
Results at a glance
CentralSquare’s engineering teams have applied these practices to their own code since the first workshop in March 2026. Results observed during or shortly after the workshops:
Connect AI tools to the systems where the work lives
The first practice was integration, not prompting. Teams worked in Kiro and Claude Code, AI coding tools that read a codebase and propose changes when a developer asks. Claude Code ran Anthropic Claude models on Amazon Bedrock.
CentralSquare uses AWS as its preferred cloud provider, and it chose Amazon Bedrock so that model access runs through the AWS accounts and governance the company already operates. Amazon Bedrock also offers foundation models (FMs) from Amazon and other leading AI companies through a single AWS service. The teams can evaluate and adopt additional models under the same account and credentials. As they adopt agentic AI, the teams can also build on capabilities such as Amazon Bedrock AgentCore, for deploying and operating agents securely at scale.
The teams connected Kiro and Claude Code to their DevOps system through the Model Context Protocol (MCP). MCP is an open standard that gives AI applications access to external tools and data. That system holds both the teams’ tickets and their continuous integration and continuous delivery (CI/CD) pipelines. With that connection in place, the tools can act as AI agents, carrying out multistep tasks instead of answering one request at a time.
An agent can read a ticket, its attachments, and its history, then write its analysis back where the team already works. With an MCP connection to the monitoring system, one engineer located an issue in about a minute. Previously, locating that kind of issue took hours of log analysis.
Teams also captured how they handle recurring jobs as skills, reusable written instructions for the tool, much like the checklist a new team member follows. One skill reads a work item, traces the request into the codebase, and writes a root cause analysis onto the ticket. A second skill implements the fix and presents it for developer approval.
One product owner built a pre-screening step that analyzes incoming defects and drafts test cases before a developer picks up the ticket. On those pre-screened defects, developer ramp-up dropped from hours to minutes.
Give the model rich context about the codebase
A model asked to fix a defect in a codebase it has never seen is like a contractor asked to renovate a building with no blueprints. The contractor must open wall after wall to learn which ones carry the load, and much of the job becomes discovery instead of renovation. CentralSquare’s teams gave the model blueprints before it touched code.
The most basic blueprint was a context file stored with the code. Claude Code’s /init command generates a CLAUDE.md file that records how to build the project, how the code is organized, and which conventions to follow. Teams extended those files with each product’s architecture and constraints and committed them to the repository, so every developer’s session starts from the same context.
For a fuller set of blueprints, one team fed a comprehensive codebase analysis from AWS Transform into sessions as standing context. One engineer exposed a semantic index of the codebase as an MCP server. In that engineer’s comparison, the index produced roughly three times as many planning artifacts as the team’s earlier spec-driven workflow alone.
Package what works as skills and agents
Packaging what works is the practice we’d point other engineering organizations to first, because skills and agents are what let a good result on one ticket repeat on the next. What worked went into a shared library of skills and agents that more than 100 engineering team members can access and improve. Entries in the library include:
- Defect resolution: A skill that runs five steps, from root-cause investigation and a test-first fix to a scan for similar patterns, and pauses for developer approval after each.
- Change impact: A skill that takes a user story, identifies the files most likely to be affected, classifies the surrounding tests, and recommends an order of work.
- Parallel resolution: A resolver skill that splits an approved plan into parallel code, unit test, and functional test tracks, so three developers can work the same branch at once.
- Pull request review: An agent running in the teams’ CI/CD pipelines that reviews every pull request.
Use verification to unblock modernization
The strongest result we observed came where the blocker was not a code change but the absence of a safe way to verify one. One team’s Vue 2 to Vue 3 upgrade had no automated upgrade path, and the breaking change meant their existing test suite would not run across the version boundary.
The team built a side-by-side harness in Playwright where one agent drives both application versions and confirms that every page and flow behaves identically. With a verification method in hand, the upgrade moved forward.
Know where the approach fits
Some of the most useful feedback came from teams that pushed back. One team with a mature delivery process ran two user stories through both the full methodology and their existing process. For small changes in familiar code, their existing process produced the better result.
Another team used the methodology to evaluate a mapping-library conversion and concluded it was not worth a multi-month, full-retest effort. Steering a team away from low-value work proved as useful as accelerating high-value work.
The approach tended to pay off most on net-new features, test-coverage gaps, change-impact analysis, and large modernization assessments. CentralSquare also used Claude Code to complete a SQL Server to PostgreSQL data migration. Sizing the process to the work is built into the open source AI-DLC workflows, which offer workflow profiles from a full enterprise lifecycle down to lightweight bugfix and Express runs.
Keep developers responsible for the result
Developers approve the requirements, plan, code, tests, and review response, and can challenge assumptions before code changes. Those approval gates act as a production control for responsible AI. AI accelerates the analysis and the construction, and CentralSquare developers remain accountable for what enters the codebase.
If you build software that supports agency operations, the infrastructure under the agents matters too. With Amazon Bedrock, your prompts and responses are processed within the AWS data boundary, are not shared with the model provider, and are not used to train the underlying models.
Amazon Bedrock is also in scope for compliance programs including SOC, ISO, and FedRAMP Moderate. You can reach it from your virtual private cloud (VPC) through interface endpoints powered by AWS PrivateLink, which keep that traffic off the public internet.
Conclusion
To apply these practices in your own teams:
- Securely connect your AI tools to the systems where your teams already track, monitor, and ship work.
- Give those tools durable context about your codebase.
- Package what works as skills and agents in a shared library.
- Size the process to the change, and keep developer approval at every gate.
We’ve observed teams adopt these patterns fastest when they apply them together, hands-on, against their own real work.
To go deeper, read the AI-Driven Development Lifecycle overview, explore the open source AI-DLC workflows (GitHub), and learn more about Amazon Bedrock and Kiro. Learn how CentralSquare Technologies supports the communities it serves at centralsquare.com.
