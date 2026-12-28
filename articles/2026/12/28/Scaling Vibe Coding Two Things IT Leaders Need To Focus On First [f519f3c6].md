---
id: "f519f3c60ba12f5f"
title: "Scaling Vibe Coding: Two Things IT Leaders Need To Focus On First"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/28/scaling-vibe-coding-two-things-it-leaders-need-to-focus-on-first"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/28/scaling-vibe-coding-two-things-it-leaders-need-to-focus-on-first"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-28T12:30:00Z"
published_date: "2026-12-28"
collected_at: "2026-12-28T13:04:42Z"
authors: ["Buyan Thyagarajan, Forbes Councils Member"]
language: "en"
summary: "Vibe coding makes code cheap; intent is now the expensive part, so invest in the people and processes that get it right."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: []
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 1036
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6a569b706f19461755b11114/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Scaling Vibe Coding: Two Things IT Leaders Need To Focus On First

Forbes · Buyan Thyagarajan, Forbes Councils Member · 2026-12-28

Buyan Thyagarajan is a CRM/marketing automation expert at EigenX, specializing in manufacturing, higher education and financial services.
We have all done it: You walk up to a glass door, see a big handle and pull with confidence. Nothing moves. Then you notice the small sign: “PUSH.” The door wasn’t broken; the handle seemed to suggest one thing, and the sign said another.
AI-generated code is starting to feel the same way. It does exactly what the story said and still misses what the business meant. Most IT teams I see are going full steam ahead on AI coding. Leaders tag stories as AI-generated to prove value to their leadership. Developers lean on coding tools, hit their limits and learn to live with them. Token budgets that ran hot are being pulled back toward the use cases that truly pay off.
Next year’s rollout plans often focus on tactics: which tools, which agents and which methods. Architecture and design get skipped. That gap can come back to bite you later, as time spent building the wrong requirements and as security issues that stop projects from delivering.
User stories were never written for machines.
I have worked in agile teams for more than 10 years, and the story format hasn’t changed: “As a [user], I want [capability], so that [benefit].” On paper, the “so that” carries the intent. In practice, it rarely does. Most of a story’s weight sits in the acceptance criteria: where the feature starts, where it ends, some technical notes and a reminder to collaborate.
The real “why” stays in the head of the business user or business analyst. It’s left out on the assumption that it doesn’t add value. Human developers covered that gap by asking questions. An AI coding agent doesn’t ask; it builds what the story says.
I have seen this happen on two projects where we used AI coding. In one, a story covered a claimant changing who represents them: complete the form, sign it and submit. Every requirement was there. What was missing was the intent: An internal user had to review and approve the change before anything became final. Because that wasn’t in the story, the generated code updated the database at submission. Unwinding it meant painful design and implementation changes.
That pattern has a price. In my experience, a missed or misread intent adds about 60% more effort across delivery: roughly 20% in design, 20% in build and 20% in testing, plus the extra meetings and architecture rework that come with it.
Put intent ahead of the build.
Design should run one step ahead. You might think a separate design sprint is a step back to waterfall. The bigger fallacy is believing that design happens inside the build sprint, or that it can be skipped. When AI generates code in hours, skipping design only means building the wrong thing faster.
The answer isn’t a heavy requirements phase. It’s a small set of minimum artifacts, produced in one or two sprints by a parallel team and handed to the build teams as input: a data model, a security architecture and a technical design document that walks through the key use cases and explains the data model. These can give every story, and every agent, the context the story itself leaves out.
Intent can become a gate. Every story should carry an explicit intent statement, written by the business analyst and captured from the business, not inferred by the developer. That intent should get its own acceptance criteria, so it is tested rather than assumed. A story isn’t done until its intent passes. In the claimant example, one line (“changes take effect only after internal approval”) and one test would have saved weeks of rework.
Agents can then check the work. The best use of agents here isn’t writing more code; it’s reviewing. Agents can review stories for missing or conflicting intent, then validate the generated code against those stories during code review and update the stories when they find gaps. People should still own the intent; agents can make sure it survives into the code.
Grow developers and analysts into architect thinkers.
Process alone won’t close the gap. Someone still has to notice that the intent is missing, and an AI agent won’t. Thinking like an architect starts with one habit: asking the missing why.
Before a story goes to an agent, the developer or business analyst should challenge it. Why does this change matter? What has to happen before it becomes final? Who else is affected? In the claimant example, one question (“What happens after they submit?”) would have surfaced the approval step. Human developers used to ask these questions while they coded. With agents doing more of the coding, the questioning has to move earlier and become deliberate.
Leaders can build that habit the way architects learned it: by working next to one. Pair developers and analysts with architects in the design sprint so they coauthor the data model and technical design. Rotate them through the design team for a sprint or two, so the skill spreads across the build teams instead of sitting with a few people. 
Then measure what matters. Stop rewarding story points; reward intent captured and verified and track the rework you avoid. Make architect thinking an explicit expectation in the existing developer and business analyst career ladders. The junior path should change, too: Juniors must start by writing intent tests and reviewing agent output, learning the system by validating it rather than by writing boilerplate.
For IT leaders looking ahead, here are two key initiatives you can plan for next year:
• Prioritize process with a design sprint ahead of the build (data model, security architecture and technical design), intent written by the analyst with its own acceptance criteria and agents reviewing stories and validating code.
• Champion developers and business analysts who ask the missing why. Help them grow through pairing and rotations with architects, and measure that growth via rework avoided.
Vibe coding makes code cheap. Intent is now the expensive part, so invest in the people and processes that get it right.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
