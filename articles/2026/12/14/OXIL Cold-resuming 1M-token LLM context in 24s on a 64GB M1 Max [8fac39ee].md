---
id: "8fac39ee9477e996"
title: "OXIL: Cold-resuming 1M-token LLM context in 24s on a 64GB M1 Max"
url: "https://github.com/zach0028/oxil/blob/main/docs/ARCHITECTURE.md"
link: "https://github.com/zach0028/oxil/blob/main/docs/ARCHITECTURE.md"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-14T14:02:47Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["zachlba"]
language: "en"
summary: "oxil is a low-level Rust + C++20 + custom Metal inference engine built directly over Apple Silicon's libmlx for hybrid MoE LLM & VLM architectures (Qwen4-35B-A3B in v0.1).\ncrates/\n├── oxil-backend   C++20 cxx bridge over libmlx + 21 hand-written Metal kernel modules\n├── oxil-kv        HYPIC-Qwen4 non-prefix KV engine, DriftGuard, Blake3 NVMe SSD LRU store\n├── oxil-models    Qwen4-35B-A3B…"
tags: []
orgs: ["Apple", "OpenAI", "Anthropic"]
topics: ["models & research", "agents & coding", "chips & infrastructure", "products & launches"]
content_source: "fulltext"
word_count: 1038
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50890109"
score: 32
comments: 1
community: "Hacker News"
---

# OXIL: Cold-resuming 1M-token LLM context in 24s on a 64GB M1 Max

GitHub · zachlba · 2026-12-14

