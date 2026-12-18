---
id: "4f53b7c642df2c03"
title: "To adapt an AI model to a small device, keep its training notes concise"
url: "https://news.mit.edu/2026/to-adapt-ai-model-to-small-device-keep-training-notes-concise-1217"
link: "https://news.mit.edu/2026/to-adapt-ai-model-to-small-device-keep-training-notes-concise-1217"
source: "MIT News"
domain: "news.mit.edu"
source_type: "research"
collector: "rss"
date: "2026-12-17T21:00:00Z"
published_date: "2026-12-17"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Alex Shipps | MIT CSAIL"]
language: "en"
summary: "Imagine trying to run artificial intelligence models directly on a device with very limited computing power, like a smartphone or health wearable. It needs to respond in real-time, so instead of training it in the cloud, you have to do that on-device, where it takes up many gigabytes (GBs). The likely result is an out-of-memory error. To make training more efficient, engineers have often used a…"
tags: ["Research", "Artificial intelligence", "Mobile devices", "Energy", "Computing", "Machine learning", "Computer science and technology", "Energy efficiency", "Electrical engineering and computer science (EECS)", "Computer Science and Artificial Intelligence Laboratory (CSAIL)", "MIT Schwarzman College of Computing", "School of Engineering"]
orgs: ["Nvidia", "AMD"]
topics: ["models & research", "chips & infrastructure", "health & science", "jobs & society"]
content_source: "fulltext"
word_count: 814
paywalled: false
image: "https://news.mit.edu/sites/default/files/styles/news_article__cover_image__original/public/images/202612/MIT-csail-LARS2.jpg?itok=LHTQrmIf"
discussion_url: null
score: null
comments: null
community: null
---

# To adapt an AI model to a small device, keep its training notes concise

MIT News · Alex Shipps | MIT CSAIL · 2026-12-17

Imagine trying to run artificial intelligence models directly on a device with very limited computing power, like a smartphone or health wearable. It needs to respond in real-time, so instead of training it in the cloud, you have to do that on-device, where it takes up many gigabytes (GBs). The likely result is an out-of-memory error.
To make training more efficient, engineers have often used a technique called “parameter-efficient fine-tuning” (PEFT). It tweaks only a fraction of a model’s parameters — the values that capture patterns learned when taking in data — under the assumption that fewer updates mean less memory usage. But that’s not exactly the case, according to new research from a team at MIT’s Computer Science and Artificial Intelligence Laboratory (CSAIL) and Harvard University.
The issue, the argue, is that the models write out all their mental notes during training. As a large language model (LLM) is learning from different data, it uses something called “intermediate activation storage” to essentially describe its extensive calculations in a hidden place. During these moments, memory usage peaks sharply, so CSAIL engineers developed the “Low-memory Activation Rank Subspace” (LARS) method, which pools those details into something more concise, instead of stashing every calculation. The approach uses only 77 percent of an LLMs’ memory footprint on GPUs, and about 53 percent on CPUs, compared to top PEFT techniques.
“Imagine you’re attending a lecture,” says Irene Tenison, MIT electrical engineering and computer science (EECS) PhD student and CSAIL researcher. “And instead of summarizing what you’ve learned by transcribing it all, you recap it in a couple of sentences. That’s basically what LARS is doing to help us run AI on tiny devices. After all, models are fine-tuning their parameters more efficiently, but the hardware they rely on has memory limits, which we don’t upgrade as often.”
Tenison adds that LARS could be helpful when you want an on-device LLM to analyze long contexts. For example, if you’re wearing a fitness watch, you may want it to analyze your heart rate over the span of a few minutes. On a tiny device, this is challenging because of memory limits, but CSAIL’s approach could make that kind of intelligence possible directly on your hardware.
LARS might also be useful in tracking different units in a factory in real-time, one day. That way, AI models can oversee workflows without relying on the cloud to process all their data. Likewise, this more-efficient training approach could potentially help a robot process its surroundings locally.
Memory (and energy) saved
To better understand how much memory LARS saves, Tenison and her colleagues tried their method on Raspberry Pi 5, a small edge computing device with an 8 GB limit. They used LARS and top PEFT approach, “LoRA,” to adjust an LLM’s parameters (also called fine-tuning), where their approach saved 9 percent more memory at a 128,000 context length. Notably, savings increased with context length.
When the team asked LLMs to answer more-detailed questions on chips with more memory available, the researchers noticed a subtle trade-off. LARS saved significantly more GBs than all baselines, but was slightly less accurate than LoRA. Fittingly, MIT CSAIL’s approach saved the most GBs and performed the most competitively on long-context prompts, where it had to summarize detailed information. Across all questions, LARS saved about 10 GB more than its leading baseline on high-performance NVIDIA GPUs, and on less-powerful AMD CPUs, it saved twice as much memory.
But LARS’ memory efficiency also has a downstream effect on energy consumption, as Tenison and her coauthors later found out. They tasked an LLM with short, intermediate, and long prompts on a CPU and observed that their method used roughly 88 percent the amount of power and energy of comparable baselines. “The data we’ve collected so far shows LARS may be a more sustainable LLM fine-tuning approach,” says Tenison.
Shrinking the memory footprint even further
To maximize memory savings, MIT CSAIL’s method can be combined with approaches that address other parts of the training process, or the ways it completes prompts.
For instance, tools that optimize attention mechanisms — basically, which parts of a prompt a model focuses on, or how the prompts are processed within the kernels — or freeze certain layers processing the data, or partly or fully quantize a model, are compatible with LARS. This is because other tools don’t address models’ intermediate, hidden calculations.
“These approaches are actually complementary,” says Tenison. “We think that if you use them in tandem, you’ll save even more energy.”
The project was introduced in a paper that was presented at the Asia-Pacific Chapter of the Association for Computational Linguistics in November. Tenison authored it with several MIT CSAIL colleagues: Stella Ahn ’25, SM ’26; visiting researcher and Harvard student Miriam Kim; Broad Institute of MIT and Harvard researcher Ebtisam Alshehri; and senior author Lalana Kagal, who is a principal research scientist at CSAIL.
