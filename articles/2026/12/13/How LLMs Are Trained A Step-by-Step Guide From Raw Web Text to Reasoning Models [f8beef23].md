---
id: "f8beef238b0330ec"
title: "How LLMs Are Trained: A Step-by-Step Guide From Raw Web Text to Reasoning Models"
url: "https://marktechpost.com/2026/12/13/how-llms-are-trained"
link: "https://marktechpost.com/2026/12/13/how-llms-are-trained"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-13T11:27:32Z"
published_date: "2026-12-13"
collected_at: "2026-12-13T13:04:28Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Every modern LLM is built in 2 phases: pretraining on trillions of tokens, then post-training to make it useful. Meta’s Llama 3 405B consumed 15.6T text tokens and 3.8×10²⁵ FLOPs on up to 16,384 H100 GPUs. That base model was still not a chatbot. Supervised fine-tuning, preference optimization and, more recently, reinforcement learning turned it into one. This guide walks through each stage in…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Comparison", "Editors Pick", "Harness", "Language Model", "Large Language Model", "Machine Learning", "New Releases"]
orgs: ["Meta", "OpenAI", "Hugging Face", "Google"]
topics: ["models & research", "chips & infrastructure", "products & launches"]
content_source: "summary"
word_count: 2470
paywalled: false
image: "https://www.marktechpost.com/wp-content/uploads/2026/12/image-d2067490.png"
discussion_url: null
score: null
comments: null
community: null
---

# How LLMs Are Trained: A Step-by-Step Guide From Raw Web Text to Reasoning Models

MarkTechPost · Asif Razzaq · 2026-12-13

