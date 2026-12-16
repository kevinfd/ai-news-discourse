---
id: "b52570dd8d641900"
title: "Groundcover wants to make debugging production issues a multiplayer experience"
url: "https://thenewstack.io/groundcover-ai-agents-observability"
link: "https://thenewstack.io/groundcover-ai-agents-observability"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-15T18:45:41Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Chris J. Preimesberger"]
language: "en"
summary: "AI coding agents are helping developers produce software at a velocity that would have seemed unimaginable just a few years ago. Unfortunately, production environments haven’t become correspondingly more forgiving. \n\n More code, more frequent deployments, and increasingly complex application dependencies create additional opportunities for things to go wrong. The software industry is discovering…"
tags: ["AI Agents", "AWS re:Invent", "Observability", "Operations", "Podcast", "sponsor-groundcover", "Sponsored", "sponsored-podcast", "Video"]
orgs: ["Anthropic", "Amazon"]
topics: ["agents & coding", "robotics & autonomy"]
content_source: "summary"
word_count: 643
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Groundcover wants to make debugging production issues a multiplayer experience

The New Stack · Chris J. Preimesberger · 2026-12-15

AI coding agents are helping developers produce software at a velocity that would have seemed unimaginable just a few years ago. Unfortunately, production environments haven’t become correspondingly more forgiving. 

 More code, more frequent deployments, and increasingly complex application dependencies create additional opportunities for things to go wrong. The software industry is discovering that accelerating development without accelerating the ability to investigate and resolve production issues is an exercise in moving bottlenecks around. 

 In a conversation with The New Stack Senior Editor for AI, Frederic Lardinois, this month at AWS re:Invent in Las Vegas, groundcover co-founder and CEO Shahar Azulay discusses how his company’s new Investigations product addresses this emerging operational challenge. 

 Groundcover, an observability platform built around eBPF technology and a bring-your-own-cloud architecture, sees an opportunity to become a central component of the AI-native software development lifecycle (SDLC). 

 “We’re kind of obsessed with that problem of autonomous operations and where it’s going,” Azulay said. 

 Making observability a multiplayer experience 

 Developers increasingly use coding agents such as Claude and Codex to investigate production problems, retrieving logs, metrics, and traces through the Model Context Protocol (MCP) . 

 That’s useful, but these investigations often take place within isolated sessions. Three engineers investigating the same incident with three separate agents could inadvertently duplicate considerable amounts of work, consuming tokens, time, and computational resources. 

 Groundcover Investigations , now generally available, introduces an AI-powered moderator that coordinates investigation activities across the platform’s user interface, Slack, and MCP-connected coding agents. When an alert fires, engineers can initiate an investigation manually or configure the platform to launch one automatically based on predefined severity levels and other criteria. 

 The moderator organizes the investigation into a tree of hypotheses, allowing engineers and agents to pursue different potential causes simultaneously while sharing findings, operational context, and progress. 

 An infrastructure engineer might investigate resource contention within a Kubernetes cluster while an application developer examines recent code changes. Each can benefit from the other’s findings without starting another investigation from scratch. 

 The business value lies in reducing duplicated effort, improving knowledge sharing, and making better use of both engineering time and AI inference budgets. 

 Collaboration before full autonomy 

 Interestingly, Azulay isn’t positioning Investigations primarily as a way to immediately reduce mean time to resolution (MTTR) . His initial priority is establishing an environment in which humans and agents can work together effectively and confidently. “We focus more on distributing the work, moderating the work, and making sure that we can collaborate into that,” Azulay said. 

 Organizations can govern token consumption, determine who participates in investigations, and control which incidents warrant autonomous analysis. That financial discipline matters. Running an AI-powered investigation against every production alert sounds appealing until the monthly inference bill arrives. 

 Groundcover’s approach uses its existing knowledge of production telemetry, data schemas, and previous investigations to provide agents with more relevant context, potentially making broader automation economically practical. 

 Closing the software development loop 

 Azulay’s longer-term ambition extends well beyond root-cause analysis. Groundcover envisions observability becoming part of a continuous feedback loop connecting code generation, testing, deployment, production monitoring and remediation. 

 Eventually, agents could identify production problems, recommend or implement fixes, open pull requests and potentially merge changes within established guardrails, with an auditable record of their decisions. 

 “We’re building the infrastructure that will let humans interleave with their agents,” Azulay said. 

 For site reliability engineers (SREs) , that could mean spending less time manually assembling evidence and more time validating conclusions, establishing operational policies and supervising autonomous workflows. And perhaps, eventually, getting a little more sleep. 

 Watch the full interview on The New Stack’s YouTube channel to hear Azulay discuss the economics of agent-driven investigations, the evolving role of SREs, and why observability platforms could become instrumental in governing the next generation of autonomous software development. 
 The post Groundcover wants to make debugging production issues a multiplayer experience appeared first on The New Stack .
