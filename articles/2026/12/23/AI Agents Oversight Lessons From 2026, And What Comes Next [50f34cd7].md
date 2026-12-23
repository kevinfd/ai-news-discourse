---
id: "50f34cd713e5653c"
title: "AI Agents: Oversight Lessons From 2026, And What Comes Next"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/23/ai-agents-oversight-lessons-from-2026-and-what-comes-next"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/23/ai-agents-oversight-lessons-from-2026-and-what-comes-next"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-23T12:00:00Z"
published_date: "2026-12-23"
collected_at: "2026-12-23T13:03:53Z"
authors: ["Ratnesh Pandey, Forbes Councils Member"]
language: "en"
summary: "The challenge for 2027 is finding a practical balance between asking people to approve every AI agent's action and giving agents unrestricted freedom."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Anthropic", "US government"]
topics: ["agents & coding", "jobs & society", "models & research", "business & funding"]
content_source: "fulltext"
word_count: 981
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6ae22c54c40811ddcf5bed5e/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# AI Agents: Oversight Lessons From 2026, And What Comes Next

Forbes · Ratnesh Pandey, Forbes Councils Member · 2026-12-23

Ratnesh Pandey is the co-founder and CTO of Metano, on a mission to make AI autonomy accountable.
Before giving an AI agent more responsibility, we should know how much work it leaves for everyone else. If it saves an hour but creates an afternoon of checking and correction, that afternoon has to be counted, too.
Looking back at 2026, I think this consideration received less attention than it deserved.
As the CTO of a company offering an agentic security platform, I believe there are good reasons to be encouraged by the growing use of agents. However, making them a dependable part of a business requires more than improvements in model capabilities. We also need to understand the risks that come with giving them greater responsibility.
What Changed In 2026
In 2026, more large organizations began using agents at scale. An August McKinsey survey found that 40% of respondents from companies with annual revenues above $1 billion said they were scaling agents in at least one business function. A year earlier, the figure was 27%. Among smaller companies, it remained at 22%.
But the number of deployments gives only a partial picture of what the organization has handed over. A business using agents to draft emails for staff to check has made a different commitment from one letting them change customer records.
Agents’ access to enterprise systems, tools and data, for example, introduced new security challenges, and the security guidance is only starting to address how to manage that responsibility. In October 2026, for instance, NIST proposed principles for managing agent identities and access. These included limiting the authority passed to an agent, being able to withdraw it and enforcing restrictions outside the model itself.
As models improve, businesses will understandably want agents to handle more complex workflows and give them access to more systems and data. An agent may make fewer mistakes than it did a year ago, but the consequences of a single mistake could be considerably greater.
Identity management, endpoint security, network security and AI guardrails are still important, but authorizing access does not necessarily establish whether a particular action is appropriate in the context of an agent’s assigned task.
The Trouble With Constant Approvals
In May, Anthropic reported that users approved roughly 93% of permission prompts in its Claude Code telemetry. But that doesn’t establish whether the approvals were appropriate, and Anthropic described approval fatigue as a weakness in supervision.
As agents take on more work, people cannot give every step the same attention. Businesses need to decide where human judgement is essential and where a firm limit should do the job.
Good oversight requires choices about where to spend attention. An agent reading an approved document and one sending customer information to a new destination deserve different treatment. Personally, I would reserve interruptions for decisions that need judgement and allow routine work within tested limits to proceed.
Why Agents Must Be Secured While They Work
Consider an agent tasked with preparing a revenue report. It has legitimate access to financial records and the company’s email system. As part of gathering information, it encounters misleading instructions embedded in a document asking it to send financial data to an external address.
The agent has valid credentials, the applications it is using are approved and it may have permission to send emails. Yet sending that information externally was never part of the job it was given.
This is a particularly difficult problem for security teams. Looking at an individual action in isolation may tell us very little about whether it is legitimate. We need to understand the task the agent was given, the information it encountered and the sequence of actions that led to that decision.
There is also the question of how quickly an agent’s environment changes. A tool that was assessed and approved yesterday may behave differently following a software update. An agent may start using new tools or delegate work to another agent, introducing risks that were not present when it was originally assessed.
Security assessments before deployment remain necessary, but they cannot account for every situation an agent will encounter once it starts working.
Organizations need to understand how agents behave during execution, recognize when their actions present a risk and intervene before the damage is done. Ideally, that intervention should stop the harmful action without preventing the agent from completing the work it was originally asked to do.
The Job For 2027
I believe security teams should begin with some fairly fundamental questions. Which agents are operating in their organization? Whose identities are they using? What systems and information can they access? What are they actually doing with that access? And how can the security team intervene when something goes wrong?
Answering these questions should be a shared responsibility between business owners, security and engineering teams. They should agree on what an agent is allowed to do and establish whether those restrictions work in practice.
I also expect the cost of supervision to receive more scrutiny in 2027. An agent that finishes quickly but leaves hours of checking and correction has moved some of the work to someone else, and organizations should measure the time saved after that effort.
Businesses will inevitably want to give AI agents more responsibility. Asking people to approve every action defeats much of the purpose of automation, while giving agents unrestricted freedom introduces risks that few organizations would willingly accept.
The challenge for 2027 is to find a practical way between the two. That will require security controls capable of understanding what agents are doing while they are doing it, and intervening when necessary without bringing legitimate work to a halt.
The success of enterprise AI will depend as much on our ability to secure autonomy as on our ability to build it.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
