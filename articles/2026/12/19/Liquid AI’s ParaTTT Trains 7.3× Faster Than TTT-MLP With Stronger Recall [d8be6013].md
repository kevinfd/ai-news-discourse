---
id: "d8be6013fbf57794"
title: "Liquid AI’s ParaTTT Trains 7.3× Faster Than TTT-MLP With Stronger Recall"
url: "https://marktechpost.com/2026/12/19/liquid-ai-parattt-parallel-test-time-training"
link: "https://marktechpost.com/2026/12/19/liquid-ai-parattt-parallel-test-time-training"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-19T09:26:59Z"
published_date: "2026-12-19"
collected_at: "2026-12-19T13:03:05Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Liquid AI has released ParaTTT, a way to parallelize test-time training (TTT) layers that use deep, nonlinear memories. ParaTTT test-time training targets an old trade-off in recurrent language models: expressive memories recall more but train slowly. \n\n TL;DR \n\n Size: 340M and 1.3B research models. Recurrent memory stays fixed in size as context grows. \n\n Runs on: Trained on 8 AMD MI325X GPUs…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["AMD", "Nvidia", "Hugging Face"]
topics: ["models & research", "products & launches", "chips & infrastructure"]
content_source: "summary"
word_count: 938
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Liquid AI’s ParaTTT Trains 7.3× Faster Than TTT-MLP With Stronger Recall

MarkTechPost · Asif Razzaq · 2026-12-19

Liquid AI has released ParaTTT, a way to parallelize test-time training (TTT) layers that use deep, nonlinear memories. ParaTTT test-time training targets an old trade-off in recurrent language models: expressive memories recall more but train slowly. 

 TL;DR 

 Size: 340M and 1.3B research models. Recurrent memory stays fixed in size as context grows. 

 Runs on: Trained on 8 AMD MI325X GPUs in bf16. Decoding was timed on 1 MI325X. No pretrained checkpoints are listed. 

 Performance: Beats Gated DeltaNet and Mamba-2 on SWDE and FDA at both sizes, with no attention layers. 

 Best: 41.9% on SWDE at 340M, vs 32.5% for Gated DeltaNet and 25.8% for Mamba-2. 

 Worst: 62.8% on SWDE at 1.3B, still well behind a Transformer at 75.3%. 

 What is ParaTTT? 

 ParaTTT is a parallel training algorithm for TTT layers from Liquid AI. A TTT layer stores context in the weights of a small neural network. Those weights update by gradient descent as each token arrives, including at inference. 

 In ParaTTT, that memory is a 2-layer MLP whose hidden width equals the head dimension (128). The repo notes that with a linear memory, the layer reduces to Gated DeltaNet . 

 Why is TTT-MLP slow to train? 

 Exact TTT updates are sequential. Each token’s gradient needs the weights left by every earlier update. TTT-MLP works around this with block-wise updates. According to the research paper , these run several times slower than chunkwise-parallel linear layers and only approximate the exact recurrence. 

 How does ParaTTT parallelize the memory updates? 

 ParaTTT guesses the whole trajectory of memory updates at once, then refines it. Each refinement round runs 3 chunkwise-parallel passes: 

 A forward pass through the memory MLP. 

 An exact gated-delta-rule readout pass. 

 A backward pass that produces a new trajectory estimate. 

 The exact token-by-token recurrence is a fixed point of this loop. Training and prompt processing use 2 rounds (N=2). Generation applies 1 exact memory update per token. The authors prove geometric convergence for a 2-layer variant under contraction conditions. 

 How does ParaTTT score on recall benchmarks? 

 Liquid AI trained all models on SlimPajama : 15.7B tokens at 340M and 100B tokens at 1.3B. Baselines share the recipe, data order and seed. SWDE tests field extraction from web pages. FDA tests extraction from US Food and Drug Administration documents. 

 At 340M, ParaTTT scored 41.9% on SWDE and 20.3% on FDA. Gated DeltaNet scored 32.5% and 17.8%. At 1.3B, ParaTTT reached 62.8% on SWDE vs 59.0% for Gated DeltaNet and 56.7% for Mamba-2 . 

 It also posted the lowest LAMBADA perplexity at both sizes: 26.93 at 340M and 9.00 at 1.3B. On 32K needle-in-a-haystack, ParaTTT led at 340M (16.0 vs 9.3 for Gated DeltaNet). At 1.3B it trailed (14.7 vs 17.5). 

&&

 How fast is ParaTTT? 

 The Liquid AI team reports 3 speed results: 

 Training: 56,900 vs 7,800 tokens/s for TTT-MLP at 340M on 4,096-token sequences, using 8 MI325X GPUs. That is 7.3×. 

 Memory updates: 2 rounds took about 2.0 ms at 1.3% relative error. TTT-MLP’s interpolated time at that error was about 75 ms, or 38×. 

 Generation: About 14 ms/token from 1K to 128K context, batch size 1, on 1 MI325X. 

 Comparison: ParaTTT vs Gated DeltaNet, Mamba-2 and TTT-MLP 

 Feature ParaTTT Gated DeltaNet Mamba-2 TTT-MLP Memory type 2-layer MLP Linear (gated delta rule) Linear state space 2-layer MLP Parallel training Iterative refinement, N=2 Chunkwise parallel Chunkwise parallel Block-wise approximation Code license MIT NVIDIA Source Code License-NC Apache-2.0 Not disclosed SWDE, 340M 41.9% 32.5% 25.8% 33.1% FDA, 340M 20.3% 17.8% 5.7% 16.2% SWDE, 1.3B 62.8% 59.0% 56.7% Not trained FDA, 1.3B 28.1% 27.0% 21.5% Not trained LAMBADA ppl, 1.3B 9.00 10.56 11.62 Not trained Training tokens/s, 340M 56,900 About 2× ParaTTT (absolute not disclosed) Not disclosed 7,800 

 Where does ParaTTT fall short? 

 Transformers still recall more. SWDE is 41.9% vs 54.6% at 340M and 62.8% vs 75.3% at 1.3B. 

 Throughput lags linear layers. One ParaTTT layer at N=2 costs 4.7× a Gated DeltaNet layer, per the paper. 

 More rounds can hurt. Going from 2 to 10 rounds at inference cut 1.3B SWDE from 62.8% to 44.4%. 

 Convergence is not guaranteed in practice. Trained models fall outside the proof’s conditions, so error is measured, not bounded. 

 Small evidence base. There is 1 seed per configuration, and runs are not compute- or state-matched. 

 How can developers try ParaTTT? 

 The repo builds on Flash Linear Attention. It ships the layer, Triton kernels, 340M and 1.3B configs, an optional sliding-window attention branch and training scripts. Install with pip install -e . after cloning. The README reports all 101 tests passing on an AMD Instinct MI325X with ROCm 7.1. Adding a 2,048-token sliding window lifted 340M SWDE to 59.8%. 

 Key Takeaways 

 ParaTTT parallelizes deep MLP memories by refining update estimates in 2 rounds. 

 7.3× TTT-MLP training throughput at 340M, per Liquid AI. 

 Beats Gated DeltaNet and Mamba-2 on SWDE and FDA at both sizes. 

 Still trails Transformers on recall and Gated DeltaNet on speed. 

 MIT-licensed code, tested on AMD MI325X. 

 Check out the paper , the Liquid AI blog post and the GitHub repo . For background, see our earlier coverage of Lyria 3 . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Liquid AI’s ParaTTT Trains 7.3× Faster Than TTT-MLP With Stronger Recall appeared first on MarkTechPost .
