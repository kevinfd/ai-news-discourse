---
id: "714b14c8ec584aaa"
title: "ShardStow: offline neural ebook vault in Rust (integer-only, no mmap)"
url: "https://softwaremechanic.mataroa.blog/blog/neural-compression-for-quick-moving-a-bunch-of-e-books-from-computer-to-an-android-app"
link: "https://softwaremechanic.mataroa.blog/blog/neural-compression-for-quick-moving-a-bunch-of-e-books-from-computer-to-an-android-app"
source: "Lobsters"
domain: "softwaremechanic.mataroa.blog"
source_type: "community"
collector: "rss"
date: "2026-12-27T14:37:41Z"
published_date: "2026-12-27"
collected_at: "2026-12-28T13:04:42Z"
authors: ["softwaremechanic.mataroa.blog by HanaMMWonko"]
language: "en"
summary: "With Anna's Archive going down, I was enraged at the nature of the publishing houses, IP monopolies and their violence(not direct, but indirect I still remember Aaron Swartz) once again. Only this time even though I still hadn't had bandwidth for developing something, I had Gen. AI and a google gemini access. So did some research, readings and decided to build a compaction tool for e-books that…"
tags: ["show", "ai"]
orgs: ["Samsung"]
topics: ["models & research", "chips & infrastructure", "safety & ethics", "search & media"]
content_source: "fulltext"
word_count: 1181
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# ShardStow: offline neural ebook vault in Rust (integer-only, no mmap)

Lobsters · softwaremechanic.mataroa.blog by HanaMMWonko · 2026-12-27

