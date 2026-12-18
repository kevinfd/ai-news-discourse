---
id: "902965a99bc435b4"
title: "Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement"
url: "https://arxiv.org/abs/2611.29513"
link: "https://arxiv.org/abs/2611.29513"
source: "arXiv"
domain: "arxiv.org"
source_type: "community"
collector: "hackernews"
date: "2026-12-18T03:46:18Z"
published_date: "2026-12-18"
collected_at: "2026-12-18T13:03:16Z"
authors: ["kristianpaul"]
language: "en"
summary: "Computer Science > Machine Learning\n  [Submitted on 22 Nov 2026]\nTitle:Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement\nView PDF HTML (experimental)\n            Abstract:Recursive self-improvement asks a system to improve the very system that improves it. Today's language models improve themselves through data, training recipes or scaffolds. Whenever their weights…"
tags: []
orgs: ["Hugging Face"]
topics: ["models & research", "search & media"]
content_source: "fulltext"
word_count: 401
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50946711"
score: 23
comments: 2
community: "Hacker News"
---

# Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement

arXiv · kristianpaul · 2026-12-18

Computer Science > Machine Learning
  [Submitted on 22 Nov 2026]
Title:Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement
View PDF HTML (experimental)
            Abstract:Recursive self-improvement asks a system to improve the very system that improves it. Today's language models improve themselves through data, training recipes or scaffolds. Whenever their weights change, gradient descent writes the update, not the model. We let the model write its own weights. In SELFWRITE, each generation the current model studies its own reasoning on fresh training problems, inspects its own weights and activations in a persistent Python session, and writes a program that constructs a low-rank weight edit for itself from white-box primitives (singular directions, activation contrasts between its right and wrong answers, rank-one projections, tensor computations), with no training or gradient tool. Every candidate is graded once on a hidden gate set against the current model; the best strictly improving edit is merged into the weights, and the edited model writes the next edit. On Qwen3.8-27B and math problems from DAPO-Math, five generations of SELFWRITE raise gate accuracy from 73.95% to 76.45% and accuracy on a held-out test split that the loop never sees from 76.30% to 77.75% (avg@4) and from 82.60% to 84.80% (pass@4), without a single gradient step. A language model can author useful changes to its own weights without gradients, and the edited model keeps writing useful edits.
    
Additional Features
Current browse context:
cs.LG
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
