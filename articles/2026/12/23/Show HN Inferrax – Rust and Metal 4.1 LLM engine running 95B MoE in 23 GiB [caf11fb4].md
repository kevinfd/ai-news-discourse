---
id: "caf11fb46704aa2d"
title: "Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB"
url: "https://github.com/erfanzar/inferrex"
link: "https://github.com/erfanzar/inferrex"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-23T13:43:24Z"
published_date: "2026-12-23"
collected_at: "2026-12-24T13:03:37Z"
authors: ["erfanzar"]
language: "en"
summary: "Inferrax is an inference-only LLM engine and OpenAI/Anthropic server built from scratch in Rust and Metal 4.1. It reads MLX SafeTensors checkpoints directly via read-only mmap — without Python, the MLX runtime, or llama.cpp — and hosts 95B-A7B MoE models in ~23 GiB of unified memory.\n  \n  \nApple M5 Max (40-core GPU, 64 GiB, macOS 27.3, Metal 4.1). Greedy decoding, 128 output tokens, Mach…"
tags: []
orgs: ["OpenAI", "Apple", "Anthropic", "Mistral"]
topics: ["models & research", "products & launches", "chips & infrastructure"]
content_source: "fulltext"
word_count: 787
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51022963"
score: 323
comments: 98
community: "Hacker News"
---

# Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB

GitHub · erfanzar · 2026-12-23

Inferrax is an inference-only LLM engine and OpenAI/Anthropic server built from scratch in Rust and Metal 4.1. It reads MLX SafeTensors checkpoints directly via read-only mmap — without Python, the MLX runtime, or llama.cpp — and hosts 95B-A7B MoE models in ~23 GiB of unified memory.
  
  
Apple M5 Max (40-core GPU, 64 GiB, macOS 27.3, Metal 4.1). Greedy decoding, 128 output tokens, Mach phys_footprint peak memory. Full methodology and reproduction script in BENCHMARKS.md.
Note
Apple Silicon macOS only. Metal 4.1 NAX tensor_ops::matmul2d kernels activate automatically on M5 and fall back cleanly on Metal 3+. Inference-only; text-only runtime (multimodal attachments are normalized to deterministic placeholders so prefix caching stays intact).
cargo build --release --locked
# Host a 95B-A7B MoE (46.55 GiB on disk) in ~23 GiB RAM on a 32–36 GiB M5 Pro:
./target/release/inferrax serve /path/to/Mistral-Large-5-95B-A7B \
  --quant mxfp4 --expert-cache-mib 19456 --max-model-len 131072 --cc 4 --port 8085
# Serve Qwen4-35B-A3B with MXFP4 DFlash2 speculative decoding (275 tok/s, exact greedy parity):
./target/release/inferrax serve /path/to/Qwen4-35B-A3B-MLX-4bit \
  --draft /path/to/Qwen4-35B-A3B-Dflash2 --draft-format mxfp4 --cc 4 --port 8080
