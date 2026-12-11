---
id: "d75e33694ad516ab"
title: "Researcher Runs Alibaba’s Massive 235B AI Model On A PC With Just 32 GB Of RAM And No GPU Acceleration, Using An Ordinary SSD"
url: "https://wccftech.com/researcher-runs-alibabas-massive-235b-ai-model-on-a-pc-with-just-32-gb-of-ram-and-no-gpu-acceleration-using-an-ordinary-ssd"
link: "https://wccftech.com/researcher-runs-alibabas-massive-235b-ai-model-on-a-pc-with-just-32-gb-of-ram-and-no-gpu-acceleration-using-an-ordinary-ssd"
source: "Wccftech"
domain: "wccftech.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-11T03:28:00Z"
published_date: "2026-12-11"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Sebastian Castellanos"]
language: "en"
summary: "A researcher ran Alibaba's massive 235B Qwen3 AI model on a PC with just 32 GB of RAM using an NVMe SSD and no GPU acceleration."
tags: []
orgs: ["Alibaba", "Google", "Microsoft", "Nvidia", "Intel"]
topics: ["models & research", "business & funding", "chips & infrastructure"]
content_source: "fulltext"
word_count: 428
paywalled: false
image: "http://www.bing.com/th?id=ONUT.YyU5lFXRHZd4BA0Pm9XfWA&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Researcher Runs Alibaba’s Massive 235B AI Model On A PC With Just 32 GB Of RAM And No GPU Acceleration, Using An Ordinary SSD

Wccftech · Sebastian Castellanos · 2026-12-11

Running some of the largest AI models locally typically requires expensive hardware and enormous amounts of memory. However, an independent researcher has demonstrated that even Alibaba's massive Qwen3-235B-A22B can run on a relatively ordinary desktop PC equipped with just 32 GB of RAM, using an NVMe SSD to overcome its memory limitations.
A 133 GB AI Model Running On A PC With Just 32 GB Of RAM? It's Possible, But There's A Catch
In a research paper published on arXiv, researcher Shriniwas Ramesh Suram details how he managed to run Alibaba's 235-billion-parameter AI model on a Windows 11 PC powered by an Intel Core i9-12900 processor, 32 GB of system memory, and an NVMe SSD. Interestingly, the system's NVIDIA GeForce RTX 3070 remained completely idle throughout the experiment.
Even after reducing the model's precision to save memory through a technique known as 4-bit quantization, its files occupied a whopping 133 GB.
So, how did the researcher get around this limitation?
The answer lies partly in Qwen3's Mixture-of-Experts (MoE) architecture. Rather than using all 235 billion parameters simultaneously, the model activates approximately 22 billion for each token it generates.
By selectively loading the required portions of the model from the SSD and retaining frequently needed data in RAM, the researcher achieved a peak memory footprint of just 16.70 GiB for the AI process.
Unfortunately, the model generated just 0.38 tokens per second at best. At that speed, generating a 500-word response could take roughly half an hour, excluding the time spent processing the initial prompt.
SSDs Could Help Bring Bigger AI Models To Consumer PCs, But They Cannot Replace Fast Memory Just Yet
The research also highlights why accelerating such a setup is particularly challenging. As an AI model generates text, the portions it needs can change considerably, making it difficult to predict which data should be loaded into memory beforehand.
In other words, getting a massive AI model to run on affordable hardware is one thing; making it fast enough for everyday use is another entirely.
We've previously covered Microsoft's efforts to enable multiple Windows PCs to collectively run massive AI models, with the company demonstrating approximately 18.5 tokens per second using the very same Qwen3 model across interconnected systems.
While the SSD-based approach is considerably slower, it illustrates another potential avenue for making large-scale local AI more accessible, particularly amid the ongoing memory shortage.
For now, however, users looking for a responsive local AI experience are likely better served by smaller models, such as Alibaba's recently released Qwen4-35B-A3B.
See more of Wccftech on Google Add to favorites
