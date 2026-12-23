---
id: "696fbb00696422e5"
title: "LLMs Do Lossy Lookups"
url: "https://ianbarber.blog/2026/12/21/llms-do-lossy-lookups"
link: "https://ianbarber.blog/2026/12/21/llms-do-lossy-lookups"
source: "Ian’s Blog"
domain: "ianbarber.blog"
source_type: "community"
collector: "hackernews"
date: "2026-12-22T09:04:40Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["matt_d"]
language: "en"
summary: "The holidays are a wonderful time to see relatives use the free version of many of the major models, and to observe that those models are still, surprisingly, not all that good. Those models often default to instant, non-thinking modes, and it’s understandable if they are less good at, for example, solving Millennium problems, but they also just seem to be… dumber?\nBack in March, folks from…"
tags: []
orgs: ["Google", "Anthropic"]
topics: ["models & research"]
content_source: "fulltext"
word_count: 889
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51003741"
score: 23
comments: 3
community: "Hacker News"
---

# LLMs Do Lossy Lookups

Ian’s Blog · matt_d · 2026-12-22

The holidays are a wonderful time to see relatives use the free version of many of the major models, and to observe that those models are still, surprisingly, not all that good. Those models often default to instant, non-thinking modes, and it’s understandable if they are less good at, for example, solving Millennium problems, but they also just seem to be… dumber?
Back in March, folks from Google and the Technion published a paper, Thinking to Recall, showing that
enabling reasoning substantially expands the capability boundary of the model’s parametric knowledge recall, unlocking correct answers that are otherwise effectively unreachable
Which is weird! They took the exact same model with reasoning switched on and off (Gemini 2.5 Flash and Pro, Qwen3-32B), and they retrieved things they knew better with reasoning on. Sometimes model errors are because they don’t have the answer in their weights, but sometimes it is that they didn’t look it up properly.
The other day I referenced the idea that much of an LLM’s weights are a kind of lossy key-value store, and that requires mapping a key to a place. Another Google-associated paper, Zucchet et al. How do language models learn facts?, talks a bit about how that happens.
They found that when a transformer learns facts from scratch, it doesn’t start by storing them. What appears to happen is:
- The model learns how tokens relate, in the embedding/unembedding space, which triggers a drop in loss
- Attention learns to map the entity names to location in the weight. During that, loss plateaus.
- Only then does it start storing (and retrieving) the facts in the FFN layers, and loss starts to fall again
Because they are focused on learning dynamics, the paper shows that you can get through this plateau faster by using a restricted subset of the world, which you repeat more. This increases the signal-to-noise ratio, and triggers the attention entity-mapping circuits to form earlier.
This replicates well on a small synthetic product catalog: starting on a subset of the data moved the median point where recall started from 2k steps to 700 for me. More interestingly, the products that were left out of the warm-up were still over 80% correct by step 2,048, vs less than 8% for the broadly trained model.
Both this, and the paper, were on synthetic datasets though. Training actual “large” language models on web-scale data doesn’t appear to show an obvious plateau in the loss curve. Plausibly that’s because real web text data is already not uniform: it’s bursty, power-law distributed, and repeats common entities a lot, so, in aggregate across many topics, there isn’t a visible plateau.
I do think those plateaus exist within that loss curve, though. I tried a small web-text version of the approach that was focused on US places. You could ask something like “Seattle is located in…” and across the places it would happily rank Washington first (about 81% of the time). But the circuit that had formed was extremely brittle: change the prompt to “Seattle can be found in…” and it completely collapsed, to about 7%. With that phrasing, at one point every one of the first 24 places I checked was located in Florida (Seattle and Milwaukee included) which maybe says something about the cultural impact of GTA6.
The paper had an interesting trick though: take the attention activations from one checkpoint of a model and patch them into another. Doing this within the same model, moving the “located in” attention to the “can be found in” attention, took it from about 7% right to about 40% right. Even copying activations from a different city (like a query about Boston) got Washington back more than 25% of the time. 1
My takeaway is that the attention pattern is, mostly, not smuggling the answer over. Instead, it’s moving the “how do you look this up” circuit, and it is close enough to work even with different facts.
This is, I think, a good part of why “thinking” makes the model better even for retrieving facts. By introducing new tokens it gives the model chances to create the patterns it needs to find the fact through rewording, or adding entities which can trigger the lookup. It also helps explain prompt engineering: giving semantically similar instructions can impact how well the retrieval circuit works for the right information.
All of this helps particularly when pretraining models (so note these papers before Claude refuses to tell you about them). Yamaguchi et al found that starting pretraining with just 500 steps on synthetic sequences of interleaved brackets, where each closing bracket has to match the opening one, saved at least 21B of 84B tokens of data on a 3B model. They put the gain down to better long-range retrieval rather than anything grammatical: the same kind of recall circuit patterns, in this case, on the context window.
Training isn’t just smearing facts across weights, its also pushing the model to learn pointer-chasing circuits to go find them. So, I guess, encourage your in-laws to use thinking=on?
- This is among states: my model was tiny and dumb, so it also suggested other irrelevant tokens. But the pattern seemed real: going the other way and giving the working prompt the attention weights of the bad pattern dropped it from 81% to 19%. ↩︎
