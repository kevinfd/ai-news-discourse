---
id: "a0634f95bc1dfc3a"
title: "How SPACE Might Save Your AI Road Map"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/11/how-space-might-save-your-ai-road-map"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/11/how-space-might-save-your-ai-road-map"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-11T15:00:00Z"
published_date: "2026-12-11"
collected_at: "2026-12-12T13:04:23Z"
authors: ["Gulabi Rajasekar, Forbes Councils Member"]
language: "en"
summary: "One of the most valuable product skills today is not only knowing how to build AI-powered products but also knowing when not to."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Anthropic", "OpenAI"]
topics: ["models & research", "agents & coding", "products & launches", "jobs & society"]
content_source: "fulltext"
word_count: 1016
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/664799c0930477aa063a1e35/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# How SPACE Might Save Your AI Road Map

Forbes · Gulabi Rajasekar, Forbes Councils Member · 2026-12-11

Gulabi Rajasekar is the Principal Product Manager at Upwork.
AI is a remarkable tool, and it continues to change the paradigm of work. So it is natural that companies with long-standing successful products have shared a familiar road map item: “Add AI.” Sometimes, it’s tied to a real user problem. Other times, it has been a reaction to a competitor’s launch or a belief that standing still is riskier than moving. The result has been a wave of AI features bolted onto products that already worked well, adding latency, cost and uncertainty in exchange for one very impressive demo.
Having led the development of several AI products, I’ve come to believe that one of the most valuable product skills today is not only knowing how to build AI-powered products but also knowing when not to. To make that call systematic, I use a five-part framework called SPACE: schema structure, predictability, automation context, cost-to-serve and effort.
S: Schema Structure
Implement AI when incoming data is unstructured: emails, free-text payloads, images, call transcripts. These inputs need semantic interpretation before any system can act on them, and that is exactly what language and vision models do well.
Keep it deterministic when the schema is already rigid and relational. A standard SQL ledger calculation doesn’t need to be “understood.” A model between a well-structured query and its answer adds a failure mode and removes nothing.
P: Predictability
Implement AI when the best path is probabilistic and benefits from flexible pattern matching: triaging, brainstorming, summarizing, suggesting upon prompt. Variance and nuance, in this context, bring about delightful “aha!” moments as the tool becomes a trusted thought partner.
Keep it deterministic when the core execution loop demands 100% predictability and/or stakes are high, which translates to users wanting more control. Automated accounting, security compliance gates and page navigation are some good examples. Variance here reads as AI slop.
A: Automation Context
Implement AI when what you’re building can naturally evolve into headless, machine-to-machine orchestration: background layers where agents delegate tasks to other agents or services.
Keep it deterministic when the surface is a sensitive, consumer-facing service where human authenticity, individual taste and touch matter. For example, when hiring managers can’t differentiate between different applicant responses to a job and they all sound like polished yet generic machine output, the platform ends up inheriting the trust erosion.
C: Cost-To-Serve
Implement AI when the value created scales high enough to absorb variable token inference fees.
Keep it deterministic when you’re running high-frequency, low-margin microservices. Heavy compute on a thin-margin, high-volume workflow produces margin compression that no model optimization will fix.
Alternatively, decide if you need a fine-tuned model or if prompting is sufficient for your MVP AI feature. Aakash Gupta, who writes the Product Growth newsletter, has seen this play out: One B2B team spent six months and $150,000 fine-tuning a support model, and it came out marginally better. A competitor shipped the same feature in three weeks with a prompt template and document retrieval. Start with a prompt and retrieval. Fine-tune only when the evidence says the cheap version can’t do the job.
E: Effort (Interaction Cost)
Interaction cost is the effort a user spends to get an outcome: the clicks, the typing, the waiting, the learning curve and the re-checking of results they don’t fully trust. Your current product’s interaction cost is the baseline, and the benchmark an AI feature has to beat.
Implement AI when it shortens the distance between the user’s intent and the outcome they need: fewer steps, less time to outcome, minimal verification and cheap recovery when a prediction is wrong. Consider why tools such as ChatGPT and Claude are so compelling. They consolidate work that once meant searching by keywords, navigating multiple websites, cross-checking sources and manually synthesizing information into one conversational interface that starts with a plain-language prompt.
Keep it deterministic when AI adds rounds of prompting, waiting or checking the user didn’t have before, or when a wrong prediction would take them somewhere they must work to get back from. User control matters, so the manual path should stay fast.
A chat box that replaces a two-click workflow with a prompt, a wait and a verification step has raised interaction cost. A feature that removes a form entirely by reading the email the user already received has lowered it.
This is why I keep returning to a quote by Anthropic’s Boris Cherny on latent demand, which sits at the center of good product work: “You can never get people to do something they do not yet do. You can find the intent they have and steer it to let them better capitalize on that intent and do what they want more easily.” Users arrive with a goal: Reconcile the invoice, find the right apartment, get the answer. They did not arrive wanting to prompt an AI. The best AI products honor that intent and drive interaction cost down, often until users never think about the model at all.
Be disciplined about where AI earns its place: on unstructured inputs, in probabilistic problems, in the machine-to-machine layer, at margins that can bear it and in service of an intent the user already had.
Like any tool, the craft in mastering AI is knowing its merits and its flaws. Time to build has dropped significantly, but when a launched feature does not work, learning and identifying next steps on whether a feature needs to be sunset versus just iterated upon still takes time and costs real money.
AI and user behavior will keep evolving, and this framework may evolve with them. But decisions grounded in first principles and core human needs will outlast any technology shift, and they will produce honest, scalable and successful products.
So before your next road map review, take every item tagged “AI” and score it against all five letters. Keep the ones that earn their place, shrink/rethink the ones that only half earn it, and cut the ones that exist to make a good demo.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
