---
id: "808f19956b762c74"
title: "AWS once again tries to make its Amplify app platform a thing"
url: "https://thenewstack.io/aws-amplify-coding-agents"
link: "https://thenewstack.io/aws-amplify-coding-agents"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-01T03:30:00Z"
published_date: "2026-12-01"
collected_at: "2026-12-01T13:06:57Z"
authors: ["Frederic Lardinois"]
language: "en"
summary: "AWS is taking a third swing at Amplify , the company’s service for hosting web apps and running their backends. \n\n At its re:Invent conference, AWS on Monday launched a rebuilt version of Amplify that lets developers set up managed hosting and backend services for their applications in “under a minute,” as AWS claims. \n\n Amplify offers a free Basic plan with no time limit, as well as two paid…"
tags: ["AI Agents", "Developer tools"]
orgs: ["Amazon", "Anthropic", "Google", "Cursor"]
topics: ["agents & coding", "products & launches", "chips & infrastructure", "models & research"]
content_source: "summary"
word_count: 970
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# AWS once again tries to make its Amplify app platform a thing

The New Stack · Frederic Lardinois · 2026-12-01

AWS is taking a third swing at Amplify , the company’s service for hosting web apps and running their backends. 

 At its re:Invent conference, AWS on Monday launched a rebuilt version of Amplify that lets developers set up managed hosting and backend services for their applications in “under a minute,” as AWS claims. 

 Amplify offers a free Basic plan with no time limit, as well as two paid plans , Pro at $20 per month and Pro Plus at $45 per month. 

 Amplify’s third major version 

 AWS first launched Amplify in 2017 as an open-source JavaScript library for building cloud-connected web and mobile apps. It then added a CLI and a hosting service in 2018 and a visual builder, Amplify Studio , in 2021. 

 In late 2023, the company previewed Amplify Gen 2 . At the time, it described Gen 2 as a code-first rethink that had developers define their data models, user authentication, and business logic in TypeScript. That version became generally available in May 2024 . 

 Amplify Gen 2 already bundled hosting, user sign-in, and a data backend. This time around, AWS rebuilt the service with coding agents in mind and replaced Amplify’s usage-based pricing with a flat monthly fee that covers the whole team, though developers can still opt into overages. AWS hasn’t said yet what this means for existing Gen 2 apps. 

 In its Gen 2 launch post , AWS even asked developers who had tried Amplify before and decided it “wasn’t quite for you” to give it another look. It doesn’t quite say this now, but the company surely hopes that this new version will now find product/market fit in the age of agentic development. 

 Hosting, databases, and sign-in 

 Today’s coding agents make it easy to write new applications and run them on a hosting provider. But, AWS argues, “these platforms only solve part of the problem” because developers still have to rely on additional third-party providers to manage databases, user sign-in and more. 

 “When each piece comes from different companies, it means another account, another bill, and another place where something can break,” the company writes in its announcement. “Hosting services don’t scale, so when an app gains users, developers need to move or rebuild their app at the worst possible moment just as it’s taking off.” 

 There is some truth to this, of course. On Vercel, for example, you need a third-party storage integration from the platform’s Marketplace to use a Postgres database. 

 But it’s not true for every platform, though. Google’s Firebase has long combined hosting and user authentication with its own databases, and it now offers a managed Postgres service , too. AWS’s argument that hosting services don’t scale is also something those services will likely take umbrage with. 

 AWS argues that each additional service adds complexity and cost, while its new Amplify platform lets developers manage everything they need in a single platform that can then also scale without issues when their application becomes popular. 

 “Amplify gives developers the simplicity of one place without that ceiling,” AWS claims. 

 Out of the box, Amplify recognizes 18 frameworks, including the likes of Next.js (which is closely linked to Vercel), Nuxt, and Astro, and configures the build process to match. 

 Skills and APIs for agents 

 To help developers deploy to Amplify, AWS is shipping skills that popular coding agents like Kiro , Claude Code, Codex, and Cursor can then use to connect to the service. These agents also get a single API for deploying apps, digging through logs, and rolling back changes when things go awry. 

 Agents can test changes in private preview environments before they go live, and with the Agent Toolkit for AWS , developers can restrict what their agents are allowed to do in the first place. 

 Bharadwaj Swaminathan, the CTO of Y Combinator startup Mica AI, says that as his team explores the new Amplify, it can “tell our coding agent to deploy and it’s live in seconds, instead of the 5-10 minutes it used to take.” 

 Flat-rate pricing for teams 

 Amplify never charged per seat, but until now, everything else was billed by usage, from build minutes to the data an app served. The new flat fee replaces those meters, which will make it easier for developers to get started, knowing they won’t suddenly face a huge bill. 

 The Pro plan includes 100 vCPU-hours of hosting compute, 10 GB of database storage, and 1 TB of data transfer. Pro Plus bumps that to 150 vCPU-hours, 20 GB, and 50 TB. 

 Vercel, by comparison, charges $20 per month for every developer seat on its Pro plan, so on paper, Amplify’s $20 Pro plan comes out ahead as soon as a second developer joins a project. 

 In a press briefing ahead of the announcement, AWS said that the new plan will allow teams to work together at no additional cost. 

 Developers on either paid plan can opt into overages for compute and the backend and cap them at an amount they set. Once usage hits that cap, it pauses, so the bill never goes above the plan price plus the cap. 

 Data transfer and requests aren’t billed at all on the paid plans, and AWS will absorb traffic spikes of up to three times the allowance for up to three billing cycles before delivery may slow down. On the free plan, resources simply pause for the rest of the month once they run out. 

 An enterprise plan that charges only for usage and supports compliance regimes like HIPAA and FedRAMP is coming soon. 

 Whether those allowances hold up once developers put real traffic on Amplify will decide how it stacks up against the likes of Vercel, Netlify, and Firebase. 
 The post AWS once again tries to make its Amplify app platform a thing appeared first on The New Stack .
