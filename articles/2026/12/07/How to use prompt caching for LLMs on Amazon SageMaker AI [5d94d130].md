---
id: "5d94d1309a87ee52"
title: "How to use prompt caching for LLMs on Amazon SageMaker AI"
url: "https://aws.amazon.com/blogs/machine-learning/how-to-use-prompt-caching-for-llms-on-amazon-sagemaker-ai"
link: "https://aws.amazon.com/blogs/machine-learning/how-to-use-prompt-caching-for-llms-on-amazon-sagemaker-ai"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-07T16:19:03Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Shailesh Shivakumar"]
language: "en"
summary: "With prompt caching, an inference engine keeps the intermediate key/value (KV) state it computed for a prompt prefix and reuses it on later requests that begin the same way. A cache hit skips the prefill work for the shared prefix, which lowers time-to-first-token (TTFT) and frees GPU capacity for more requests. \n Prompt caching is often assumed to be a feature of managed model APIs only. It…"
tags: ["Advanced (300)", "Amazon SageMaker AI", "Technical How-to"]
orgs: ["Amazon", "DeepSeek", "Alibaba", "OpenAI"]
topics: ["models & research", "chips & infrastructure", "business & funding"]
content_source: "fulltext"
word_count: 3659
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# How to use prompt caching for LLMs on Amazon SageMaker AI

AWS Machine Learning Blog · Shailesh Shivakumar · 2026-12-07

