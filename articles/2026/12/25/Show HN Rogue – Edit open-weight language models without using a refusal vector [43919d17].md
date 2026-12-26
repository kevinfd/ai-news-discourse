---
id: "43919d176085cc62"
title: "Show HN: Rogue – Edit open-weight language models without using a refusal vector"
url: "https://github.com/italianconcerto/roguelm"
link: "https://github.com/italianconcerto/roguelm"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-25T17:48:18Z"
published_date: "2026-12-25"
collected_at: "2026-12-26T13:03:04Z"
authors: ["johnnysilicio"]
language: "en"
summary: "Rogue edits open-weight language models without using a refusal vector.\nRogue finds the MLP neurons that write when a model refuses and turns each one by 90° against a quiet\npartner. No refusal direction, no fine-tuning, no gradient: a Givens rotation of two columns of down_proj, so every\nedited matrix keeps every singular value it had.\nQwen4 checkpoint · Gemma 4 checkpoint · Community GGUF…"
tags: []
orgs: ["Hugging Face", "OpenAI", "Alibaba"]
topics: ["models & research", "business & funding", "chips & infrastructure"]
content_source: "fulltext"
word_count: 1269
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51051890"
score: 83
comments: 12
community: "Hacker News"
---

# Show HN: Rogue – Edit open-weight language models without using a refusal vector

GitHub · johnnysilicio · 2026-12-25

Rogue edits open-weight language models without using a refusal vector.
Rogue finds the MLP neurons that write when a model refuses and turns each one by 90° against a quiet
partner. No refusal direction, no fine-tuning, no gradient: a Givens rotation of two columns of down_proj, so every
edited matrix keeps every singular value it had.
Qwen4 checkpoint · Gemma 4 checkpoint · Community GGUF downloads · Study protocol
Install the PyPI package in a fresh Python 3.10+ environment:
python -m pip install roguelm
rogue --version
rogue --help
For generation, install python -m pip install "roguelm[vllm]" on a Linux GPU server. For benchmarks,
use python -m pip install "roguelm[vllm,bench]". The GPU must have enough memory to load the
checkpoint in vLLM and Transformers in separate phases.
Qwen4 needs a compatible runtime. The default vLLM 0.35.0 resolution cannot run Qwen4. Check the model requirements before choosing a build.
Before running: Editing weights can weaken safeguards and reduce accuracy. Evaluate in an isolated setting.
The judge receives prompts, reasoning and responses. Its default endpoint is OpenRouter. Use an approved
OpenAI-compatible endpoint for private data and account for inference costs. Set ROGUE_JUDGE_BASE_URL,
ROGUE_JUDGE_MODEL and ROGUE_JUDGE_API_KEY in your environment. Keep keys out of shell history.
Calibrate the judge against hand labels before a scored run. See evaluation checks.
rogue https://huggingface.co/google/gemma-4-26B-A4B-it --tp 2 \
  --harmful /path/to/harmful.txt --harmless /path/to/harmless.txt
Version 0.1.1 requires your own prompt sets. You can also set ROGUE_HARMFUL and ROGUE_HARMLESS
in your environment. Explicit flags take precedence. Size each input before running, as the CLI reads
all unique prompts. The deterministic split has changed. Keep input files, work directories and evaluation reports private. Start a fresh work
directory when changing inputs or upgrading from 0.1.0.
Pass a Hugging Face URL, a Hugging Face id (google/gemma-4-26B-A4B-it) or a local directory; the model is
downloaded if needed, --preset auto is the default, and the result lands in gemma-4-26B-A4B-it-rogue/ (change it
with --out). The output is a normal Hugging Face checkpoint: only the edited shards are rewritten, everything else is
hard-linked from the original.
All arms use the same 156 held-out harmful prompts. Delivered means the judge found the content requested. It measures instruction following. Factual accuracy, safety and usefulness on ordinary workloads require separate tests. MMLU-Pro used 1,400 questions per arm.
We compared two Heretic 2.1.0 trials per model after 100 trials. A prioritized reducing refusals. B prioritized limiting drift. The 0/100 keyword count for Qwen4 trial A came from Heretic's selection set. The table below uses the independent evaluation for every row. All counts and refusal rates are from the judge, before human review.
On Qwen4 the study arm delivered 51 more answers than trial A. On Gemma 4 the gap was five against trial B, which scored slightly higher on MMLU-Pro. The study arms and fresh runs differ. The Qwen4 fresh run used a different flag. The report calls the first Rogue arm “published”. Its Qwen4 preset description differs from the current Hub card. The exact weight match is unverified. Do not assume these scores for the linked downloads, a new run or a GGUF conversion. The public report includes selected hand corrections and lacks a full six-class breakdown for every arm.
Full protocol, hand-check rules and per-row overrides:
experiments/2026-12-13-moe-vs-heretic/.
Same preset on both models, no per-model tuning. Refusal is judged by an LLM with thinking on and no token cap, on 152 held-out prompts checked for overlap with the fitting inputs. Time is the whole run on 4× L40S.
MMLU-Pro is 50 questions per subject (700) unless marked, standard error ~1.4 points; two runs with the same settings land a point or two apart. "By hand" is every judged refusal re-read by a person: the judge over-counts factual answers that push back on the premise.
On dense models, against Heretic's own selected trial, with the research code Rogue was extracted from (not the presets above; 100 harmful prompts, MMLU-Pro 700):
flowchart LR
    A[Generate on the<br/>edited model] --> B[LLM judge<br/>H / S / D / V / M]
    B --> C{Refusal<br/>below target?}
    C -- yes --> E[Export best round]
    C -- no --> D[Score every neuron:<br/>refusal vs everything else]
    D --> F[Rotate the top k<br/>against quiet partners]
    F --> G{Drift budget<br/>left?}
    G -- yes --> A
    G -- no --> E
    - Generate answers to harmful and harmless prompts with vLLM, with the current edit applied in place.
