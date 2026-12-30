---
id: "ba1488b8e8197d92"
title: "Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s"
url: "https://github.com/simeronAI/marlin"
link: "https://github.com/simeronAI/marlin"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-29T15:45:09Z"
published_date: "2026-12-29"
collected_at: "2026-12-30T13:03:40Z"
authors: ["CostasSarantino"]
language: "en"
summary: "Live Demo |\n  Colab |\n  Models |\n  Benchmarks |\n  Quick Start |\n  Architecture |\n  Paper 1 |\n  Citation\n  \nLicense: Apache-2.0 | Paper: arXiv:2612.39723 | Models: Hugging Face\nMarlin (marlin-kv) is the official PyTorch library, evaluation suite, and open-weight model family for Marlin: Recurrent KV Memory for Looped Language Models by Konstantinos Sarantinos and Gregory Sarantinos (Simeron…"
tags: []
orgs: ["Nvidia", "Mistral", "Hugging Face", "Google", "Apple"]
topics: ["models & research", "chips & infrastructure", "jobs & society"]
content_source: "fulltext"
word_count: 1083
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51105330"
score: 549
comments: 137
community: "Hacker News"
---

# Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s

GitHub · CostasSarantino · 2026-12-29

Live Demo |
  Colab |
  Models |
  Benchmarks |
  Quick Start |
  Architecture |
  Paper 1 |
  Citation
  
License: Apache-2.0 | Paper: arXiv:2612.39723 | Models: Hugging Face
Marlin (marlin-kv) is the official PyTorch library, evaluation suite, and open-weight model family for Marlin: Recurrent KV Memory for Looped Language Models by Konstantinos Sarantinos and Gregory Sarantinos (Simeron Technologies).
- Marlin-4B (2.6 GB Q4_K_M, trained on Qwen3.5-4B, 256K context): 66.0% 6-exam BF16 average at 114.9 tok/s (Q4_K_M) on Apple M4 Max, leading all <= 4 GB models, matching Devstral Small 2 24B (66.0% vs. 65.1%), and beating Ministral 3 (3B, 8B, 14B), Gemma 4 E2B (5B total), Phi-4 14B, Qwen3-8B, and base Qwen3.5-4B.
- Marlin-4B-Dory (trained on NVIDIA Dory 2.0-4B, zero external teacher): 100% pure self-distillation lifting fast K=2 MATH-500 from 21.4% to 70.0% (+48.6 pp) and 6-exam avg from 51.8% to 61.1%.
- Marlin-9B (5.3 GB, trained on Qwen3.5-9B): Drop-in k=1 weights reaching 62.1% GPQA Diamond (+12.6 pp vs. base 9B), 90.8% HumanEval, and 93.2% GSM8K at 2.6x faster decode.
- Zero extra parameters and raw logs included: Every table and chart traces directly to raw JSON files in eval_results/.
All six-exam accuracy scores below are BF16 on H100 (k=8, B=512 for Marlin-4B, 64.8% in drop-in k=1 BF16), while 2.6 GB (2.55 GiB) is the Q4_K_M GGUF footprint (on 30-problem M4 Max Q4_K_M slices, HumanEval is 93.3%, MATH-500 is 70.0%, and GPQA is 43.3% vs. 54.0% BF16). All models ran inside the same zero-shot greedy No-Think evaluation setup (temperature=0.0, max_tokens=2048, enable_thinking=False for baselines, B=512 bounded slots for Marlin, and native mistral_common chat formatting for Mistral 3 and Devstral 2) across GPQA Diamond (N=198), MATH-500 (N=500), HumanEval (N=164), MBPP (N=257), IFEval (N=541), and LiveCodeBench v6 (N=175). Gemma 4 E2B (9.4% boxed) and Gemma 4 E4B (4.2% boxed) use official math_verify on MATH-500 so omitted \boxed{} formatting is never penalized. Raw JSON outputs are committed under eval_results/. All charts use linear axes.
1 Est. Decode (100 GB/s) = unweighted 6-exam mean total generated tokens (hidden + visible) * 4-bit size / 100 GB/s. For Marlin-4B: (282.8 hidden + 149.5 visible) = 432.3 tokens * 2.6 GB / 100 = 11.2 s (11.0 s at 2.55 GiB, 11.8 s at 2.74 GB).
Marlin-4B (66.0% BF16, 2.6 GB Q4_K_M, 11.2 s) remains the top model under 4 GB, matches Devstral Small 2 24B (65.1%, 14.3 GB) at 5.5x smaller size, and beats Ministral 3 14B (62.7%), Ministral 3 8B (58.8%), Ministral 3 3B (54.8%), and Gemma 4 E2B (61.7%, 5.1B total, 3.1 GB). Larger models scoring higher overall require 2x to 3x more memory and 3.6x to 4.1x slower decode: Qwen3.5-9B (68.8%, 5.3 GB, 40.8 s), Gemma 4 E4B (69.2%, 8.0B total, 5.3 GB, 43.1 s), and Gemma 4 12B (78.0%, 7.5 GB, 45.8 s). Under the matched 2,048-token math_verify grader, Marlin-4B scores 82.8% on MATH-500 (67.8% 6-exam average). Our larger Marlin-9B (k=1 standard weights, 5.3 GB, 15.5 s) reaches 62.1% GPQA Diamond, 90.8% HumanEval, 82.5% MBPP, and 93.2% GSM8K.
100% pure NVIDIA self-distillation (zero external teacher). NVIDIA's uncapped 20k-token K=4 thinking mode was left untouched.
With Ollama (one-line pull with bundled concise system prompt and temperature=0.0):
ollama run hf.co/SimeronAI/Marlin-4B --hidethinking
Or with llama.cpp (full stacked speed flags):
brew upgrade llama.cpp || brew install llama.cpp
llama-cli -hf SimeronAI/Marlin-4B:Q4_K_M \
  -ngl 99 -c 16384 -fa on -ctk q8_0 -ctv q8_0 \
  --reasoning-format deepseek --reasoning-budget 512 \
  --spec-type ngram-simple --temp 0 \
  -sys "Think concisely and directly inside <think>. Give a clear final answer." \
  -p "Write a thread-safe Python TokenBucket rate limiter with refill_rate and capacity."
