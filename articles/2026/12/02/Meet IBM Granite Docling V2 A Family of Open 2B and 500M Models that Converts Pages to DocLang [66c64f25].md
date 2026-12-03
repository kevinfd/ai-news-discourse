---
id: "66c64f2533b3042d"
title: "Meet IBM Granite Docling V2: A Family of Open 2B and 500M Models that Converts Pages to DocLang"
url: "https://marktechpost.com/2026/12/02/ibm-granite-docling-v2-doclang-document-conversion"
link: "https://marktechpost.com/2026/12/02/ibm-granite-docling-v2-doclang-document-conversion"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-02T13:17:04Z"
published_date: "2026-12-02"
collected_at: "2026-12-03T13:06:55Z"
authors: ["Michal Sutter"]
language: "en"
summary: "IBM’s Docling team just released Granite Docling V2 . Granite Docling V2 is a family of 2 open vision-language models, sized 2B and 500M. Each one turns a page image into a fully structured document in a single pass. The output is DocLang , an open markup that keeps element type, page position and reading order. For RAG and agent builders, that replaces a stitched OCR and layout stack with 1…"
tags: ["Agentic AI", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning", "New Releases"]
orgs: ["IBM", "Apple", "Nvidia", "Hugging Face"]
topics: ["models & research", "agents & coding"]
content_source: "summary"
word_count: 892
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Meet IBM Granite Docling V2: A Family of Open 2B and 500M Models that Converts Pages to DocLang

MarkTechPost · Michal Sutter · 2026-12-02

IBM’s Docling team just released Granite Docling V2 . Granite Docling V2 is a family of 2 open vision-language models, sized 2B and 500M. Each one turns a page image into a fully structured document in a single pass. The output is DocLang , an open markup that keeps element type, page position and reading order. For RAG and agent builders, that replaces a stitched OCR and layout stack with 1 small model. Both models ship under Apache 2.0 . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 2B model has 2.48B parameters with its output head; the 500M has 0.54B . vLLM examples use a 32,768-token max length. 

 Runs on: 1 H100 80GB (IBM’s test rig), Apple silicon via MLX (8-bit about 4 GB), vLLM, Transformers. 

 Performance: the 2B scores 95.8 content accuracy across 20,502 pages, ahead of every model IBM tested. 

 Best: 98.2 on DocLayNet v1 and olmOCR-Bench (2B). 

 What is Granite Docling V2? 

 Granite Docling V2 succeeds SmolDocling and Granite-Docling 258M . It shipped with Granite Vision 5.0 4B and Granite Embedding 748M Vision R2. Granite Docling converts the page. Granite Vision extracts data from complex visuals. Granite Embedding Vision makes the result searchable. 

 How does DocLang differ from Markdown or HTML? 

 Markdown and HTML drop layout and element types. DocLang keeps each element’s type, position and reading order. It covers headings, nested lists, tables with full cell structure, formulas, code and captioned pictures. Each tag and location is a single token, so pages need fewer tokens and convert faster. DocLang converts losslessly to Markdown, HTML or JSON through docling-core . 

 What is inside the 2B and 500M models? 

 The 2B pairs a 414M SigLIP2 vision encoder with a 1,460M Granite 4.0 decoder. A 55M connector uses pixel shuffle and DeepStack. 3 multi-token prediction (MTP) heads add 208M, used only for speculative decoding. 

 The 500M builds on Granite 4.0 350M. It adds a 0.1M-parameter density router. The router scores each page and assigns 64 vision tokens per tile, or 256 for dense pages. On OmniDocBench, 428 of 1,649 pages (26%) took the dense route. 

 The research team describes 4 training stages. They are captioning alignment, document pre-training, supervised fine-tuning and RL with verifiable rewards. 

 How do you prompt Granite Docling V2? 

 The prompt <doclang> converts a full page. Bracketed tasks limit the output: <ocr> , <table> , <formula> , <picture> , <code> , <layout> and <detailed> . Tasks combine freely, and the model decodes nothing else. It also works on cropped single elements. 

 How does Granite Docling V2 perform on benchmarks? 

 IBM scores content as 1 minus normalized edit distance, pooled over 20,502 pages from 10 benchmarks. Results come from the Docling Benchmark Explorer . 

 Granite Docling V2 2B: 95.8 

 Granite Docling V2 500M: 94.0 

 dots.mocr (3B): 93.5 

 MinerU 2.5 Pro (1.2B): 93.0 

 Nemotron 3.5 Parse (0.6B): 91.6 

 Granite-Docling 258M: 76.7 

 Competitors still win some splits. MinerU 2.5 Pro leads OmniDocBench 1.6 at 97.2 versus 95.6 for the 2B. dots.mocr edges it on DocLayNet v1 (98.6 vs 98.2). 

&&

 How fast is it, and what hardware does it need? 

 On 1 H100 80GB, the 2B converts 10.1 pages/s with MTP and 6.8 without. The 500M reaches 18.5 pages/s with MTP, faster than Granite-Docling 258M at 12.9. Nemotron 3.5 Parse remains faster at 20.4 pages/s. 

 Install paths cover transformers>=5.23.0 , a vLLM nightly server, and MLX-VLM on Apple silicon. The MLX 8-bit build is about 4 GB versus about 6 GB in bfloat16. Faster “Flash” variants exist only in Docling for IBM watsonx. 

 Granite Docling V2 vs competitors 

 Feature Granite Docling V2 2B Granite Docling V2 500M dots.mocr MinerU2.5-Pro Nemotron 3.5 Parse Developer IBM IBM rednote-hilab OpenDataLab NVIDIA Parameters 2.48B (2.68B with MTP) 0.54B (0.58B with MTP) 3B 1.2B 0.631B License Apache 2.0 Apache 2.0 MIT Apache 2.0 OpenMDW 1.1 Output DocLang DocLang Not disclosed Markdown Text with classes and boxes Overall score (IBM eval, 20,502 pages) 95.8 94.0 93.5 93.0 91.6 OmniDocBench 1.6 (IBM eval) 95.6 93.6 96.0 97.2 92.1 RealDocBench (IBM eval) 91.3 87.5 78.8 81.5 78.0 Throughput 10.1 pages/s, 1 H100 18.5 pages/s, 1 H100 Not disclosed 2.12 pages/s, 1 A100 (vendor) 20.4 pages/s, 1 H100 (IBM test) 

 Scores and H100 throughput come from IBM’s model card . They are not comparable to public leaderboards. 

 Key Takeaways 

 2 Apache 2.0 models, 2B and 500M, convert a page to DocLang in one pass. 

 The 2B scores 95.8 across 20,502 pages, IBM’s best result. 

 The 500M hits 18.5 pages/s on 1 H100 using a density router. 

 MinerU 2.5 Pro and dots.mocr still win some individual benchmarks. 

 All scores rely on IBM’s self-revised ground truth. 

 Check out the Technical Report , 2B model , 500M model , Playground and Docling repo . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Meet IBM Granite Docling V2: A Family of Open 2B and 500M Models that Converts Pages to DocLang appeared first on MarkTechPost .
