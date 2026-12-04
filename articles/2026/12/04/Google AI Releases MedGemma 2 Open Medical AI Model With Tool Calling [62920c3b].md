---
id: "62920c3b5bd50228"
title: "Google AI Releases MedGemma 2: Open Medical AI Model With Tool Calling"
url: "https://marktechpost.com/2026/12/04/google-medgemma-2-open-medical-model"
link: "https://marktechpost.com/2026/12/04/google-medgemma-2-open-medical-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-04T08:17:08Z"
published_date: "2026-12-04"
collected_at: "2026-12-04T13:04:28Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Google has released MedGemma 2 , which it calls its most advanced open model for health AI developers. MedGemma 2 is an open medical model family from Google, built on Gemma 4, that reads clinical text, images, and records and calls tools. It ships in 2 sizes: a 26B Mixture-of-Experts model for servers and a compact E4B model for phones and laptops. The practical shift is from medical Q&A to…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Google", "Hugging Face"]
topics: ["models & research", "health & science", "agents & coding", "products & launches"]
content_source: "summary"
word_count: 985
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google AI Releases MedGemma 2: Open Medical AI Model With Tool Calling

MarkTechPost · Asif Razzaq · 2026-12-04

Google has released MedGemma 2 , which it calls its most advanced open model for health AI developers. MedGemma 2 is an open medical model family from Google, built on Gemma 4, that reads clinical text, images, and records and calls tools. It ships in 2 sizes: a 26B Mixture-of-Experts model for servers and a compact E4B model for phones and laptops. The practical shift is from medical Q&A to agentic workflows. Think FHIR record queries, guideline-based score code, and answers that cite their sources. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 26B MoE (25.2B total, 3.8B active) and E4B (about 8B total, 4.5B effective). Validated at 128K context; the 26B architecture supports up to 256K. 

 Runs on: 26B needs ~58 GB in BF16 (80 GB+ GPU recommended). E4B needs ~18 GB in BF16, or ~4 to 5 GB as a 4/8-bit LiteRT-LM build on phones, tablets, and laptops. 

 Performance: Beats its Gemma 4 base on agentic, EHR, and grounding tests at both sizes (self-reported). 

 Best: 86.3% success on MedAgentBench (26B), vs 81.3 for Gemma 4 26B. 

 Worst: 23.2 on MedCaseReasoning (E4B) and 26.5 F1 on AgentEHR rare cases (26B). 

 What is MedGemma 2? 

 MedGemma 2 succeeds MedGemma 1 and MedGemma 1.5 . Google team states that MedGemma models have been downloaded more than 10 million times since 2025. Developers have published over 1,000 derivative models. The foundational research appears in Nature Medicine . 

 Weights are on Hugging Face . They use the HAI-DEF Terms of Use , not the Apache 2.0 license of Gemma 4 . 

 How does MedGemma 2 work? 

 The 26B model reuses the Gemma 4 26B A4B Mixture-of-Experts design. The model card lists 25.2B total parameters and 3.8B active per token. It has 30 layers and 128 routed experts, with 8 active plus 1 shared. A ~550M vision encoder handles images, 3D volumes, and video. 

 E4B is a dense model. It holds about 8B parameters including per-layer embeddings, with 4.5B effective. It adds a ~300M audio encoder. Only E4B accepts medical dictation audio, at 16 kHz and up to 30 seconds. 

 Both sizes output text only. Covered image types include radiology, histopathology, dermatology, and ophthalmology. 

 What are the agentic features? 

 The Google research team lists 3 clinician-facing capabilities: 

 Patient records: queries and reasons over EHRs using FHIR . 

 Clinical scores: writes code for guideline-based scores, which developers run in their own secure environment. 

 Citations: searches PubMed or hospital protocols and cites source passages so clinicians can verify answers. 

 How does MedGemma 2 perform on benchmarks? 

 All figures below are self-reported on the model card , with thinking mode enabled. 

 Agentic tool use. The 26B model reaches 86.3% on MedAgentBench, vs 81.3 for Gemma 4 26B. On MedCalc-Bench Verified it scores 72.8 vs 66.2. E4B scores 53.3 on MedAgentBench and 59.1 on MedCalc-Bench Verified. Gemma 4 E4B scores 48.7 and 37.9. 

 Medical text (E4B only). E4B scores 82.3 on MedQA (4-option). MedGemma 1.5 4B scores 69.1 and Gemma 4 E4B scores 74.0. 

 Records and grounding. E4B scores 95.6 on EHRQA over FHIR, vs 38.0 for MedGemma 1.5 4B. On Google’s internal Grounded Clinical QA set, 26B scores 95.6. 

 Imaging. The 26B model posts 89.8 macro F1 on MIMIC-CXR. On Chest ImaGenome anatomy boxes it reaches 54.2 IoU, vs 34.1 for Gemma 4 26B. 

&&

 How do you run MedGemma 2 locally? 

 Google’s get-started guide lists memory needs per build: 

 26B MoE, BF16: ~58 GB inference memory, 80 GB+ hardware recommended. 

 E4B, BF16: ~18 GB, 24 GB+ recommended. 

 E4B LiteRT-LM (4/8-bit): ~4 to 5 GB, 12 GB+ device memory. 

 Runtimes include Transformers, vLLM, LiteRT-LM , llama.cpp , Ollama , Unsloth , and MLX . The ggml-org Q4_K_M GGUF of the 26B model is 17.5 GB. Google Cloud users can deploy through Model Garden . 

 Field use is already underway. Jacaranda Health fine-tuned MedGemma for its PROMPTS maternal health SMS service in Tanzania. AIIMS New Delhi is adapting it for outpatient triage and dermatology screening. 

 MedGemma 2 vs competitors 

 Feature MedGemma 2 26B MedGemma 2 E4B Gemma 4 26B A4B MedGemma 1.5 4B gpt-oss-20b Total params 25.2B ~8B (incl. PLE) 25.2B 4B class 20.9B Active / effective 3.8B 4.5B 3.8B Dense 3.6B Context 128K validated (256K arch.) 128K validated 256K Not disclosed 128K License HAI-DEF HAI-DEF Apache 2.0 HAI-DEF Apache 2.0 Inputs Text, images, volumes, video + audio Text, image Text, 2D/3D images, WSI Text only Memory (BF16) ~58 GB ~18 GB Not disclosed Not disclosed Not disclosed MedAgentBench 86.3 53.3 81.3* No native tools Not disclosed MedCalc-Bench Verified 72.8 59.1 66.2* No native tools Not disclosed MedQA (4-op) Not reported 82.3 Not reported 69.1* Not disclosed MIMIC-CXR macro F1 89.8 86.3 84.9* 89.5* Not applicable (text only) Native tool calling Yes Yes Yes No Yes 

 *Scores for Gemma 4 26B and MedGemma 1.5 4B come from Google’s MedGemma 2 model card evaluations. 

 Key Takeaways 

 MedGemma 2 ships as a 26B MoE (3.8B active) and an offline E4B. 

 26B hits 86.3 on MedAgentBench, 5 points over Gemma 4 26B. 

 Native FHIR queries, score code, and citations target clinician oversight. 

 E4B runs in ~4 to 5 GB as a LiteRT-LM build. 

 Weak spots: hard case reasoning and some 4B imaging regressions. 

 Check out the model card , the Hugging Face collection , the get-started guide , and the Google blog post . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Google AI Releases MedGemma 2: Open Medical AI Model With Tool Calling appeared first on MarkTechPost .
