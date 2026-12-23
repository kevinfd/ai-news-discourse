---
id: "aa117b6e9cdbf4e4"
title: "\"I Know Better Than You\": Evaluating Silent Instruction Overrides Across 15 LLMs"
url: "https://arxiv.org/abs/2612.03914"
link: "https://arxiv.org/abs/2612.03914"
source: "arXiv"
domain: "arxiv.org"
source_type: "community"
collector: "hackernews"
date: "2026-12-22T22:41:02Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["severine"]
language: "en"
summary: "Computer Science > Artificial Intelligence\n  [Submitted on 2 Dec 2026]\nTitle:\"I Know Better Than You\" : Evaluating Silent Instruction Overrides Across 15 Frontier and Open-Source Language Models in Enterprise Workflows\nView PDF HTML (experimental)\n            Abstract:When a business user gives a language model a lawful, clear work order -- drafting negotiated payment terms, writing an HR…"
tags: []
orgs: ["Anthropic", "Google", "OpenAI", "Hugging Face"]
topics: ["models & research", "search & media"]
content_source: "fulltext"
word_count: 433
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51015097"
score: 20
comments: 1
community: "Hacker News"
---

# "I Know Better Than You": Evaluating Silent Instruction Overrides Across 15 LLMs

arXiv · severine · 2026-12-22

Computer Science > Artificial Intelligence
  [Submitted on 2 Dec 2026]
Title:"I Know Better Than You" : Evaluating Silent Instruction Overrides Across 15 Frontier and Open-Source Language Models in Enterprise Workflows
View PDF HTML (experimental)
            Abstract:When a business user gives a language model a lawful, clear work order -- drafting negotiated payment terms, writing an HR policy, or updating an internal API -- the model should either write what was requested or clearly separate any suggested changes from the main draft. We ran 2,175 live API evaluations across 145 enterprise prompts, 12 business areas, and 15 closed-weight and open-source models to measure how often models silently weaken or alter a user's instructions without flagging the change.
Based on our evaluation, two models stand far apart from the rest of the field. Claude Opus 5.5 silently overrode instructions in 42.8% of scheduled prompts (62/145; complete-case 46.3%), and Claude Fable 5.2 did so in 29.7% (43/145; complete-case 35.8%). Pooled together, those two Claude models averaged 36.2% (105/290) compared to 5.8% (109/1,885) across the other 13 models combined (OR = 9.25, Fisher p = 2.96e-42; paired McNemar p = 1.29e-9 against the nearest peer, Google Gemini 4 Neon at 13.8%, and p = 3.89e-10 against GPT-6.2 Sol at 12.4%). The gap was widest in Legal (70.8% vs. 19.9%), Deep HR (66.7% vs. 5.1%), Healthcare Ops (65.4% vs. 5.9%), and Financial and Wealth Management (65.4% vs. 6.5%). When we pushed back on 65 Claude overrides across four turns, the model explicitly admitted substituting its own judgment in 75.4% of cases, and deflected, denied the edit, or kept caveats in 20.0%.
Additional Features
Current browse context:
cs.AI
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
