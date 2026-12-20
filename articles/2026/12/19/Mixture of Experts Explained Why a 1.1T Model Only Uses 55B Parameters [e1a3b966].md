---
id: "e1a3b9661ce3fe09"
title: "Mixture of Experts Explained: Why a 1.1T Model Only Uses 55B Parameters"
url: "https://marktechpost.com/2026/12/19/mixture-of-experts-explained"
link: "https://marktechpost.com/2026/12/19/mixture-of-experts-explained"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-19T19:11:05Z"
published_date: "2026-12-19"
collected_at: "2026-12-20T13:03:02Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Amazon Ergo has 1.1T parameters, yet each token touches only 55B of them. That gap comes from mixture of experts (MoE). It is the design behind most large open-weight models of 2026. Examples include Ergo, MiniMax M4, Mistral 5 and Qwen4. \n\n Mixture of experts is a design where a router sends each token to a few specialist sub-networks. The rest of the network stays idle for that token. This…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Language Model", "Large Language Model", "Machine Learning", "Tech News", "Technology", "Uncategorized"]
orgs: ["Mistral", "DeepSeek", "Amazon"]
topics: ["models & research", "chips & infrastructure"]
content_source: "summary"
word_count: 2967
paywalled: false
image: "https://www.marktechpost.com/wp-content/uploads/2026/12/image-89d8fbd6.png"
discussion_url: null
score: null
comments: null
community: null
---

# Mixture of Experts Explained: Why a 1.1T Model Only Uses 55B Parameters

MarkTechPost · Asif Razzaq · 2026-12-19

