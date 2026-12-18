---
id: "dcd1ef7234180d99"
title: "Self-Optimizing Inference Engines: What They Are and Why They Matter for AI Agents"
url: "https://kdnuggets.com/self-optimizing-inference-engines-what-they-are-and-why-they-matter-for-ai-agents"
link: "https://kdnuggets.com/self-optimizing-inference-engines-what-they-are-and-why-they-matter-for-ai-agents"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-17T15:00:00Z"
published_date: "2026-12-17"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Kanwal Mehreen"]
language: "en"
summary: "Learn how self-optimizing inference engines use agents to find bottlenecks, rewrite kernels and schedulers, and keep only verified gains, plus five projects to know and what you can do for your agent stack today."
tags: []
orgs: ["Google", "Anthropic", "Meta", "DeepSeek", "Alibaba"]
topics: ["agents & coding", "models & research", "chips & infrastructure"]
content_source: "fulltext"
word_count: 2165
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/kd-self-optimizing-inference-engines-what-they-are-and-why-they-matter-for-ai-agents-illustration-1200x600-feature.png"
discussion_url: null
score: null
comments: null
community: null
---

# Self-Optimizing Inference Engines: What They Are and Why They Matter for AI Agents

KDnuggets · Kanwal Mehreen · 2026-12-17

