---
id: "83ace9c86017f05c"
title: "AI agents don't need GPUs for most of what they do"
url: "https://businessinsider.com/sc/why-ai-agents-dont-need-gpus-for-every-task"
link: "https://businessinsider.com/sc/why-ai-agents-dont-need-gpus-for-every-task"
source: "Insider"
domain: "businessinsider.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-15T08:22:00Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Sponsor Post"]
language: "en"
summary: "Discover why AI agents use CPUs for data retrieval and orchestration, saving GPUs for demanding AI workloads to cut costs and improve performance."
tags: []
orgs: ["Intel", "Meta"]
topics: ["chips & infrastructure", "agents & coding", "models & research", "policy & regulation"]
content_source: "fulltext"
word_count: 965
paywalled: false
image: "http://www.bing.com/th?id=ONUT.Ii7wvvBFX1J67TNQlsTApg&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# AI agents don't need GPUs for most of what they do

Insider · Sponsor Post · 2026-12-15

Enterprise AI planning often assumes that running AI models requires graphics processing units (GPUs), as a recent Lenovo study observed. GPUs are specialized chips built for vast numbers of simultaneous calculations, which makes them the right tool for the heaviest jobs, such as training large models. But they are expensive to buy and run, and much of the capacity companies buy sits idle. In a VentureBeat Research survey, 83% of enterprises running their own GPUs said they use half or less of their capacity.
AI agents don't require GPUs for most of what they do. Tasks like searching document libraries, querying databases, checking records, and running short scripts are all jobs for a central processing unit (CPU), the general-purpose chip in every server and laptop, designed to handle a variety of tasks in sequence. The CPU also plays a very big role in ensuring security for accelerators and in the agentic loop. The GPU comes in mainly when the agent calls on the AI model to reason or draft an answer.
Enterprise AI is really a question of placement: directing each task to the right chip, in the right place. That placement affects speed and cost, but also security: where sensitive data stays, who and what can reach it, and whether it remains where policy and regulations require. Because agents search files, query databases, and activate tools, every step they take widens the surface that must be protected. Where AI runs is now a design decision, and security is a critical part of that design, built into the architecture before an agent ships rather than added afterward.
Adding GPUs won't speed up most agentic work
Most of an agent's time is spent away from the GPU. In research by the Georgia Institute of Technology and Intel, CPU processing, such as database searches and step coordination, accounted for up to 88% of an agent's total response time in some workloads. More GPU power won't reduce that time, because the GPU is left waiting for the CPU.
In Bank-World, a recent benchmark of AI agents on banking workflows, a typical task involved 33 tool calls and 15 document retrievals, all run or coordinated by the CPU. That work multiplies as agents spread across a business.
The market has noticed. Global market intelligence firm TrendForce expects server CPU shipments to grow 40% in 2027 as AI providers roll out agents.
Some AI models don't need a GPU at all
CPUs can also handle some inference, getting answers from a trained model. Intel® Xeon® 6 Processors have a built-in feature, Intel® Advanced Matrix Extensions (AMX), that speeds up the calculations AI models depend on, allowing them to run some small and medium-sized AI models without a GPU.
That is enough to serve a small team. In tests by Lenovo, servers powered by Xeon 6 ran Meta's eight-billion-parameter Llama 3 model for up to eight users at once, starting each reply in under 0.2 seconds — fast enough for an internal assistant.
A complete retrieval-augmented generation (RAG) system, which grounds AI answers in a company's own documents, can run this way too. NetApp's AIPod Mini with Intel runs a RAG chat pipeline on Xeon 6, with no GPU. It's air-gapped (cut off from outside networks), so documents stay on the premises, and NetApp says it can serve more than 30 users at once.
Intel recommends reserving GPUs for tasks such as training a large model or serving it to hundreds of simultaneous users, and running other tasks on servers the company already owns. Costly GPU capacity is then dedicated to work that justifies it.
Each step should run where it fits best
No single location suits every AI task. Before deploying an agent, teams can measure each step against latency, cost, data sensitivity, and governance, using tools such as Intel's software.
Intel® Core™ Ultra Processors have a neural processing unit (NPU) designed for AI, which is well-suited to work with sensitive data. Edge computing, near where data is produced, suits low-latency work. A self-hosted data center suits governed services, with Intel® Trust Domain Extensions (Intel® TDX) isolating confidential workloads in hardware. The cloud offers scale and the largest models.
A single agentic workflow can use several of these. Sensitive documents can be processed on an employee's PC, with retrieval and business logic in the company's data center, and only the most complex reasoning sent to the cloud. Customer records stay in-house, and cloud costs arise only where they add value.
Intel collaborated with Arizona State University (ASU) to co-develop a custom, built-in play card AI agent that automatically translates opponent game footage into digital whiteboard diagrams, leading to an ASU projected 15% to 20% reduction in game preparation time for ASU coaching staff.
That is the architecture Intel is engineering, from the PC to the cloud: The right work on the right compute, in the right place, judged by what a completed task costs rather than how fast a model runs.
Discover how Intel is shaping the future of enterprise AI with the right compute for every workload.
This sponsored post was created by BI Studios with Intel.
Notice & Disclaimers
© Intel Corporation. Intel, the Intel logo, and other Intel marks are trademarks of Intel Corporation or its subsidiaries. Other names and brands may be claimed as the property of others.
No product or component can be absolutely secure.
AI features may require software purchase, subscription or enablement by a software or platform provider, or may have specific configuration or compatibility requirements. Data latency, cost, and privacy advantages refer to non-cloud-based AI apps. Learn more at intel.com/AIPC.
Your costs and results may vary. Intel technologies may require enabled hardware, software or service activation.
Intel does not control or audit third-party data. You should consult other sources to evaluate accuracy.
