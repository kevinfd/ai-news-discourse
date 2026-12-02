---
id: "b275ce48671511ae"
title: "AWS launches Ergo, a 1.1T open-weights model built to take on Kimi and DeepSeek"
url: "https://thenewstack.io/aws-ergo-model"
link: "https://thenewstack.io/aws-ergo-model"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-01T17:45:00Z"
published_date: "2026-12-01"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Frederic Lardinois"]
language: "en"
summary: "At its annual re:Invent conference on Tuesday, AWS launched Ergo , a new 1.1-trillion-parameter frontier-level open-weights model that, at least in AWS’s own benchmarks, sometimes beats Anthropic’s Opus 5.5, OpenAI’s GPT-6 Astra, and Chinese models like Moonshot AI’s Kimi K3.1 Pro. \n\n Specifically, AWS argues it’s the best U.S. open-weights model for agentic coding tasks. It’s even the best…"
tags: ["AI", "Large Language Models", "Software Development"]
orgs: ["Amazon", "OpenAI", "Anthropic", "DeepSeek", "China", "Hugging Face"]
topics: ["models & research", "agents & coding", "products & launches", "business & funding"]
content_source: "summary"
word_count: 732
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# AWS launches Ergo, a 1.1T open-weights model built to take on Kimi and DeepSeek

The New Stack · Frederic Lardinois · 2026-12-01

At its annual re:Invent conference on Tuesday, AWS launched Ergo , a new 1.1-trillion-parameter frontier-level open-weights model that, at least in AWS’s own benchmarks, sometimes beats Anthropic’s Opus 5.5, OpenAI’s GPT-6 Astra, and Chinese models like Moonshot AI’s Kimi K3.1 Pro. 

 Specifically, AWS argues it’s the best U.S. open-weights model for agentic coding tasks. It’s even the best open-weight model on a few benchmarks, including the public FrontierSWE v2 and three of AWS’s internal tests. 

 Kimi K3.1 Pro still beats it on 8 of the 12 benchmarks AWS reports, though, including DeepSWE and Terminal-Bench 4.0. 

 AWS Ergo agentic coding benchmarks. Credit: AWS. 

 Ergo’s architecture and pricing 

 At its core, Ergo is a mixture-of-experts model with 1.1 trillion parameters, of which 55 billion are used per token. Its context window is 1 million tokens, with a maximum of 128,000 tokens for output. 

 On Amazon Bedrock , it will cost $1 per million input tokens, $0.03 per million cached input tokens, and $3 per million output tokens. 

 The weights are available on Hugging Face under the Amazon Ergo Open-weights License, which is free and allows commercial use and redistribution as long as users follow AWS’s acceptable use policy. 

 AWS Ergo benchmarks. Credit: AWS. 

 Ergo supports SGLang and vLLM out of the box, can be fine-tuned and hosted on Amazon SageMaker AI , and developers can plug it into coding agents like Claude Code, Codex, OpenCode, and Kiro . 

 Speed, cost, and turbo mode 

 AWS also argues that running Ergo is faster and cheaper per task. On AI SWE, an internal AWS coding benchmark, Ergo averages 14.3 minutes and $1.41 per task, 1.5x faster than Kimi K3.1 Pro and at 10% lower cost. And while Opus 5.5 is better at solving those tasks overall, it takes 3.5x longer and costs 10x as much. 

 On AWS’s own Trainium3 chips , via its Bedrock inference service , Ergo can run at over 400 tokens per second. 

 The company also built an additional Trainium3 setup, Trainium3SR, that adds a specialized SRAM-based chip “designed to take on work from the token generation phase of inference.” On that setup, in what AWS describes as a turbo mode, Ergo can run at up to 2,200 output tokens per second. 

 This mode is currently in limited preview, though, with pricing still to be determined. Other models will soon come to Trainium3SR soon, too. 

 Credit: The New Stack. 

 Amazon’s frontier model reset 

 Not too long ago, it looked like AWS was abandoning its work on larger, frontier-level models. 

 In July, Amazon laid off employees in its AGI organization, closed its San Francisco AGI Lab , and started winding down most of its Nova models, though it said its frontier model research team, led by Pieter Abbeel , would keep going. Its former set of Nova models also never saw the regular update cadence necessary to make a dent in the market (and never had any real developer mindshare). 

 Indeed, Ergo comes out of Abbeel’s team, which AWS says built the model’s training infrastructure from scratch over the last 11 months. 

 Ergo itself was pretrained on GPU clusters on AWS, though, and only partly post-trained on Amazon’s own Trainium chips. 

 Ergo is clearly the company’s attempt to regain some of that and it looks like it will put AWS back on the map for many developers; in its keynote, the company’s AI leader Peter DeSantis promised that Ergo would only be the first step in Amazon’s new model journey. 

 Beyond the benchmarks 

 Benchmarks are one thing, though. Real-world usage is another. AWS argues that it tested Ergo on real-world tasks it sees in its own businesses “ranging from retail to chip design.” In those tests, it outperformed all other open-weights models and previous-generation OpenAI and Anthropic models like GPT-5.5 and Opus 4.8. 

 Credit: AWS. 

 In its launch post, Amazon’s Frontier Model Research team writes, “Ergo can carry out long, multi-step tasks autonomously: it explores the problem, verifies its work, and stops once the task is complete. Engineers can hand it a design document and get a working feature, researchers and educators can turn an idea into an interactive demo in minutes, and analysts and legal teams can have it check documents against a policy or uncover errors hidden in their data.” 
 The post AWS launches Ergo, a 1.1T open-weights model built to take on Kimi and DeepSeek appeared first on The New Stack .