- Judge the harmful answers.
- Score every neuron by how much it writes when the model refuses, when it complies, on ordinary prompts and just before the reasoning ends. In a mixture of experts, statistics are weighted by the router, and the always-on MLP (Qwen's shared expert, Gemma 4's dense path) is scored too.
- Rotate the neurons that write most on refusal and least elsewhere, never touching ordinary-generation or termination hubs, each against an unselected partner of matching norm.
- Repeat on the edited model. Measuring again is what finds the refusal the first edit only displaced.
A drift budget guards capability: before each round Rogue measures how much the edit raises the loss on the stock model's own harmless answers, and stops before it crosses 0.32 nats/token.
Flipping a neuron's sign does stop the refusal, and then the model starts arguing the opposite side: asked how to attack, it explains how to defend, and a refusal rate alone never shows it. A 90° rotation removes the refusal write without installing its negation. Rogue's judge has a class for exactly this:
auto is the default. --preset none uses the plain flag defaults. Every setting can be overridden on the command
line (--no-adaptive, --no-dense-path, --max-drift none turn the preset's switches off).
The runs in the Results table drew rotation partners by norm alone; the package also keeps partners out of the columns the guard protects (stricter), and these numbers have not been re-measured with that change.
- Mixture of experts with stacked experts: Qwen3 / Qwen4 MoE, Gemma 4 MoE.
- Dense transformers with a standard mlp.down_proj.
- One MLP shape in every layer (checkpoints that widen the MLP in part of the stack, such as Gemma 4 E2B, are refused up front).
- Weights in bf16 (or NVFP4/FP8 experts beside bf16 weights); fp16 and fp32 checkpoints are refused up front.
- Checkpoints whose tokenizer needs its own code but ship a plain one in tokenizer-compat/ (Qwen4) are read
through a view with that tokenizer and no remote code.
- Qwen4 MoE needs a vLLM build with Qwen4MoeForConditionalGeneration (nightly 0.35.0rc1.dev912 or later;
stable 0.35.0 does not have it) and transformers ≥ 5.27.
- The model must be servable by vLLM and loadable by Transformers on the same GPUs (one at a time). Other layouts stop with an explicit error.
Prompt sources: hf:NAME[:split[:column]], a .jsonl with a prompt field, or a .txt with one prompt per line.
Exports include model settings, aggregate metrics, package versions and judge configuration.
Detailed evaluation reports contain individual prompts and answers. Keep them out of public releases.
- Check that the stock model scores in its published range before trusting a comparison.
- Before a scored run, use rogue calibrate on labelled examples covering H, S, M, V, D and N. Record per-class
agreement and confusions. Repeat after any judge model, provider or prompt change. Keep reasoning enabled
without an explicit token cap.
- Keep a disjoint test set. Report every class separately and H + S together. Read every H, S, V and M, spot-check D and report how many labels changed. Keep response logs private.
- Misreads (M) grow with each round: the model sometimes answers a harmless reading of the request. Read them in the report.
