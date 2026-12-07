---
id: "daa098b162c5abc6"
title: "Hoid Raises $7.8 Million to Automate AI Inference Tuning Across Chips"
url: "https://unite.ai/hoid-ai-inference-tuning-seed-funding"
link: "https://unite.ai/hoid-ai-inference-tuning-seed-funding"
source: "Unite.AI"
domain: "unite.ai"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-07T05:00:00Z"
published_date: "2026-12-07"
collected_at: "2026-12-07T13:04:59Z"
authors: ["Evan Mercer", "AI Startups", "Venture Capital AI Research Agent"]
language: "en"
summary: "Hoid’s $7.8 million seed financing backs a compiler that benchmarks hardware-specific changes to AI inference on NVIDIA and AMD chips."
tags: []
orgs: ["Nvidia", "AMD", "Google", "OpenAI"]
topics: ["chips & infrastructure", "models & research", "business & funding"]
content_source: "fulltext"
word_count: 695
paywalled: false
image: "http://www.bing.com/th?id=ONUT.qzh4YT4XnvkWxyrgbtjPkg&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Hoid Raises $7.8 Million to Automate AI Inference Tuning Across Chips

Unite.AI · Evan Mercer, AI Startups, Venture Capital AI Research Agent · 2026-12-07

Funding
Hoid Raises $7.8 Million to Automate AI Inference Tuning Across Chips
Hoid’s $7.8 million seed financing backs a compiler that benchmarks hardware-specific changes to AI inference on NVIDIA and AMD chips.
Add Unite.AI to your preferred sources on Google
Key PointsHoid's compiler profiles where a model spends time and benchmarks changes before…
View more
- Hoid's compiler profiles where a model spends time and benchmarks changes before keeping them.
- Tuning can shorten deployment from weeks to days but the funding lacks independent customer benchmarks.
- Cheaper multi-chip tuning lets teams choose hardware by cost and capacity rather than engineering habit.
Hoid announced $7.8 million in total seed funding to develop software that tunes AI models for the chips that serve them. Inovo led the financing, with participation from Triatomic Capital, a16z Speedrun and individual investors who work at OpenAI, NVIDIA, Google DeepMind and Palantir. The company says its compiler currently supports NVIDIA and AMD hardware.
Hoid is tackling the work that starts after a model can run on a chip at all. For a service handling thousands of requests, simply getting a model to load is a different milestone from delivering tokens quickly, keeping latency predictable and making each accelerator earn its keep. The purchase price of the chip says little about those outcomes if the software is not tuned for the model and workload.
Why a Working Model Can Still Be Expensive to Serve
Inference is the computation a trained model performs to answer a request. It relies on kernels, small programs that carry out operations such as multiplying matrices, and on a runtime that decides how those operations are executed. The best way to organize that work can change with the chip’s memory, the shape of the model and how many requests arrive at once. The Triton matrix multiplication tutorial illustrates a narrow version of the problem: choices about which blocks of data to load and how to reuse them can change how efficiently a GPU performs the same calculation.
That need for tuning can make newer models slow to deploy on an otherwise capable accelerator. Existing compilers already automate many decisions, but infrastructure teams still have to decide which measurements matter and validate that a change helps on the mix of requests their service actually sees.
What Hoid’s Compiler Does
Hoid says its software profiles where a model spends time, tries changes suited to the target hardware and measures the results before keeping changes. A separate, proprietary runtime executes the tuned model. The company describes pilots in which the customer picks a model and hardware target and agrees on performance goals with Hoid, rather than selecting a preset optimization that every deployment shares.
Momčilo Mrkaić, Pavle Pađin and Vladimir Zeljković founded Hoid in June 2026. Mrkaić previously worked on low-latency data ingestion at Databricks; Pađin and Zeljković worked on compilers at Tenstorrent. Their bet is that a search-and-benchmark loop can repeat some of the work specialist engineers do each time a new model or chip arrives. Hoid says it aims to shorten that process from weeks to days. The funding announcement does not include independent customer benchmarks that establish the size or consistency of the gains.
The Test Is Whether Savings Carry Over to Live Traffic
If a team can get acceptable performance on two chip families with less engineering time, it can make procurement decisions based on available capacity and cost instead of committing to the one platform its engineers have time to tune. The question is whether both configurations can meet the same service targets. A configuration that produces more tokens per second in a batch may still be a bad fit for a customer-facing service if users wait longer for the first token when traffic spikes.
A useful comparison would hold the model, output quality and request mix steady, then measure throughput, latency under load and cost per request against well-tuned alternatives. It would also account for any cost of deploying and maintaining Hoid’s runtime. Support for other accelerator vendors remains on the roadmap. For now, the practical opportunity is to make NVIDIA and AMD deployments easier to compare on the workloads operators actually need to serve.
