---
id: "1f2f7e4fefb5aa93"
title: "Why the most successful software factories in 2027 will be dim"
url: "https://thenewstack.io/dim-software-factories-2027"
link: "https://thenewstack.io/dim-software-factories-2027"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-30T15:30:00Z"
published_date: "2026-12-30"
collected_at: "2026-12-31T13:03:24Z"
authors: ["Manish Kapur"]
language: "en"
summary: "Much of the conversation around AI-assisted software development this year centered on how much work coding agents could take on. In 2027, I expect the more consequential question will be how much of that work engineering teams can confidently allow agents to complete on their own. \n\n Ask an engineering leader how their team knows the code an AI agent produces is ready to ship, and you’re likely…"
tags: ["AI Agents", "AI Strategy", "Software Development", "sponsor-sonarsource", "sponsored-post-contributed"]
orgs: []
topics: ["agents & coding", "models & research", "products & launches"]
content_source: "summary"
word_count: 1262
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Why the most successful software factories in 2027 will be dim

The New Stack · Manish Kapur · 2026-12-30

Much of the conversation around AI-assisted software development this year centered on how much work coding agents could take on. In 2027, I expect the more consequential question will be how much of that work engineering teams can confidently allow agents to complete on their own. 

 Ask an engineering leader how their team knows the code an AI agent produces is ready to ship, and you’re likely to hear some version of “We still have a developer review every change.” 

 It’s a reassuring answer. It’s also worth asking what that review looks like when the developer has several agents working in parallel, each capable of making changes across an entire codebase. 

 Does the developer read every line? Do they focus on the parts they consider most important? Or do they ask another agent to summarize the changes and flag anything that warrants a closer look? 

 In all three cases, the team can say it has a human in the loop. What that person can reasonably vouch for varies considerably. 

 That distinction matters because the productivity gains we’re seeing from AI coding tools diminish as code moves into production. In a National Bureau of Economic Research working paper , researchers studying more than 500,000 GitHub developers estimated that adopting autonomous coding agents increased commits by 240%. The corresponding increase in software releases was 30%. 

 “We’ve changed how much work can enter the delivery process while leaving many of the decisions about whether that work is any good until the end.” 

 Code review is only one part of that gap. But it illustrates a broader problem with how we’ve introduced agents into software development. We’ve changed how much work can enter the delivery process while leaving many of the decisions about whether that work is any good until the end. 

 A coding agent can make an incorrect assumption about a requirement, carry it through the implementation, and write tests that confirm the software behaves exactly as the agent assumed it should. By the time a developer opens the pull request, the code and the tests agree. Both can be wrong. 

 That’s why I’d ask a different question: Where in the development process could we have caught that assumption before the agent built on it? 

 The case for a dim software factory 

 In a software factory, agents take on connected tasks across the development lifecycle, from planning and writing code to testing and fixing it. Addy Osmani describes these factories on a spectrum. At one end is a light factory, where people stay closely involved and review what agents produce. The team’s ability to deliver ultimately depends on how much its engineers can review. At the other end is a dark factory, where agents can take work from a specification through release without a person reading the code. 

 According to Sonar’s State of Code Developer Survey 2027 , 34% of developers and engineering managers expect their teams to use agentic software factories within the next year, compared with just 5% today. As adoption grows, engineering teams will need to decide how much human oversight to retain and where it will have the greatest impact. 

 I believe the most successful teams will adopt what Sonar CEO Tariq Shaukat calls a “dim” software factory . Engineers decide up front what the software should do, which standards it must meet, and how much latitude an agent has to make changes. Independent checks run as the agent works and can stop the line when one fails. People step in where their judgment makes a difference. 

 “I believe the most successful teams will adopt what Sonar CEO Tariq Shaukat calls a ‘dim’ software factory. People step in where their judgment makes a difference.” 

 It’s tempting to think of this as a way to decide what percentage of pull requests people should review. But I’d start somewhere else. What decisions has your team already made, and which ones are you still asking a reviewer to make over and over again? 

 The answers should shape three parts of your development process. 

 Decide what stops the line 

 If your team has agreed on an architectural constraint, an agent should detect violations as soon as it introduces the change. Give it the opportunity to correct the problem before it builds anything else on top of it. 

 A proposed change that breaks compatibility for customers is a different matter. The agent may be perfectly capable of implementing it. Whether the benefit justifies asking customers to change their applications is a decision for the people responsible for the product. 

 Make those distinctions explicit before work begins. Define what an agent can correct on its own, what it can’t change, and when an unresolved failure needs an engineer’s attention. A simple version might look like this: 

 The agent can fix on its own The agent cannot change Stop and escalate to an engineer Violations of agreed architecture rules, failing lint or analysis checks, missing tests Acceptance criteria, public API contracts, security policies Breaking changes for customers, the same check failing after repeated fix attempts 

 Keep verification independent 

 Where a rule can give you a repeatable answer, use it. A compiler, a deterministic analysis rule, or a test against an agreed requirement can give the agent immediate feedback without waiting for a reviewer. 

 Other questions take more judgment. Does the implementation reflect the intent of the feature? Has the agent overlooked a business rule? A different model can help surface assumptions for a developer to examine. Agreement between two models, on its own, tells you little about whether either understood the requirement. 

 “Letting an agent add tests is useful. Letting it change the acceptance criteria it must satisfy gives it two ways to resolve a failure. Only one involves fixing the software.” 

 Independence also depends on what the agent can edit. Letting an agent add tests is useful. Letting it change the acceptance criteria it must satisfy gives it two ways to resolve a failure. Only one involves fixing the software. 

 Give reviewers the evidence behind the change 

 When work does stop, the reviewer should know why. Show them what the agent was asked to do, what changed, which checks ran, what failed, and what the agent tried before asking for help. Make it possible to trace those results back to the code. 

 That gives the engineer a starting point for a decision. It also leaves a record of why the team considered the change acceptable, something that matters long after the pull request has closed. 

 How dim should your factory be? 

 I wouldn’t set the same level of oversight for every team, or even every change within a single application. The consequences of getting a change wrong, the strength of the checks available, and any regulatory obligations should all influence where people stay involved. 

 “What I’d resist is treating a fully dark factory as the measure of how far an engineering organization has progressed. I’d leave those lights on.” 

 What I’d resist is treating a fully dark factory as the measure of how far an engineering organization has progressed. Some of the most valuable work a developer can do is question a requirement before an agent starts, recognize when a technical choice has consequences for customers, or decide that the evidence is too weak to ship. 

 If those decisions get more of an engineer’s attention as agents take on more of the work, I’d consider that a more productive software factory . I’d leave those lights on. 
 The post Why the most successful software factories in 2027 will be dim appeared first on The New Stack .
