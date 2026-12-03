---
id: "8c5d30bc595d65a8"
title: "AWS is making Anthropic Claude available on-premises for the first time"
url: "https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time"
link: "https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time"
source: "TechCrunch"
domain: "techcrunch.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-02T14:00:00Z"
published_date: "2026-12-02"
collected_at: "2026-12-03T13:06:55Z"
authors: ["Julie Bort"]
language: "en"
summary: "By becoming an option in AWS's fully managed AI Factories infrastructure, Anthropic is putting Claude into its customers' data centers for the first time."
tags: ["AI", "Enterprise", "Amazon", "Anthropic", "AWS", "Claude"]
orgs: ["Amazon", "Anthropic", "Nvidia"]
topics: ["chips & infrastructure", "models & research", "agents & coding"]
content_source: "fulltext"
word_count: 349
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# AWS is making Anthropic Claude available on-premises for the first time

TechCrunch · Julie Bort · 2026-12-02

Amazon Web Services and its close partner Anthropic announced Tuesday at the AWS re:Invent conference that enterprise customers will be able to run Claude in their own data centers for the first time. The new on-premises offering will be available through AWS’s AI Factories service and its AI management service, Bedrock.
AI Factories is what was once called a private cloud. It provides a fully managed AWS AI system and supporting infrastructure that run in a customer’s own data center. It includes AWS’s homegrown Trainium AI chips and/or Nvidia GPUs, along with the networking, storage, databases, and other AWS services that customers would otherwise run in the cloud. Organizations that are working in the most secure and sensitive areas can still have access to AWS cloud services without sharing the physical infrastructure. The customers provide the power and the data center space; Amazon provides and manages the rest.
Now Claude will be accessible via AI Factories and Bedrock. AWS and Anthropic are also announcing a service called Claude Managed Agents for Amazon Bedrock, which allows enterprises to run agents on Claude within their own AWS infrastructure.
These systems rely on a new version of some of Amazon’s homegrown hardware called Nitro v7. This version of Nitro isolates the workloads so that none of the enterprise’s data, including prompts, outputs, or file uploads, can be accessed by the model provider or AWS. That means that neither Amazon nor Anthropic can scoop up what’s often called “context exhaust” and use it for their own needs, like training new models or creating new competing products.
Amazon says Nitro v7 is one reason Anthropic allowed Claude to be deployed on-premises for the first time.
Anthropic may benefit from this partnership for another reason. Enterprises are increasingly adopting open-weight models for their needs, which they can run on their own hardware — no need to trust a proprietary AI lab. By making Claude available through AI Factories, Anthropic puts the AI model where it couldn’t otherwise go as a closed, proprietary model: into the data centers of some of the largest, most regulated organizations.