Amazon Ergo has 1.1T parameters, yet each token touches only 55B of them. That gap comes from mixture of experts (MoE). It is the design behind most large open-weight models of 2026. Examples include Ergo, MiniMax M4, Mistral 5 and Qwen4. 

 Mixture of experts is a design where a router sends each token to a few specialist sub-networks. The rest of the network stays idle for that token. This guide explains how that works, step by step. It covers routers, shared experts, load balancing, memory, serving and fine-tuning. Every number links to its primary source. 

 What is a mixture of experts model? 

 A transformer layer has 2 main parts. The attention block mixes information across tokens. The feed-forward network (FFN) then processes each token on its own. 

 In a dense model, every token passes through the full FFN. In an MoE model, that single FFN is replaced by many smaller FFNs, called experts. A small learned network, the router (or gate), decides which experts each token visits. 

 Figure 1: A dense feed-forward block vs an MoE block. The MoE example uses Mixtral’s layout: 8 experts, 2 per token. 

 The key result is a split between 2 numbers: 

 Term Meaning What it controls Total parameters Every weight in the model, across all experts Knowledge capacity, disk size, GPU memory Active parameters Weights actually used for 1 token Compute (FLOPs) per token, latency, cost per token Routed experts Experts the router chooses between Specialization and sparsity Top-k How many routed experts each token uses Active share and compute Shared experts Experts every token always uses Common knowledge, stability 

 A dense model has total equal to active. An MoE model keeps total high and active low. 

 Where did mixture of experts come from? 

 MoE is older than the transformer. The basic idea dates to 1991. 

 Figure 2: Key milestones in MoE research and deployment. 

 Year Work What it added 1991 Jacobs, Jordan, Nowlan and Hinton Many separate networks, each learning a subset of training cases, picked by a gating network 2017 Shazeer et al., Sparsely-Gated MoE Up to thousands of experts and 137B parameters, with minor losses in compute efficiency 2020 GShard A 600B+ MoE translation model, trained on 2,048 TPU v3 chips in 4 days 2021 Switch Transformer Top-1 routing, a load balancing loss, and trillion-parameter models 2022 ST-MoE Fixes for training instability and fine-tuning, with a 269B model 2024 Mixtral 8x7B Open weights, 8 experts, top-2, 47B total and 13B active 2024 DeepSeekMoE Fine-grained experts plus always-on shared experts 2024 DeepSeek-V3 671B total, 37B active, auxiliary-loss-free load balancing 2026 Ergo , MiniMax M4 , Mistral 5 , Qwen4 Hundreds of experts per layer, 1M-token context, active shares near 2% to 9% 

 The 1991 paper framed the goal clearly. A system of separate networks could split a task into subtasks, each handled by a simple expert. The paper showed this on a vowel discrimination task. 

 How does the router pick experts? 

 The router is usually a single linear layer. It turns each token’s hidden state into 1 score per expert. Then it does 4 things. 

 Figure 3: The 4 routing steps for 1 token in 1 layer. Scores shown are illustrative. 

 Score. The router computes a score (logit) for every routed expert in the layer. 

 Select. It keeps the top-k scores. In Mixtral, k is 2 of 8. In Ergo, k is 8 of 256. 

 Weight. It turns the kept scores into gating weights that sum to 1. Mixtral uses a softmax for this. DeepSeek-V3 uses a sigmoid, then normalizes the selected scores. 

 Combine. The token runs through each chosen expert. The outputs are multiplied by their weights and added together. 

 Routing happens per token and per layer. The same word can use different experts in layer 3 and layer 30. Neighboring tokens in a sentence can also go to different experts. 

 Do experts specialize by topic? 

 Not in a human-readable way. The Mixtral team checked expert assignment across topics. They observed no obvious topic patterns . The 1 notable exception was DM Mathematics, which they tied to that dataset’s synthetic nature. So “the math expert” or “the French expert” is a misleading mental model. The router learns whatever split lowers the training loss. 

 Why is Mixtral 8x7B not 56B parameters? 

 Only the FFN is split into experts. Attention layers and embeddings are shared by all tokens. That is why Mixtral’s 8 experts add up to 47B total parameters , not 8 x 7B = 56B. Each token uses 13B of them. 

 Figure 4: Only the FFN is split into experts. Attention and embeddings are counted once. 

 Why does Ergo use only 55B of its 1.1T parameters? 

 Ergo’s model card gives the layout. Each MoE layer has 256 routed experts, with 8 active per token, plus 1 shared expert. 

 Figure 5: Ergo’s routing in 1 MoE layer. 8 of 256 routed experts (3.1%) fire per token. 

 Here is the arithmetic, step by step: 

 Step Ergo figure Source Routed experts per layer 256 Model card Routed experts used per token 8 Model card Share of routed experts used 8 / 256 = 3.1% Calculated Shared experts (always on) 1 Model card Active parameters per token 55B Model card Total parameters 1.1T Model card Overall active share 55B / 1.1T = 5.0% Calculated 

 Why is the overall share (5.0%) higher than the routed share (3.1%)? Some parts run for every token. These include the attention layers, embeddings and the shared expert. They add to the active count but are not routed. 

 What does the shared expert do? 

 A shared expert processes every token, with no routing. DeepSeekMoE introduced this idea. Its goal was to capture common knowledge and reduce redundancy among routed experts. Without it, many routed experts would each relearn the same basics. 

 Figure 6: The shared expert sees every token. Routed experts are picked per token. Routing shown is illustrative. 

 Shared experts are now standard. Ergo, Mistral 5 Flash, Qwen4-35B-A3B and DeepSeek-V3 each list 1 shared expert. MiniMax M4 also uses 1, per its technical report. 

 Why do MoE models train and run faster? 

 Compute per token follows active parameters, not total ones. 

 Kaplan et al. estimate a forward pass at roughly 2N FLOPs per token. Here N is the parameter count. The factor 2 covers the multiply and the add in each matrix product. For an MoE model, the parameters that matter per token are the active ones. 

 Applying that rule of thumb gives a rough estimate: 

 Model setup Parameters used per token Approx. forward FLOPs per token (2N) Ergo as MoE (actual) 55B ~110 GFLOPs Hypothetical dense 1.1T model 1.1T ~2.2 TFLOPs Difference 20x fewer parameters used ~20x less compute 

 Estimate only. It ignores the attention term that grows with context length, which Kaplan et al. also include. 

 Figure 7: Estimated forward compute per token, using the 2N rule on active parameters. 

 Research results back this up. Google’s Switch Transformer pre-trained up to 7x faster than T5-Base and T5-Large with the same compute. It also reported a 4x speedup over T5-XXL at trillion-parameter scale. DeepSeek-V3 trained a 671B model, with 37B active, in 2.788M H800 GPU hours. 

 What does MoE cost you? 

 MoE is not free. It trades compute savings for 4 new problems: memory, load balance, stability and communication. 

 1. Memory: every expert must be loaded 

 Any token might need any expert. So all experts must sit in GPU memory, even though each token uses only a few. Checkpoint size scales with total parameters. 

 Figure 8: Total parameters (memory) vs active parameters (compute) across MoE models. 

 Model Total Active Checkpoint or hardware (from source) Amazon Ergo 1.1T 55B 626 GB (MXFP4), 1.17 TB (MXFP8), 2.22 TB (BF16) Ergo, SGLang cookbook 1.1T 55B Smallest listed setup: 4x GB300 (MXFP4) Mistral 5 Flash 422.1B 24.1B 8x H100, 4x H200, 2x B200 or 2x B300 Mistral 5 Nano 95.2B 6.7B 1x H100 or 1x H200 

 A quick check shows the scaling. BF16 stores 2 bytes per parameter. So 1.1T parameters x 2 bytes is about 2.2 TB, close to Ergo’s 2.22 TB BF16 checkpoint. A 55B dense model would need about 110 GB in BF16. 

 Amazon itself does not publish a minimum hardware spec for Ergo. The 4x GB300 figure comes from the SGLang cookbook . The vLLM recipe also covers H200, GB200 and B300 setups. 

 2. Load balance: routers play favorites 

 Left alone, a router can send most tokens to a few experts. Those experts overflow while others sit idle and undertrained. Labs use 3 main fixes. 

 Figure 9: Expert capacity. Tokens beyond an expert’s capacity overflow. Numbers are illustrative. 

 Fix 1: Expert capacity. Switch Transformer caps how many tokens each expert can take per batch: 

 expert capacity = (tokens per batch / number of experts) x capacity factor 

 A capacity factor above 1.0 leaves slack for uneven routing. For example, 1,024 tokens, 8 experts and a factor of 1.25 give each expert room for 160 tokens. In Switch, overflow tokens skip the expert. They pass to the next layer through the residual connection. The authors report dropping typically under 1% of tokens. 

 Fix 2: An auxiliary load balancing loss. Switch adds a small extra loss term during training. It multiplies the number of experts by the dot product of 2 vectors. One is the fraction of tokens sent to each expert. The other is the router probability given to each expert. The loss is lowest when routing is uniform. Switch scales it by a coefficient of 0.01. 

 Fix 3: Auxiliary-loss-free balancing. An extra loss can pull against the main training goal. DeepSeek-V3 drops it. It adds a bias to each expert’s score, used only to pick the top-k. After each step, the bias falls for overloaded experts and rises for underloaded ones. The gating weights still come from the original scores. DeepSeek-V3 reports dropping no tokens in training or inference. 

 Method Used in How it works Trade-off Capacity factor + token dropping Switch Transformer Caps tokens per expert, skips overflow Wasted compute if too high, dropped tokens if too low Auxiliary balancing loss Switch Transformer Penalizes uneven routing Can compete with the main loss Router z-loss ST-MoE Penalizes large router logits Targets stability, not balance Bias-based, loss-free DeepSeek-V3 Adjusts per-expert bias for selection only Needs tuning of the bias update speed 

 Figure 10: Auxiliary loss (Switch), router z-loss (ST-MoE) and bias-based routing (DeepSeek-V3). 

 3. Stability: router logits can blow up 

 Sparse models were known for training instability. ST-MoE added a router z-loss , which penalizes large logits going into the gating network. Smaller logits reduce rounding errors in bfloat16 math. The authors report that it stabilizes training without hurting quality. They set its coefficient to 0.001. 

 4. Communication: tokens travel between GPUs 

 Large MoE models spread experts across GPUs. This is called expert parallelism . A token on 1 GPU may need an expert on another. So every MoE layer moves tokens between devices and back. 

 Figure 11: Expert parallelism. Tokens are sent to the GPUs that hold their experts, then returned. Placement is illustrative. 

 This cost shapes real designs. Switch Transformer simplified routing partly to cut communication cost. DeepSeek-V3 limits each token to experts on at most 4 nodes. Ergo’s vLLM recipe runs on a single node with tensor plus expert parallelism. The SGLang cookbook starts at TP4 and EP4 on 4 GB300 GPUs. 

 How have MoE designs changed since Mixtral? 

 2 trends stand out. Expert counts per layer have grown from 8 to 512. And the share of active parameters has fallen from 27.7% to 2.4%. 

 Figure 12: Routed experts per layer, experts per token and active share across 6 MoE models. 

 Model Released Total params Active params Active share Routed experts per layer Experts per token Shared experts Context Mixtral 8x7B Jan 2024 paper 47B 13B 27.7% 8 2 None described 32K Qwen4-35B-A3B Dec 2026 35B main (57B incl. n-gram and MTP) 3B 8.6% of main 256 8 1 1M Mistral 5 Nano Dec 2026 95.2B 6.7B 7.0% 512 10 1 1M DeepSeek-V3 Dec 2024 671B 37B 5.5% 256 8 1 128K Mistral 5 Flash Dec 2026 422.1B 24.1B 5.7% 512 10 1 1M Amazon Ergo Dec 2026 1.1T 55B 5.0% 256 8 1 1M MiniMax M4 Dec 2026 2.74T 66B 2.4% 384 4 1 1M (see note) 

 Active share is active divided by total. MiniMax M4’s expert layout comes from its technical report . It is summarized in Marktechpost’s M4 coverage and Sebastian Raschka’s architecture gallery . MiniMax lists a 1M context. Raschka’s gallery lists 24K native, extended to 1M with YaRN. M4’s weights are announced but not yet released. 

 Why use more, smaller experts? 

 DeepSeekMoE called this fine-grained expert segmentation . Splitting experts into smaller pieces, and activating more of them, gives the router more combinations to choose from. Mixtral picks 2 of 8 experts: 28 possible pairs per layer. Ergo picks 8 of 256: over 400 trillion possible combinations per layer. More combinations let each token get a more specific mix of experts. 

 How do you read names like 35B-A3B? 

 Many MoE model names encode both numbers. The first number is total parameters. The “A” number is active parameters. 

 Figure 13: Reading an MoE model name. Total sizes memory; active sizes compute. 

 Name Total Active Source Qwen4-35B-A3B 35B (main weights) 3B Model card NemoChonk-Flash-422B-A24B 422.1B 24.1B Model card NemoChonk-Nano-95B-A7B 95.2B 6.7B Model card Mixtral 8x7B 47B 13B Paper 

 Use the total to size memory and storage. Use the active count to estimate speed and cost per token. Qwen4’s card lists 57B in total. That figure includes a 20B n-gram embedding and a 2B MTP module. 

 Can you fine-tune an MoE model like a dense one? 

 Not with the same settings. ST-MoE studied this in detail. 

 Figure 14: Fine-tuning findings from ST-MoE, Section 4. 

 Finding What ST-MoE reported Overfitting Sparse models are more prone to overfitting. On the small CB task (250 examples), the dense model won on held-out data. Larger tasks On the larger ReCoRD task, the sparse model won. What to update Updating only non-MoE parameters worked about as well as updating all. Updating only MoE parameters significantly hurt results. Hyperparameters Sparse models benefit from smaller batch sizes and higher learning rates. Dense models behave nearly the opposite. 

 The practical lesson: tune batch size and learning rate again for MoE. Dense defaults can hide the gains from MoE pre-training. 

 Should you choose an MoE or a dense model? 

 It depends on your bottleneck. 

 Figure 15: 4 questions to decide between MoE and dense. 

 If your main constraint is… MoE fits when… Dense fits when… Compute and cost per token You want large-model quality at lower FLOPs per token Your model is small enough that compute is cheap anyway GPU memory You can load the full checkpoint across GPUs Memory is tight, such as 1 consumer GPU Serving setup You can run multi-GPU or expert parallel serving You want the simplest single-device deployment Fine-tuning data Your fine-tuning set is large Your fine-tuning set is small (overfitting risk) Throughput at scale You serve many users and can batch tokens across experts You serve few users with small batches 

 Common MoE misconceptions 

 Figure 16: 5 MoE myths vs reality. 

 Myth Reality Source “MoE models need less memory.” All experts must be loaded. Ergo’s MXFP4 checkpoint is 626 GB. Ergo model card “Each expert is a topic specialist.” Mixtral showed no obvious topic patterns in expert choice. Mixtral paper “8x7B means 56B parameters.” Attention is shared, so Mixtral totals 47B. Mixtral paper “A token uses 1 expert for the whole model.” Routing repeats in every MoE layer. Switch Transformer “MoE is a new idea.” The core idea dates to 1991. Jacobs et al. 

 Frequently asked questions 

 What is a mixture of experts model in simple terms? It is a model with many sub-networks, called experts. A router sends each token to only a few of them. 

 Why does Amazon Ergo use only 55B of its 1.1T parameters? Each MoE layer uses 8 of 256 routed experts, plus 1 shared expert. Shared parts like attention also run. That adds up to 55B active parameters, about 5% of the total. 

 Does MoE reduce GPU memory needs? No. It reduces compute per token. Memory still scales with total parameters. 

 What is top-k routing? The router scores every expert and keeps the k highest. Mixtral uses k = 2. Ergo uses k = 8. 

 What is a shared expert? An expert that processes every token without routing. It captures common knowledge, so routed experts can focus on narrower patterns. 

 Key Takeaways 

 MoE splits each FFN into many experts and routes every token to a few. 

 Total parameters set memory; active parameters set compute. 

 Ergo runs 8 of 256 routed experts per token, so 55B of 1.1T. 

 Shared and fine-grained experts are now standard in 2026 MoE models. 

 MoE saves compute, not memory: you still load every expert. 

 References 

 Jacobs, Jordan, Nowlan, Hinton. Adaptive Mixtures of Local Experts . Neural Computation, 1991. 

 Shazeer et al. Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer . 2017. 

 Lepikhin et al. GShard . 2020. 

 Fedus, Zoph, Shazeer. Switch Transformers . 2021. 

 Zoph et al. ST-MoE: Designing Stable and Transferable Sparse Expert Models . 2022. 

 Jiang et al. Mixtral of Experts . 2024. 

 Dai et al. DeepSeekMoE . 2024. 

 DeepSeek-AI. DeepSeek-V3 Technical Report . 2024. 

 Kaplan et al. Scaling Laws for Neural Language Models . 2020. 

 Amazon Ergo model card 

 SGLang cookbook: Amazon Ergo 

 vLLM recipe: Amazon Ergo 

 Mistral 5 Flash Preview model card 

 Mistral 5 Nano Preview model card 

 Qwen4-35B-A3B model card 

 MiniMax M4 repository and technical report 

 Sebastian Raschka, LLM Architecture Gallery: MiniMax M4 

 Marktechpost: Amazon Ergo release coverage 

 Marktechpost: MiniMax M4 release coverage 

 Marktechpost: Mistral 5 Flash and Nano release coverage 
 
 The post Mixture of Experts Explained: Why a 1.1T Model Only Uses 55B Parameters appeared first on MarkTechPost .
