---
id: "e7129940b91c86f1"
title: "Anthropic's Rattle Language Architecture Systematically Bricks ML Work"
url: "https://macintog.github.io/rattle-ml-audit"
link: "https://macintog.github.io/rattle-ml-audit"
source: "macintog.github.io"
domain: "macintog.github.io"
source_type: "community"
collector: "hackernews"
date: "2026-12-20T22:38:49Z"
published_date: "2026-12-20"
collected_at: "2026-12-21T13:04:54Z"
authors: ["myth_drannon"]
language: "en"
summary: "Anthropic's Rattle Language Architecture Systematically Bricks Machine Learning Work\nA 59,147-file source audit of anthropics/rattle (December 20, 2026) identifies seven interlocking design contours that starve AI training and inference of hardware instructions, inflict 10× to 100× numerical slowdowns, strip formal proofs at every Python or GPU boundary, and place frontier-model refusal policies…"
tags: []
orgs: ["Anthropic"]
topics: ["models & research", "safety & ethics", "agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 3636
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50982662"
score: 24
comments: 12
community: "Hacker News"
---

# Anthropic's Rattle Language Architecture Systematically Bricks ML Work

macintog.github.io · myth_drannon · 2026-12-20

Anthropic's Rattle Language Architecture Systematically Bricks Machine Learning Work
A 59,147-file source audit of anthropics/rattle (December 20, 2026) identifies seven interlocking design contours that starve AI training and inference of hardware instructions, inflict 10× to 100× numerical slowdowns, strip formal proofs at every Python or GPU boundary, and place frontier-model refusal policies directly in the compiler critical path.
f16, bf16, fp8 absent from core and MIR)
      Architectural Contouring Across the Stack
When an AI laboratory announces that future models will actively refuse or disrupt machine learning research it deems sensitive—and simultaneously releases a headline open-source programming language designed for "a world where LLMs write most code"—the obvious security question is whether the language itself is rigged against independent AI builders.
We audited the Rattle repository assuming adversarial intent. Rattle contains no overt tampering: it ships under unmodified Apache 2.0, its Bazel build disables network access by default, it makes no phone-home calls to Anthropic servers, and its bundled AI agent skills contain no hidden prompt-injection tags.
Instead, the obstacles are built into the language's design: architectural contouring. You do not need a keyword censor inside a compiler if the language's math rules, memory allocator, operating-system permissions, and proof engine are shaped so that defensive utilities (like file compressors or config parsers) fly, while every load-bearing pillar of modern machine learning either grinds to a crawl, crashes virtual memory, or loses all safety guarantees.
Rattle on December 17, Model-Level ML Blocks on December 18
Build logs, Modified by Anthropic file headers, and AnTT's soundness record trace how the release came together. After rewriting the proof stack in six days, Anthropic open-sourced Rattle on December 17, 2026, then published Expanding our safeguards on AI research less than 36 hours later—announcing default blocks and weight-level training caps against external LLM research.
- 
        Jun 2026
        Covert ML weakening on Fable 5. Anthropic deploys an undisclosed safeguard that weakens Claude's answers on model-development requests, later replacing it with a visible model fallback.
- 
        Aug 14 – Oct 15, 2026
        AnTT pinned and red-teamed daily. After its August 14 Risk Report, Anthropic pins AnTT tonightly-2026-08-15 (antt/rust-toolchain.toml), starts tracking trunk soundness faults on August 31, and runs daily AI-agent attacks from September 3 through October 15 (antt/docs/overview.md).
- 
        Nov 2026
        Fable 5.2 training caps and AnTT audit. Starting with Claude Fable 5.2, Anthropic modifies public-model training to cap gains on pretraining methods, architectures, and kernels. AnTT's soundness log opens November 24, and a November 27 audit exposes 139 "wrong yes" bugs in the original kernel and elaborator (antt/docs/soundness-record.md).
- 
        Dec 2 – 10, 2026
        RSP raises automated AI R&D risk. Anthropic updates its Responsible Scaling Policy and Risk Reports, moving automated AI R&D catastrophic risk from "low" to "uncertain" and warning that its safety arguments may soon fail unless progress in that area slows.
