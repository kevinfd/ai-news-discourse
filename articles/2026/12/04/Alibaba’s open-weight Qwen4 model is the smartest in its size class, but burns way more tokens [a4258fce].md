---
id: "a4258fce25dc5a1a"
title: "Alibaba’s open-weight Qwen4 model is the smartest in its size class, but burns way more tokens"
url: "https://thenewstack.io/alibaba-qwen4-open-weights"
link: "https://thenewstack.io/alibaba-qwen4-open-weights"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-04T14:01:44Z"
published_date: "2026-12-04"
collected_at: "2026-12-05T13:03:50Z"
authors: ["Paul Sawers"]
language: "en"
summary: "As promised, Alibaba has launched the first open-weight model in its Qwen4 family, with a focus on enabling AI agents to tackle complex professional tasks. \n\n Available via Hugging Face now , Qwen4-35B-A3B is a multimodal mixture-of-experts (MoE) model released under the Apache 2.0 license, with Alibaba claiming that it can match the performance of its considerably larger Qwen3.8-Flash-Next…"
tags: ["AI", "AI Models", "Large Language Models", "Open Source"]
orgs: ["Alibaba", "OpenAI", "Hugging Face"]
topics: ["models & research", "business & funding", "agents & coding", "products & launches"]
content_source: "summary"
word_count: 988
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Alibaba’s open-weight Qwen4 model is the smartest in its size class, but burns way more tokens

The New Stack · Paul Sawers · 2026-12-04

