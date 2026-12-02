---
id: "cbe1503c0c1b423b"
title: "The Rise Of AI Operations As A Board-Level Concern"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/02/the-rise-of-ai-operations-as-a-board-level-concern"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/02/the-rise-of-ai-operations-as-a-board-level-concern"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-02T12:00:00Z"
published_date: "2026-12-02"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Russell Sarder, Forbes Councils Member"]
language: "en"
summary: "In an AI-enabled business, competitive advantage shifts from who can build models to who can run services safely, consistently and at scale."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Google", "IBM"]
topics: ["health & science", "policy & regulation", "safety & ethics", "models & research"]
content_source: "fulltext"
word_count: 1025
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/68b9bdca7444d8d607e5569e/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# The Rise Of AI Operations As A Board-Level Concern

Forbes · Russell Sarder, Forbes Councils Member · 2026-12-02

Russell Sarder, CEO & Founder of AI CERTs – advancing global AI certification & education.
Boards did not wake up one day and decide they wanted to “talk about AI.” They are reacting to a simple operational shift: AI is moving from pilots into core workflows, and failure now shows up as customer impact, regulatory exposure and revenue drag.
That shift is visible in how organizations are structuring oversight. Gartner reported in mid-2024 that 55% of organizations have an AI board, based on a poll of more than 1,800 executive leaders. And EY’s analysis of Fortune 100 disclosures shows AI oversight moving into formal board committee coverage, with around 40% disclosing committee responsibility in 2025, versus 11% the year before.
The mistake is to treat that as a governance trend. It is an operating reality. Once AI touches the work that runs your business, you either operate it continuously or you accept preventable surprises.
Reliability Is Not Uptime When The System Can Sound Right While Being Wrong
Traditional software tends to fail loudly. When it crashes, you see it. On the other hand, AI often fails quietly. The output can remain fluent and confident while accuracy slips, compliance boundaries blur or edge cases multiply.
New York City’s small-business chatbot is a clean illustration of “quiet failure.” It is reported the bot gave guidance that could encourage illegal behavior.
For boards, this reframes the reliability question. It is not only “is it available?” It is also:
• Is it still performing to the agreed quality bar?
• Is it staying inside policy and legal boundaries?
• Is it behaving predictably under real traffic and real users?
• Is the cost of running it stable enough to scale?
If you only track uptime, you are measuring the wrong thing.
The Reliability Contract Every Tier-1 AI Service Must Have
The simplest way to make AI Operations (AIOps) board-relevant is to set a standard that is easy to audit. I call it a reliability contract. If an AI service is Tier 1, the contract must exist before you let the business depend on it.
A good contract has five parts.
1. Clear service targets: Availability and latency are table stakes, but Tier-1 AI also needs a defined quality target and a safety target. “Works well most of the time” is not a target.
2. Drift and degradation thresholds: AI services degrade when inputs shift, user behavior changes, products evolve or upstream data is altered. The contract must define what triggers investigation, rollback, retraining or feature-off.
3. Fallback paths that protect the business: When confidence is low or systems are down, what happens? Human review, rules-based fallback or graceful degradation. If the only fallback is “keep answering,” you do not have a safe service.
4. Change control with authority: Every production AI service needs versioning and release controls for prompts, policies, tools and model updates. The contract must also name who can stop a release and who can pull the kill switch.
5. Evidence, not opinions: You need logs and traceability sufficient to explain what happened after an incident. If you cannot reconstruct decisions, you cannot learn, and you cannot defend outcomes.
Observability That Matches How AI Actually Fails
Operations fails when you are blind. With AI services, the blind spots are predictable: data shifts, tool failures, latency spikes and outcome drift that nobody measures.
So observability has to cover the full service, not just the model.
At minimum, you want four layers of monitoring.
The first is data health. This requires an audit of freshness, missing fields, schema changes and distribution shifts. If your input moves, your output will move.
Then there is service health, which considers latency, timeouts, failure rates and dependency limits such as vendor throttling. These issues are common at scale and rarely show up in demos.
Next is behavior health. Consider your policy pass rate, refusal rate and abnormal usage signals. You are looking for early signs of misuse and boundary failure.
Finally, is outcome health. You will need to examine your escalation rate, human override, complaint categories and task success. This is where “up but wrong” becomes visible before it becomes public.
McDonald’s decision to end its AI drive-thru pilot with IBM after testing it for several years shows why outcome monitoring matters in real operating conditions.
In environments like that, accuracy is not the only metric. Recovery time, fallback behavior and operator trust become critical. If your AIOps stack cannot surface failure quickly and route it to the right owner, scale will punish you.
Mature AI Operations Looks Like Pause, Fix, Constrain, Then Relaunch
The most credible signal of operational maturity is not perfection. It is how a company responds when the service fails in public.
Google’s handling of Gemini image generation is a useful example because it shows controlled intervention. In February 2024, Google paused Gemini’s image generation of people after high-profile inaccuracies. That pause mattered because it reduced exposure while improvements were made, rather than arguing with users while the system kept producing errors.
In August 2024, Google began restoring the feature with tighter restrictions and a phased rollout.
That is the AIOps pattern boards should expect: containment, fixes, stronger guardrails and controlled reentry.
What Boards Should Ask For, Without Becoming The Operations Team
Boards should not run AI services. They should demand the operating evidence that indicates services are being run properly.
For each Tier-1 AI service, a board committee should be able to review a one-page view that answers:
• Are we meeting our targets for availability, latency, quality and safety?
• What drift or degradation did we detect, and what did we do about it?
• What were the highest-severity incidents, and how fast did we detect and recover?
• What changed in production since the last review, and what was rolled back?
• Who is the accountable owner for the business outcome, by name?
Boards are right to care about AIOps because reliability is now strategy. In an AI-enabled business, competitive advantage shifts from who can build models to who can run services safely, consistently and at scale.
If you can’t operate it, you can’t trust it.
