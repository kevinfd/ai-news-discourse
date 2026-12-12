---
id: "fceac82e65e0e9ff"
title: "“A generation behind”: Cloudflare open-sources its in-house inference engine, but won’t use it for new models"
url: "https://thenewstack.io/cloudflare-infire-inference-engine"
link: "https://thenewstack.io/cloudflare-infire-inference-engine"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-11T16:16:12Z"
published_date: "2026-12-11"
collected_at: "2026-12-12T13:04:23Z"
authors: ["Paul Sawers"]
language: "en"
summary: "When Cloudflare revealed back in August 2025 that it had developed its own AI inference engine, Infire, the company was looking to overcome the limitations of existing engines such as vLLM and make better use of GPUs across its global edge network. \n\n Some 15 months on, Cloudflare has revealed that it’s open-sourcing Infire and has no plans to use it itself for new model deployments, citing the…"
tags: ["AI", "AI Infrastructure", "Open Source", "Rust"]
orgs: ["Hugging Face", "OpenAI", "Anthropic", "Meta", "DeepSeek", "Nvidia", "China"]
topics: ["models & research", "chips & infrastructure", "agents & coding", "products & launches"]
content_source: "summary"
word_count: 911
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# “A generation behind”: Cloudflare open-sources its in-house inference engine, but won’t use it for new models

The New Stack · Paul Sawers · 2026-12-11

When Cloudflare revealed back in August 2025 that it had developed its own AI inference engine, Infire, the company was looking to overcome the limitations of existing engines such as vLLM and make better use of GPUs across its global edge network. 

 Some 15 months on, Cloudflare has revealed that it’s open-sourcing Infire and has no plans to use it itself for new model deployments, citing the engineering resources required to keep pace with rapidly evolving AI model architectures. 

 In a blog post published on Friday, Sven Sauleau , a systems engineer at Cloudflare, says that much of the project’s value lay in the technical expertise the company acquired along the way. 

 “When we started Infire, we had limited experience with GPUs and inference internals,” Sauleau writes. “Building it gave us a deeper understanding of the inference stack.” 

 “When we started Infire, we had limited experience with GPUs and inference internals.” 

 The cost of keeping up 

 By way of a brief recap, an inference engine is the software responsible for executing a trained AI model on the underlying hardware. For large language models (LLMs), this involves loading model weights into GPU memory, processing input tokens, managing memory and scheduling concurrent requests, and generating output tokens. The efficiency with which an engine performs these tasks dictates how much computing capacity is required to serve a given volume of requests. 

 Frontier AI labs such as OpenAI and Anthropic have the luxury of developing inference infrastructure in tandem with their own models, with OpenAI even designing its own chips for inference and Anthropic recently revealing plans to establish its own chip design team . 

 Companies that offer third-party models as a service have to accommodate a range of architectures, each with potentially different computational and memory requirements. Sauleau points to Moonshot AI’s recent Kimi K3.1 Pro release as an example of how much can change between model generations. 

 “Compared with Kimi K2.5, it grows from 1T to 2.8T parameters, changes its attention architecture, and uses different data types for weights and activations,” Sauleau writes. 

 Cloudflare had been using vLLM for Workers AI, a service that lets developers run AI models on Cloudflare’s infrastructure via an API. However, in its original Infire announcement , the company argued that vLLM was better suited to centralized data centers running dedicated AI workloads, citing the challenges of fluctuating workloads, distributed infrastructure, and securely running inference alongside other services. 

 Written in Rust, Infire initially powered Meta’s Llama 3.1 8B model on Workers AI. Cloudflare subsequently extended support to larger models, including Moonshot AI’s Kimi K2.7 Code . In Cloudflare’s own benchmarks using servers equipped with eight Nvidia H200 GPUs each, Infire achieved up to 44% higher prefill throughput and 14% higher decode throughput than SGLang 0.5.18 at higher concurrency levels. 

 However, accommodating successive model releases was consuming engineering time that Cloudflare wanted to devote to other research. Even with AI agents assisting in development, engineers still had to review, test, and oversee the changes. 

 “Today, Infire is a generation behind other popular inference engines in its support for newer models and serving features.” 

 “Today, Infire is a generation behind other popular inference engines in its support for newer models and serving features,” Sauleau notes. “But it served its purpose as a research project: we learned what a custom engine could do.” 

 Moving forward, Sauleau says that Cloudflare intends to build on existing open-source inference engines and contribute improvements to those projects where possible. 

 “In the inference infrastructure space, things have already fundamentally changed many times; new models, serving techniques, or different architectures are announced regularly,” Sauleau writes. “Projects like SGLang and vLLM have large contributor communities.” 

 Build or borrow? 

 Cloudflare isn’t alone in reassessing the merits of maintaining its own inference engine. Last December , Hugging Face put its Text Generation Inference (TGI) engine into maintenance mode before archiving its GitHub repository in March. 

 In explaining its decision, Hugging Face highlighted TGI’s pioneering role in bringing model architectures from its Transformers library to optimized inference engines. 

 “This approach is now adopted by downstream inference engines, which we contribute to and recommend using going forward,” Hugging Face notes , citing vLLM and SGLang among others. 

 Others, meanwhile, are continuing to invest in their own engines. In October, Chinese AI lab DeepSeek open-sourced DeepInfer , the inference engine underpinning its commercial API. Developing its own models gives DeepSeek greater control over the architectures its inference software needs to accommodate. 

 “Cheaper inference obviously matters, but squeezing more tokens from a GPU does not always improve the experience people have with an agent.” 

 Cloudflare also questions the relative merits of optimizing inference performance in the agentic AI era. With agents often making multiple model and tool calls before returning a result, improvements in token generation speed may have a limited impact on the overall user experience. 

 “Cheaper inference obviously matters, but squeezing more tokens from a GPU does not always improve the experience people have with an agent,” Sauleau writes. 

 For Cloudflare, releasing Infire under the Apache 2.0 license as a reference implementation , rather than a production-ready inference engine, allows others to build on its research, while the company can redirect its engineering efforts toward other aspects of AI infrastructure. 

 “Keeping Infire current with new models has taken time away from experimenting with new ideas,” Sauleau writes. 
 The post “A generation behind”: Cloudflare open-sources its in-house inference engine, but won’t use it for new models appeared first on The New Stack .
