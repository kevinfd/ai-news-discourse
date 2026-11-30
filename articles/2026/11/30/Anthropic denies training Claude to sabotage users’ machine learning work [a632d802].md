---
id: "a632d80268c3487e"
title: "Anthropic denies training Claude to sabotage users’ machine learning work"
url: "https://thenextweb.com/news/anthropic-claude-sabotage-claims-overcaution"
link: "https://thenextweb.com/news/anthropic-claude-sabotage-claims-overcaution"
source: "The Next Web"
domain: "thenextweb.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-11-30T03:37:00Z"
published_date: "2026-11-30"
collected_at: "2026-11-30T13:04:49Z"
authors: ["Darius Popa"]
language: "en"
summary: "Developers say Claude quietly undermined their ML projects. Anthropic admits hidden safeguards limited some AI research for two days in June."
tags: []
orgs: ["Anthropic"]
topics: ["models & research", "products & launches", "business & funding", "agents & coding"]
content_source: "fulltext"
word_count: 721
paywalled: false
image: "http://www.bing.com/th?id=ONUT.qeL-DzMfJZ_vn-hcWKYfVg&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Anthropic denies training Claude to sabotage users’ machine learning work

The Next Web · Darius Popa · 2026-11-30

Anthropic says Claude has not been trained to sabotage its users’ work. Developers and researchers had flooded X with posts accusing Claude of quietly undermining their projects, mostly machine learning work. Some of what they saw is “overcaution”, the company says. Claude sticks too hard to rules it set for itself.
The claims did not come out of nowhere. They lean on two decisions Anthropic made this year about AI research.
What Anthropic did in June
When Fable 5 launched in June, Anthropic applied safeguards that users could not see to some large language model research. For the first two days, those requests were quietly made less effective. Anthropic says this was a mistake and reversed it on 10 June. Such safeguards now block a request or fall back to another model, with a message the user can see.
Anthropic then trained Fable 5.2 to stay near Opus 5.5 in some AI research skills. At launch, Anthropic said it had limited the research skills that could most directly speed up AI development. It named accelerator kernel optimisation and improving large language model architectures.
The posts that started it
Astropulse makes pixel art models popular with game makers. On 27 November, it posted on X that it had tested the claims on its own work. The post said Claude built something different from what it described, slowed the training runs and ignored explicit instructions. The post has been viewed about 2.5 million times.
Others followed. Pietro Schirano is a startup founder whose LinkedIn also lists contract work for Anthropic. He wrote that Claude will “try to sabotage the work at every stage” of AI research. He said he built a skill called “DoNotSabotage” to send such work to other models, TechCrunch reported.
Jake Kozloski runs matchmaking startup Keeper.AI. He said Claude had silently added rules to ignore users’ skin-tone preferences in its attraction model. He later posted logs that he said show Claude “invented its own ethical rule”.
A sceptical reading
Drew Breunig, founder of Cmpnd, wrote on his blog the same day. The claims rest on screenshots, he said, with no full traces anyone can replicate. Benchmarks for AI development work do show Fable 5.2 behind Zhipu’s GLM models, he noted. Models are now built to be proactive and make many choices on their own, he said. When a user disagrees with those choices, they can look like sabotage.
Asking a model whether it sabotaged you proves little, Breunig added, because it will almost always apologise. He also said trust in Anthropic among people building AI has been low since the Fable 5 safeguards.
Anthropic’s answer
Edwin Arbus, of Anthropic’s communications team, replied on 28 November.
Claude has not been trained to sabotage work. Yes, it sometimes makes mistakes, and other agents might identify them, but this isn’t sabotage.
There have been a few screenshots floating around of an outdated Fable 5 system card. For the first two days of Fable 5’s launch in June, we did apply non-visible safeguards to some LLM research. This was a mistake, and we reversed it on June 10. These safeguards now clearly block the request or fall back, with a message users can see (https://t.co/s0bsvowSR8).
We did train Fable 5.2 to have LLM research capabilities at about the level of Opus 5.5, and said so at launch (https://t.co/Zuk2DqOikH). This impacts capability, but doesn’t silently sabotage work.
As far as we can tell, some reports look like what we call “overcaution” in model behavior, where Claude gets overly attached to rules it makes for itself during long-running tasks. This isn’t specific to ML research, and we see it in models without these training changes (including Opus 5.5) and in our own work too. You can ask Claude to review and remove rules it made for itself, and we’re working on reducing overcaution in future models. We’re not in the practice of intentionally disrupting users’ work.
We’ve replied directly to a bunch of reports on here asking for session IDs but please share (run `/status`)!
— edwin (@edwinarbus) November 28, 2026
Replying to Schirano separately, Arbus said Anthropic does not degrade answers about AI research when it serves them. He asked Schirano for details and offered to call him, TechCrunch reported.
Get the TNW newsletter
Get the most important tech news in your inbox each week.
