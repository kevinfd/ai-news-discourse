---
id: "714dc2c9fa2f1cf1"
title: "HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering"
url: "https://arxiv.org/abs/2612.19018"
link: "https://arxiv.org/abs/2612.19018"
source: "arXiv"
domain: "arxiv.org"
source_type: "community"
collector: "hackernews"
date: "2026-12-15T15:44:26Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["donk8r"]
language: "en"
summary: "Computer Science > Artificial Intelligence\n  [Submitted on 11 Dec 2026]\nTitle:HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering\nView PDF HTML (experimental)\n            Abstract:Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations. They do not inherently learn continuously or maintain persistent memory, and their…"
tags: []
orgs: ["Hugging Face"]
topics: ["models & research", "search & media", "health & science"]
content_source: "fulltext"
word_count: 431
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50906326"
score: 56
comments: 3
community: "Hacker News"
---

# HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering

arXiv · donk8r · 2026-12-15

Computer Science > Artificial Intelligence
  [Submitted on 11 Dec 2026]
Title:HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering
View PDF HTML (experimental)
            Abstract:Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations. They do not inherently learn continuously or maintain persistent memory, and their reasoning can be limited and difficult to audit. The performance of LLM-based systems depends both on model weights and on their harness, the set of mechanisms that determines what information is stored, retrieved, and presented to the model. Context engineering seeks to optimize these inputs at inference time, but harness design still depends heavily on manual decisions. We introduce HarnessKG, a method that improves an LLM's performance by evolving its external memory, structured as a knowledge hypergraph. The system uses an evolutionary loop in which memory candidates are modified, evaluated by the model itself on validation data, and selected only when there is empirical evidence that the change improves performance. In this way, the structure and content of memory themselves become objects of search and optimization. Across medical, chemical, and legal benchmarks, HarnessKG improves accuracy over prompting the frozen model without memory. It achieves the highest observed accuracy on each benchmark among the retrieval methods evaluated and the highest average accuracy among the harness optimization methods evaluated under a shared protocol. The selected knowledge hypergraphs also improve a second frozen model's average accuracy when transferred unchanged. These findings show that task knowledge acquired through experience can be inspected and reused across models.
    
Submission history
From: João Viterbo Vieira [view email]
[v1] Fri, 11 Dec 2026 18:56:09 UTC (2,418 KB)
Additional Features
References & Citations
    
    Loading...
Bibliographic and Citation Tools
            Bibliographic Explorer (What is the Explorer?)
          
            Connected Papers (What is Connected Papers?)
          
            Litmaps (What is Litmaps?)
          
            scite Smart Citations (What are Smart Citations?)
          
Code, Data and Media Associated with this Article
            alphaXiv (What is alphaXiv?)
          
            CatalyzeX Code Finder for Papers (What is CatalyzeX?)
          
            DagsHub (What is DagsHub?)
          
            Gotit.pub (What is GotitPub?)
          
            Hugging Face (What is Huggingface?)
          
            ScienceCast (What is ScienceCast?)
          
Demos
Recommenders and Search Tools
              Influence Flower (What are Influence Flowers?)
            
              CORE Recommender (What is CORE?)
            
arXivLabs: experimental projects with community collaborators
arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.
Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.
Have an idea for a project that will add value for arXiv's community? Learn more about arXivLabs.