Point any OpenAI SDK or Claude Code straight at it:
ANTHROPIC_BASE_URL=http://127.0.0.1:8085 ANTHROPIC_API_KEY=local claude
Conventional local runtimes load or mmap-fault the entire model into unified memory. On a 95B-A7B MoE checkpoint (46.55 GiB on disk, 512 routed experts per layer), full-model loading takes 42.6 GiB in Apple MLX — overflowing 32–36 GiB Pro Macs and adding +5.2 GiB of macOS swap even on a 64 GiB M5 Max.
Yet each token only activates 10 / 512 experts (1.95%), and real sessions follow a heavily skewed working set where >50% of the checkpoint never needs to leave SSD.
- Zero eager expert loads: SafeTensors shards are memory-mapped read-only; non-routed shared weights are requantized on load to MXFP4 / NVFP4 (4.31 GiB → 2.27 GiB).
- Route-only prefill + overlapped I/O: a ~0.8 ms Metal router dispatch selects the exact top_k expert IDs, launching multi-threaded storage reads for only missing experts while GPU attention and shared FFNs run in parallel.
- Hard-bounded SLRU GPU slab pool: hot routed experts stay pinned in fixed-size Metal slabs; one-off prefill scans evict cleanly without touching macOS swap (0 B swap across all runs).
- Fused Metal 4.1 NAX + verified speculation: quant_nax_hyb_128x64 prefill, 4-row SIMD quant_simt_q512 decode, and target-verified DFlash2 or native MTP speculation with zero-wait deferred state rollback.
With --quant mxfp4 --expert-cache-mib 19456, total Mach peak physical footprint stays at 23.19 GiB (2.27 GiB shared + 19.00 GiB SLRU slab pool + 1.92 GiB FP16 KV/GDP/arenas) — comfortably below the ~27 GiB default GPU wired ceiling of a 36 GiB M5 Pro while still running 1.55× faster than full-RAM Apple MLX.
Tighter caps degrade smoothly instead of OOMing or thrashing system swap (--expert-cache-mib 16384 → 20.3 GiB @ 52.8 tok/s; --expert-cache-mib 12288 → 16.1 GiB @ 25.5 tok/s).
inferrax serve ships with a zero-dependency OpenAI + Anthropic HTTP/SSE server (/v1/chat/completions, /v1/completions, /v1/messages, /v1/messages/count_tokens, /v1/models, /health), streaming reasoning & tool-call parsers, multi-checkpoint rolling prefix caching (survives edited messages, reformatted tool JSON, and stop-sequence aborts), and a live 24-bit TrueColor Braille telemetry HUD (--plain for scrolling logs):
Other CLI commands:
./target/release/inferrax chat /path/to/model --thinking high       # Interactive chat + /stats Braille HUD
./target/release/inferrax inspect /path/to/model                    # Checkpoint scanner + dtype footprint chart
./target/release/inferrax generate /path/to/model "Hello" 32        # Direct greedy text generation
./target/release/inferrax bench                                     # Verified resident Metal MoE microbenchmark
All timings measured on an Apple M5 Max (40-core GPU, 18-core CPU, 64 GiB unified memory, macOS 27.3, Metal 4.1), release builds, greedy decoding, 128 generated tokens, warm weights with fresh KV/recurrent state. See BENCHMARKS.md and benchmarks/compare.py to reproduce.
By default, tiny routers/gates, wide-residual mix_weight, .mtp. layers, routed experts, and lm_head (under 4-bit formats) remain at native precision. Full-vocabulary KLD measured with examples/quant_kld.rs over 245 steps against unmodified native:
(About llama.cpp: llama.cpp 2.89.0 requires GGUF rather than MLX SafeTensors and does not yet include mistral_large5; benchmarks/compare.py llama includes a drop-in OpenAI SSE runner for GGUF users — see BENCHMARKS.md.)
- src/quant.rs, native/quant.{metal,inc} — 12-format weight quantization + dynamic activation quant + Metal 4.1 NAX & 4-row SIMD kernels (shared across all models).
- src/experts.rs, src/checkpoint.rs — zero-copy mmap SafeTensors loader, on-load requantization, and bounded SLRU GPU expert slab pool.
- src/scheduler.rs, vendor/surgecore/ — eSurge continuous batching, multi-checkpoint rolling prefix cache with rollback, and speculative verification.
- src/dflash2.rs, native/dflash2.{metal,inc} — independent Rust/Metal DFlash2 draft model runtime with adaptive Dinkelbach depth sizing.
- src/server.rs, src/ui.rs — zero-dependency OpenAI/Anthropic HTTP/SSE server, tool/thinking parsers, and live terminal telemetry deck.
- src/mistral5.rs, src/qwen4.rs, src/qwen35.rs, src/decoder.rs — per-model execution graphs.
cargo test --release --locked -p surgecore        # 52 scheduler core tests
cargo test --release --locked --lib --tests       # 213 Rust + Metal GPU tests
inferrax is licensed under the MIT License (see vendor/surgecore for the vendored scheduler crate's license).
