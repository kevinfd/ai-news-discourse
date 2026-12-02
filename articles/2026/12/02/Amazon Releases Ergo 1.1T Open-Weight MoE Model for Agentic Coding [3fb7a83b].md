---
id: "3fb7a83bb4691cb3"
title: "Amazon Releases Ergo: 1.1T Open-Weight MoE Model for Agentic Coding"
url: "https://marktechpost.com/2026/12/01/amazon-ergo-open-weight-coding-model"
link: "https://marktechpost.com/2026/12/01/amazon-ergo-open-weight-coding-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-02T06:25:46Z"
published_date: "2026-12-02"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Amazon Frontier Model Research (FMR) has released Amazon Ergo , an open-weight model for software engineering and agentic workflows. The Amazon Ergo open-weight model is a 1.1T-parameter mixture-of-experts (MoE) transformer with 55B active parameters per token. It ships on Hugging Face under a commercial-use license, with day-one vLLM and SGLang support . For developers, this is Amazon’s first…"
tags: ["Agentic AI", "AI Agents", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Amazon", "Hugging Face", "Mistral", "Anthropic", "Nvidia"]
topics: ["models & research", "agents & coding", "products & launches", "chips & infrastructure"]
content_source: "summary"
word_count: 874
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Amazon Releases Ergo: 1.1T Open-Weight MoE Model for Agentic Coding

MarkTechPost · Asif Razzaq · 2026-12-02

Amazon Frontier Model Research (FMR) has released Amazon Ergo , an open-weight model for software engineering and agentic workflows. The Amazon Ergo open-weight model is a 1.1T-parameter mixture-of-experts (MoE) transformer with 55B active parameters per token. It ships on Hugging Face under a commercial-use license, with day-one vLLM and SGLang support . For developers, this is Amazon’s first frontier-class model you can download, fine-tune and self-host. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 1.1T total parameters, 55B active per token; 1M-token context, 128K max output. 

 Runs on: 4x NVIDIA GB300 (MXFP4) minimum in a single node, or 8x B200/B300/GB200; Blackwell or newer required for MXFP4/MXFP8. Weights: 626 GB (MXFP4), 1.17 TB (MXFP8), 2.22 TB (BF16). 

 Performance: Top U.S. open-weight model on 7 coding benchmarks Amazon reports; second to Kimi K3.1 Pro on most public ones. 

 Best: 65.4 on FMR-Bench AI SWE, 6.8 points ahead of Kimi K3.1 Pro (Amazon internal benchmark). 

 Worst: 46.2 on Terminal-Bench 4.0, 17.1 points behind Kimi K3.1 Pro (63.3). 

 What is Amazon Ergo? 

 Amazon Ergo is a text-only MoE model from Amazon FMR, built for long-running coding and agent tasks. Each MoE layer has 256 routed experts, 8 active per token, and 1 shared expert . The model supports a 1M-token context window and up to 128K output tokens. 

 It always reasons before answering. On Bedrock, you set reasoning_effort from low to max ; none returns an error . 

 How was Ergo trained? 

 Amazon says it built its training stack from scratch in 11 months. Pretraining ran on AWS GPU clusters at a reported 96% goodput, with no loss spikes. Post-training used mixed accelerators, including Trainium. 

 On held-out code, the Ergo base model reached 0.1559 nats per byte, versus 0.1564 for Kimi K3.1 Pro. Amazon also estimates 19.6x the compute efficiency of Kimi K2 Base on held-out code. Both figures are Amazon’s own measurements . 

 How does Ergo perform on coding benchmarks? 

 Amazon claims Ergo ranks first among U.S. open-weight models on all 7 coding benchmarks it reports. That qualifier matters. Against all open-weight models, Moonshot’s Kimi K3.1 Pro beats Ergo on DeepSWE, Terminal-Bench 4.0 and ProgramBench. 

 Ergo’s clearest wins come from Amazon’s internal FMR-Bench, built from held-out tasks across Amazon businesses: 

 AI SWE: 65.4 vs 58.6 (Kimi K3.1 Pro) 

 Ultra Long Horizon: 20.5 vs 13.1 

 Code Quality rubric: 32.1 vs 28.1 

 On public agentic coding benchmarks, results are mixed: 

 DeepSWE: 74.2 vs 77.9 (Kimi K3.1 Pro) 

 FrontierSWE v2: 31.5, the top open-weight score 

 Terminal-Bench 4.0: 46.2 vs 63.3 

 ProgramBench: 23.5 vs 24.1 

 Amazon also reports Ergo finishing AI SWE tasks in 14.3 minutes at $1.41 on average. Kimi K3.1 Pro averaged 21.7 minutes and $1.58. 

&&

 How does Ergo compare with other open-weight models? 

 Feature Amazon Ergo Kimi K3.1 Pro GLM-5.3 Mistral Large 4 Developer Amazon FMR Moonshot AI Z.ai Mistral AI Total params 1.1T 2.8T 753B ~1T (1.05T in docs ) Active params 55B 104B Not disclosed 49B (52B incl. embeddings) Context 1M 1,048,576 1,048,576 1M Modality Text Text + image Text Text + image License Amazon Ergo Open-Weights License Kimi K3.1 Pro License GLM-5.3 License Mistral Ecosystem Open-Weight License Min. self-host setup 4x GB300 (MXFP4) Not disclosed Not disclosed Not disclosed DeepSWE (Amazon table) 74.2 77.9 69.5 59.1 Terminal-Bench 4.0 (Amazon table) 46.2 63.3 36.9 30.1 Hosted price (in/out, per 1M) $1 / $3 ( Bedrock ) Not disclosed Not disclosed Not disclosed 

 Benchmark rows use Amazon’s published table . Vendor cards report different numbers: Kimi lists 65.7 on Terminal-Bench 4.0 and 75.5 on DeepSWE v1.1; GLM-5.3 lists 66.9 on DeepSWE v1.1. 

 How can developers deploy Ergo? 

 There are 3 weight variants: MXFP4 (default), MXFP8 and BF16 . The SGLang cookbook lists 4x GB300 as the smallest MXFP4 footprint. MXFP8 needs 8 Blackwell GPUs, and full BF16 needs 16. 

 Self-hosting works with vLLM, SGLang, Transformers and Docker Model Runner. Amazon SageMaker AI supports fine-tuning and hosting. 

 On Amazon Bedrock, Ergo runs on Trainium3 at over 400 output tokens per second. Global pricing is $1 input, $0.03 cached input and $3 output per million tokens. A Turbo mode on Trainium3SR reaches about 2,200 tokens per second in limited preview. Bedrock applies zero data retention. Ergo also works with Claude Code, Codex, OpenCode and Kiro. 

 Key Takeaways 

 Ergo is a 1.1T MoE with 55B active parameters and 1M context. 

 Weights are free for commercial use, fine-tuning and redistribution. 

 Leads U.S. open-weight models on 7 coding benchmarks Amazon reports. 

 Kimi K3.1 Pro still wins on DeepSWE and Terminal-Bench 4.0. 

 Bedrock pricing is $1/$3 per million tokens at 400+ tokens per second. 

 Check out the model weights on Hugging Face , the launch post and the Bedrock model card . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Amazon Releases Ergo: 1.1T Open-Weight MoE Model for Agentic Coding appeared first on MarkTechPost .
