---
id: "1cb23b769cfbd920"
title: "zLLM: CPU, GPU and NVMe acceleration primitives for local LLMs (Apache-2.0"
url: "https://github.com/MuhammadSadiyev/zllm"
link: "https://github.com/MuhammadSadiyev/zllm"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-26T20:11:08Z"
published_date: "2026-12-26"
collected_at: "2026-12-27T13:03:01Z"
authors: ["xabarquti"]
language: "en"
summary: "Fast local AI on CPUs, GPUs, and NVMe SSDs\nBenchmarks / Architecture & Roadmap / Technical Report / Community Benchmarks\nThe goal of zLLM is to make local AI models fast on everyday laptops, servers, and GPUs with minimal setup.\nIt saves compressed document memory directly on your SSD (answering questions over long files 15x to 21x faster without re-reading them), provides a drop-in OpenAI API…"
tags: []
orgs: ["Alibaba", "OpenAI", "Intel"]
topics: ["chips & infrastructure", "models & research"]
content_source: "fulltext"
word_count: 426
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51066020"
score: 27
comments: 2
community: "Hacker News"
---

# zLLM: CPU, GPU and NVMe acceleration primitives for local LLMs (Apache-2.0

GitHub · xabarquti · 2026-12-26

Fast local AI on CPUs, GPUs, and NVMe SSDs
Benchmarks / Architecture & Roadmap / Technical Report / Community Benchmarks
The goal of zLLM is to make local AI models fast on everyday laptops, servers, and GPUs with minimal setup.
It saves compressed document memory directly on your SSD (answering questions over long files 15x to 21x faster without re-reading them), provides a drop-in OpenAI API server (zllm serve), and includes a standalone C engine (zllm-run) with its own .zllm single-file model format.
git clone https://github.com/MuhammadSadiyev/zllm.git
cd zllm
make build
pip install -e ".[rag]"
Index a folder of .txt, .md, or .pdf files once and start asking questions (automatically downloads Qwen/Qwen2.5-1.5B-Instruct on first run):
# Index documents onto SSD once and ask questions
zllm index ./docs --out ./idx
zllm ask ./idx "Where is Project Aegis-0000 headquartered?"
# Ask across multiple documents at once (RoPE-shifted KV composition)
zllm ask ./idx "Compare Project Aegis and Project Borealis." --top-k 2
# Launch an OpenAI-compatible server (Open WebUI, LM Studio, Continue, Python SDK)
zllm serve ./idx --port 8000
For maximum CPU or CUDA GPU speed (18.4x CPU / 15.5x GPU speedup), pass any local GGUF model with --backend llama-cpp:
zllm index ./docs --out ./idx --backend llama-cpp --gguf /path/to/qwen2.5-1.5b-instruct-q4_k_m.gguf --ngl 99
zllm serve ./idx --ngl 99 --port 8000
  
  
1x real-time document QA on an Intel Core i5 laptop: zLLM (0.27s) vs llama.cpp re-prefill (5.03s)
Measured on real hardware with Qwen/Qwen2.5-1.5B-Instruct (see docs/BENCHMARKS.md for raw tables, charts, and reproducible scripts):
zLLM includes a zero-dependency C11 + OpenMP runtime (build/zllm-run, no Python or PyTorch required) and a 64-byte aligned .zllm single-file format (775.2 MiB for Qwen2.5-1.5B with 3-plane Bit-Plane FFN, group-32 INT4 Attention, FP16 KV cache, embedded BPE tokenizer, and lm_head Plane-0 screening):
zllm convert Qwen/Qwen2.5-1.5B-Instruct --out qwen2.5-1.5b.zllm
zllm inspect qwen2.5-1.5b.zllm
./build/zllm-run qwen2.5-1.5b.zllm --prompt "What is the capital of France?" --chat --steps 48 --threads 8
Note: On an Intel Core i5-13420H laptop CPU, zllm-run runs dense 3-bit QAT weights at 49.31 tok/s (20.26 ms/tok: attn 6.31 ms, ffn 12.16 ms, lm_head 1.79 ms, mmap 19.28 ms) and generates coherent English after 1,000 QAT steps (PPL 1,550 -> 30.06, RAG 66.7%, Math 50.0%). Longer QAT runs to match full FP16 quality are in progress (see docs/BENCHMARKS.md).
- Benchmarks & Charts (llama.cpp, vLLM, PyTorch, QAT pilot)
- Architecture & Roadmap (KVC2, Bit-Plane FFN, lm_head screening, .zllm v1)
- Reproducible Benchmark Scripts (bench_kv_prefill.py, bench_lm_head.py, bench_vllm_vs_zllm.py)
- Technical Report (LaTeX / Typst)
Pull requests, bug reports, and hardware benchmarks are welcome. See CONTRIBUTING.md or post your CPU/GPU numbers in Issue #1.
Apache License 2.0 - see LICENSE.