Every modern LLM is built in 2 phases: pretraining on trillions of tokens, then post-training to make it useful. Meta’s Llama 3 405B consumed 15.6T text tokens and 3.8×10²⁵ FLOPs on up to 16,384 H100 GPUs. That base model was still not a chatbot. Supervised fine-tuning, preference optimization and, more recently, reinforcement learning turned it into one. This guide walks through each stage in order. 

 Key Takeaways 

 Pretraining is next-token prediction over 10T+ cleaned web, code and math tokens. 

 Compute scales as roughly 6 × parameters × tokens; Chinchilla showed both should grow together. 

 Training at frontier scale is a systems problem: 4D parallelism, BF16 and constant failure recovery. 

 SFT teaches format; RLHF or DPO teaches preference; verifiable-reward RL (GRPO) teaches reasoning. 

 Data quality beats data quantity at every stage, from FineWeb-Edu filtering to curated SFT sets. 

 The Training Pipeline at a Glance 

 An LLM moves through 7 stages before release. The first 5 build a base model. The last 2 turn it into an assistant. 

 Data: crawl, extract, filter and deduplicate text, code and math. 

 Tokenization: convert text into integer IDs from a fixed vocabulary. 

 Architecture: pick a decoder-only Transformer and its size. 

 Pretraining: predict the next token, trillions of times, across thousands of GPUs. 

 Mid-training: extend context length and anneal on high-quality data. 

 Supervised fine-tuning (SFT): imitate curated prompt-response pairs. 

 Preference and RL training: RLHF, DPO or GRPO shape behavior and reasoning. 

 The InstructGPT paper made this split concrete. Its 1.3B post-trained model was preferred over the 175B GPT-3 base model. Post-training changed behavior more than 100× extra parameters did. 

 1. Data: Turning the Web Into a Training Corpus 

 Pretraining data is mostly filtered web text, plus code, math and multilingual sources. Raw crawls are noisy, duplicated and full of boilerplate. Most engineering effort goes into removing text, not adding it. 

 Hugging Face’s FineWeb documents a public version of this pipeline. It built a 15T-token dataset from 96 Common Crawl snapshots. The steps run in a fixed order: 

 Extract: pull main text from raw HTML, dropping menus and ads. 

 Filter: apply language ID, URL blocklists and heuristic quality rules. 

 Deduplicate: remove near-duplicate documents, which waste compute and encourage memorization. 

 Classify for quality: score pages with a model and keep the best. 

 The last step matters more than expected. FineWeb-Edu keeps 1.3T tokens of educational text, scored by an LLM-based classifier. Models pretrained on it improved sharply on knowledge and reasoning benchmarks like MMLU and ARC. The processing code ships as datatrove , and the data is on Hugging Face . 

 Frontier labs also tune the mix . Llama 3’s final pretraining mix was roughly 50% general knowledge, 25% math and reasoning, 17% code and 8% multilingual tokens ( Llama 3 paper ). 

 2. Tokenization: From Characters to Integer IDs 

 A neural network cannot read text directly. A tokenizer splits text into subword pieces and maps each to an integer ID. 

 Most LLMs use byte pair encoding (BPE) . Sennrich et al. (2015) adapted this old compression algorithm for neural translation. Training a BPE tokenizer works like this: 

 Start with single bytes or characters as the vocabulary. 

 Count every adjacent pair in the corpus. 

 Merge the most frequent pair into a new token. 

 Repeat until the vocabulary hits a target size. 

 Common words become 1 token. Rare words split into reusable pieces, so nothing is ever out of vocabulary. Vocabulary size is a real trade-off. Larger vocabularies compress text into fewer tokens but enlarge the embedding and output layers. 

 Llama 3 uses a 128K vocabulary: 100K tokens from OpenAI’s tiktoken plus 28K added for non-English languages. Token counts depend on the tokenizer, so cross-model token comparisons are approximate. 

 3. Architecture: The Decoder-Only Transformer 

 Nearly every production LLM is a decoder-only Transformer. The design comes from Google’s Attention Is All You Need (2017), leaving the encoder. 

 A forward pass has 4 parts: 

 Embedding: each token ID becomes a learned vector. 

 Transformer blocks, stacked N times: each block has causal self-attention, then a feed-forward MLP. Residual connections and normalization wrap both. 

 Causal mask: a token can attend only to earlier tokens. This makes next-token prediction possible. 

 Output head: a final projection produces one score (logit) per vocabulary entry. 

 Self-attention lets every position pull information from every earlier position. The original paper defines it as softmax(QKᵀ/√dₖ)V, where Q, K and V are learned projections of the input. 

 Attention ( Q , K , V ) = softmax ( Q K ⊤ d k ) V \mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(\frac{QK^{\top}}{\sqrt{d_k}}\right)V 

 Modern models keep this skeleton but swap parts. Llama 3 405B, for example, is a dense Transformer with a 128K-token context window. Mixture-of-experts models replace the MLP with many expert MLPs and route each token to a few. 

 4. Pretraining: Predict the Next Token 

 Pretraining uses one objective: given tokens 1 to t, predict token t+1. No human labels are needed. The text itself supplies the answer at every position. 

 One training step works like this: 

 Sample a batch of token sequences, for example 4,096 or 8,192 tokens long. 

 Run a forward pass and get a probability distribution over the vocabulary at every position. 

 Compute cross-entropy loss : the negative log-probability assigned to the true next token. 

 Backpropagate to get a gradient for every parameter. 

 Update all parameters with the optimizer, usually AdamW. 

 ℒ ( θ ) = − 1 T ∑ t = 1 T log ⁡ p θ ( x t + 1 | x 1 , … , x t ) \mathcal{L}(\theta) = -\frac{1}{T}\sum_{t=1}^{T}\log p_\theta\left(x_{t+1}\mid x_{1},\dots,x_{t}\right) 

 The causal mask makes this efficient. One sequence of 8,192 tokens yields 8,192 prediction problems in a single pass. As loss falls, the model must learn grammar, facts, code syntax and some reasoning to keep improving. 

 The result is a base model . It continues text well but does not reliably follow instructions. The FineWeb paper describes this as producing a distribution over the next token, conditioned on past tokens. 

 Scaling Laws: How Big, and How Long? 

 Before a run starts, labs decide how to split a fixed compute budget. Two papers set the rules. 

 OpenAI’s Kaplan et al. (2020) found that loss falls as a power law in model size, data and compute. The trends held across more than 7 orders of magnitude. 

 DeepMind’s Chinchilla paper refined the budget split. It trained over 400 models, from 70M to 16B+ parameters, on 5B to 500B tokens. The finding: parameters and tokens should scale equally. Double the model, double the data. Chinchilla tested this directly. At Gopher’s compute budget, a 70B model trained on more tokens beat the 280B Gopher. It reached 67.5% on MMLU, over 7 points above Gopher ( DeepMind blog ). 

 A standard estimate links the 3 quantities: training compute C ≈ 6 × N × D, for N parameters and D tokens. 

 C ≈ 6 N D C \approx 6ND 

 Plugging in Llama 3 405B: 6 × 405B × 15.6T ≈ 3.79×10²⁵ FLOPs. That matches the 3.8×10²⁵ FLOPs Meta reports. Note that Llama 3 trained well past the Chinchilla ratio. Over-training a smaller model costs more up front but makes inference cheaper. 

 Distributed Training: Splitting One Model Across 16,384 GPUs 

 A 405B-parameter model does not fit on one GPU. In mixed-precision Adam training, each parameter needs about 16 bytes for weights, gradients and optimizer states. That is roughly 6.5 TB before counting activations. 

 Microsoft’s ZeRO paper quantified the problem. Plain data parallelism ran out of memory above about 1.4B parameters on 32 GB GPUs. ZeRO shards optimizer states, gradients and parameters across data-parallel workers instead of copying them. It ships in DeepSpeed ; PyTorch’s FSDP follows the same idea. 

 Llama 3 combined 4 kinds of parallelism, which Meta calls 4D parallelism: 

 Dimension What gets split Main cost Tensor (TP) Each layer’s weight matrices Heavy traffic; kept inside 1 server Context (CP) The sequence length Needed for 128K-token sequences Pipeline (PP) Groups of layers Idle “bubbles” between stages Data / FSDP (DP) The batch; sharded model states Gradient sync across the cluster 

 The reported efficiency was 38% to 43% model FLOPs utilization (MFU) in BF16. On 16,384 GPUs at 8K sequences, MFU was 41%. 

 Failures are routine at this scale. During a 54-day snapshot, Llama 3 pretraining saw 466 job interruptions, 419 of them unexpected. About 78% were confirmed or suspected hardware issues, and GPU problems caused 58.7%. Frequent checkpointing and fast restarts are core training infrastructure, not extras. 

 5. Mid-Training: Optimizer, Schedule and Training Stages 

 A pretraining run is not one flat pass. The Llama 3 paper splits 405B training into 3 stages. 

 Stage 1 — Initial pretraining : The optimizer is AdamW with a peak learning rate of 8×10⁻⁵. The rate warms up linearly over 8,000 steps. It then follows cosine decay to 8×10⁻⁷ over 1.2M steps. 

 The batch size also grows during the run, which stabilizes early training: 

 Tokens seen Batch size Sequence length 0 to 252M 4M tokens 4,096 252M to 2.87T 8M tokens 8,192 After 2.87T 16M tokens 8,192 

 Stage 2 — Long-context pretraining : Context grows from 8K to 128K tokens in 6 increments. This stage used about 800B tokens. 

 Stage 3 — Annealing : For the final 40M tokens, the learning rate drops linearly to 0. High-quality sources are upsampled. Meta then averages checkpoints from this phase to produce the final base model. 

 AI researchers now call stages 2 and 3 mid-training . They are where context length, data quality and domain focus get their last push before post-training. 

 6. Supervised Fine-Tuning: Teaching the Assistant Format 

 A base model completes text. Ask it a question and it may answer, or write 5 more questions. Supervised fine-tuning (SFT) fixes this by training on prompt-response pairs. 

 The loss is the same next-token cross-entropy. Two things change: 

 The data: curated conversations, written by people or generated and filtered by models. 

 The mask: loss is usually computed only on response tokens, not on the prompt. 

 OpenAI’s InstructGPT started from labeler-written demonstrations on real API prompts. Its human evaluators preferred the post-trained models to GPT-3 on that prompt distribution ( OpenAI blog ). 

 Today, much SFT data is synthetic. Llama 3 used rejection sampling : generate several answers per prompt, score them with a reward model, keep the best. SFT then ran with a learning rate of 10⁻⁵ over 8.5K to 9K steps. Meta repeated this loop over several rounds, each round starting from a stronger model. 

 7. Preference and RL Training: RLHF, DPO and Constitutional AI 

 SFT shows the model good answers. Preference training teaches it which of 2 answers is better. That signal is cheaper to collect than full demonstrations. 

 RLHF (reinforcement learning from human feedback). InstructGPT used a 3-step recipe: 

 Fine-tune with SFT on demonstrations. 

 Collect human rankings of model outputs and train a reward model to predict them. 

 Optimize the SFT model against that reward with PPO, plus a KL penalty that keeps it near the SFT model. 

 DPO (direct preference optimization) : Stanford’s DPO paper showed the same objective can be solved without RL. DPO trains directly on chosen/rejected pairs with a classification-style loss. There is no separate reward model and no sampling during training. Llama 3 used DPO with β = 0.1 and a learning rate of 10⁻⁵. 

 ℒ DPO = − log ⁡ σ ( β log ⁡ π θ ( y w | x ) π ref ( y w | x ) − β log ⁡ π θ ( y l | x ) π ref ( y l | x ) ) \mathcal{L}_{\mathrm{DPO}} = -\log\sigma\left(\beta\log\frac{\pi_\theta(y_w\mid x)}{\pi_{\mathrm{ref}}(y_w\mid x)} – \beta\log\frac{\pi_\theta(y_l\mid x)}{\pi_{\mathrm{ref}}(y_l\mid x)}\right) 

 Here y_w is the preferred response, y_l the rejected one, and π_ref the frozen SFT model. 

 Constitutional AI (RLAIF). Anthropic’s Constitutional AI replaces most human harm labels with AI feedback. A written list of principles guides self-critique and revision in an SL phase. An AI preference model then supplies the reward in an RL phase. 

 Method Reward model? RL loop? Preference source RLHF (PPO) Yes Yes Human rankings DPO No (implicit) No Human or AI pairs Constitutional AI Yes (AI-trained) Yes AI feedback guided by principles 

 RL for Reasoning: Verifiable Rewards and GRPO 

 The newest stage trains reasoning with reinforcement learning on checkable tasks. Math answers and code tests give a reward without a human judge. 

 DeepSeek’s GRPO (Group Relative Policy Optimization) made this cheaper. PPO needs a separate critic (value) model as large as the policy. GRPO drops the critic and builds its baseline from a group of samples: 

 Sample a group of G answers to the same prompt. 

 Score each answer, for example 1 if the final math answer is correct. 

 Set each answer’s advantage to its reward minus the group mean, divided by the group’s standard deviation. 

 Push up answers above the group average and push down those below it. 

 In DeepSeekMath, GRPO lifted GSM8K from 82.9% to 88.2% and MATH from 46.8% to 51.7%. 

 DeepSeek-R1 scaled the idea. DeepSeek-R1-Zero ran GRPO directly on the base model, with no SFT first. Long chains of reasoning emerged, but outputs had poor readability and mixed languages. The final R1 recipe added cold-start SFT data and multiple stages, alternating SFT and RL. 

 Putting It Together 

 The full recipe reads as one chain. Clean data feeds a tokenizer. Tokens feed a Transformer trained to predict the next token. Scaling laws size the run, and 4D parallelism makes it fit. Mid-training extends context and polishes data. SFT teaches format, preference training teaches judgment, and verifiable-reward RL teaches multi-step reasoning. 

 Each stage is also evaluated on its own. Labs track pretraining loss, then benchmark scores like MMLU, GSM8K and MATH, then human and model preference tests. A gain that shows up in loss but not on held-out tasks usually signals contamination or overfitting. 

 Sources 

 Vaswani et al., Attention Is All You Need , Google, 2017 

 Sennrich et al., Neural Machine Translation of Rare Words with Subword Units , 2015 

 Kaplan et al., Scaling Laws for Neural Language Models , OpenAI, 2020 

 Hoffmann et al., Training Compute-Optimal Large Language Models (Chinchilla) , DeepMind, 2022 

 DeepMind, An empirical analysis of compute-optimal LLM training , 2022 

 Rajbhandari et al., ZeRO: Memory Optimizations Toward Training Trillion Parameter Models , Microsoft, 2019 

 Penedo et al., The FineWeb Datasets , Hugging Face, 2024 

 Hugging Face, FineWeb dataset card and datatrove 

 Llama Team, The Llama 3 Herd of Models , Meta, 2024 

 Meta, Introducing Llama 3.1 , 2024 

 Ouyang et al., Training language models to follow instructions with human feedback , OpenAI, 2022 

 OpenAI, Aligning language models to follow instructions , 2022 

 Rafailov et al., Direct Preference Optimization , Stanford, 2023 

 Bai et al., Constitutional AI: Harmlessness from AI Feedback , Anthropic, 2022 

 Shao et al., DeepSeekMath (GRPO) , DeepSeek, 2024 

 DeepSeek-AI, DeepSeek-R1 , 2025 

 Common Crawl , tiktoken , DeepSpeed 
 
 The post How LLMs Are Trained: A Step-by-Step Guide From Raw Web Text to Reasoning Models appeared first on MarkTechPost .
