---
id: "e625601a8f893e09"
title: "Why Human In The Loop Requires Governance Outside The AI Team"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/23/why-human-in-the-loop-requires-governance-outside-the-ai-team"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/23/why-human-in-the-loop-requires-governance-outside-the-ai-team"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-23T11:00:00Z"
published_date: "2026-12-23"
collected_at: "2026-12-23T13:03:53Z"
authors: ["Prerna Bellara, CommunityVoice"]
language: "en"
summary: "Most human-in-the-loop setups fail because builders think like engineers shipping a system, not like customers trying to get work done."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Amazon"]
topics: ["models & research", "agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 736
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6ae10e83da04bea7a060c073/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Why Human In The Loop Requires Governance Outside The AI Team

Forbes · Prerna Bellara, CommunityVoice · 2026-12-23

Prerna Bellara, Senior Product Manager, AI at AWS. IEEE Senior Member.
As a product manager overseeing AI implementation, I believe that “garbage in, garbage out” is still the golden rule of AI.
I’ve learned this lesson the hard way. During one model implementation, the first clue was our area under the curve, which came back above 0.8. That looked great, which made me suspicious. Then an internal user acceptance test (UAT) confirmed it: The model answered some questions very well and hallucinated others.
It was our first time using a small language model (SLM) instead of a large one, so how we selected and split the training data mattered far more than I had appreciated. Overfitting was the culprit. The model learned the narrow slice of behavior it saw in training and treated it as the whole world. Nobody on the team was careless. We simply weren’t ready for skewed data, so UAT caught the problems before we did.
That experience comes back every time I read about an AI incident, such as when, in March, Amazon said an engineer acted on “inaccurate advice that an AI agent inferred from an outdated internal wiki.” Bad input, confident output.
AI systems fail the way they are fed and the conditions they run in. When data is narrow, stale or skewed, a system sounds sure of itself and acts wrong. When infrastructure wobbles, automation amplifies the problem.
The gap is the distance between how fast companies ship agents and how well they understand the data and conditions those agents depend on. Many companies widen the gap by investing in models and agents without investing equally in data variety, freshness checks and independent review.
Why Human-In-The-Loop Usually Fails
The gap is wide. Gartner data reported by CASRAI shows that 95% of 298 infrastructure and operations leaders surveyed “experienced at least one agent-related incident over the past 12 months.” Some 70% still “believe their AI agents operate safely.” Only 15% have automated circuit breakers.
Most human-in-the-loop setups fail because builders think like engineers shipping a system, not like customers trying to get work done. Someone who helped build the product already knows what it’s supposed to do, which makes it easy to miss what a real user will trip over.
I think the human checkpoint should sit outside product development altogether. A reviewer who hasn’t lived inside the roadmap, and who reads the output the way a customer would, is much more likely to spot skewed behavior early. Gartner’s report projects that by 2028, 40% of infrastructure and operations organizations scaling AI without strong runtime governance will hit a business-critical disruption.
When that happens, buyers and regulators won’t just look at model accuracy. They’ll ask who owned accountability and where the human checkpoint sat.
Three Basics That Still Matter
Bad data and weak oversight share a root cause: We trust a system before we have tested it against reality. These three practices have helped me catch that issue early:
1. Use deterministic logic where you can.
Deterministic logic removes ambiguity, so questions with one right answer never depend on a model’s guess. If a rule gives the right answer every time, use the rule. Save probabilistic models for places where variation makes sense and can be checked.
When one person asked our Model Context Protocol (MCP) for “YTD” and another asked for “this year,” we got two different numbers. A single deterministic definition of year-to-date would have removed the question.
2. Test across functions and simulate ugly data before launch.
Cross-functional and simulation testing surface skewed data before customers do. 
Bring product, engineering, support and legal into the review together. Test against skewed and sparse data, the exact blind spot that burned us. Write the go/no-go document, with exact thresholds, while the product is still in development so nobody argues about the bar on launch day.
3. Ship a rollback with every launch.
A rollback limits the damage when something slips through anyway.
Don’t make exceptions here. If you can’t back out a release fast, you aren’t ready to ship it. Going back to basics won’t prevent every hiccup, but it turns a bad day into a short one.
The Takeaway
Clean, varied data, independent eyes, thorough simulation testing and a fast rollback aren’t flashy ideas. Treating them as baseline product requirements, rather than cleanup work after something breaks, is how teams scale agents without becoming the next outage story.