As promised, Alibaba has launched the first open-weight model in its Qwen4 family, with a focus on enabling AI agents to tackle complex professional tasks. 

 Available via Hugging Face now , Qwen4-35B-A3B is a multimodal mixture-of-experts (MoE) model released under the Apache 2.0 license, with Alibaba claiming that it can match the performance of its considerably larger Qwen3.8-Flash-Next model and run on a single GPU when quantized. 

 The model can process text, images and video, and supports a one-million-token context window. 

 Qwen4-35B-A3B is open-weight under Apache 2.0, ready to tackle your real-world tasks! 🎉 ⚡ Qwen4-35B-A3B: – A native multimodal MoE model (35B total, 3B activated), 1M-token native context. – Outperforms dense Qwen3.8-27B, and matches Qwen3.8-Flash-Next at ~1/3 the size. -… pic.twitter.com/gecz8qTvFZ — Qwen (@Alibaba_Qwen) December 4, 2026 

 The launch comes just weeks after Alibaba unveiled Qwen4-Max , its proprietary flagship model, alongside a commitment to release the weights of smaller models in the Qwen4 family. 

 However, while independent testing suggests that Qwen4-35B-A3B sets a new intelligence benchmark among similarly sized open-weight models, it also has a voracious appetite for tokens. 

 Punching above its weights 

 Qwen4-35B-A3B comprises around 35 billion main model parameters, with 3 billion activated for each token it processes, according to Alibaba, though Hugging Face puts the latter figure at approximately 3.8 billion. 

 As with its larger Max sibling, the model incorporates additional parameters dedicated to N-gram embeddings — some 20 billion in this instance. Factoring in another 2 billion parameters for multi-token prediction (MTP) brings the overall parameter count to around 57 billion. 

 According to benchmark results published by Alibaba , Qwen4-35B-A3B matches or outperforms the company’s previous-generation dense Qwen3.8-27B model across a range of evaluations, while also surpassing the considerably larger Qwen3.8-Flash-Next on several benchmarks. 

 On DeepSWE v1.1, which assesses AI agents’ software engineering capabilities, Qwen4-35B-A3B scored 61.8 compared with 58.7 for Qwen3.8-Flash-Next and 42.2 for Qwen3.8-27B. The new model also performed better than both on AutomationBench-AA, which evaluates agents on business automation tasks. 

 Qwen3.8-Flash-Next retained an advantage on several other benchmarks, however, including Terminal-Bench 4.1 and FrontierCode-AA 2.0. 

 Qwen4-35B-A3B compared with Qwen3.8-Flash-Next, Qwen3.8-27B and Inkling2 Mini. 

 A voracious appetite for tokens 

 Independent testing by Artificial Analysis offers further evidence of the new model’s capabilities, awarding Qwen4-35B-A3B a score of 25 on its Intelligence Index when configured to use its highest reasoning setting. That puts it first among 17 evaluated open-weight models with between 4 billion and 40 billion main model parameters, with a score more than double the group’s median of 11. 

 However, the model generated some 175 million output tokens across Artificial Analysis’s evaluations, around 82% more than the median of 95.9 million and more than any of the 15 other models ranked for verbosity in its class. 

 That high token consumption is also apparent when comparing Qwen4-35B-A3B with some of the industry’s leading proprietary models. On a per-task basis, it generated a weighted average of 205,000 output tokens, including 160,000 reasoning tokens. That’s nearly twice as many output tokens as Alibaba’s flagship Qwen4-Max and five times as many as OpenAI’s GPT-6.2 Astra at its highest reasoning setting. 

 Qwen4-35B-A3B uses an average of 205,000 output tokens per task, including 160,000 reasoning tokens. 

 Such verbosity has implications for developers deploying AI agents in production, where generating more tokens can increase computational costs and reduce the number of tasks that can be handled with a given amount of computing resources. This is particularly relevant for developers running models on their own hardware, where they bear the computational cost directly. 

 Qwen4-35B-A3B is already available through Vercel’s AI Gateway , with the company highlighting several efficiency improvements over earlier generations of Qwen models. 

 In a blog post , Vercel’s Jerilyn Zheng and Zachary Chen note that the model’s combination of linear and sparse attention mechanisms reduces the computational and memory overhead associated with processing large amounts of information, which they say “suits long documents, large codebases, and long-running agent sessions.” 

 They also highlight improvements in the model’s reasoning efficiency. 

 “Thinking is more concise than in earlier Qwen models, so tasks finish in fewer tokens,” they write. 

 That may seem at odds with the other findings, but Vercel is describing improvements relative to earlier Qwen models. Artificial Analysis’s figures show that, whatever gains Alibaba has made over previous generations, the new model remains particularly verbose relative to its peers when operating at its highest reasoning setting. 

 For developers accessing the model through an API, however, Alibaba’s pricing helps offset that additional token usage. At $0.06 per million input tokens and $0.36 per million output tokens, Qwen4-35B-A3B costs an average of $0.55 per task across Artificial Analysis’s evaluations. That compares with $3.27 for Alibaba’s flagship Qwen4-Max model. 

 There are models that score higher on the Intelligence Index while costing less per task, however, including OpenAI’s GPT-6 Luna and Xiaomi’s MiMo-V2.6-Pro , according to Artificial Analysis. 

 With an output speed of 218 tokens per second, Qwen4-35B-A3B takes an estimated 15.7 minutes per task, in line with the median for comparable models. 

 Qwen4-35B-A3B scores 25 on Artificial Analysis’s Intelligence Index at an average cost of $0.55 per task. 

 Waiting for Qwen4-27B 

 While the arrival of the first open-weight Qwen4 incarnation fulfills Alibaba’s promise to make smaller models in the family available for download, some in the community are already looking ahead to the next release, with discussions on Reddit pointing to references to a Qwen4-27B model in Hugging Face’s Transformers documentation . 

 There is precedent here, of course. Alibaba released Qwen3.8-27B back in August, offering developers a dense multimodal model with adjustable reasoning capabilities that could be deployed on their own hardware. 

 A dense 27B model would give developers an alternative to the MoE architecture of Qwen4-35B-A3B, potentially requiring less memory to run locally. However, Alibaba has yet to formally announce such a model. 
 The post Alibaba’s open-weight Qwen4 model is the smartest in its size class, but burns way more tokens appeared first on The New Stack .