oxil is a low-level Rust + C++20 + custom Metal inference engine built directly over Apple Silicon's libmlx for hybrid MoE LLM & VLM architectures (Qwen4-35B-A3B in v0.1).
crates/
├── oxil-backend   C++20 cxx bridge over libmlx + 21 hand-written Metal kernel modules
├── oxil-kv        HYPIC-Qwen4 non-prefix KV engine, DriftGuard, Blake3 NVMe SSD LRU store
├── oxil-models    Qwen4-35B-A3B text/vision loaders, native tokenizers, M-RoPE, DFlash2 & MTP
├── oxil-engine    Single-stream Metal worker, 4-slot HotSessionPool, Darwin RAM guard, telemetry
├── oxil-server    Headless Axum HTTP server (OpenAI /v1/chat/completions + Anthropic /v1/messages)
├── oxil-cli       Unified `oxil` CLI (daemon lifecycle, auto-discovery, `oxil launch` agent launcher)
└── oxil-bench     Reproducible parity, KLD, needle recall, and roofline benchmark CLI
Every .rs, .cpp, .hpp, and .metal source file is CI-gated to <= 400 lines (scripts/check_line_limits.sh) with clippy::pedantic and zero unwrap() / expect() / panic!() in production code.
- Keeps up to 4 concurrent conversations or sub-agents live in unified memory simultaneously under an auto-scaled RAM budget (10% of physical RAM, clamped [4..32] GiB, always retaining at least 1 active slot so ~1M sessions stay hot on 64 GB Macs).
- 4-Checkpoint Rewind Ring: Each slot stores up to 4 lightweight tensor-handle snapshots (0 KV copy) for < 1 ms in-place hot_rewind on Esc cancellation or prompt edits.
- Side-Call Protection & Sub-Agent Fork Guard: Ephemeral side requests (<= 2,048 tokens, e.g. title generation) execute as parked_side without touching active slots. Sub-agents branching from a shared prefix fork into a fresh slot via NVMe SSD prefix_restore instead of rewinding the parent session.
- Per-Turn Token Cache (TurnTokenCache): BLAKE3-keyed per-turn BPE cache cuts repeated prompt tokenization overhead by ~10x.
Hybrid architectures combine recurrent linear attention (30 GatedDeltaNet layers) with full sparse attention (10 QSA layers):
- Pre-RoPE QSA Keys (EPIC LegoLink): Cached chunks store position-independent Pre-RoPE keys and raw indexer keys; stitching re-applies RoPE at the new global offsets and re-pools aligned index blocks across a coalesced w = 64 semantic seam.
- Decay-Sparse Affine GDN State Composition: Each chunk captures exact recurrent transitions (M_full = M_seam @ M_body) only on long half-life heads (exp(-decay) > threshold), composing post-edit recurrent states algebraically (S_out = S_in @ M_active + U_active).
- Fail-Closed DriftGuard: Probes early QSA seam KV L2 drift and GDN state drift before committing a stitched suffix, automatically falling back to exact recomputation if drift exceeds calibrated bounds.
- Streams .safetensors chunk weights asynchronously on a dedicated background I/O thread (0 wait on the decode critical path) with zero-copy mmap hydration and parallel multi-core Blake3 tamper/integrity verification.
- Enforces strict --ssd-max-gb on-disk LRU eviction while preserving active session boundaries.
- Block-H64 TurboQuant4 (TQ4): Fuses orthogonal Walsh-Hadamard rotation (H64) with Lloyd-Max 4-bit scalar quantization directly in Metal, cutting live KV + QSA index memory to 6.20 MB / 1K tokens (~6.0 GiB total for 986K tokens -> 43.2 GiB total process RAM on 64 GB Macs).
- 2-Level Admissible Quest-RoPE Sparse Attention: Groups pooled index blocks into 16-block super-pages with exact min/max bounds (Quest Cauchy-Schwarz upper bound). Decode and simdgroup_matrix MMA prefill stay exact up to 131K tokens and switch smoothly to sparse super-page selection up to 1,048,576 tokens (~0.25% of KV read per token).
crates/oxil-backend/cpp/ implements 21 specialized Metal kernels engineered around Apple Silicon AGX microarchitecture:
- Weight-Outer HC L = 1..8 (kernels_hc.cpp, kernels_hc_l8.cpp): Reads Hyper-Connection projection weights once across all L speculative tokens with zero register spill (~26 regs/thread) and vectorized SRAM loads.
- Fused MoE v2 (kernels_moe.cpp): Supports BF16, Q4, and Q8 quantized expert projections across mixed checkpoints, leveraging Apple Silicon's 48 MB System-Level Cache (SLC) for implicit expert weight reuse during L = 8 verification.
- Multi-Token GDN Prep & Verify (kernels_gdn_verify.cpp): Fuses Conv1D + SiLU + decay/beta prep and executes L = 1..8 gated delta updates under a single compiled PSO (steps_in runtime parameter, avoiding mid-stream JIT stalls).
- Single-Launch 64-Bin Histogram GPU Top-K (kernels_sampling.cpp): Tightens logit pruning to the exact top_k histogram bin in threadgroup SRAM (with GPU mx::argpartition fallback on pathological ties), transferring ~20-80 candidates instead of 248,320 logits even at temp = 1.0.
- Model-Derived Boot Shader Warmup (warmup.rs): Pre-compiles Metal PSOs against 3 resident layers (GDN, PLE, QSA) + lm_head + active drafters + optional ViT at startup (~110-760 ms), eliminating Request #1 JIT stalls.
Key libmlx 0.32.5 hardware invariants enforced in tests:
- Always invoke mx::fast::gated_delta_update at native Hv % 16 == 0 head counts and slice active heads afterward to stay on the fast Metal kernel path.
- Pass 3D [N, 1, H] activations with 1D [N] sorted indices to gather_qmm(..., sorted_indices = true).
- Cast scalar constants (0.0f, 1e-6f) to input.dtype() in bfloat16 GDN/PLE ops to preserve bit-exact numerical parity.
- Batch GPU evaluations via EvalBatch rather than per-layer eval calls.
- Dual-Drafter (DFlash2 L = 8 <-> Lightning MTP k = 1): See ADR 0001 for the full bandwidth-invariant switching policy and zero-overhead deferred state sync.
- Adaptive DFlash2 <-> L = 1 Fallback (dflash_adaptive_l1.rs): On checkpoints without a bundled MTP head (such as lmstudio-community/Qwen4-35B-A3B-MLX-4bit), AdaptivePolicy drops cleanly to L = 1 during low-AL prose/<think> or <tool_call> bursts while deferring DFlashKvRing tap updates and re-engaging DFlash2 on </think>, code fences, or exponential backoff.
- Lossless Guarantee: Greedy decoding verifies bit-for-bit against target argmax (129/129 exact); stochastic decoding (temp > 0) uses exact Leviathan rejection sampling (TVD < 0.005 over 200K draws).
- Vision Tower (vision.rs, mrope.rs): 27-block Qwen4VisionTower (BF16) with smart_resize, 2D Axial RoPE, and 3D Interleaved M-RoPE ([11, 11, 10] temporal/height/width sections).
- Async Off-Worker Decode (media_predecode.rs, media_cache.rs): Image (PNG/JPEG + macOS sips/ffmpeg fallback) and ffmpeg timestamped video frame extraction run on Tokio's blocking pool (Semaphore(2)) before entering the Metal worker, while a BLAKE3 MediaCache skips both CPU decode and ViT on Turn 2+ (~87 ms TTFT).
- Local Security Policy: Remote http(s):// media URLs are rejected; local filesystem/file:// paths are permitted only on loopback binds (127.0.0.1 / ::1) unless --allow-local-media is explicitly passed.
- HYPIC / Non-Prefix Caching: EPIC: Position-Independent Context Caching (LegoLink coalesced seam), algebraic affine state composition for linear-attention hybrids.
- KV Compression: TurboQuant (orthogonal Walsh-Hadamard rotation + Lloyd-Max scalar quantization).
- Long-Context Sparse Attention: Quest (query-aware admissible min/max super-page bounds with RoPE awareness).
- Lossless Speculative Decoding: Leviathan et al. (2023) exact rejection sampling, DFlash2 parallel block-diffusion drafting, and native MTP verification.
