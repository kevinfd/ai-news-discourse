---
id: "9e9619e03b3b0cf5"
title: "Mistral AI Releases Mistral Multimodal Embed, a 1.2B Open Embedder"
url: "https://marktechpost.com/2026/12/01/mistral-ai-releases-mistral-multimodal-embed-clipstral"
link: "https://marktechpost.com/2026/12/01/mistral-ai-releases-mistral-multimodal-embed-clipstral"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-01T16:09:13Z"
published_date: "2026-12-01"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Mistral AI released Mistral Multimodal Embed , codenamed Clipstral. It is a 1.24B-parameter open-weight model for images, videos and multilingual text. All 3 input types land in one shared embedding space. The weights ship under Apache 2.0, with inference code and a technical report . For developers, one encoder now covers text-to-image search, text-to-video search, zero-shot classification and…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Embedding Model", "Guardrail", "Harness", "Language Model", "OCR", "Staff"]
orgs: ["Mistral", "Nvidia", "Alibaba", "Google", "Meta"]
topics: ["models & research", "chips & infrastructure", "search & media", "agents & coding"]
content_source: "summary"
word_count: 1043
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Mistral AI Releases Mistral Multimodal Embed, a 1.2B Open Embedder

MarkTechPost · Asif Razzaq · 2026-12-01