Most neural compression demos stop at a Python notebook: take a huge model, compress 100 KB of Wikipedia on a datacenter GPU, admire the bits-per-byte, and ignore that nobody can decompress it on a laptop or a phone.
I wanted the opposite. ShardStow is an offline ebook vault written in Rust that packs multi-gigabyte libraries onto a cheap USB pen drive, searches metadata in milliseconds, and streams or exports books on Linux or Android over USB-C OTG—with zero floats, zero mmap, and zero GPU dependencies in the reader.
On my real library of 5,676 books (172,748 chapters, 3.41 GB of normalized Markdown across EPUB, MOBI, PDF, and TXT), the v0.0.14 / v0.0.15 build (plm-mixed-v6-41m-cal, 40.9M params) packs the vault to 626.99 MB—1.4689 bpb on frames, 1.5860 bpb total including the 49.98 MB model/vocab/dict overhead. Dictionary-trained zstd -19 on the same normalized frames lands at 1,155.31 MB (2.7067 bpb), so the vault is 45.7% smaller.
Data-leakage caveat: v6-41m-cal was trained on 955 unzipped books (~16%, 551.8 MB) from the same library root. On 20 strictly zero-overlap held-out books (471 chapters, 8.85 MB), it scores 1.4129 bpb.
Every decoded chapter is bit-exact (SHA-256 verified) across CUDA Triton encode, x86-64 AVX2/VNNI, and ARM64 NEON/SDOT using INT8 weights, INT16 residuals, and fixed-point CDF-24 arithmetic coding. Metadata search runs off a 17 MB catalog.redb (no body inverted index or vector DB on the USB stick): 11.3 ms cold on CLI, 1–5 ms warm on an Exynos 2100.
Getting those numbers forced me to throw out a few textbook assumptions. Here are the four bugs and surprises that actually mattered.
1. The PTQ Bug Wasn't in the Weights
After training the custom 40.9M Qwen3-style model from scratch (best validation loss 3.8262 at step 7,500), the INT8 quantized NLL still carried a stubborn +0.12 nat gap.
The obvious culprit was lm_head, which uses a single global per-tensor INT8 scale instead of per-channel quantization. The textbook fix would have meant bumping the wire format to PLM3 and carrying per-channel scales.
Before breaking the format, I ran an A/B ablation on 16 held-out sequences (8,192 tokens, FP NLL 3.65444):
- Global INT8 head_w vs. FP head_w: 0.0000 nats cost (3.65588 vs. 3.65604). Per-channel quantization would have done nothing.
- The actual culprit: cdf_exp_lut peaked at 2^16 (~11.09 nats), even though the arithmetic coder uses a 24-bit CDF (CDF_TOTAL = 2^24). That ceiling inflated low-probability tail weights by ~256x above the real CDF-24 floor (1/2^24).
Raising the LUT peak to 2^24, evaluating _eval_int8_nll on exact CDF-24 probabilities, and searching logit_shift cut the PTQ gap nearly in half (+0.12006 -> +0.06617 nats) and shaved -0.0173 bpb on the 20 unseen books (1.4302 -> 1.4129 bpb)—with zero wire-format changes. Both Triton's int64 path and Rust's u128 path already had >30,000x headroom.
2. Why AVX-512 VNNI Made My Decoder Slower (and How Batching Fixed It)
At 49.74 MB of weights, single-chapter CPU decoding took roughly a minute for a 28-chapter novel on a Ryzen 9 8945HS.
My first two instincts both fell flat on real workloads:
- Replacing the 16,384-entry linear CDF scan with a 256-bin histogram + sparse n-gram skip path made CDF decoding 2.23x faster in microbenchmarks (41.65 ms -> 18.70 ms). End-to-end speedup? 1.01x. Profiling showed KvState::step was 99.2% of CPU time; CDF was 0.8%.
- Writing 4-row strided AVX-512 VNNI kernels made a 1-thread L3-resident lm_head 1.80x faster (31.99 ms -> 17.76 ms), then regressed real 4-thread decode to 0.78x.
The problem wasn't ALU throughput; it was the cache hierarchy. 49.74 MB spills past the Ryzen 9's 16 MiB L3 cache, so four independent threads decoding four chapters were thrashing DRAM bandwidth and defeating the prefetcher. Even precomputing VNNI bias terms (bias_w[r] = 128 * sum(w_row)) turned out to be a +0.9% net regression on Zen 4—the extra dpbusd hid completely behind memory latency, so I reverted ~600 lines of prebias code rather than keep dead complexity.
The real fix was cross-chapter batched decoding: persistent worker threads stream each weight row from DRAM once and advance B chapters together. Once matmuls stopped dominating, GQA attention jumped to 43% of runtime, so I vectorized attn_scores_gqa_i8 and attn_weighted_v_i8 (handling -128 * -128 safely in vpdpbusd via x ^ 0x80 bias subtraction).
On four real unseen books (all SHA-256 bit-exact across CUDA Triton, v0.0.9 AVX2, and v0.0.10 B=4 VNNI):
Sweeping (B, T) on The Caves of Steel (book 4544, 24 ch, 434,897 B raw) pushed throughput even further by raising arithmetic intensity per DRAM read:
3. Zero-Copy redb Over Android USB OTG
Because ShardStow forbids mmap, reading a vault off a USB-C OTG pen drive on Android goes through the Storage Access Framework (SAF), which hands you a read-only ParcelFileDescriptor—no POSIX path, no write permissions.
Reading vault.nlib was easy via atomic pread over the detached file descriptor. The pure-Rust metadata store (catalog.redb) was the catch: even when opened read-only, redb tries to issue a tiny header-only recovery write on open. On a read-only SAF fd, that fails—which originally forced the app to copy the entire 627 MB vault into internal storage just to browse it.
The fix was a ReadOnlyOverlayBackend for redb: a 4 KiB in-memory page overlay that absorbs the header recovery write in RAM while routing reads straight to the underlying read-only fd. On a Samsung Galaxy S21 FE (SM-G990E, Exynos 2100):
- Zero-copy SAF open (5,676 books): 181 ms warm (574 ms cold), zero bytes copied
- catalog.redb v2 search: 1–5 ms warm (13 ms cold)
- Live chapter streaming (book 578, ch 17): 261 ms TTFB
4. Spin-Barriers vs. big.LITTLE Thermal Throttling
The initial SpinBarrier (65,536 spins + yield_now()) behaved fine on Ryzen 9. On the Exynos 2100 (1xX1 + 3xA78 + 4xA55), the moment cpu4 thermally throttled to 533 MHz (SKIN 38.1C, status 1), the faster cores spin-locked waiting on the throttled core—burning 80% sys CPU and over 22.5 CPU-minutes on a single book without finishing.
Switching to an adaptive short-spin + Condvar park barrier and fusing gate + up + silu (dropping 8 barriers per token) solved it cleanly:
- A 13-chapter export (book 2) dropped from 95.9 s to 82.4 s (-28.4% CPU) and matched the Ryzen 9 SHA-256 byte-for-byte.
- A 24-chapter in-app SAF export (The Caves of Steel, 462 KB XHTML) finished in 171.2 s at AP 35.5C / SKIN 35.2C.
- A 20-chapter v0.0.14 in-app SAF export (book 3, 410 KB EPUB) finished in 199.4 s ice-cold (AP 34.0C, SKIN 33.7C, BAT 33.1C, mStatus=0).
Known Tradeoffs & What's Next
Neural decoding is still orders of magnitude slower than zstd (~13–15 s per novel on desktop, ~1.5–3 min on phone), context hard-wraps at 512 tokens, n-gram skipping sits at 6.12%, PDF extraction trails EPUB (1.6130 vs. 1.3657 bpb), and media.pack image extraction isn't wired into ingest yet.
Next up: cross-ISA determinism CI (x86_64 + QEMU aarch64), a copyright-clean open-weights STEM model (plm-stem-v1) with manifest_id-keyed multi-model routing so a single vault can mix prose and technical chapters per frame, and a smaller ~15M mobile tier to cut phone exports under a minute.
Code, full benchmark tables, and raw telemetry are at github.com/nandhinianandj/shardstow (encoder/MODEL_RESULTS.md and encoder/models_registry.json).
