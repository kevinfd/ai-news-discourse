---
id: "55f3299329e64e9b"
title: "Human code review may not survive 2027"
url: "https://thenewstack.io/human-code-review-2027"
link: "https://thenewstack.io/human-code-review-2027"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-28T16:01:00Z"
published_date: "2026-12-28"
collected_at: "2026-12-29T13:03:43Z"
authors: ["Frederic Lardinois"]
language: "en"
summary: "Coding agents became mainstream in 2026, but all this new code still needed a human to review it, and that became the new bottleneck. Unsurprisingly, that meant vendors then started to look at how they could automate the code review process, too. \n\n In March, for example, Anthropic launched a multi-agent code review tool that checked for bugs before a human reviewer ever saw the code. In…"
tags: ["AI"]
orgs: ["Anthropic"]
topics: ["agents & coding", "products & launches", "business & funding", "policy & regulation"]
content_source: "summary"
word_count: 789
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Human code review may not survive 2027

The New Stack · Frederic Lardinois · 2026-12-28

Coding agents became mainstream in 2026, but all this new code still needed a human to review it, and that became the new bottleneck. Unsurprisingly, that meant vendors then started to look at how they could automate the code review process, too. 

 In March, for example, Anthropic launched a multi-agent code review tool that checked for bugs before a human reviewer ever saw the code. In November, the company launched Claude Ship, which allows agents to approve some routine changes based on a policy each team writes. 

 Other companies are going even further. Entire, the startup launched by former GitHub CEO Thomas Dohmke, focused on replacing the pull request with evals that agents automatically score on every push. 

 Not everybody agrees that code review is even the real holdup, though. Octopus’ Steve Fenton argued on The New Stack in July that the problem sits further downstream: in how teams batch their deployments. 

 To get a sense of what’s coming, we asked engineering leaders about how they expect coding — and especially code reviews — will change in 2027. 

 Some of them expect humans to stop reading every diff, and some think watching deploys is on its way out, too. But in the end, deciding what to build, and making sure you’re solving the right problem, will still take people, they say. 

 Thanks to David Eastman, Nick Lucchesi, and Jennifer Riggins for collecting these predictions. 

 Rachel Laycock , CTO, Thoughtworks 

 “By the end of 2027, the most advanced software engineering teams will no longer rely on human code review as their primary mechanism for assuring software quality. 

 “Today, we’re generating code at machine speed but reviewing it at human speed. That simply doesn’t scale. We’ll increasingly see engineering rigor move upstream into specifying intent, defining constraints and establishing architectural boundaries, and downstream into automated, deterministic verification. 

 “This doesn’t mean we need less engineering expertise. Quite the opposite. We’ll need engineers who can exercise good judgment about what to build, how to constrain agents and what constitutes sufficient evidence that something works. 

 “The interesting question is no longer whether AI can write good code, but whether we can design engineering systems in which we can trust the software produced without having to read every line of it.” 

 Wei-Wei Wu , CEO and co-founder, Momentic 

 “A year from now, we’ll see coding agents testing their own changes and fixing what they break before a human ever looks at the diff, because they already write code faster than people can QA it. 

 The human’s job will shift from reading code to deciding how the product should work, then trusting an independent verifier that comes back with the evidence (screenshots, videos, logs) to confirm it in seconds.” 

 Liz Fong-Jones , technical fellow, Honeycomb 

 “I don’t make predictions a year out. I do up to 6 months now. I think my prediction then is, humans looking at deploys after they ship, like Charity [Majors] and I have advocated for a decade, it’s dead. The robots will do it for us, and do a far better job. Write your observability plan and rollback/rollforward gates, have the robots follow it through for you. 

 It sucks to kill off a best practice recommendation you yourself advocated for a decade, but it’s no longer going to be best practice for humans to watch observability in production after deploys.” 

 Steve Fenton , director of developer relations, Octopus 

 “2027 will be the year to professionalize agentic software delivery. In the experimentation phase, we dropped many established practices in the rush to work out how to use new tools. 

 As we make AI a serious part of software, we will need to rediscover a good number of these, like working in small batches, trunk-based development, and working behind feature flags. These old ideas will make us more impactful with AI.” 

 Margaret-Anne Storey , professor of computer science, University of Victoria 

 “As AI makes software cheaper and faster to produce and deploy, I think we’ll see AI coding tools evolve into richer habitats for teams. They’ll help people build a shared understanding of their software, change it safely and mindfully, and both capture and test its intent. I’d like our tools to help us map what we build to the problems people are trying to solve and keep that map up to date as users’ needs change. 

 Even when all the tests pass, we’ll still have to ask, ‘Are we still solving the problem people actually have? And how well are we solving it for them?’ 

 A year from now, I think we’ll start judging our tools by how well they help us answer those questions together.” 
 The post Human code review may not survive 2027 appeared first on The New Stack .
