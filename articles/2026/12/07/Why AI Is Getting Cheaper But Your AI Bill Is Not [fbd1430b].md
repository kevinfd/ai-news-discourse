---
id: "fbd1430b0a15b239"
title: "Why AI Is Getting Cheaper But Your AI Bill Is Not"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/07/why-ai-is-getting-cheaper-but-your-ai-bill-is-not"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/07/why-ai-is-getting-cheaper-but-your-ai-bill-is-not"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-07T12:00:00Z"
published_date: "2026-12-07"
collected_at: "2026-12-07T13:04:59Z"
authors: ["Prashant Jalan, Forbes Councils Member"]
language: "en"
summary: "Although AI models are becoming cheaper, efficiency gains can be offset by growing usage and more complex workflows."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Google", "UK"]
topics: ["models & research", "agents & coding", "policy & regulation", "chips & infrastructure"]
content_source: "fulltext"
word_count: 858
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/69271558cff998ddddfee339/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Why AI Is Getting Cheaper But Your AI Bill Is Not

Forbes · Prashant Jalan, Forbes Councils Member · 2026-12-07

Prashant Jalan is the founder of Guickly and previously led applied AI teams in the mapping technology industry.
When I worked at Google, my team spent real effort making models cheaper to run. We profiled them, found the waste and removed it.
However, the savings rarely showed up as savings. A model that became twice as efficient did not halve anything the following quarter. It got run twice as often, or it made room for a larger model that needed exactly the headroom we had just freed. I think about that every time an executive tells me they are waiting for AI to get cheap.
The prices are falling, but the bills are not.
These executives are right about the prices. Model costs really are collapsing, on the order of tenfold per generation by Bain’s estimate. What does not follow is the part everyone assumes comes next.
Bain’s analysis puts both numbers side by side. The cost of a million tokens fell by half between December 2024 and December 2025. Over the same period, tokens consumed grew four and a half times. Cost per task often stayed flat. Each new model generation is expected to be the turning point. While this has yet to be the case, companies keep budgeting as though the next one will settle it.
The reason sits inside your company.
The vendors are the easy target here. The mechanism is mostly internal. Bain names three behaviors that match what I see in nearly every company I talk to.
First, companies rarely retire older models. When a new model launches, teams move to it, even for tasks the previous model handled well. The savings from continuing to use the older model go unrealized, while the newer model becomes the default. Meanwhile, the previous generation keeps getting cheaper, but much of the work has already moved on.
Tasks also become more complex. A single request to an agent can trigger a series of model calls as it plans, checks its work and retries. Each call adds to the bill. As workflows become more ambitious, the number of tokens required to complete a task can grow faster than the cost of each token falls.
Finally, usage expands. When a team sees an agent succeed on one workflow, it looks for other tasks the agent could handle.
I continue to see the Jevons paradox used to highlight this pattern. In 1865, the economist William Stanley Jevons noticed that more efficient steam engines did not reduce Britain’s coal consumption. They increased it. Cheaper power made more things worth doing with power, so people did more of them.
Efficiency lowers the price of an input, but it does not lower the bill when the input is genuinely useful. AI is genuinely useful. That is precisely why the savings keep getting spent rather than banked.
Measure the task before you touch the model.
If the price curve will not deliver the savings, something inside the company has to. It starts with measurement.
On my team at Google, compute cost was a number that we watched as closely as latency. Profiling taught me that the expensive part of a workload is rarely where anyone assumes it is. You find it by measuring, not by guessing.
Most companies I talk to cannot say what a single task costs them. They know the monthly invoice and the number of seats, but they cannot tell whether one workflow is quietly consuming most of the budget. Attributing spend to the task and the team that generated it is unglamorous work, but until it exists, every other cost decision is a guess.
Match the model to the work.
The most common pattern I see is one frontier model wired into every workflow, often because it was the first one procurement approved. Summarizing a meeting and investigating a production outage often run on the same expensive model, even though the former requires far less capability than the latter.
Analysts expect this to change. Gartner predicts that by 2027, organizations will use small, task-specific models at least three times more than general-purpose large language models, pointing to faster responses and lower compute costs.
Architecture is where that choice pays off. Route routine steps to smaller models and reserve frontier models for work that requires more complex reasoning. When the same questions recur, reuse previous answers rather than paying to generate them again. The goal is to match the cost of each model call to the value and complexity of the work it performs.
Here’s the question for your next budget cycle.
The strategic question is not when AI gets cheap. It is whether your margins depend on that happening. If your business case assumes the price curve will bail you out, you do not have a business case. You have a bet on somebody else’s roadmap, with no control over the timing and no fallback if it slips.
Model prices will keep falling. That part is not in doubt. What is still open is whether anyone inside your company is responsible for turning cheaper tokens into better margin, or whether the savings get spent the way they always have.