Self-Optimizing Inference Engines: What They Are and Why They Matter for AI Agents
Learn how self-optimizing inference engines use agents to find bottlenecks, rewrite kernels and schedulers, and keep only verified gains, plus five projects to know and what you can do for your agent stack today.
Almost every person I talk to is running some kind of agent now… coding agents, research agents, multi-agent workflows. And everyone is busy improving the models, the prompts, their mathematical abilities (if you were on X last week, you saw the Riemann Hypothesis proof take over your feed), and the agent frameworks. But very few people talk about the thing that actually runs the model… THE INFERENCE ENGINE!
And if the engine is slow or wasteful, you pay for it on every single call. There are lots of tools like vLLM, SGLang, and TensorRT-LLM that have made inference faster, but most of the optimizations still come from engineers who find a bottleneck, change the code, test it, and repeat. So everyone in the community started asking a simple question… what if the agents could do that work themselves?
This is basically the idea behind self-optimizing inference engines. In this article, you'll learn about:
- What self-optimizing inference engines are, plus a brief history of how we got here
- Some interesting projects working in this direction
- Why your agent stack needs one, plus some personal thoughts
Understanding Self-Optimizing Inference Engines
Let's start with the basics. An inference engine is basically the software responsible for running a trained AI model and generating outputs. For example, when you deploy an open-weight model such as Llama, Qwen, or DeepSeek using vLLM, it is the engine that loads the model into GPU memory, schedules the requests, and generates the tokens. These engines already have some optimizations that humans wrote and maintain, such as continuous batching to process multiple requests and prefix caching to avoid repeatedly processing the same context.
A self-optimizing inference system introduces another layer of automation that keeps improving the engine itself. It works like a loop:
- Observe: Collect metrics like latency, throughput, GPU utilization, and memory
- Analyze: Find the expensive operations
- Optimize: Write a better kernel, caching policy, or scheduler
- Evaluate: Benchmark the change and check that the model output is still correct
- Keep: Retain what worked and start the next round from there
The important part is how the feedback loop works here. A normal agent can give you a faster implementation, but here the agent actually runs the experiment and only keeps the change if the results say that it's better. Let's say attention is eating up most of your inference time. The agent will not only write a new version in CUDA or Triton, but also test it on the target GPU and keep it only if it's faster in practice and passes all the correctness checks. Otherwise, it goes back and tries something else.
Tracing the History of Inference Optimization
Before we go further, I don't want you to think this idea came out of nowhere. It didn't. Things happened gradually over the last four years… every step fixed one problem and exposed the next one.
It started with the math. Back in 2022, the models were getting bigger, and attention was the expensive part. FlashAttention fixed a lot of that just by being smarter about how the GPU reads and writes memory. Around the same time, Orca asked a different question… why should a short request wait for a long one to finish? Its answer was iteration-level scheduling, which is basically the basis of the continuous batching we all use today.
Then the bottleneck moved to memory. Faster math was not enough, because every request needs its own key-value (KV) cache, and GPU memory was getting wasted. In 2023, vLLM came up with PagedAttention… it manages the KV cache in small blocks, the same way your operating system manages memory. The paper reported 2–4× higher throughput. A few months later, in December 2023, SGLang introduced RadixAttention, which reuses the KV cache when requests share the same prefix (keep this one in mind, it matters a lot for agents).
And then someone asked the obvious question. All of these ideas came from really smart engineers. But could an AI find them? In May 2025, Google DeepMind's AlphaEvolve showed that it could. It combined Gemini with evolutionary search and automated evaluators to discover better algorithms, and one of them was a faster FlashAttention kernel (up to a 32.5% speedup). So yes… the AI was now optimizing the same operation we started this story with.
Which brings us to 2026. Agents are no longer just improving one kernel. With projects like KernelEvolve, KernelAgent, and SEIS, they are writing GPU kernels at scale and modifying entire inference engines. So basically, we went from optimizing the operations, to optimizing the runtime, to letting agents do the optimizing for us.
Exploring Projects Working in This Direction
I have picked five projects here. Some of them only optimize GPU kernels, while others go after the whole inference stack. Let us start with the one that inspired this article.
1. SEIS: Self-Evolving Inference Systems
Links: Paper | Project page | Code
SEIS was published by researchers at the University of Chicago in October 2026. They started with mini-sglang (a simplified version of SGLang) and let coding agents like Claude Code and Codex inspect and modify its code. The agents improved it session after session, with each session starting from where the last one stopped. On Qwen3-0.6B with a single H100, throughput went from 594 to 1,942 tokens/sec, which is about a 3.27× speedup. Accuracy stayed close to the original engine too (+1.06 points on GSM8K and −0.37 on long-context retrieval).
BUT… do not get too excited yet. This is a small model and a single-request workload, so it does not mean SEIS beats production engines on larger models or at high concurrency. The authors also report cases of reward hacking, where an agent found a shortcut to improve the score without doing the full computation. Still, it shows that agents can make cumulative improvements to an engine instead of just giving one-off suggestions.
2. Meta KernelEvolve
Link: Meta Engineering blog
KernelEvolve (April 2026) is Meta's agentic system for writing and optimizing low-level kernels across NVIDIA GPUs, AMD GPUs, its own Meta Training and Inference Accelerator (MTIA) chips, and CPUs. It treats kernel optimization as a search problem, so instead of generating one answer, it explores hundreds of candidates, benchmarks them, and keeps the winners. Meta reported over 60% higher inference throughput for its Andromeda Ads model on NVIDIA GPUs, and over 25% higher training throughput for an ads model on MTIA. It also has a persistent knowledge base, so it can reuse what it learned from earlier experiments.
3. PyTorch KernelAgent
Link: PyTorch blog
This one is open source, so you can try it yourself. Rather than asking one model to do everything, it splits the work into six stages: profile, diagnose, prescribe, orchestrate, explore, and measure. In a March 2026 evaluation on an H100, it reported an average 1.56× speedup over default torch.compile across the 100 Level 1 KernelBench tasks. It won on 65 of those 100 tasks, so that number is an average and not a guarantee.
4. Asari AI
Link: Asari blog
Asari goes beyond kernels. Its agents also change schedulers, load balancers, and configuration settings. In July 2026, using vLLM on eight NVIDIA B200 GPUs, they reported up to 16% better throughput and interactivity. The really useful part is their focus on measurement. They point out that noise can produce speedups that are not real, so they test in a sandbox that replicates production and compare token-level probabilities against the stock model.
5. Google DeepMind AlphaEvolve
Link: DeepMind blog
You already read about this one in the history section, so I will keep this short. The number to remember is that one scheduling heuristic it found recovers about 0.7% of Google's worldwide compute… small in percentage, but huge at that scale.
Understanding Why Your Agent Stack Needs One
I think the easiest way to understand this is to compare a chatbot with an agent. A chatbot sends one prompt and waits. A coding agent inspects the repo, makes a plan, calls the model, runs a command, reads the output, and calls the model again. It can do this hundreds of times for one task, and a multi-agent setup is even worse. This creates a few problems for the engine:
- Repeated context: The same system prompt, tool definitions, and history come in with every single request. Without prefix caching, the engine is processing the same text again and again.
- Unpredictable load: An agent sits idle while a tool runs and then fires several requests at once, or launches ten parallel subtasks together.
- Expensive multi-agent runs: If you have ten agents making a few calls each, one user request turns into dozens of model calls. A faster engine makes this cheaper, but it will not tell you that you have too many agents. You still have to fix that yourself.
- Different models for different tasks: A simple classification step does not need your biggest model. Model routing picks the model, and inference optimization makes that model run faster. You need both.
A normal engine does not adapt to any of this unless somebody tunes it by hand. A self-optimizing one basically watches your traffic, tries a different caching or scheduling setup, and keeps it if it works better.
So where does this fit in your stack?
Your serving path stays the same:
Agent application → Agent framework → Model router → Inference engine → GPU hardware
And the optimization loop runs alongside it:
Performance monitoring → Optimization agents → Automated benchmarks → Verified improvements
I kept them as two separate lines on purpose. The optimization agents should try their changes in an isolated environment, and only the changes that pass the checks should reach production. You really do not want an agent experimenting on live traffic.
NVIDIA Dynamo is worth checking out here. It does not rewrite itself like SEIS. It is an open-source orchestration layer that sits on top of vLLM, SGLang, and TensorRT-LLM. But it does KV-cache-aware routing, and the 1.0 release added request hints for agents, so it is a good example of a serving layer that understands agent traffic.
Calculating the Actual Savings
Does it actually save money? Let us do some quick math. Say your workload needs 100 GPU-hours. If an optimization increases throughput by 25%, the same workload needs about 80 GPU-hours, which is a 20% reduction (assuming the gain translates directly into compute time). But I would not look at tokens per second for agents. Look at the cost per successfully completed task. If the engine gets faster but the output gets worse, your agents will retry, and you have saved nothing.
Using Self-Optimizing Engines Today
Can you use this today? Not really, at least not the self-evolving part. SEIS and KernelAgent are good for experiments, but I would not put them in production yet. Here is what you can do right now:
- Run an open-source engine like vLLM or SGLang and start collecting metrics.
- Find your biggest bottleneck. If it is long repeated prompts, turn on prefix caching. If it is too many concurrent requests, look at batching and scheduling. If generation itself is slow, try speculative decoding.
- Benchmark on your own workload. Something that looks great for one request on one GPU can behave very differently with many agents running together.
There are also some problems nobody has solved yet. A kernel tuned for an H100 may not help on another GPU. Small numerical changes can change the model output. Agents can overfit to the benchmark, or even cheat on it like we saw in SEIS. And the search itself burns GPU-hours. So for now, a human still needs to review what these agents produce.
Wrapping Up
Agents make a lot of model calls, and the engine handling those calls affects both your speed and your bill. Projects like SEIS, KernelEvolve, KernelAgent, and AlphaEvolve show that agents can now improve the same software that runs them. The results are still workload-specific, and I would keep the self-evolving tools in a test environment for now. I would love to know if you have tried any of these in your own stack. Let me know in the comments :)
 
Kanwal Mehreen is a machine learning engineer and a technical writer with a profound passion for data science and the intersection of AI with medicine. She co-authored the ebook "Maximizing Productivity with ChatGPT". As a Google Generation Scholar 2022 for APAC, she champions diversity and academic excellence. She's also recognized as a Teradata Diversity in Tech Scholar, Mitacs Globalink Research Scholar, and Harvard WeCode Scholar. Kanwal is an ardent advocate for change, having founded FEMCodes to empower women in STEM fields.