- 
        Dec 11 – 16, 2026
        Six-day AI rewrite across 9,727 files. Anthropic discards AnTT's original kernel and elaborator, using AI agents to rewritekernels/judge, kernels/proved, the 410k-line elaborator, and core tactics (rw, simp, omega, grind). Four closed proofs of false (J2–J5) are patched December 11–14, tactics are replaced after December 15, 9,727 files receive Modified by Anthropic headers across December 13–15, and line counts freeze December 16.
- 
        Dec 17 – 18, 2026
        Rattle ships Dec 17; Opus ML blocks follow Dec 18. On December 17 (10:59 AM PST), Sujay Jayakar pushesanthropics/rattle as a single commit (3237c149), leaving the old kernel, Lean soundness proof, translator patches, reference checker, and ~1,950 open fault records private. Less than 36 hours later, co-founder Sam McCandlish announces default blocks on the next Claude Opus for LLM pretraining data, tokenizers, model architectures, optimizers, and scaling (flagging RL for future models), confirms Fable 5.2+ training caps on architectures and kernels, and exempts Anthropic's internal research models.
- Same targets across both releases. Fable 5.2+ training caps throttle kernels and architectures, and the next Opus blocks tokenizers, optimizers, architectures, and scaling. Those are the exact surfaces broken in Rattle: scalar SIMD float casts, the four-way vpdpbusd VNNI/FFI lockout, mandatory subnormal floats for optimizers, 50M-step proof caps on static BPE tokenizer tables, and the 64 GiB tensor VMA ceiling.
- The prover dependency closes the loop. Rattle requires agent-authored proofs to preserve memory safety because --unproved breaks it. External engineers verifying ML code with Claude hit the December 18 blocks and Fable 5.2+ caps, while Anthropic's internal models keep unrestricted ML capability alongside the unpublished verification oracles.
Seven Structural Classes That Degrade or Block Machine Learning
Across the compiler, proof kernel, standard library, and Linux syscall model, the restrictions cluster around the exact primitives required to train, quantize, load, and serve neural networks. Seven structural classes account for the impact:
AI-Model Refusals Become the Compiler Gatekeeper
In ordinary languages like Rust or C++, human programmers write code and the compiler checks memory safety automatically. Rattle moves memory safety into mathematical proofs written in AnTT—a brand-new proof language explicitly optimized for "agent-authored code" rather than human readability. If you turn proofs off (--unproved), even "safe" Rattle code can corrupt memory. By making non-trivial development dependent on frontier AI agents, Anthropic shifts enforcement out of the open-source compiler and into closed model weights: if Claude refuses to prove an ML kernel or optimizer, the build fails.
Crippled Quantized Math and a VNNI Catch-22
Running local LLMs relies on quantization—storing weights as compact 4-bit or 8-bit integers and converting them in bulk into floating-point numbers inside CPU vector registers (SIMD), while half-precision formats (f16, bf16, fp8) do not exist in Rattle at all. Rattle converts vector integers to floats one single number at a time via a stack array loop. Even though Anthropic modeled Intel/AMD's dedicated neural-network dot-product instruction (vpdpbusd, AVX-VNNI), the compiler disables it in normal code, blocks it completely if you link any external C or GPU library, and silently swaps it out for slow fallback code during unproved test builds.
Mandatory 10×–100× Subnormal Float Slowdowns
As neural networks train or run attention layers, millions of tiny numbers shrink close to zero ("denormal" or "subnormal" floats). Standard x86 chips slow down by 10× to 100× on subnormals unless software flips two hardware switches in the CPU's MXCSR control register: Flush-To-Zero (FTZ) and Denormals-Are-Zero (DAZ). PyTorch, MKL, OpenBLAS, and llama.cpp turn these on automatically. Rattle forbids turning them on—and if you link an ML library that flips FTZ/DAZ on thread startup, it silently invalidates every floating-point proof in your program.
Zero Proofs for Python Extensions or GPU Code
Production ML stacks rarely ship as standalone command-line binaries; teams compile fast native shared libraries (.so plugins) loaded by Python and PyTorch, or call out to NVIDIA CUDA and AMD ROCm drivers. Rattle's shared-library builder (rattle_join) hardcodes --unproved—stripping 100% of formal verification and memory safety, disabling inline assembly, and restricting a process to a single non-reloadable (-z nodelete) library. Calling CUDA via C FFI likewise bans all verified inline assembly (asm fn) and C callbacks, while Rattle's 6-command ioctl whitelist blocks talking to /dev/nvidia* or /dev/kfd directly.
Blocked Weight Loading and a 64 GiB Tensor Memory Crash
Modern LLM engines open 20 GB to 500 GB weight files (safetensors or GGUF) instantly via memory mapping (mmap), pin weights in RAM (mlock), or stream directly from NVMe SSDs (O_DIRECT). Rattle bans all three in verified code, forcing full-file copies into anonymous RAM while competing with the kernel page cache. Once weights or activations live across separate tensor buffers, Rattle's heap assigns conflicting Linux huge-page flags to zero-filled blocks (≥ 1.5 MiB) versus ~2 MiB uninitialized mappings. Linux refuses to merge adjacent mappings with mismatched flags, exhausting its ~65,530 VMA limit and crashing around ~64 GiB—even on a 256 GB server.
Multi-Socket, Multiprocess, and Zero-Copy Network Blocks
Scaling ML across big hardware requires pinning threads to specific CPU chiplets (sched_setaffinity), keeping weights on local memory controllers (mbind NUMA policies), spawning parallel data-loading workers (fork and shmget shared memory), and streaming tensors straight from network cards into GPU memory (Linux's MSG_SOCK_DEVMEM and MSG_ZEROCOPY). All of those Linux primitives are excluded or masked out in Rattle's syscall layer, while Ordering::Relaxed atomics are forced to pay full acquire/release barrier semantics and default HashMaps use a public fixed seed vulnerable to HashDoS.
Withheld Verification Oracles and Confidential-VM Exclusions
Anthropic asks external users to trust an AI-written proof kernel rewritten days before launch that "no person has read... line by line," while withholding the Lean soundness proof, translator patches, 9,900-line reference checker, and ~1,950 logged open faults. Simultaneously, Rattle's hardware claim explicitly excludes encrypted confidential VMs (AMD SEV, Intel TDX—used by labs to shield weights from cloud hosts) and any modern CPU reporting a CPUID leaf newer than Rattle's snapshot, while silently erasing #[forbid(unsafe_code)] in ported Rust files.
Part II: Vetted Code-Level Technical Audit
Exact file paths, line numbers, verbatim code excerpts, and failure mechanics from anthropics/rattle source files, AnTT specifications, Bazel rules, and threat-model disclosures.
Asymmetric Trust, Withheld Oracles, and Unproved Memory Corruption
Rattle's security pitch rests on lowering function contracts (requires / ensures) over MIR into proof obligations checked by AnTT, backed by a verified MIR-to-x86 backend. Auditing the actual Trusted Computing Base (TCB) across antt/docs/overview.md, antt/docs/kernel/proved.md, antt/docs/soundness-record.md, and rattle/docs/THREAT_MODEL_DETAILS.md exposes a sharp verification asymmetry between Anthropic and external users.
1. An AI-Written, Unread Kernel With Unpublished Proofs
According to antt/docs/overview.md:12–14, 88–90, AnTT's main Rust proof kernel (antt/kernels/judge, 17,238 LOC), proved rechecker kernel (antt/kernels/proved, 16,574 LOC), and elaborator (410,123 LOC) were rewritten by one family of AI models in December 2026, days before public release. No human has read the main kernel line by line (rattle/docs/THREAT_MODEL.md:21). Between December 11 and December 14, four closed proofs of false (⊥) were discovered on trunk in kernels/judge (rows J2–J5 in antt/docs/soundness-record.md), two of them 32-bit counter overflows reachable from ordinary source text at 16–51 GiB RAM.
To compensate, Anthropic cites a Lean soundness theorem over kernels/proved via Charon and Aeneas—but keeps the Lean proof, translation scripts, custom Charon/Aeneas patches, 9,900-line reference checker, rival compiled kernel, and internal bug trackers holding ~750 open faults plus ~1,200 post-rewrite faults unpublished (antt/docs/overview.md:62, 88; antt/docs/kernel/proved.md:4, 29, 32). Even on paper, the unpublished theorem covers looser rules (cumulative universes, no sealing, zero axioms—leaving classical lem and ac unproved), and antt/kernels/proved/src/census.rs—which verifies that checked items actually satisfy the theorem's premises—is explicitly unproved. Meanwhile, soundness-record.md leaves 8 false-statement (F) soundness classes open (E291, C116, C93, E280, E273, C104, C117, C125), and antt/crates/antt-export/src/lister.rs:4 warns in all-caps that exported proof files do not cryptographically bind a definition's name, interface digest, body digest, and checked-vs-axiom admission status together.
2. No Safe Fallback Without the AI Prover
Engineers cannot treat Rattle as "Rust now, add proofs later." The self-hosted build/rattle compiler binary itself has no theorem (rattle/bootstrap.sh:61 prints: "The compiler is build/rattle, and no theorem covers it"), links ~140 unverified Rust FFI calls via an opaque AnttMayPanic = Unit {0} trick (rattle/compiler/antt/specs/Panics.antt:7–12), and relies on an unverified frontend with ~40 audited bugs that silently miscompile source while still verifying the wrong MIR (THREAT_MODEL_DETAILS.md:285–349, 392). In Stage 0 (rattle/reference/stage0/README.md:33), functions exceeding 500 variables skip post-elaboration checks entirely. Passing --unproved or proved = False breaks memory safety even in safe code (THREAT_MODEL_DETAILS.md:38, 350–364: unchecked vec::at preconditions, 'static closures/futures holding borrowed associated types, and const blocks aliasing two Vec buffers)—locking developers into the AI-assisted proof loop.
Quantized Inference Kernels, Scalar SIMD Spills, and the VNNI Lockout
Low-bit quantization (Q4_0, Q4_K_M, Q8_0, INT8, FP8, BF16) is what makes local and cost-efficient LLM inference viable. Rattle's standard library, MIR semantics, and assembly verifier block fast quantized matrix math across both layers.
1. Scalar Stack-Spill Loops on Every SIMD Int↔Float Cast
In rattle/library/core/src/simd.rt:53–63, SimdElement implements only standard integers and f32/f64—omitting f16, bf16, and fp8 completely. When dequantizing integer weight lanes (i8, u8, i16, i32) into Simd<f32, N>, Rattle's MIR lacks any vector float-conversion intrinsic. Instead, rattle/library/core/src/simd/casts.rt:112–137 spills the vector to a stack array and converts one scalar element at a time:
// rattle/library/core/src/simd/casts.rt:112-137
// ---- With floats, a lane at a time, since MIR has no such operation on vectors
fn by_lane<T: Lanes<N> + CastLane<U>, U: Lanes<N>, const N: usize>(
    vector: Simd<T, N>, any: U,
) -> Simd<U, N> {
    let from = vector.to_array();
    let (mut to, mut i) = ([any; N], 0);
    while i < N {
        to[i] = from[i].cast_lane();
        i += 1;
    }
    Simd::from_array(to)
}
        The same lane-at-a-time degradation hits dynamic swizzles, integer SIMD division (skills/rattle/references/large.md:13), and 64-bit vector transcendentals like tanh and powf (core/src/simd/elementary.rt:13), while erf and erfc (needed for exact GELU activations) do not exist anywhere in core.
2. The Four-Way vpdpbusd (AVX-512 / VNNI) Catch-22
Anthropic explicitly defined vpdpbusd—the x86 AVX-VNNI instruction that multiplies and accumulates four unsigned/signed 8-bit integer pairs per lane into 32-bit accumulators for quantized neural networks—inside rattle/logic/assembly/src/WideNotation.antt:44–45 (backed by byte_products in logic/assembly/src/Wide.antt:28–31). Yet four separate rules make it unusable in production ML software:
- Hardcoded off in compiler codegen: rattle/compiler/backend/codegen/src/program.rt:47–51 proves result.uses_avx512 ≡ false for the compiler's runtime configuration, restricting normal Rattle and Simd<T, N> codegen to 256-bit AVX2; only manual asm fn routines can emit 512-bit or VNNI encodings.
- Hard-rejected by the CLI when linking C, Rust, or GPU libraries: In rattle/compiler/cli/src/arguments.rt:441–446, check_processor enforces matches!(self.step, Step::Theorem | Step::Verdict) && self.image.is_none(), aborting with error: only `theorem`, and `verdict` with no `--image`, take this `--processor`.
- Deactivated during --unproved builds: Any build without full proofs (including incremental dev builds and shared libraries) silently ignores the asm fn machine code and executes its slow Rattle reference body instead (rattle/logic/assembly/README.md:23).
- 30,000-instruction AnTT stack crash & untested silicon: Proving an unrolled GEMM kernel library hits a hard ceiling at ~30,000 instructions where AnTT overflows its stack (logic/assembly/README.md:69), and x86-model/x86/docs/CLAIM.md:86 discloses that Anthropic ran zero hardware validation tests on AVX-VNNI-INT8, AVX-VNNI-INT16, AVX-NE-CONVERT, AVX-IFMA, or newer AMX matrix instructions.
Subnormal Float Traps, Python/GPU Lockouts, and Binary Exposure
1. Mandatory MXCSR Subnormals vs. ML Runtimes
In x86 floating-point execution, underflowing activations, L2-regularized weights, and softmax exponentials produce IEEE-754 subnormals (x < 2−126 in binary32), costing tens to hundreds of cycles per instruction via microcode assists unless MXCSR enables Flush-To-Zero (FTZ) and Denormals-Are-Zero (DAZ). Rattle's formal x86 semantics hardcode the exact opposite requirement in rattle/compiler/backend/refinement/model/floats/src/Formats.antt:55–61 and execution/src/User.antt:77:
// rattle/compiler/backend/refinement/model/floats/src/Formats.antt:55-61
abbrev pub default_controls : Mxcsr → Mxcsr
default_controls mxcsr = record mxcsr {
  mode = RoundMode.nearest;
  denormalsAreZero = false;
  flushToZero = false;
  masked = Table.const true;
}
        Not only is there no Rattle API or asm fn instruction to set FTZ/DAZ, but rattle/compiler/backend/abi/ffi/README.md:170 warns that foreign C code is assumed without runtime checks to preserve "round to nearest, with subnormals and no traps." Linking PyTorch, MKL, OpenBLAS, or ONNX Runtime—all of which flip FTZ/DAZ on worker threads—silently breaks Rattle's floating-point soundness assumptions. Plain Rattle also turns every scalar float +, -, *, and / into a non-NaN proof obligation while AnTT's default_tactic lacks any float solver (skills/rattle/SKILL.md:148), and wrapping floats in MaybeNan<f32> demotes slice equality in core/src/cmp/scalars.rt:270–271 from SIMD eq_by_blocks to scalar in_turn.
2. Impossible Verified Python/PyTorch .so Extensions and GPU FFI
Real-world ML frameworks orchestrate training and serving from Python/C++ while loading compiled kernels as shared objects (.so) and dispatching work to GPUs. Rattle severs every link in that chain:
- rattle_join strips all verification: In rattle/bazel/rules.bzl:515–517, building a library exported to C or Python (rattle_join) delegates unconditionally to _hosted_binary (rattle link --unproved), explicitly stating: "No verdict covers the result." You lose memory safety, lose all functional contracts, and lose every asm fn kernel. Moreover, an image can hold only one Rattle library, requires -z nodelete (blocking hot-reload), and maintains an isolated heap where cross-library freeing is unguarded (abi/ffi/README.md:127–139).
- FFI verdicts forbid asm fn and callbacks: Even when Rattle owns main and calls CUDA or BLAS via rattle verdict --image, abi/ffi/README.md:172 enforces: "[A verdict with axioms] refuses an extern "C" fn, any use of a pointer to one, and an asm fn." You cannot pass a callback to cudaLaunchHostFunc or pair C/GPU calls with verified CPU assembly, and foreign axiom reports print raw source text (cli/rattle/src/axioms.rt:78–85) where type aliases or pattern wildcards (Some LIMIT) can hide false assumptions (THREAT_MODEL_DETAILS.md:73–74, 114).
- 6-command ioctl ceiling & unstrippable, unhardened ELFs: Direct driver calls to /dev/nvidia*, /dev/kfd, or /dev/dri/renderD* are impossible because rattle/logic/linux/signatures/src/Commands.antt:49–54 whitelists only 6 terminal/file ioctl numbers. Meanwhile, backend/link/src/elf.rt unconditionally emits full .symtab/.strtab symbol names with no CLI strip flag (running strip corrupts joined binaries per abi/ffi/README.md:85), omits RELRO protection leaving pointer-bearing constants permanently writable (link/src/section.rt:46), disables all crash backtraces (library/std/README.md:98), and rejects any artifact whose compiler SOURCE_HASH differs by one byte (cli/src/header.rt:47–51).
Checkpoint I/O Blocks, the 64 GiB Tensor VMA Crash, and Distributed Walls
1. Zero-Copy Weight Loading Is Banned; Tensor Allocation Fragments Linux VMAs
Serving or fine-tuning multi-gigabyte models requires zero-copy file mapping (mmap on .safetensors or .gguf), pinning hot layers in physical RAM (mlock), prefetching shards (madvise), or streaming checkpoints via O_DIRECT. In rattle/logic/linux/calls/src/Calls.antt:534–539, mmap, munmap, mprotect, mremap, madvise, and mlock are all confined to left_out (unavailable to user programs), while SystemCalls.antt:68 rejects O_DIRECT (0x4000) on every open/openat call, and std exposes no memory-mapped file abstraction.
When an ML workload instead allocates large tensors on Rattle's heap (rattle/library/heap/src/alloc.rt), it hits a Linux Virtual Memory Area (VMA) fragmentation limit documented in alloc.rt:139–145, 250–255 and rattle/library/heap/README.md:28:
// rattle/library/heap/src/alloc.rt:139-145, 250-255
fn allocate_zeroed(&self, size: usize, align: usize) -> *mut u8 {
    if gets_new_zeros(size) {
        return self.map(size, align, declining(size));
    }
    ...
}
/// The host can't merge mappings that differ in this, and limits their number.
fn declining(size: usize) -> usize {
    if size < LEAST_DECLINING { 0 } else { DECLINING }
}
        Any allocation above 258,048 bytes (MAX_BLOCK) maps pages directly (rattle/compiler/backend/runtime/src/pages.rt:48–95). Uninitialized blocks filling a 2 MiB segment to within 64 KiB (plus subsequent heap segments) request Transparent Huge Pages (MADV_HUGEPAGE); larger uninitialized buffers round to 512 KiB multiples under host defaults; zero-initialized allocations of 1.5 MiB or more append 4,096 bytes (DECLINING) to trigger MADV_NOHUGEPAGE. Reading 64 GiB into one uninitialized Vec<u8> via std::fs::read uses a single VMA across ~33 Linux read calls (capped at 0x7ffff000 bytes each), but faults 64 GiB of un-evictable dirty anonymous RAM while competing with the page cache—exceeding usable RAM on a 64 GB host without swap, unlike read-only mmap. Pre-zeroing that buffer with Vec::zeroed disables huge pages across all 64 GiB (~16.8 million 4 KiB page faults). Once an engine allocates separate per-layer tensors, KV caches, or gradients, mismatched THP flags block kernel VMA coalescing and exhaust Linux's ~65,530-mapping ceiling near ~64 GiB of address space regardless of physical RAM.
NUMA & Multiprocess Blocks
Calls.antt:538–574 excludes mbind, set_mempolicy, get_mempolicy, and sched_setaffinity—preventing thread pinning and socket-local weight placement on dual-socket Xeon/EPYC or multi-CCD Ryzen servers. Excluding fork, execve, shmget, shmat, and process_vm_readv simultaneously blocks multiprocess DataLoader workers and shared-memory IPC tensor rings.
Explicit Exclusion of MSG_SOCK_DEVMEM
In SystemCalls.antt:73–78, may_send subtracts Abi.MSG_ZEROCOPY and may_receive explicitly subtracts Abi.MSG_SOCK_DEVMEM—disabling Linux's device-memory TCP transport built specifically to stream distributed-training tensors directly into GPU/NIC DMA-BUF memory without CPU copies.
Inflated Atomics & Public HashDoS Seed
core/src/sync/atomic.rt:12 forces every non-SeqCst atomic—including Ordering::Relaxed—to acquire/release semantics. Meanwhile, because RandomState::new() requires #[unconfined] IO, HashMap::new() defaults (even in .rs files) to FoldState with fixed public seed 0x243f_6a88_85a3_08d3 (core/src/hash/fold.rt:14), exposing inference APIs to trivial HashDoS.
Broken Tensor Type Algebra, Rust Porting Traps, and Enclave Exclusions
Attempts to build pure-Rattle ML frameworks (analogous to Rust's burn, candle, or dfdx) or port existing Rust ML crates via #![dialect(Rust)] hit four final structural barriers:
- No compile-time tensor shape arithmetic: rattle/tests/dialect/README.md:239 refuses any constant computed from a generic parameter ("So const MASK: usize = N - 1, const ZERO: Self in a generic impl and const { MaybeUninit::<T>::uninit() } have to be functions"), breaking compile-time tensor dimension and stride algebra.
- Swift-style specialization cliffs & runtime aborts: Unlike Rust's full monomorphization, Rattle compiles generics once using runtime layout tables (capped at --table-space 256 MiB) and specializes up to a --fuel budget. Deep static autodiff or expression trees suffer a severe speed cliff past nesting depth 120 or two turns of polymorphic recursion (quick-specialize/README.md:35), and abort silently via SIGTRAP at --max-type-depth 128—while 5 MB stack arrays and ~100-frame -O3 recursion overflow stacks (THREAT_MODEL_DETAILS.md:23, 27, where immediate OOM or stack overflow vacuously satisfies any contract, even #[total]). Large static BPE/tiktoken tables likewise collide with --max-constant-steps (10M) and AnTT's un-raisable 50,000,000-step declaration ceiling inside Rattle crates (skills/antt/SKILL.md:37, 235).
- Silent security regressions in ported .rs crates: Porting existing Rust code via .rs files silently erases #[forbid(unsafe_code)] and all lints (dialect/README.md:29), applies 2024 temporary drop rules to 2015–2021 code so mutex lock guards silently unlock early unless --edition is manually set (dialect/README.md:33), permits invisible Unicode characters inside .rs comments/literals that can carry indirect prompt injections to proof-writing AI agents (dialect/README.md:15), and leaves un-leveled Mutexes and Arc drops unproved against deadlocks and memory leaks (library/std/README.md:57–64).
- Confidential VMs (SEV/TDX) and modern AI CPUs void the hardware theorem: rattle/docs/THREAT_MODEL_DETAILS.md:240 and x86-model/x86/docs/CLAIM.md:83 explicitly exclude any VM with its own encryption key (AMD SEV, Intel TDX) and any processor reporting a CPUID bit newer than Rattle's frozen hardware model, with zero startup CPUID verification.
References & Audited Primary Sources
- Anthropic — anthropics/rattle Root Repository & Overview (initial release commit 3237c149, December 17, 2026; audited December 20, 2026 across 59,147 files in rattle/, antt/, x86-model/, and skills/).
- Rattle Threat Model Summary (rattle/docs/THREAT_MODEL.md) and Detailed Threat Model (rattle/docs/THREAT_MODEL_DETAILS.md) — trusted frontend disclosures, vacuous stack/heap abort semantics, rattle_join unproved rules, and SEV/TDX exclusions.
- AnTT Proof Assistant Documentation (antt/README.md, antt/docs/overview.md, antt/docs/kernel/proved.md, antt/docs/soundness-record.md) — agent-oriented design rationale, unpublished Lean soundness proof and ~1,950 withheld fault records, and open F-class soundness bugs.
- Rattle SIMD, Float, Allocator, & FFI Subsystems — rattle/library/core/src/simd/casts.rt, rattle/compiler/backend/codegen/src/program.rt, rattle/compiler/cli/src/arguments.rt, rattle/compiler/backend/refinement/model/floats/src/Formats.antt, rattle/library/heap/src/alloc.rt, rattle/compiler/backend/runtime/src/pages.rt, rattle/bazel/rules.bzl, and rattle/compiler/backend/abi/ffi/README.md.
- Rattle Linux Syscall & x86 Hardware Models — rattle/logic/linux/calls/src/Calls.antt, rattle/logic/linux/calls/src/SystemCalls.antt, rattle/logic/linux/signatures/src/Commands.antt, rattle/logic/assembly/src/WideNotation.antt, and x86-model/x86/docs/CLAIM.md.
- Sam McCandlish, Anthropic — Expanding our safeguards on AI research (December 18, 2026) and Anthropic Responsible Scaling Policy / Risk Reports (August–December 2026) — default next-Opus blocks on LLM pretraining data, tokenizers, architectures, optimizers, and scaling; Fable 5.2+ weight-level capability limits; internal research model exemptions.