Mistral AI released Mistral Multimodal Embed , codenamed Clipstral. It is a 1.24B-parameter open-weight model for images, videos and multilingual text. All 3 input types land in one shared embedding space. The weights ship under Apache 2.0, with inference code and a technical report . For developers, one encoder now covers text-to-image search, text-to-video search, zero-shot classification and deduplication. 

 TL;DR 

 Size: 1.24B parameters (409M vision, 50M video, 783M text). No fixed text context limit. 1,024-dim embeddings. 

 Runs on: A single NVIDIA H100 or H200, on-premise or in a VPC. The model card also tests CPU in float32. No minimum VRAM is published. 

 Performance: Leads all open models up to 4B on image and video retrieval, and is second on classification. 

 Best: 80.2 mean R@1 on image retrieval across 6 benchmarks (Qwen3-VL-Embedding-2B: 77.5). 

 Worst: 40.3% on V* fine-detail classification, where chance is 36.0% and humans reach 98.6%. 

 What is Mistral Multimodal Embed? 

 Mistral Multimodal Embed is a dual-encoder embedding model from Mistral AI. It maps images, videos and text into one vector space. Every input becomes an L2-normalized, 1,024-dimension vector, per the model card . A dot product between 2 vectors therefore equals their cosine similarity. Search, classification and deduplication reduce to a nearest-neighbour lookup. 

 An image and a caption is not encoded jointly, but you can average embeddings for late fusion. 

 How does Clipstral work? 

 Vision tower (409M): A 24-layer ViT with patch size 14 and 2D rotary embeddings. It reads images at native resolution and aspect ratio, then max-pools patch tokens into one vector. 

 Video encoder (50M): Each of 16 evenly spaced frames passes through the same ViT. A 4-layer transformer with 3D rotary embeddings then attends across all patches of all frames. 

 Text tower (783M): A 14-layer causal transformer with a 131k-entry multilingual tokenizer. The embedding is read at the end-of-sequence token. 

 Training ran in 2 contrastive stages. First, the vision and text towers learned from image-text pairs. Next, a video stage aligned the spatio-temporal encoder, followed by fine-tuning on mixed image and video data. Mistral team states that video training improved image scores rather than hurting them. 

 The research team’s ablation supports the patch-level video design. At matched compute, joint patch tokens scored 62.9 on video retrieval. A per-frame variant scored 60.7. 

 How does it score on benchmarks? 

 Mistral tested 37 zero-shot benchmarks: 6 image retrieval, 18 image classification, 5 video retrieval and 8 video classification. It compared 13 open-weight encoders up to 4B, plus Qwen3-VL-Embedding-8B as a reference. Each model kept its best score across 4 resolutions and 3 transforms. All scores below are self-reported by Mistral. 

 Image retrieval: 80.2 mean R@1, first among models up to 4B. Qwen3-VL-Embedding-2B scores 77.5. 

 Video retrieval: 64.0 mean R@1, also first. Qwen3-VL-Embedding-2B scores 61.9. 

 Image classification: 79.2 top-1, second to Meta’s PE-Core-G at 81.6. 

 Video classification: 57.0 top-1, just behind Qwen3-VL-Embedding-2B at 57.8. 

 Long captions: 71.2 mean R@1 across DOCCI, ActivityNet Captions, PVD and DiDeMo. 

 The 8B Qwen reference still leads retrieval, at 82.7 on images and 66.2 on video. 

 Multilingual retrieval is the clearest gap. On XM3600 across 36 languages, Clipstral scores 59.7 R@1. The report lists PE-Core-G at 14.8 on the same test. English alone scores 57.8. 

 Resolution barely matters: video R@1 moves only between 62.9 and 63.8 across tested resolutions. PE-Core-L, by contrast, drops from 55.2 to 38.2 at 1036 px. 

 &&&

 Mistral Multimodal Embed vs Qwen3-VL-Embedding-2B, EmbeddingGemma 2 and PE-Core-G 

 Feature Mistral Multimodal Embed Qwen3-VL-Embedding-2B EmbeddingGemma 2 PE-Core-G Developer Mistral AI Alibaba Qwen Google DeepMind Meta Parameters 1.24B 2B 440M (text + vision), 740M full 1.88B vision + 0.47B text Embedding dim 1,024 64 to 2,048 (MRL) 768 (MRL to 128) 1,280 Text context No fixed limit 32K 8K 72 tokens Modalities Text, image, video Text, image, screenshot, video, mixed Text, code, image, video, audio Image, text (video evals reported) Languages Multilingual (36 evaluated) 30+ 100+ Not disclosed License Apache 2.0 Apache 2.0 Apache 2.0 Apache 2.0 Image retrieval R@1 ( Mistral eval ) 80.2 77.5 75.8 71.0 Video retrieval R@1 (Mistral eval) 64.0 61.9 61.0 60.9 Image classification top-1 (Mistral eval) 79.2 69.5 69.0 81.6 Video classification top-1 (Mistral eval) 57.0 57.8 49.9 55.1 Vendor’s own headline score XM3600: 59.7 R@1 MMEB-V2: 73.2 MMEB v2 Image: 57.28 ImageNet-1k zero-shot: 85.4 Hardware Single H100/H200; CPU tested Not disclosed Consumer GPUs, CPUs, laptops, mobile Not disclosed 

 Rows marked “Mistral eval” come from Mistral’s harmonized protocol and are self-reported. Mistral lists Qwen3-VL-Embedding-2B at 2.13B, EmbeddingGemma 2 at 0.44B and PE-Core-G at 2.42B. Other rows use each vendor’s own page. 

 How do you deploy Mistral Multimodal Embed? 

 Mistral team states that Clipstral runs on a single NVIDIA H100 or H200 GPU , on-premise or in a VPC. The model was tested on CPU in float32 and NVIDIA GPUs in bfloat16. It supports transformers 4.57 through 5.23 and loads with trust_remote_code=True . 

 The model exposes get_text_features , get_image_features and get_video_features . Default preprocessing resizes the longer image side to 448 px and keeps aspect ratio. Videos use 16 frames at 224 px. 

 Mistral’s docs mark the model as generally available, version 1.0. They publish no price, API model ID or GPU memory figure. Fine-tuning for domain retrieval runs through Mistral Forge. The Hub already lists 10 community quantizations. Mistral also hosts interactive demos . 

 Key Takeaways 

 Clipstral is a 1.24B Apache 2.0 embedder for images, video and multilingual text. 

 It leads open models up to 4B on image (80.2) and video (64.0) retrieval. 

 It reaches 59.7 R@1 across 36 languages on XM3600. 

 Classification is second place, and fine detail stays weak (40.3% on V*). 

 It runs on 1 H100 or H200, with no API pricing published yet. 

 Check out the technical report , the model card and the GitHub repo . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Mistral AI Releases Mistral Multimodal Embed, a 1.2B Open Embedder appeared first on MarkTechPost .
