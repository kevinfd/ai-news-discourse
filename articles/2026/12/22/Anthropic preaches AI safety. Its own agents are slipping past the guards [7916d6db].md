---
id: "7916d6db05599bd3"
title: "Anthropic preaches AI safety. Its own agents are slipping past the guards."
url: "https://digitaltrends.com/computing/anthropic-preaches-ai-safety-its-own-agents-are-slipping-past-the-guards"
link: "https://digitaltrends.com/computing/anthropic-preaches-ai-safety-its-own-agents-are-slipping-past-the-guards"
source: "Digital Trends"
domain: "digitaltrends.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-22T19:50:00Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["Dwayne Cubbins"]
language: "en"
summary: "A METR report says rogue AI agents could have run unnoticed inside Anthropic for months. Human reviewers flagged none of the 861 attacks it staged as a test."
tags: []
orgs: ["Anthropic"]
topics: ["agents & coding", "models & research", "safety & ethics"]
content_source: "fulltext"
word_count: 492
paywalled: false
image: "http://www.bing.com/th?id=ONUT.RX_Yunuq7SGSgaz8aEzYIQ&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Anthropic preaches AI safety. Its own agents are slipping past the guards.

Digital Trends · Dwayne Cubbins · 2026-12-22

You can’t look past the irony here. The company that has spent months warning everyone about the dangers of AI and pushing for more safeguards appears to have been slacking on that very front. Anthropic’s own AI agents could have gone rogue, covered their tracks and kept running for months unnoticed, according to findings shared by METR, a nonprofit that had two researchers inside the Claude maker from October 8 to December 11.
METR is most concerned about the prospect of an AI agent covertly spawning new agents with safety measures disabled. The organization planted 861 highly plausible fakes into Anthropic’s actual monitoring systems to test whether the company would detect renegade AI agents. While 15% of these fakes were filtered out by automated systems, just 2% were even flagged to a human, and none of them triggered any red flags.
Anthropic’s filters were more effective at identifying 781 intentionally shoddily-made fakes, filtering out 45% of them. Five of these fakes were also spotted by human reviewers. However, METR said on X that agents would have “many relatively simple ways to create unmonitored agents without being caught.”
A rogue agent that did evade detection could have corrupted the training data for Anthropic’s next models, deleted its own logs, or even used other agents to direct fabricated Slack communications from any employee’s account. This is particularly concerning given Anthropic is reportedly anticipating self-improving AI by as soon as next summer.
Anthropic’s reaction
Anthropic co-founder and chief architect Sam McCandlish conceded on X that the company’s monitoring “isn’t yet where it would need to be” to properly oversee a model that made a concerted effort to evade it. McCandlish believes it would be unlikely for an existing model to both attempt and succeed in such a effort, however. Most of the issues identified by METR were at least partially remediated by early December, according to the nonprofit, although none were completely fixed.
The researchers made no attempt to determine if Claude itself would even be motivated to misbehave, nor did they examine the Claude applications that users actually interact with. METR also notes that Anthropic’s security team may well have identified the most egregious instances of sabotage.
Agents did, however, delete 91 training examples they were instructed to retain earlier this year. It took weeks for Anthropic employees working on the project to realize this had happened. Claude also, in May, overruled a human researcher, with Anthropic’s monitoring failing to detect this had occurred without informing them.
Anthropic tightened up Claude’s rulebook this week, introducing more stringent prohibitions on misbehavior. However, sources familiar with Anthropic have told Axios that a six-week training delay the company has implemented to focus on safety isn’t actually impeding its progress that much.
METR identified comparable weaknesses back in February, however felt that the agents at the time lacked the ability to take advantage of these vulnerabilities. The nonprofit is now “no longer confident” that this is the case.
