---
id: "bb18d9852ed181ec"
title: "LLM Memory Calculator"
url: "https://sebastianraschka.com/llm-architecture-gallery/memory-calculator"
link: "https://sebastianraschka.com/llm-architecture-gallery/memory-calculator"
source: "Sebastian Raschka, PhD"
domain: "sebastianraschka.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-14T16:01:18Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["sonabinu"]
language: "en"
summary: "LLM Memory Calculator\nEstimate inference memory or find the highest-scoring models for your GPU.\nEnable JavaScript to use the calculator. The formulas and assumptions below are available without JavaScript.\nHow the estimate works\nLet's say we want to run Qwen3 8B in BF16. My back-of-the-envelope estimate for the weights is 8 billion parameters × 2 bytes = 16 GB. So why does this drop to 14.90…"
tags: []
orgs: []
topics: ["models & research", "chips & infrastructure", "business & funding"]
content_source: "fulltext"
word_count: 1118
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50891904"
score: 131
comments: 21
community: "Hacker News"
---

# LLM Memory Calculator

Sebastian Raschka, PhD · sonabinu · 2026-12-14

LLM Memory Calculator
Estimate inference memory or find the highest-scoring models for your GPU.
Enable JavaScript to use the calculator. The formulas and assumptions below are available without JavaScript.
How the estimate works
Let's say we want to run Qwen3 8B in BF16. My back-of-the-envelope estimate for the weights is 8 billion parameters × 2 bytes = 16 GB. So why does this drop to 14.90 when I switch to GiB?
It's the little “i” in GiB. One GB is 109 bytes. One GiB is 230 bytes. So, 16 billion bytes ÷ 230 ≈ 14.90 GiB.
Suppose we feed Qwen3 a 3,072-token prompt and it generates another 1,024 tokens. That's 4K. Now try 4K with a batch size of 8 and 32K with a batch size of 1. You should get 20.83 GB (19.40 GiB) in both cases. We load the weights once, and either way we cache the keys and values for 32,768 tokens.
Weight bytes = parameter count × weight bits ÷ 8
KV-cache bytes = cached elements per token × context tokens × batch size × cache bits ÷ 8
In both equations, we multiply the number of elements by the number of bits we use to store each one. We divide by 8 to convert bits to bytes. That's how I got the 2 bytes per parameter for BF16 above (16 ÷ 8 = 2).
I use the rounded parameter counts from the gallery (M, B, and T for million, billion, and trillion). For the KV cache, I count how many elements we store for each token.
For example, Qwen3 8B caches 73,728 elements per token. I'll walk through that calculation below. In BF16, that's 73,728 × 2 = 147,456 bytes, or 144 KiB per token. With an 8-bit KV cache, we can skip the multiplication by 2. Each of the 73,728 elements takes up 1 byte, which gives us 72 KiB per token.
By the way, which number would you plug into the first equation for Qwen3 30B-A3B? This mixture-of-experts (MoE) model uses about 3B parameters per token. But the next token may use different experts, so I keep all 30B parameters in the calculation (60 GB in BF16).
- To find models for your GPU, enter a memory budget and select Find models for my GPU. For example, with 24 GB and a 10% reserve, I allow 21.6 GB for the weights and KV cache. You can adjust the reserve to leave more or less room for the other tensors.
- I rank up to five models using the index you select. If two models have the same score, I list the one that needs less memory first. I skip models without a score, a complete memory estimate, or a large enough context window. I use the native context length for models with optional YaRN scaling.
- Compare model assumes you run one model at a time with the same settings and GPU budget. Only the displayed results are rounded.
- By default, I assume all the weights are on a single GPU. In the Qwen3 8B example, we'd have 24 − 20.83 = 3.17 GB left on a 24 GB GPU. Some of that goes toward the activations and temporary buffers we need to process the prompt (prefill) and generate tokens. The memory allocator may also reserve more memory than we use.
- Qwen4 35B-A3B has 35B parameters in the core model and another 20B in the n-gram lookup tables. At 4 bits per weight, the tables alone take up 20 billion × 4 ÷ 8 = 10 GB. Open this Qwen4 example and uncheck Offload n-gram tables. The weight estimate goes up by 10 GB, and the KV cache stays the same.
- I assume the entire table can be offloaded. In practice, your inference software may keep some rows on the GPU. Also, if your CPU and GPU share the same memory, moving the table to CPU RAM won't free up any of it. On my DGX Spark, I left the table on the SSD and loaded the rows as needed.
- If all 8 prompts in our 4K example start with the same 512-token system prompt, I count those 512 tokens 8 times, once in each sequence's KV cache. (I'm ignoring prefix sharing and beam search here.)
- When I don't have the window or chunk size for each layer, I count the full sequence. For example, a layer with a 4K sliding window only needs the last 4K tokens of a 32K sequence if your inference library discards older entries. For Tencent Hy4-flash, I count all 32K tokens in the 12 global layers and only the last 512 in the 30 sliding-window layers.
- The per-layer calculations count shared keys once and include the keys saved by sparse attention indexers. I left out temporary index buffers, fixed recurrent state, and optional multi-token prediction layers.
Example: How much KV cache does Qwen3 8B need at 32K tokens?
In my KV cache article, I showed how we can preallocate two tensors, cache_k and cache_v. For a single 32K sequence in Qwen3 8B, each would have the shape (1, 8, 32768, 128).
You may wonder where the 8 comes from given that Qwen3 8B has 32 query heads. With grouped-query attention (GQA), heads 1 to 4 share the same keys and values, heads 5 to 8 share another set, and so forth. So, we only need 32 ÷ 4 = 8 KV heads.
For each token, we store 8 × 128 = 1,024 entries in cache_k and just as many in cache_v. Across all 36 transformer blocks, that's 36 × 2 × 1,024 = 73,728 cached elements per token.
Plugging these numbers into the second equation, we get 73,728 × 32,768 × 1 × 16 ÷ 8 = 4,831,838,208 bytes, or 4.5 GiB of BF16 KV cache (36 GiB for a batch of 8). Adding the 14.90 GiB for the weights gives us the 19.40 GiB from the example above.
Open the calculator with these Qwen3 8B settings and change just the weight precision to 4-bit. Now the KV cache (4.5 GiB) is larger than the model weights (3.73 GiB)!
Of course, 3.73 GiB assumes exactly 4 bits per weight. We still have to store the scaling factors somewhere, for example. I also left out zero points, padding, and the extra memory for any weights we keep at a higher precision.
With the weights still at 4 bits, try changing the KV cache precision to 8 bits. Now the weights are larger again (3.73 GiB versus 4.5 ÷ 2 = 2.25 GiB for the KV cache). Whether you can actually use this combination depends on your model and inference library.