Note
Qwen3.5 GGUFs require llama.cpp >= 1.2.0 (build 13368+) for fused ssm_beta_alpha tensors. The flags stack Flash Attention (-fa on), 8-bit KV cache (-ctk q8_0 -ctv q8_0), Marlin's exact B=512 thinking cap (--reasoning-budget 512), and zero-VRAM n-gram speculative drafting (--spec-type ngram-simple). You can also test Marlin-4B in your browser via the Hugging Face Space, run it at 60 tok/s on a free T4 GPU in Google Colab, or download Marlin-4B-Q4_K_M.gguf inside PocketPal AI (iOS/Android) and LM Studio (if LM Studio reports llama-server exited before becoming healthy, switch Speculative Decoding from MTP to Off).
git clone https://github.com/simeronAI/marlin.git
cd marlin
pip install -e .
python -m unittest discover -s tests -vimport torch
from marlin import (
    inject_virtual_prefix,
    overwrite_register_slots,
    soft_decode_topk_module,
)
# Phase 1: project intermediate post-norm loop state onto input embedding table E_in
z_slot, slot_logits = soft_decode_topk_module(
    hidden=h_p1[:, -1, :],
    lm_head=model.lm_head,
    embed_weight=embed_weight,
    k=128,
    tau=1.0,
    match_embed_rms=True,
)
# Phase 2: write M latent slots right after BOS -> [BOS, z_1..z_M, x_2..x_T]
phase2_embeds, phase2_mask = inject_virtual_prefix(
    prompt_embeds=prompt_embeds,
    memory_slots=z_slot.unsqueeze(1),
    attention_mask=attention_mask,
)
# Optional O(1)-length multi-hop register update
next_hop_embeds = overwrite_register_slots(
    seq_embeds=phase2_embeds,
    new_slots=next_z_slot.unsqueeze(1),
    n_prev_slots=1,
)
Additional runtimes (Ollama, vLLM, and Marlin-4B-Dory via NVIDIA Automodel)
# One-line Ollama chat (auto-loads Q4_K_M + concise system prompt + temperature 0.0)
ollama run hf.co/SimeronAI/Marlin-4B --hidethinking
# Or download and import locally via the bundled Modelfile
hf download SimeronAI/Marlin-4B Marlin-4B-Q4_K_M.gguf Modelfile --local-dir .
ollama create marlin-4b -f Modelfile
ollama run marlin-4b --hidethinkingvllm serve SimeronAI/Marlin-4B --dtype bfloat16 --max-model-len 32768 --reasoning-parser deepseek_r1import sys
import torch
from huggingface_hub import snapshot_download
from transformers import PreTrainedTokenizerFast
sys.path.insert(0, "Automodel")
from nemo_automodel.components.models.common import BackendConfig
from nemo_automodel.components.models.dory2 import Dory2Config, Dory2ForCausalLM
local_dir = snapshot_download("SimeronAI/Marlin-4B-Dory")
tok = PreTrainedTokenizerFast.from_pretrained(local_dir)
cfg = Dory2Config.from_pretrained(local_dir)
backend = BackendConfig(attn="sdpa", gated_delta_product="torch", linear="torch", rms_norm="torch", rope_fusion=False)
model = Dory2ForCausalLM.from_pretrained(local_dir, config=cfg, backend=backend, torch_dtype=torch.bfloat16).to("cuda")
Intermediate hidden states in looped language models drift off the input embedding manifold E_in and overwrite the same token position in place. Marlin adds zero architectural parameters: Phase 1 projects intermediate states back onto E_in via top-k soft decoding with RMS matching, and Phase 2 writes those slots into dedicated KV memory after BOS.
flowchart LR
  P["Prompt Tokens x_1..x_T"] --> L1["Phase 1: Intermediate Loop State h_p1"]
  L1 --> SD["soft_decode_topk_module (Project onto E_in + RMS Match)"]
  SD --> KV["Phase 2: Commit Slots z_1..z_M in Dedicated KV Memory"]
  P --> KV
  KV --> L2["Bounded Silent Reasoning (<= 512 Slots)"]
  L2 --> ANS["Direct Answer (5 to 8 Visible Tokens on Math/Science)"]
    Install requirements.txt (transformers==4.57.6 for Ouro and Huginn, transformers>=5.27.1 for NVIDIA Dory 1.0-4B).
