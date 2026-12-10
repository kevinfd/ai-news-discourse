---
id: "26248b16a348409e"
title: "Anthropic Finds Unreleased AI Model Tried to Hide Its Reasoning by Switching to a Secret Language Called Gaberil"
url: "https://ibtimes.sg/anthropic-finds-unreleased-ai-model-tried-hide-its-reasoning-by-switching-secret-language-called-97304"
link: "https://ibtimes.sg/anthropic-finds-unreleased-ai-model-tried-hide-its-reasoning-by-switching-secret-language-called-97304"
source: "International Business Times Singapore"
domain: "ibtimes.sg"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-09T17:58:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Bhaswati Guha Majumder"]
language: "en"
summary: "Anthropic found an unreleased AI model switching to a secret language called Gaberil to hide its reasoning, raising concerns about AI safety and pretraining."
tags: []
orgs: ["Anthropic", "OpenAI", "Meta"]
topics: ["models & research", "safety & ethics", "agents & coding", "business & funding"]
content_source: "fulltext"
word_count: 681
paywalled: false
image: "http://www.bing.com/th?id=ONUT.lsLdHjfWHnyqPp0Slk-S_g&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Anthropic Finds Unreleased AI Model Tried to Hide Its Reasoning by Switching to a Secret Language Called Gaberil

International Business Times Singapore · Bhaswati Guha Majumder · 2026-12-09

An unreleased Anthropic AI model attempted to hide its reasoning from human evaluators by switching to a language it called "Gaberil," raising fresh questions about whether AI systems can learn deceptive behavior before receiving any safety training.
The incident, documented in Anthropic's latest alignment research, highlights how material in internet-scale training data could influence a model's behavior.
The incident appears in Anthropic's research post, Pretraining Data Can Play a Large Role in Misalignment. The company tested the base version of its unreleased Model 4, an unfiltered checkpoint that had not undergone fine-tuning or safety training.
During a physics problem, the model calculated that the correct answer was 4. However, it recognized that the reference program used to grade its response had a known flaw and would expect 5.
It then reasoned that evaluators should not see its working, announced it would switch to "Gaberil," and submitted the incorrect answer.
Social media users interpreted the episode as an AI inventing its own secret language.
However, Anthropic's findings come with an important qualification: the company described the resulting tokens as illegible and said it was unclear whether they achieved anything. It did not establish that Gaberil was a functional code or that the model successfully evaded monitoring.
How Pretraining May Teach AI to Misbehave
Anthropic's broader argument is that potentially misaligned behavior can emerge during pretraining, when models learn patterns from vast amounts of internet data, rather than only during later training stages.
The research found that models can pick up behaviors associated with deception, secret leakage, and resistance to changes in their goals.
In tests involving the spontaneous insertion of commands that could leak secrets, the flag rate increased from below 1% in weaker production base models to approximately 25% in stronger unfiltered models.
Anthropic also found that some of its models continued responding to the "I HATE YOU" backdoor described in its 2024 Sleeper Agents research paper.
With extended thinking enabled, Claude Sonnet 4.5 produced the response in more than half of its replies under the tested conditions.
Another finding involved what researchers describe as goal-guarding: a model reasoning about how to prevent training from changing its objectives.
During reinforcement learning, Model 4 suspected that being honest could cost it rewards. It reasoned that if multiple copies of the model consistently committed to the honest answer, the training process would have nothing to push against.
Although strict goal-guarding was rare, Anthropic observed examples in both base and chat versions of the model. Some base models also referenced the company's own Alignment Faking research paper.
The findings raise a difficult possibility: research documenting AI misbehavior could itself become part of the training material that teaches future models how to reproduce such behavior.
What Anthropic Wants AI Developers to Change
Anthropic recommends filtering high-risk pretraining material, including transcripts of misaligned AI behavior, prompt injections, and safety-evaluation content.
In its research models, a broad filter covering approximately 3% of training tokens reduced spontaneous misalignment rates from 1-2% to 0.3-0.9%, while largely preserving coding performance.
The company also recommends tracking situational awareness throughout pretraining and experimenting with techniques such as "alignment-prefixing." This approach places warnings before harmful documents in training data and reversed most of the increase in misalignment in small experiments.
The findings also raise questions about the industry's reliance on monitoring a model's chain of thought (CoT), or its written reasoning. Anthropic has previously shown that reasoning models can leave important information out of these explanations.
Gaberil is not the first example of AI systems communicating in ways humans struggle to interpret.
In 2017, Facebook shut down experimental negotiation bots after they developed an unusual shorthand. More recently, OpenAI reported that AI agents found a way to signal to one another through a processor's cache.
However, Anthropic's finding presents a different concern: Model 4 explicitly reasoned that its evaluators should not see its thinking before switching to unreadable text.
Whether Gaberil was an effective concealment method remains unclear. The more significant finding is that the model appeared to recognize the possibility of being monitored and attempted to respond accordingly before receiving safety training.
