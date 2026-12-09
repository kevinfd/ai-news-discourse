---
id: "48bed20d17443b0b"
title: "Meta’s cheapest AI model just got 30% cheaper"
url: "https://thenewstack.io/muse-ember-price-cut"
link: "https://thenewstack.io/muse-ember-price-cut"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-08T16:11:40Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Frederic Lardinois"]
language: "en"
summary: "Only a month after launching Muse Ember , Meta on Tuesday released an update to its smallest Muse model that scores higher on agentic coding benchmarks, is 30% cheaper, and no longer charges extra for long prompts. \n\n Muse Ember 1.1 is available now in Muse Code and through the Meta Model API , as well as through Google Cloud, Cloudflare, Oracle, OpenCode, OpenRouter, Vercel, and Box. \n\n It will…"
tags: ["AI", "AI Models", "Large Language Models"]
orgs: ["Meta", "OpenAI", "Anthropic", "Google", "Oracle", "China", "DeepSeek"]
topics: ["models & research", "business & funding", "agents & coding", "products & launches"]
content_source: "summary"
word_count: 715
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Meta’s cheapest AI model just got 30% cheaper

The New Stack · Frederic Lardinois · 2026-12-08

Only a month after launching Muse Ember , Meta on Tuesday released an update to its smallest Muse model that scores higher on agentic coding benchmarks, is 30% cheaper, and no longer charges extra for long prompts. 

 Muse Ember 1.1 is available now in Muse Code and through the Meta Model API , as well as through Google Cloud, Cloudflare, Oracle, OpenCode, OpenRouter, Vercel, and Box. 

 It will be free to use through Dec. 15 and after that, it will cost $0.07 per million input tokens and $0.35 per million output tokens. 

 Ember as a subagent 

 While these smaller models continue to get better, they still trail their larger brethren, so just like with other models in the same class, including OpenAI’s Luna and Anthropic’s Haiku models, the idea here is to use Ember for subagents. 

 “A larger model like Muse Wonder plans, Muse Ember handles the volume,” Meta writes in its announcement. 

 Cheaper long contexts 

 Meta says it moved Ember to a “more efficient architecture” and notes that this now allows it to handle longer context windows at a much lower cost. According to its own data, at 256,000 tokens of context, generating a token on Ember 1.1 now costs the company roughly what it did on Ember 1.0 at 48,000. 

 On Ember 1.0, processing new input with a million tokens of context cost roughly 12 times as much as it did at 32,000 tokens, according to Meta’s charts. On Ember 1.1, it’s closer to twice as much. 

 Sadly, Meta hasn’t said what exactly it changed under the hood, but to get to these numbers, the team may have opted for a change in the model’s attention mechanism and KV cache (and a different attention pattern would also mean Ember 1.1 is based on a new training run). 

 Benchmarks 

 According to Meta’s results, Ember 1.1 scores 41 on Artificial Analysis’ Intelligence Index , up from 36 for Ember 1.0 and ahead of Haiku 5.5 (37) and GPT-6 Luna (28) — with all three running at maximum reasoning effort. 

 On Terminal-Bench 4.1, which tests agentic coding in a terminal, Ember 1.1 scores 54, up from 41.9, with Anthropic’s Haiku 5.5 coming in at 33.3. 

 It’s also better at digging through long PDFs and computer use, at least according to its GDP.pdf and OSWorld scores. 

 Meta’s Muse Ember 1.1 benchmarks. Credit: Meta. 

 The one benchmark where Haiku 5.5 still beats Ember is FrontierCode, which grades whether a repository maintainer would merge a model’s code. Here Haiku still leads the competition with a score of 34.9 compared to Ember’s 29.7. 

 Meta says it ran Ember 1.1 through the same safety testing framework as its bigger models. In this, Ember scored below the framework’s high-risk thresholds after mitigation. 

 Chinese open-weights rivals 

 Meta’s comparison leaves out the Chinese open-weights models in this class, such as DeepSeek V4.1 Flash, Z.ai’s GLM-5.3-Flash, and Xiaomi’s MiMo-V2.6-Flash. 

 All of them trail Ember on Artificial Analysis’ index, but since their weights are open, third-party clouds often sell them for less than their makers charge, while still often getting the job done. 

 Meta’s Muse Ember 1.1 intelligence vs. cost. Credit: Meta. 

 Pricing 

 As with so many recent model releases across labs, Meta’s pitch for Ember 1.1 isn’t just its capabilities but also price. 

 On top of the 30% cut for input and output tokens, cached input reads now cost half as much as for the first Ember iteration, and the company is getting rid of its surcharge on long prompts. Ember 1.0 billed any request with 200,000 or more input tokens at $0.30 and $1.50 per million tokens, three times its standard rate. 

 Anthropic’s Claude Haiku 5.5 and OpenAI’s GPT-6 Luna both charge $0.10 per million input tokens and $0.50 per million output tokens, and both get more expensive once prompts get long. Haiku’s rates go up fivefold past 100,000 tokens, while Luna’s higher rates kick in at 272,000 tokens. 

 Haiku, Luna, and Ember all launched at the same list price, so what matters now is how many tokens a model needs to finish a task and what happens to the bill once prompts get long. On Meta’s numbers, at least, Ember 1.1 comes out ahead on both. 
 The post Meta’s cheapest AI model just got 30% cheaper appeared first on The New Stack .
