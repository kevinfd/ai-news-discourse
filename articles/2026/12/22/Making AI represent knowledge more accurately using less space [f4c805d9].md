---
id: "f4c805d9862d0fe5"
title: "Making AI represent knowledge more accurately using less space"
url: "https://arxiv.org/abs/2612.32595"
link: "https://arxiv.org/abs/2612.32595"
source: "arXiv"
domain: "arxiv.org"
source_type: "community"
collector: "hackernews"
date: "2026-12-22T21:20:14Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["velmu"]
language: "en"
summary: "Computer Science > Machine Learning\n  [Submitted on 19 Dec 2026]\nTitle:Small Hyperbolic Blocks, Direction-and-Magnitude Optimization, and Brier Scores for Embedding Hierarchies\nView PDF HTML (experimental)\n            Abstract:Hyperbolic space, a non-Euclidean geometry in which volume grows exponentially with distance, has become the standard setting for embedding hierarchies such as taxonomies…"
tags: []
orgs: ["Hugging Face"]
topics: ["models & research", "search & media"]
content_source: "fulltext"
word_count: 403
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51013783"
score: 65
comments: 14
community: "Hacker News"
---

# Making AI represent knowledge more accurately using less space

arXiv · velmu · 2026-12-22

Computer Science > Machine Learning
  [Submitted on 19 Dec 2026]
Title:Small Hyperbolic Blocks, Direction-and-Magnitude Optimization, and Brier Scores for Embedding Hierarchies
View PDF HTML (experimental)
            Abstract:Hyperbolic space, a non-Euclidean geometry in which volume grows exponentially with distance, has become the standard setting for embedding hierarchies such as taxonomies and lexical databases. We explore how far this idea can be pushed by changing how hyperbolic embeddings are built and trained, rather than by adding model complexity. Three changes do most of the work. First, instead of placing each item in a single hyperbolic space, we split its vector into many small hyperbolic spaces of four or five dimensions each, which does far better than one large space with the same number of parameters. Second, we train the direction and the magnitude of each small space separately, since the two play very different roles in hyperbolic space. Third, we train the model's probabilities on their Brier score in place of the usual log loss, which cuts the remaining error roughly in half at small sizes and is not specific to geometry. On standard WordNet benchmarks these methods give material improvements over the best published results at the same number of parameters per item: at ten numbers per noun, for example, the average rank of a noun's true ancestors falls from 1.46 to 1.05. We release complete code for the main results.
    
    Ancillary-file links:
    Ancillary files (details):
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
            
              IArxiv Recommender
              (What is IArxiv?)
            
arXivLabs: experimental projects with community collaborators
arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.
Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.
Have an idea for a project that will add value for arXiv's community? Learn more about arXivLabs.