Artificial Intelligence
How to use prompt caching for LLMs on Amazon SageMaker AI
With prompt caching, an inference engine keeps the intermediate key/value (KV) state it computed for a prompt prefix and reuses it on later requests that begin the same way. A cache hit skips the prefill work for the shared prefix, which lowers time-to-first-token (TTFT) and frees GPU capacity for more requests.
Prompt caching is often assumed to be a feature of managed model APIs only. It isn’t: it is a property of the inference engine. If your prompts share a long system instruction, tool schema, or few-shot block, an engine without prefix caching re-runs prefill over the same thousands of tokens on every request, and you pay GPU time for work it did moments earlier.
In this post we show how to use prefix caching with large language models (LLMs) on Amazon SageMaker AI, using the AWS SGLang Deep Learning Container (DLC) and SGLang’s RadixAttention. We deployed DeepSeek-R1-Distill-Qwen-1.5B and DeepSeek-R1-Distill-Qwen-7B to SageMaker AI real-time endpoints on a single-GPU ml.g5.xlarge instance (24 GB GPU memory) and measured, with the cache on and off:
- TTFT on a cache hit dropped 86.3% for the 7B model with a 2,048-token shared prefix (530.3 ms to 72.6 ms), and 96.4% at 8,192 tokens, with a different user query on every request.
- End-to-end latency, including 32 decoded tokens, dropped 29.8% at 2,048 tokens and 64.6% at 8,192 tokens. Decode is not cached, so this is the more conservative number.
- Under concurrent load, one 7B endpoint sustained 6.26 requests/s with the cache on versus 1.56 with it off. That is 4.0x more requests per instance-hour: $62.48 instead of $251.17 per million requests at full utilization.
By the end of this post, you can:
- Deploy an SGLang endpoint on SageMaker AI with the AWS SGLang DLC and confirm that prefix caching is on.
- Measure cold and warm TTFT and end-to-end latency, and read the cached-token counts SGLang returns.
- Measure throughput under load with the cache on and off, and turn it into cost per million requests.
- Check how much GPU memory is left for the KV cache, and what happens to the hit rate when it fills.
- Decide whether a self-hosted SGLang endpoint fits your workload, based on your model, traffic pattern, and control requirements.
- Structure prompts and endpoints to maximize cache hits.
Prerequisites
- An AWS account with permission to create SageMaker AI models, endpoint configurations, and endpoints, and an execution role that SageMaker AI can assume.
- Service quota for ml.g5.xlarge for endpoint usage. The full benchmark uses four (cache on and off for two models). One is enough to follow along with a single model and no control endpoint.
- An Amazon SageMaker Studio JupyterLab space (a CPU instance such as ml.t3.medium is enough) or another Python 3.10+ environment with boto3, in the same AWS Region as the endpoints.
- Basic familiarity with LLM inference concepts: prefill, decode, and the KV cache.
Time to complete and estimated cost
Time: about 60 minutes, including about 10 minutes for endpoint deployment.
Cost: each endpoint is one ml.g5.xlarge (one GPU, 24 GB GPU memory) at $1.408 per hour (SageMaker AI real-time inference, us-east-1, on-demand, at the time of writing. See Amazon SageMaker AI pricing). Our full run used four endpoints for about 50 minutes, about $5 in total. Delete the endpoints when you’re done (see Clean up).
How does prompt caching work?
Prompt caching, as offered by managed services, has three parts:
- A mechanism to keep the KV tensors computed for a prefix so later requests can reuse them.
- Routing, so that later requests reach the replica that holds those tensors.
- Billing, which meters reused tokens and charges a discounted rate for them.
The first part belongs to the inference engine, such as SGLang or vLLM. When you self-host, you control the first two, and billing is your instance-hours. In this post, prompt caching means the end-to-end capability and prefix caching means the engine-level KV reuse.
Why input tokens are expensive
LLM inference has two phases:
- Prefill: the model processes the whole input prompt in parallel and writes a KV entry for every token. It is compute-bound, and its cost grows with prompt length.
- Decode: the model generates output tokens one at a time, reading the KV cache. It is memory-bandwidth-bound, and its cost grows with output length.
In agentic systems the prompt is usually system instructions, tool schemas, and few-shot examples followed by the user turn. Everything except the user turn is the same across requests, and is typically 2,000 to 20,000 tokens. Prefix caching computes that shared prefix once and, on later requests, prefills only the new tokens. It doesn’t change decode: generated tokens cost the same with or without a cache hit.
Prefix caching in SGLang and vLLM
Both major open-source engines reuse KV state for a shared prefix, but they do it differently, so hit behavior on the same workload can differ:
- SGLang RadixAttention. Keeps cached KV in a radix tree keyed by token sequence. A new request walks the tree and reuses the longest matching prefix. With the default page size of 1 (used here), matching is per token, so a shared prefix, including a partial match, is reused. It is on by default.
- vLLM Automatic Prefix Caching. Hashes fixed-size KV blocks (16 tokens by default), each hash chained to the blocks before it. Only full blocks that match are reused, so up to one block of the shared prefix can be recomputed, and eviction works per block.
This post measures SGLang only. The best practices later in this post apply to both engines, but measure your own hit rate if you use vLLM.
Serving SGLang on SageMaker AI
AWS publishes an SGLang Deep Learning Container with a SageMaker AI variant (sglang:server-sagemaker-cuda). It serves SGLang’s OpenAI-compatible chat completions API on the SageMaker /invocations route, and converts each SM_SGLANG_* environment variable into an SGLang server flag. For example, SM_SGLANG_MEM_FRACTION_STATIC=0.85 becomes --mem-fraction-static 0.85. RadixAttention is on by default, so caching needs no configuration. We set only these variables:
The DLC image we used (v1.4.1) packages SGLang 0.5.19. The server arguments logged at startup confirm radix_eviction_policy='lru', page_size=1, and disable_radix_cache=False on the cache-on endpoints, and True on the control endpoints.
Experiment design
We tested two reasoning distillations of DeepSeek-R1 into the Qwen2.5 architecture: DeepSeek-R1-Distill-Qwen-1.5B and DeepSeek-R1-Distill-Qwen-7B. Both fit on the ml.g5.xlarge GPU (24 GB) in bf16. For each model we deployed two identical ml.g5.xlarge endpoints, one with the cache on and one with SM_SGLANG_DISABLE_RADIX_CACHE=true as a negative control. The benchmark client ran in a SageMaker Processing job in the same Region (us-east-1) and called the endpoints through InvokeEndpointWithResponseStream. Every number therefore includes the SageMaker AI request path, as your application would see it.
The following design choices make the test closer to a real agentic workload than repeating an identical prompt:
- Token-exact prefixes. Prefixes are sized in tokens using the model’s tokenizer, so a 2,048-token prefix means the first 2,048 tokens of the rendered prompt (BOS token, system prompt, and the user-turn tag) are shared. The system prompt is synthetic but agent-like: policy sections, JSON tool schemas, and few-shot examples.
- Fixed prefix, varying query. Every warm request reuses the prefix but sends a different user query (about 45 tokens with a random customer ID and reference), so only the prefix is shared. A few leading query tokens can still match by chance when two queries start with the same words.
- Cold requests without a cache flush. SageMaker AI forwards only /invocations and /ping, so SGLang’s /flush_cache isn’t reachable. Instead, each trial puts a random nonce at the start of its system prompt, so the first request with that prefix can’t match anything already cached.
- Latency and evidence. Each request records client-side TTFT (first streamed token), end-to-end latency, prompt_tokens, and cached_tokens.
- Workloads. Three experiments: (1) a prefix-length sweep at concurrency 1, with 5 independent prefixes for each length, each with 1 cold and 4 warm requests and 32 output tokens; (2) a closed-loop load test at 1, 4, 8, 16, and 32 concurrent clients, with 4 distinct 2,048-token prefixes (for example, four agents), a new query for each request, and 128 output tokens; (3) an eviction test that cycles through more distinct 8,192-token prefixes than the KV pool can hold.
Results
We ran three experiments and report each in turn: a prefix-length latency sweep, a throughput load test, and a KV-cache eviction test.
Cache hit compared to miss across prefix lengths
Table 1 reports medians for the cache-on endpoints: TTFT and end-to-end latency for cold requests (5 per length) and warm requests (20 per length, each with a new query).
Table 1: Cold compared to warm latency on ml.g5.xlarge, concurrency 1, 32 output tokens. E2E is end-to-end latency.
Here’s what the results show:
- The hit is the prefix, not the whole prompt. On every warm request, cached_tokens equals the shared prefix exactly (for example, 2,048 of 2,094 prompt tokens). The engine reused the prefix and recomputed only the new user turn. Across the sweep, the token-level hit rate was 92.1% to 99.5%.
- Warm TTFT is flat. Warm TTFT stays nearly flat as the prefix grows: 32–50 ms for the 1.5B model and 72–76 ms for the 7B model. Cold TTFT grows roughly linearly with prefix length, so the longer the shared context, the larger the saving.
- End-to-end gains are smaller. Decode is not cached. For the 7B model on ml.g5.xlarge, each output token takes about 32 ms, so the 31 tokens after the first take about 1,006 ms, about twice the 530 ms cold prefill at 2,048 tokens. That’s why end-to-end latency improves by 29.8%, not 86.3%. With longer outputs, the end-to-end gain at concurrency 1 shrinks further.
- The control shows no effect. On the cache-off endpoints, warm latency was within ±1.3% of cold at every length and cached_tokens was 0. The speed-up comes from the cache, not from warm-up or the client.
Figure 1 shows that TTFT reduction rises steeply and then levels off, from 41.7% (1.5B) and 61.5% (7B) at 512 tokens to 91.6% and 96.4% at 8,192 tokens. End-to-end reduction is almost the same for both models, about 30% at 2,048 tokens and 65% at 8,192 tokens. Prefill and decode both scale with model size, so their ratio stays about the same.
In absolute terms the larger model gains more. At an 8,192-token prefix a hit saves 2,017 ms of TTFT on the 7B model, compared with 546 ms on the 1.5B model.
Throughput under load
A SageMaker AI real-time endpoint is billed per instance-hour, whether it serves one request or a hundred. Latency at concurrency 1 doesn’t tell you how many requests an instance can serve, so we ran a closed-loop load test: clients send requests back-to-back, each request picks one of four 2,048-token system prompts at random and adds a new user query, and each generates 128 tokens. The cache-on endpoints had a hit rate of 97.9–98.3% of prompt tokens.
Table 2: Sustained throughput and latency on one ml.g5.xlarge, 2,048-token shared prefix, 128 output tokens.
Figure 3 and Table 2 show where the cost benefit comes from:
- Low traffic: latency gain, little cost gain. At concurrency 1, the instance spends most of its time decoding, so the cache adds only about 10% throughput (0.238 compared to 0.215 req/s for 7B). If your endpoint mostly serves one request at a time, the benefit is mainly lower TTFT, not lower cost.
- Under load: capacity gain. With the cache off, every request spends a 2,048-token prefill that is compute-bound and blocks other requests’ decode steps. The 1.5B endpoint levels off at 4.85 req/s, and the 7B endpoint reaches only 1.56 req/s at 32 clients. With the cache on, prefill is about 45 tokens per request, decode batches well, and throughput reaches 12.45 req/s (1.5B, 16 clients) and 6.26 req/s (7B, 32 clients, still rising).
- Tail latency. At 32 clients, 7B TTFT p95 is 510 ms with the cache on and 14,842 ms with it off, because cold prefills queue behind each other.
What it means for cost
We calculate cost from measured throughput, not from modelled GPU-seconds per request: cost per request = instance price per hour ÷ sustained requests per hour. Table 3 uses $1.408 per hour and assumes the instance stays busy at the given concurrency. At lower utilization, divide by your utilization. For example, an instance that is busy 25% of the time costs four times as much per request.
Table 3: Cost per million requests from measured throughput on ml.g5.xlarge at $1.408/hour. 2,048-token shared prefix, about 45-token query, 128 output tokens.
Read Table 3 with three caveats in mind:
- The saving depends on how busy the endpoint is. At one request at a time it is about 10%. When the instance is busy it is 61.0% (1.5B) to 75.1% (7B), because one cache-on instance does the work of 2.5–4 cache-off instances.
- Under a latency target the gap widens. With TTFT p95 at or below 1 second, a cache-off 7B endpoint can serve only one client at a time (0.21 req/s), compared with 6.26 req/s with the cache on.
- The 7B cache-on figure is a lower bound on capacity, because throughput was still rising at 32 clients. Results depend on your prefix length, output length, and hit rate. Run the benchmark with your own request shape.
How much room is there for the KV cache?
SGLang logs the size of its KV pool at startup (the KV Cache is allocated ... #tokens line, also max_total_num_tokens). The notebook reads it from Amazon CloudWatch Logs. With --mem-fraction-static 0.85 on the 24 GB ml.g5.xlarge GPU:
Table 4: KV pool size reported by SGLang on ml.g5.xlarge.
The 7B model’s weights leave room for only 77,314 tokens of KV. The pool holds both cached prefixes and the KV of in-flight requests, so it fills quickly. To see what happens then, we sent requests round-robin across N distinct 8,192-token prefixes for three passes and measured the hit rate on passes 2 and 3.
For the 7B model, the hit rate was 99.4% with up to 8 prefixes (65,536 tokens). At 10 prefixes (81,920 tokens, slightly over the pool) it fell to 24.9%, and at 12 or more it was 0%, with TTFT back at cold levels (about 2,097 ms). Round-robin is the worst case for least-recently-used (LRU) eviction: each prefix is evicted just before it comes round again. The 1.5B model’s much larger pool kept 99.5% up to 24 prefixes. If you have many distinct long prefixes or high concurrency, size for KV memory, not only for model weights. Options include an instance with more GPU memory (for example, ml.g6e.xlarge with 48 GB), an FP8 KV cache (SM_SGLANG_KV_CACHE_DTYPE, check output quality), or SGLang HiCache, which spills KV to host memory.
When self-hosted prompt caching fits
The approach in this post fits workloads with three characteristics. First, you want to serve a specific model, such as DeepSeek-R1-Distill-Qwen, with an inference engine whose version, flags, and cache policy you control. Second, your prompts share long prefixes (system instructions, tool schemas, few-shot examples, or retrieved context), so a high hit rate is realistic. Third, your traffic is steady enough to keep an instance busy: a real-time endpoint is billed per instance-hour, and Table 3 shows that the saving comes from serving more requests per instance, so idle capacity dilutes it. If you also need eviction policies, an FP8 KV cache, or tiered KV storage (see Best practices), self-hosting gives you those controls directly. Amazon Bedrock also offers prompt caching as a managed feature for the models listed in its documentation, with per-token billing and a discounted rate for cached tokens. It is well suited to teams that want to call one of those models through an API with nothing to operate.
Best practices
- Put stable content first and variable content last. Caching is prefix-based, so prompt structure sets your hit rate. Put the system prompt first, then tool definitions, few-shot examples, and retrieved context, and the user turn last. One dynamic value near the top, such as a timestamp, request ID, or user name, invalidates everything after it. Our cold requests show exactly this: a 16-character nonce at the start of the prefix made the first request with each prefix a complete miss.
- Understand eviction: memory pressure, not time. SGLang’s radix cache has no TTL, and prefixes can’t be pinned. Cached KV stays in GPU memory until the pool fills, then the radix cache evicts least recently used leaves first (radix_eviction_policy=lru, the default). If a few prefixes are reused far more than the rest, set SM_SGLANG_RADIX_EVICTION_POLICY to lfu or slru so bursts of one-off prompts don’t push them out. TTL is a managed-API concept and doesn’t apply to the engine-level cache.
- Extend the cache with tiered storage. For retention beyond GPU memory, SGLang HiCache (SM_SGLANG_ENABLE_HIERARCHICAL_CACHE=true) moves evicted KV to host memory and, optionally, to external storage. For vLLM, LMCache provides similar tiered KV storage.
- Size for KV memory. Use the KV pool size from the startup log, together with your number of distinct prefixes, their length, and your concurrency, to check that the working set fits. On ml.g5.xlarge with the 7B model, it holds about 9 copies of an 8,192-token prefix.
- Keep a shared prefix on one instance. The prefix cache is local to each instance. With more than one instance behind an endpoint, SageMaker AI distributes requests across instances, so requests that share a prefix can land on different instances and miss. SGLang’s cache-aware router (sglang-router) is a separate component and doesn’t run inside a SageMaker AI endpoint. Options on SageMaker AI: (1) scale up to a single larger instance before scaling out; (2) use SageMaker AI stateful sessions (sticky session routing) to send requests for a session or tenant to the same instance. The container must implement the session-ID handshake, which the SGLang DLC doesn’t document, so plan for a thin wrapper; (3) use Amazon SageMaker HyperPod inference, which provides KV-cache-aware intelligent routing and tiered KV caching. Or (4) run sglang-router in front of SGLang workers on Amazon Elastic Kubernetes Service (Amazon EKS) or Amazon Elastic Compute Cloud (Amazon EC2).
- Monitor the hit rate. cached_tokens in the response is the ground truth. Track the ratio of cached tokens to prompt tokens across your traffic.
Hands-on walkthrough
The accompanying repository contains one notebook, sagemaker_sglang_prompt_caching.ipynb, and the script it calls, run_benchmark.py. Open the notebook in SageMaker Studio JupyterLab with a CPU kernel, in the same Region as the endpoints, and run the cells in order.
Step 1: Deploy the endpoints
rb.deploy(size, cache, role, suffix) creates the model, endpoint configuration, and endpoint shown earlier. With SIZES = ['1.5b', '7b'] and RUN_CONTROL = True it creates four endpoints, tagged project=prompt-cache-blog. Deployment takes about 8–10 minutes. The first request after an endpoint becomes InService took about 9 seconds because of one-time kernel compilation, so the benchmark sends three warm-up requests first.
Step 2: Read the KV pool size
rb.kv_pool(endpoint) parses the SGLang startup log from the CloudWatch log group /aws/sagemaker/Endpoints/<name>. It returns weights_gb, kv_tokens, the eviction policy, and the page size (Table 4).
Step 3: Check the cache with a new query
rb.build_system_prompt(2048, nonce) returns a system prompt that, once rendered with the chat template, makes exactly 2,048 shared tokens. The notebook sends it four times with different queries to both endpoints:
On the cache-on endpoint the first request reports cached_tokens close to 0, and the later ones report 2,048 of about 2,094 prompt tokens. On the cache-off endpoint every request reports 0.
Step 4: Run the benchmark
rb.bench(endpoint, size, label, ['sweep']), then ['load'] and ['evict'], run the three experiments and write a CSV row for each request to results/. If your notebook isn’t in the endpoint’s Region, use python run_benchmark.py remote, which runs the same client in a small SageMaker Processing job in the Region, so network latency doesn’t inflate TTFT.
Step 5: Build tables, figures, and cost views
rb.analyze() writes table_sweep.csv (Table 1, Figures 1–2), table_load.csv and table_cost.csv (Tables 2–3, Figure 3), and table_evict.csv (Figure 4). Edit INSTANCE_PRICE_PER_HOUR in run_benchmark.py to match your Region and current prices.
Clean up
Endpoints are billed per hour until you delete them. The last notebook cell, rb.cleanup(), deletes every endpoint, endpoint configuration, and model whose name starts with pc- and that carries the tag project=prompt-cache-blog. It doesn’t touch other resources in your account. Afterward, confirm in the SageMaker AI console that no pc-* endpoints remain.
Conclusion
Prefix caching comes with the open-source engine. You don’t need a managed API to get it. On SageMaker AI with the AWS SGLang DLC it is on by default. For DeepSeek-R1-Distill-Qwen-7B on one ml.g5.xlarge, a cache hit on a 2,048-token shared prefix cut TTFT by 86.3% and end-to-end latency by 29.8%, while the user query changed on every request. Under load, the same instance served 4.0x more requests, which is where the instance-hour saving comes from. Your results will depend on how much of each prompt is shared, how busy the endpoint is, how much KV memory the model leaves free, and whether requests that share a prefix reach the same instance.
This approach fits best when you need a specific model or full control over the engine and cache policy, and when your traffic is steady enough to keep an instance busy. Start with the notebook in the accompanying repository, run the benchmark with your own prefix length, output length, and traffic pattern, and size KV memory for the prefixes you expect to keep hot.
Reproduce it
The accompanying GitHub repository contains the notebook (sagemaker_sglang_prompt_caching.ipynb), the benchmark script (run_benchmark.py), a command-line deployment guide (DEPLOYMENT.md), and the raw per-request data and figures from this post under results/.
Environment: Amazon SageMaker AI real-time endpoints, ml.g5.xlarge (one GPU, 24 GB GPU memory), us-east-1. Image: sglang:server-sagemaker-cuda-v1.4.1 (SGLang 0.5.19). Models: DeepSeek-R1-Distill-Qwen-1.5B and DeepSeek-R1-Distill-Qwen-7B, bf16.
