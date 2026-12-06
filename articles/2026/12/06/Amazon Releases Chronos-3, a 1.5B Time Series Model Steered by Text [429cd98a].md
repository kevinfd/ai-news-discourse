---
id: "429cd98a382db947"
title: "Amazon Releases Chronos-3, a 1.5B Time Series Model Steered by Text"
url: "https://marktechpost.com/2026/12/05/amazon-chronos-3-time-series-foundation-model"
link: "https://marktechpost.com/2026/12/05/amazon-chronos-3-time-series-foundation-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-06T04:15:25Z"
published_date: "2026-12-06"
collected_at: "2026-12-06T13:03:45Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Amazon has released Chronos-3 , the third generation of its open time series foundation model family. Chronos-3 is a zero-shot forecasting model from Amazon that reads plain-text notes about future events. A written note about an Easter holiday can now shift an electricity demand forecast. Developers no longer need to hand-build a covariate for every event their history never saw. The weights…"
tags: ["Agentic AI", "Applications", "Artificial Intelligence", "Editors Pick", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning", "New Releases", "Software Engineering", "Staff"]
orgs: ["Amazon", "Anthropic", "Google", "Hugging Face"]
topics: ["models & research", "chips & infrastructure", "agents & coding"]
content_source: "summary"
word_count: 989
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Amazon Releases Chronos-3, a 1.5B Time Series Model Steered by Text

MarkTechPost · Asif Razzaq · 2026-12-06

Amazon has released Chronos-3 , the third generation of its open time series foundation model family. Chronos-3 is a zero-shot forecasting model from Amazon that reads plain-text notes about future events. A written note about an Easter holiday can now shift an electricity demand forecast. Developers no longer need to hand-build a covariate for every event their history never saw. The weights ship under Apache 2.0 in 5 sizes, from 25M to 1.5B parameters. 

 TL;DR 

 Size: 5 models: Tiny 25M, Mini 46M, Small 156M, Base 473M, Large 1.5B. Up to 32,768 steps of context. 

 Runs on: Tiny and Mini target CPUs and edge devices. Small fits many-core CPUs or GPUs. Base and Large require a GPU. Text steering adds a 0.6B embedding model plus Claude on Amazon Bedrock. 

 Performance: Large ranks first on fev-bench, GIFT-Eval and TIME in Amazon’s evaluation. Even Tiny beats Chronos-2. 

 Best: Large scores 56.9 probabilistic skill on GIFT-Eval (WQL vs Seasonal Naive). 

 Worst: TIME is the weakest benchmark at 48.5 for Large. With text, the Chronos-3 pipeline scores 59.1 skill vs 62.1 for Opus 5.5 revising forecasts. 

 What is Chronos-3? 

 Chronos-3 is an encoder-only transformer . It splits a series into patches. It then predicts quantiles for many future steps at once, with no autoregressive sampling. Each layer combines attention over time with group attention across related series and covariates. 

 The model handles univariate, multivariate and covariate-informed forecasting zero-shot. It outputs 103 quantile levels from 0.001 to 0.999, up from 21 in Chronos-2. Quantiles cannot cross by construction. 

 The Chronos family has passed 1.3 billion downloads on Hugging Face. 

 How does text steering work in Chronos-3? 

 Real time series rarely come with matching text. So Amazon trained on synthetic series with injected spikes, level shifts and trends. Each change is paired with a templated sentence that describes it. 

 At inference, 3 parts work together: 

 Translator: an LLM converts messy domain context into a restricted vocabulary of templated statements. 

 Encoder: a frozen Qwen3-Embedding-0.6B model turns those statements into prefix tokens. 

 Event markers: binary markers flag the time steps each statement refers to. 

 The forecaster then reads text tokens and series tokens together. 

 On fev-text , Amazon’s new benchmark, text context cut forecast error by about 30% on average. The benchmark covers 515 forecasts from 44 tasks in 7 scenario families. 

 Amazon team reports 3 case studies. Error fell 53% on Austrian electricity load and 79% on a new supermarket. A cloud model migration saw a 92% drop. 

 Why not let an LLM revise the forecast directly? 

 Speed and cost. With Opus 5.5 as translator, Chronos-3 runs about 12 times faster than Opus 5.5 revising forecasts. That is under 10 seconds per forecast instead of about 100. With Haiku 5.5, the gap grows to 32 to 33 times. 

 1,000 forecasts cost about $27 with Opus 5.5 as translator. Letting Opus 5.5 revise them costs about $1,120. That is roughly 98% cheaper, at Amazon Bedrock on-demand prices. 

 The trade-off is a small accuracy gap. The Chronos-3 pipeline scored 59.1 skill. Opus 5.5 revision scored 62.1, and Opus 5.5 direct forecasting scored 61.7. 

 How does Chronos-3 score on fev-bench, GIFT-Eval and TIME? 

 Scores below are probabilistic skill vs Seasonal Naive, higher is better. All figures are self-reported . 

 Model Params fev-bench (SQL) GIFT-Eval (WQL) TIME (WQL) Chronos-3 Large 1.5B 53.5 56.9 48.5 Chronos-3 Base 473M 53.1 56.4 48.4 Chronos-3 Small 156M 52.6 55.9 48.1 Chronos-3 Mini 46M 51.2 54.9 47.2 Chronos-3 Tiny 25M 49.9 53.8 46.3 Chronos-2 120M 47.3 51.5 44.4 

 Base beats Chronos-2 on 90% of benchmark tasks . Base lands within 0.5 points of Large on every benchmark. Amazon says Base costs about half as much to run as Large. 

 A new aggregation layer forecasts totals, maxima or minima over any number of steps. It cuts fev-bench error by up to 30% vs naively combining per-step forecasts. 

&&

 How does Chronos-3 compare with TimesFM 2.5 and TiRex? 

 Feature Chronos-3 Large Chronos-2 TimesFM 2.5 TiRex Org Amazon Amazon Google NX-AI Parameters 1.5B (family from 25M) 120M 200M (+30M optional quantile head) 35M Architecture Encoder-only transformer Encoder-only transformer Decoder-only transformer xLSTM Max context 32,768 8,192 16k Not disclosed Covariates Yes Yes Yes (XReg) No (TiRex-2 adds them) Text steering Yes No No No License Apache 2.0 Apache 2.0 Apache 2.0 NXAI community license Hardware GPU required (Tiny/Mini on CPU) 300+ forecasts/s on 1 A10G GPU Not disclosed CUDA kernels need compute capability 8.0+ GIFT-Eval skill (WQL) 56.9 51.5 Not disclosed Not disclosed 

 Chronos-2 scores come from Amazon’s Chronos-3 card. TimesFM 2.5 and TiRex do not publish comparable skill scores on their own model pages. 

 How do you run Chronos-3? 

 Install with pip install "chronos-forecasting>=3.0" . Load Chronos3Pipeline.from_pretrained("amazon/chronos-3-base", device_map="cuda") . Then call predict_df with a prediction length, quantiles and an optional aggregation such as "max" . 

 Text steering needs the [text] extra and a BedrockTranslator . That path calls Claude on Amazon Bedrock and requires AWS credentials. The 1.2GB Qwen3 encoder downloads on first use. 

 Key Takeaways 

 Chronos-3 ships 5 Apache 2.0 sizes, 25M to 1.5B parameters. 

 Text notes cut forecast error about 30% on fev-text. 

 Steering is about 12x faster and 98% cheaper than LLM revision. 

 Base is within 0.5 points of Large and beats Chronos-2 on 90% of tasks. 

 Context jumps to 32,768 steps; fine-tuning is not out yet. 

 Check out the model card , GitHub repo , fev-text benchmark and Amazon Science blog post . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Amazon Releases Chronos-3, a 1.5B Time Series Model Steered by Text appeared first on MarkTechPost .
