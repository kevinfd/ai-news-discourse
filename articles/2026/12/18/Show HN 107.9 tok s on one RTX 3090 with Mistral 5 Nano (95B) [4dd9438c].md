---
id: "4dd9438ca9419504"
title: "Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)"
url: "https://github.com/V3sr/chonk.cpp"
link: "https://github.com/V3sr/chonk.cpp"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-18T19:57:18Z"
published_date: "2026-12-18"
collected_at: "2026-12-19T13:03:05Z"
authors: ["V3sr"]
language: "en"
summary: "CUDA extensions for running sparse mixture-of-experts models with llama.cpp when the weights exceed GPU memory.\nOn an RTX 3090 with 24 GB of VRAM, chonk.cpp decodes NemoChonk-Nano-95B-A7B (49.7 GiB on disk) at 108.2 tokens/s on diverse 4,096-token prose prompts and 119.3 tokens/s on warm short-code prompts.\nThe runtime caches frequently used experts in VRAM, overlaps PCIe expert fills with…"
tags: []
orgs: ["Google", "Mistral"]
topics: ["models & research", "chips & infrastructure"]
content_source: "fulltext"
word_count: 519
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50956530"
score: 338
comments: 101
community: "Hacker News"
---

# Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)

GitHub · V3sr · 2026-12-18

CUDA extensions for running sparse mixture-of-experts models with llama.cpp when the weights exceed GPU memory.
On an RTX 3090 with 24 GB of VRAM, chonk.cpp decodes NemoChonk-Nano-95B-A7B (49.7 GiB on disk) at 108.2 tokens/s on diverse 4,096-token prose prompts and 119.3 tokens/s on warm short-code prompts.
The runtime caches frequently used experts in VRAM, overlaps PCIe expert fills with computation, and uses speculative decoding (MTP-2) with compact recurrent-state rollback.
Installation | Hardware Requirements | Single-GPU Benchmarks | Controlled Speedups | Quality & Fidelity | Concurrent Serving | Linux Source Build
Prebuilt CUDA 12.8 and Vulkan binaries with SHA256SUMS.txt verification and staged upgrade rollback (Python 3 and model weights are separate prerequisites; latest release: v1.2.0):
Linux:
curl -fsSL https://raw.githubusercontent.com/V3sr/chonk.cpp/main/scripts/install.sh | bash
Windows (PowerShell):
irm https://raw.githubusercontent.com/V3sr/chonk.cpp/main/scripts/install.ps1 | iex
Run with chonk_launch.py (auto-detects GPU VRAM tier, OS headroom, CPU cores, and GGUF architecture):
chonk --model /path/to/NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4.gguf \
      --draft /path/to/mtp-NemoChonk-Nano-Q3Kout-Q2Kexp.gguf
- Weights: NemoChonk-Nano-95B Q8_0-MXFP4 + MTP-2 draft (49.72 GiB target, 1.80 GiB draft).
- Linux source build: ./scripts/build_linux_cuda.sh --v1.2 (see docs/LINUX.md).
- Google Colab G4 (96 GB RTX PRO 6000): (setup notes)
Measured on NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4 + mtp-NemoChonk-Nano-Q3Kout-Q2Kexp (q8_0 KV cache, --temp 0 --seed 35028). The six PCIe-offloaded Linux runs used commit 72aae5a0 (v1.1, 8K context on 12 GB, 16K context on 16–48 GB, separate cloud hosts with 252–1,008 GiB host RAM):
From rtx3090_v2_release_matrix_receipt.json (Q8_0-MXFP4, 128 output tokens, prompt cache off):
Pinned upstream llama.cpp (80ca635e) includes --moe-cache-fit. All four configurations on the same host (A4000 A/B receipt):
With generalized prefetch enabled (LLAMA_CHONK_MOE_PREFETCH=1), a follow-up A4000 verification reached 137.4 tok/s warm with 6/6 exact token parity across both drafting and non-drafting runs (parity receipt). Prefetch remains opt-in outside NemoChonk by default (--experimental-prefetch).
- LiveCodeBench v6 (175 coding problems, PRO 6000, 32K context): 89.1% (156/175 passed; receipt)
- GPQA Diamond (198 graduate science questions, PRO 6000, 16K cap): 82.3% (163/198, including 22 answers truncated at the 16K cap; receipt)
- WikiText-2 Fidelity (RTX 3090 vs BF16-MXFP4 reference, dual KLD receipt):
  - BF16-MXFP4 reference: 5.736 PPL
  - Q8_0-MXFP4: 5.746 PPL (+0.17%), 0.00211 mean KLD, 98.1% same top-1
  - Q6_K-MXFP4: 5.751 PPL (+0.26%), 0.00475 mean KLD, 96.9% same top-1
On a single 24 GB RTX 3090 running NemoChonk-Nano-95B (Q8_0-MXFP4, 128 output tokens per request), concurrent batching amortizes PCIe expert transfers from 161.5 MiB/tok down to 47.8 MiB/tok (receipt):
(Wall-clock aggregate = total output tokens divided by elapsed time, including prompt processing.)
chonk.cpp builds on pinned upstream llama.cpp (80ca635e13fe0baadbb82861e5937b0400ce7ba2) with three modular patches:
- Core MoE Cache & Overlap (release_bundle/chonk-v1.1.patch): router-ahead PCIe expert prefetch overlapped with mixer/shared FFN computation, selective/borrowed prefill streaming, and compact 24 MiB GDP3 recurrent-state rollback for MTP-2.
- Multi-Model Prefetch (patches/chonk-v2-broadening.patch): extends deferred expert prefetch (LLAMA_CHONK_MOE_PREFETCH) beyond NemoChonk.
- CUDA Cache Overlap & Lookahead (patches/chonk-v2-sniper-strikes.patch): opt-in per-bank split-join synchronization, prefill lookahead prestaging, and CUDA graph cache sizing (--experimental-sniper).
Dense models remain unaffected; all optimizations activate automatically on sparse MoE architectures when weights exceed VRAM.
Recorded v1 terminal trace replay (1.0× real-time, RTX 3090)
Recorded from docs/traces/demo_capture_trace.json (chonk.cpp v1 on Windows RTX 3090, 768 output tokens in 7.61s = 100.78 tok/s eval, prefill 10.21s / 4,123 tokens omitted). Reproducible via python scripts/render_realtime_trace_video.py.
MIT (matching upstream llama.cpp).