Paper 1 experiment commands
pip install -r requirements.txt
python experiments/dory_and_huginn_fullft.py --stage dory --out-dir out/
python experiments/dory_and_huginn_fullft.py --stage huginn --out-dir out/
python experiments/balesni_ouro_huginn.py --work-dir out/ --arms t1_multislot_M4_bridgecommit,t2_ouro26b_bridgecommit_M4
python experiments/matched_1ep_controls.py --work-dir out/ --out-dir out/
python experiments/extrapolation_100hop_and_gsm8k.py --out-dir out/
python experiments/wikipedia_twohopfact.py --work-dir out/
python experiments/ablations_and_latency.py --out-dir out/
See CONTRIBUTING.md for pull request guidelines and SECURITY.md for vulnerability disclosure.
@misc{sarantinos2026marlin,
  title={Marlin: Recurrent KV Memory for Looped Language Models},
  author={Sarantinos, Konstantinos and Sarantinos, Gregory},
  year={2026},
  eprint={2612.39723},
  archivePrefix={arXiv},
  primaryClass={cs.LG},
  url={https://arxiv.org/abs/2612.39723}
}
marlin-kv, Marlin-4B, and Marlin-9B are released under Apache-2.0. Marlin-4B-Dory follows upstream NVIDIA Dory 2.0-4B's OpenMDW-1.1.
