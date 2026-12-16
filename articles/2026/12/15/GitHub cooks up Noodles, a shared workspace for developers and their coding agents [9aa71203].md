---
id: "9aa71203f4abf884"
title: "GitHub cooks up Noodles, a shared workspace for developers and their coding agents"
url: "https://thenewstack.io/github-noodles-coding-agents"
link: "https://thenewstack.io/github-noodles-coding-agents"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-15T19:30:23Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Paul Sawers"]
language: "en"
summary: "GitHub has announced a new collaboration tool that promises to help software development teams and their AI coding agents plan projects, make decisions and coordinate their work from a shared environment. \n\n GitHub Noodles , as it’s called, is a browser-based product that brings much of the preparatory work involved in building software — from defining requirements to developing prototypes —…"
tags: ["AI", "AI Agents", "Developer tools", "Software Development"]
orgs: ["Microsoft", "OpenAI", "Anthropic"]
topics: ["agents & coding", "models & research"]
content_source: "summary"
word_count: 915
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# GitHub cooks up Noodles, a shared workspace for developers and their coding agents

The New Stack · Paul Sawers · 2026-12-15

GitHub has announced a new collaboration tool that promises to help software development teams and their AI coding agents plan projects, make decisions and coordinate their work from a shared environment. 

 GitHub Noodles , as it’s called, is a browser-based product that brings much of the preparatory work involved in building software — from defining requirements to developing prototypes — into GitHub itself, where it can be linked to the eventual code. 

 The announcement came as part of Tuesday’s online GitHub Copilot Day event, where the Microsoft subsidiary made a number of product announcements, including updates to Copilot Code Review , Agent Merge , and Copilot’s computer use capabilities . 

 “Think about noodles as a canvas for collaboration between humans and agents.” 

 Introducing Noodles, GitHub chief product officer Mario Rodriguez pointed to the challenges of keeping developers and their agents abreast of project requirements and decisions when much of that information is scattered across documents, chat threads and meeting notes. 

 “Think about noodles as a canvas for collaboration between humans and agents,” Rodriguez said during the event. 

 Noodles is initially available as an invitation-only technical preview, with GitHub opening a waitlist . 

 Collaboration in the agentic era 

 In truth, there has been a flurry of activity in this realm over the past few months, as companies wrestle with the practical challenges that arise when AI agents become active participants in team projects. 

 OpenAI, for instance, introduced ChatGPT Space , where coworkers and their respective AI agents can collaborate on shared documents and other resources. Slack, meanwhile, rolled out Slack Code , which gives coding agents and their human counterparts dedicated channels in which to develop software. 

 Elsewhere, payments giant Block developed Buzz , an open-source, self-hostable collaboration environment for humans and agents, while Vercel introduced Board — a messaging and task management system through which agents can coordinate their activities and claim assignments. 

 “The unit of value as you enter this new loop is really completed software work.” 

 In the lead-up to the Noodles announcement, Rodriguez argues that the proliferation of coding agents warrants a rethink of how engineering teams measure productivity, questioning the value of metrics such as token consumption and story points. 

 “The unit of value as you enter this new loop is really completed software work,” Rodriguez says. 

 For GitHub, one of the prerequisites for completing that software work is ensuring that coding agents have access to the reasoning behind a team’s decisions. 

 In an accompanying blog post published on Tuesday, GitHub says that the growing involvement of AI agents in software development is changing how teams need to document and communicate their plans. 

 “Now humans and agents build software side by side at machine speed,” the company writes. “That shift calls for a new medium of collaboration where people and agents share the full context of the work from the start.” 

 “Now humans and agents build software side by side at machine speed.” 

 Giving coding agents the bigger picture 

 GitHub’s new product is organized around individual notebooks, which it calls noodles, that teams can create for specific features, projects, or investigations. 

 Each noodle can contain Markdown documents, interactive HTML pages and digital whiteboards (which GitHub calls Doodles). 

 During the online demonstration, Rodriguez showed how Noodles could be used to document the architecture of a coffee-ordering application, complete with embedded Mermaid diagrams and records of decisions about the application and its intended behavior. 

 A team developing an achievements system for a video game, for example, could use a Doodle to map out how players earn rewards, create an interactive prototype of an achievement notification, and compile an implementation checklist linked to GitHub pull requests. 

 “Decisions are a first-class primitive.” 

 Questions about the feature — such as whether achievements should be displayed on players’ profiles — can also be recorded individually, complete with an owner, deadline and supporting rationale. 

 “Decisions are a first-class primitive,” Rodriguez says. “Each call lives next to your plans and prototypes. It stays clear and settled when a new teammate or an agent joins.” 

 Planning and tracking a software feature. 

 Users can interact with Copilot through the Noodles web interface to refine requirements, edit documents, and generate prototypes. Rodriguez also demonstrated how users can edit notebooks directly inside the Copilot app, with changes synchronized between the two environments. 

 Noodles also integrates with local coding agents through a plugin incorporating a Model Context Protocol (MCP) server, tools, and skills, enabling agents to access project information, take on assignments, and report on their progress. This extends to third-party agents such as Anthropic’s Claude. 

 Returning to the gaming example, a developer could initiate an agent session directly from the achievements planning page and simply instruct Copilot to “implement next task.” The company says such handoffs pass a reference to the relevant noodle or page, enabling the agent to retrieve the supporting project context through GitHub’s remote MCP server. 

 Delegating the next task to Copilot. 

 According to the Noodles documentation , agents are instructed to treat notebook content as reference material and seek human confirmation of the target repository and branches before pushing code or opening a pull request, even in Autopilot mode. 

 Both personal and organizational GitHub accounts are eligible for the preview, though Noodles’ integrated Copilot features require a paid Copilot subscription and consume GitHub AI Credits. 

 GitHub hasn’t indicated when it plans to make Noodles more widely available. 
 The post GitHub cooks up Noodles, a shared workspace for developers and their coding agents appeared first on The New Stack .
