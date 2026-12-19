---
id: "af308dd2e69d851d"
title: "Google DeepMind Releases EmbeddingGemma for Biomedicine Embedding Model"
url: "https://marktechpost.com/2026/12/18/google-deepmind-embeddinggemma-for-biomedicine-open-medical-embedding-model"
link: "https://marktechpost.com/2026/12/18/google-deepmind-embeddinggemma-for-biomedicine-open-medical-embedding-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-18T14:43:28Z"
published_date: "2026-12-18"
collected_at: "2026-12-19T13:03:05Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Google DeepMind has released EmbeddingGemma for Biomedicine , an open multimodal embedding model for health AI developers. It maps medical images, clinical text and single-cell gene expression into 1 shared vector space. The model runs on hospital servers, workstations or fully offline , so sensitive records stay local. For teams building medical search, classification or RAG, it replaces…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Google", "Hugging Face", "Nvidia", "Apple"]
topics: ["models & research", "health & science", "agents & coding", "products & launches"]
content_source: "summary"
word_count: 938
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google DeepMind Releases EmbeddingGemma for Biomedicine Embedding Model

MarkTechPost · Asif Razzaq · 2026-12-18

Google DeepMind has released EmbeddingGemma for Biomedicine , an open multimodal embedding model for health AI developers. It maps medical images, clinical text and single-cell gene expression into 1 shared vector space. The model runs on hospital servers, workstations or fully offline , so sensitive records stay local. For teams building medical search, classification or RAG, it replaces several single-modality encoders with 1 compact checkpoint. 

 TL;DR 

 Size: 740M total checkpoint. 440M active for text + images, 270M for text only. 8,192-token context. 

 Runs on: NVIDIA L4, A100 or H100, TPU v5e/v5p, Apple Silicon via MLX, or CPU in float32. About 880 MB in bfloat16 for text + images. On-device builds start under 200 MB. 

 Performance: Wins 32 of 33 primary biomedical benchmarks in Google’s own evaluation. 

 Best: 98.49 Recall@5 on longitudinal FHIR EHR retrieval (MedSigLIP: 62.19). 

 Worst: 86.00 on VinDr-Mammo breast density, behind MedSigLIP’s 87.10. General MTEB slips to 59.31 from 61.36. 

 What is EmbeddingGemma for Biomedicine? 

 EmbeddingGemma for Biomedicine is a Google DeepMind model that turns scans, notes and gene profiles into vectors. It is fine-tuned from EmbeddingGemma 2 , which is built on Gemma 4. It ships in the Health AI Developer Foundations (HAI-DEF) collection. 

 Training data spans histopathology, radiology, mammography, ophthalmology, dermatology, literature, EHR text and single-cell transcriptomics. About 5% is general-domain data, drawn from 29 audited corpora per the model card . 

 How does the architecture work? 

 The unified checkpoint holds 3 encoders. The text model has 270M parameters (130M backbone plus 140M embedder). A 170M vision encoder and 300M audio encoder complete it. The audio encoder is inherited unchanged from EmbeddingGemma 2 and is not adapted for medicine. 

 The backbone is a 24-layer bidirectional encoder with mean pooling and a 512 to 768 projection. Outputs are 768-dimensional, L2-normalized vectors. 

 Images: 280 soft tokens by default, configurable from 70 to 1,120, with native aspect ratios kept. 

 Context: 8,192 tokens shared by text and images. That fits a full radiology report or 4-view mammogram. 

 Single-cell: Up to 2,048 genes per profile, capped at 6,400 tokens. 

 Matryoshka: Trained at 512 and 256 dimensions. The 33-task biomedical mean moves from 65.46 at 768d to 64.78 at 256d. Untrained 128d falls to 61.20. 

 How does it perform on benchmarks? 

 Google compares it with its base model and MedSigLIP , an 800M dual encoder (400M vision plus 400M text). All scores below are self-reported in the model card. 

 Radiology: CheXpert zero-shot AUROC is 88.80 vs 87.17 for MedSigLIP. NIH ChestX-ray14 hits 81.56 vs 70.20. 

 Image-to-report retrieval: MIMIC-CXR Recall@5 reaches 49.96, against 13.66 for MedSigLIP. 

 Mammography: VinDr mass and calcification zero-shot AUROC is 87.04 vs 68.83. 

 Clinical text: PubMed synthetic QA Recall@1 is 88.03, versus 16.21 for MedSigLIP. 

 Single-cell: Human cell-type AUPR is 86.07 vs 77.71 for the scFoundation baseline. 

 It wins 26 of 27 imaging and clinical text tasks against MedSigLIP. The exception is the VinDr-Mammo breast density linear probe: 86.00 vs 87.10. 

&&

 Does it improve RAG with MedGemma 2? 

 Yes, across Google’s 10 RAG benchmarks with MedGemma 2 as the generator. On longitudinal FHIR health-record QA, accuracy jumps from 10.76 closed-book to 95.00 using the top 5 retrieved records. Feeding all relevant records sets a 97.40 upper bound. 

 On PubMedQA, retrieval lifts accuracy from 54.80 to 71.60. The base EmbeddingGemma 2 retriever scored slightly higher there, at 72.00. 

 How do you deploy it? 

 Weights are on Hugging Face (gated), Kaggle and Model Garden on the Gemini platform. Supported runtimes include Transformers, Sentence Transformers, vLLM, SGLang, MLX, llama.cpp GGUF and Ollama . On-device builds use LiteRT-LM . 

 In bfloat16, memory is about 550 MB text-only, 880 MB with vision and 1.5 GB in full. Use bfloat16 or float32, since float16 can produce NaN values. In Sentence Transformers, pass audio_config: None to skip the audio encoder. Quickstart and fine-tuning notebooks are on GitHub . 

 How does it compare with other biomedical embedders? 

 Feature EmbeddingGemma for Biomedicine EmbeddingGemma 2 MedSigLIP scFoundation Total params 740M 740M 800M 100M Active params 440M (text + vision), 270M (text) 270M text-only minimum 400M vision + 400M text 100M Context 8,192 tokens 8K tokens 64 text tokens, 448×448 images 19,264 genes Output dims 768 (MRL 512, 256) 768 (MRL 512, 256, 128) Not disclosed Not disclosed Modalities Medical images, clinical text, single-cell Text, code, images, video, audio Medical images, text Single-cell transcriptomics License HAI-DEF Terms of Use Apache 2.0 HAI-DEF Terms of Use Not disclosed Smallest footprint Under 200 MB on-device About 191 MB RAM (text, quantized) Not disclosed Not disclosed CheXpert zero-shot AUROC* 88.80 49.26 87.17 N/A FHIR EHR Recall@5* 98.49 87.55 62.19 N/A Human cell-type AUPR* 86.07 50.27 N/A 77.71 

 *Google-run evaluations reported in the EmbeddingGemma for Biomedicine model card . 

 Key Takeaways 

 1 open model embeds X-rays, notes and single-cell data in 1 space. 

 440M active parameters beat the 800M MedSigLIP on 26 of 27 tasks. 

 FHIR record QA jumps from 10.76 to 95.00 with retrieval. 

 On-device builds start under 200 MB and run offline. 

 Check out the model card , Hugging Face weights , GitHub notebooks and the official blog post . For background, see our earlier coverage of Lyria 3 . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Google DeepMind Releases EmbeddingGemma for Biomedicine Embedding Model appeared first on MarkTechPost .
