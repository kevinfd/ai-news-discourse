---
id: "00707ec3f2321f85"
title: "Google DeepMind Releases CellGemma, an Open Model for Cell Drug Response"
url: "https://marktechpost.com/2026/12/01/google-deepmind-cellgemma-open-model-cell-response"
link: "https://marktechpost.com/2026/12/01/google-deepmind-cellgemma-open-model-cell-response"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-02T06:54:35Z"
published_date: "2026-12-02"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Google DeepMind and Google Research have released CellGemma , an open biological foundation model for perturbation prediction. CellGemma is a Google DeepMind model that predicts cell responses to drugs, cytokines and CRISPR edits. It is built on Gemma 4 E4B and ships under Apache 2.0. \n\n TL;DR \n\n Size: 8B total parameters with embeddings, 4.5B effective. 16K token context. \n\n Runs on: a single…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Harness", "Language Model", "Large Language Model", "Machine Learning", "New Releases", "Staff"]
orgs: ["Google", "Hugging Face"]
topics: ["models & research", "health & science", "chips & infrastructure", "products & launches"]
content_source: "summary"
word_count: 975
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google DeepMind Releases CellGemma, an Open Model for Cell Drug Response

MarkTechPost · Asif Razzaq · 2026-12-02

Google DeepMind and Google Research have released CellGemma , an open biological foundation model for perturbation prediction. CellGemma is a Google DeepMind model that predicts cell responses to drugs, cytokines and CRISPR edits. It is built on Gemma 4 E4B and ships under Apache 2.0. 

 TL;DR 

 Size: 8B total parameters with embeddings, 4.5B effective. 16K token context. 

 Runs on: a single workstation GPU. Full bf16 needs about 18 GB VRAM. 4-bit loading fits a 16 GB T4 (not formally benchmarked). 

 Performance: beats a mean-shift baseline on all 32 held-out splits across 10 datasets (Pearson Δ). 

 Best: 0.76 Pearson Δ on Tahoe, unseen perturbation and cell line (baseline 0.56). 

 Worst: 0.15 Pearson Δ on L1000, unseen cell line (baseline 0.13). 

 What is CellGemma? 

 CellGemma is a non-conversational model . It does not chat or answer questions. It reads a cell and a treatment, then predicts how gene expression shifts. 

 The launch post states that it was trained on more than 564 million cell states. It covers small molecules, cytokines, CRISPR perturbations and patient tumor treatments. It can also model combinations of genetic changes. 

 How does CellGemma work? 

 Each cell becomes a ‘cell sentence.’ The model card states that the tokenizer adds about 20K human protein-coding gene symbols. Each gene is therefore a single token. 

 The prompt carries 4 parts: 

 a fixed preamble describing the task 

 the perturbation, for example drug name, SMILES string and concentration 

 the baseline cell, as its top 1,000 expressed genes ( Source: ) 

 a dataset-wide mean-shift prediction ( Mean Global prediction: ) 

 CellGemma then works in 2 stages : 

 Stage 1: the Gemma 4 E4B checkpoint outputs ranked residual genes, tagged +GENE (up) or -GENE (down). 

 Stage 2: a dataset-specific ExpressionDecoder, a small MLP, turns those tokens into expression and log-fold-change vectors. 

 The key idea is the residual. The model does not relearn the average drug effect. It predicts only how this cell departs from it. The blog says drugs are described by molecular structure, and gene or cytokine targets by local protein networks. 

 It inherits E4B’s hybrid attention : 42 layers and 512-token sliding windows mixed with global attention. The vocabulary is about 282K tokens. 

 How well does CellGemma perform? 

 Google team reports Pearson Δ across 10 datasets and 32 held-out splits . The only comparison on the card is a mean-shift baseline. CellGemma beats it on every split. 

 Dataset / split CellGemma Mean-shift baseline Tahoe, unseen perturbation 0.56 0.26 Tahoe, unseen perturbation and cell 0.76 0.56 EmeraldBay, unseen perturbation 0.25 0.05 Norman, both genes seen 0.74 0.53 TISCH, cross-study 0.28 0.05 VCC, unseen perturbation 0.16 0.11 Norman, one gene seen 0.49 0.46 L1000, unseen cell line 0.15 0.13 

 The research blog frames this as nearly 50% more true biological signal than a simple average. It also says CellGemma alone beat the population average on all 32 evaluations in its study. Scores for those other models are not published on the blog or model card. Treat all numbers as self-reported. 

 The margins vary widely. Gains are large on unseen drugs in Tahoe and EmeraldBay. They are thin on L1000 cell-line transfer and Norman single-seen combinations. 

&&&

 What did the CAR T experiment show? 

 Academic partners tested CellGemma’s screening output in living cancer cells . The goal was making antigen-low tumor cells visible to CAR T cells that target GPNMB. 

 The team ran over 1 million virtual simulations. 

 These covered a genome-wide screen of nearly 20,000 genes and 15,000 drugs. 

 Lab tests used thyroid cancer cell lines with low or undetectable GPNMB. 

 Several prioritized drugs raised GPNMB protein levels. 

 Drug pretreatment plus GPNMB CAR T cells eliminated the tumor cells. CAR T cells alone could not. 

 How does CellGemma compare to other cell models? 

 Feature CellGemma C2S-Scale 27B Arc State Developer Google DeepMind, Google Research Yale, Google Research, Google DeepMind Arc Institute Base Gemma 4 E4B (dense) Gemma 2 27B Custom transformer ( SE + ST ) Parameters 8B total, 4.5B effective 27B SE-600M: 0.7B ; ST: Not disclosed Training cells 564M+ cell states 57M+ cells ~170M observational, 100M+ perturbational Context 16K tokens Not disclosed Not applicable Perturbations Drugs, cytokines, CRISPR, clinical Perturbation prediction listed as validated task Drugs, cytokines, genetic License Apache 2.0 CC-BY-4.0 (weights) Non-commercial Hardware ~18 GB VRAM bf16 ( docs ) Not disclosed (local GPU examples) Not disclosed Pearson Δ on CellGemma’s 32 splits Reported Not disclosed Not disclosed 

 How do you run CellGemma? 

 Weights, decoders and helper files sit on Hugging Face . Google also provides a Colab notebook , a browser demo and Google AI Studio access. 

 The inference docs list practical settings: 

 Full bf16 needs roughly 18 GB of VRAM. 

 On a 16 GB T4, load in 4-bit with bitsandbytes. 

 Sampling temperature is 0.7, so gene lists vary across runs. 

 Use MAX_NEW_TOKENS=8192 to match the model card benchmarks. 

 Keep the prompt fixed. Rewording, system prompts or a think token can degrade output. 

 Key Takeaways 

 CellGemma is a 4.5B-effective Gemma 4 model for cell perturbation prediction. 

 It beats a mean-shift baseline on all 32 held-out splits. 

 Full bf16 runs in about 18 GB VRAM on 1 GPU. 

 A virtual screen found drugs that sensitized thyroid cancer cells to CAR T. 

 No head-to-head scores against State or C2S-Scale are published yet. 

 Check out the model weights , model card , Colab and launch blog . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Google DeepMind Releases CellGemma, an Open Model for Cell Drug Response appeared first on MarkTechPost .
