---
id: "63c1a6bc34181006"
title: "NVIDIA Announces Model Risk Bench to Help Identify and Mitigate Safety Risks"
url: "https://blogs.nvidia.com/blog/open-model-risk-management-framework"
link: "https://blogs.nvidia.com/blog/open-model-risk-management-framework"
source: "NVIDIA Blog"
domain: "blogs.nvidia.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-01T10:00:04Z"
published_date: "2026-12-01"
collected_at: "2026-12-01T13:06:57Z"
authors: ["Kari Briski"]
language: "en"
summary: "NVIDIA is introducing Model Risk Bench , a suite that builds on joint risk-management and evaluation work with Microsoft and contributions from the broader ecosystem, helping developers and enterprises assess model risks and evaluate potential mitigations.  \n Working with partners across the Open Secure AI Alliance and the broader ecosystem, the Model Risk Bench brings together shared risk…"
tags: ["AI", "Agentic AI", "Cybersecurity", "NVIDIA NIM", "Open Source", "Trustworthy AI"]
orgs: ["Nvidia", "Microsoft", "Hugging Face", "Scale AI"]
topics: ["models & research", "safety & ethics", "chips & infrastructure", "agents & coding"]
content_source: "fulltext"
word_count: 613
paywalled: false
image: "https://blogs.nvidia.com/wp-content/uploads/2026/11/agentic-ai-visual-model-safety-pr-dc2026-5984655-v4.png"
discussion_url: null
score: null
comments: null
community: null
---

# NVIDIA Announces Model Risk Bench to Help Identify and Mitigate Safety Risks

NVIDIA Blog · Kari Briski · 2026-12-01

NVIDIA is introducing Model Risk Bench, a suite that builds on joint risk-management and evaluation work with Microsoft and contributions from the broader ecosystem, helping developers and enterprises assess model risks and evaluate potential mitigations.
Working with partners across the Open Secure AI Alliance and the broader ecosystem, the Model Risk Bench brings together shared risk definitions, evaluations and targeted post-training, giving developers a practical path to assessing and mitigating model risk, from identifying weaknesses to measuring the effects of mitigations. NVIDIA and Microsoft have developed a common risk taxonomy and evaluation guidance spanning cybersecurity, data protection, content, human-AI interaction and bias.
Separately, Artificial Analysis has independently applied elements of the taxonomy and evaluation approach in its Artificial Analysis Safety Index, a leaderboard comparing open weight and proprietary models through consistent tests aligned to the taxonomy. Its initial focus is cybersecurity and content-related harms, with public results for enterprises and private report cards to help model builders refine their work.
By testing both harmful and legitimate requests, Artificial Analysis offers the index to help teams check that stronger safeguards preserve useful model behavior.
The ecosystem is also actively contributing to three different areas:
Evaluation and benchmarking:
- ALICE contributes seven open evaluation datasets built from real-world adversarial examples.
- Applied Compute is working with partners to offer bespoke post-training mitigations across the Model Risk Management taxonomy.
- Fleet AI contributes safety evaluations for misaligned activity such as malicious tool calls, overreaches beyond delegated authority, excessive token generation and sandbox escapes.
- Gray Swan contributes a dozen benchmarks with public evaluation splits and a model-hardening demonstration.
- Hirundo contributes a geopolitical-alignment benchmark.
- Hugging Face contributes the INTIMA benchmark to evaluate AI companionship behaviors and how models respond to emotional and relationship-oriented interactions.
- Mercor introduces its new Mercor Safety Index to support model evaluation.
- Reflection is releasing its Iris Safety Evaluations, its comprehensive benchmarks to measure model safety and open sourcing two safeguards, Iris Cyber Probe and Iris content Guard to detect and address harm during and after inference.
- Scale AI contributes DistressBench for human-AI interaction risks, alongside its FORTRESS benchmark for national security and public safety risks, and provides four model-hardening post-training case studies.
Post-training and validation:
- AfterQuery post-trains the NVIDIA Nemotron 3.5 Super VL model to reduce sycophancy — the tailoring of a response to what users would want to hear, rather than what’s objective or accurate — and evaluate its general capabilities.
- AI21 hardens a model on synthetic data to reduce overreliance in human-AI interaction.
- Inflection AI releases an open safety dataset and reports improved safety scores on public benchmarks following its post-training of the NVIDIA Nemotron 3 Super model.
- Hirundo contributes geopolitical-realignment post-training data.
- Nous Research brings post-training work addressing information integrity and ideological bias.
- Prime Intellect brings expertise in using evaluations and reinforcement learning to improve model behavior and test whether those improvements hold.
- Straiker has shared 50 agent environments and paired before-and-after evaluations addressing harmful agent overreach.
Detection and mitigation:
- Cisco’s contribution includes a model and tools for code security, tool-call detection, personal-information protection, model provenance and content safety.
- Goodfire is collaborating with NVIDIA on safety monitors that inspect internal model activations to detect harmful intent and behavior, enabling precise interventions beyond model refusals.
Together, these contributions help enterprises select models, assess capabilities and measure risk, and apply mitigations — including post-training and re-evaluating resulting model behavior. Post-trained models can run as NVIDIA NIM microservices on Red Hat and other operating systems.
Explore the published enterprise risk taxonomy and guidance on GitHub. Livestream the NVIDIA GTC Washington, D.C., spotlight sessions from NVIDIA leaders and explore sessions.
