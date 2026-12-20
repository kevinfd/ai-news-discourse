---
id: "3d537560bfee9fc2"
title: "Don't let Anthropic's fear drive us into a government-enforced AI oligopoly"
url: "https://jacob.gold/posts/dont-let-fear-drive-us-into-a-government-enforced-ai-oligopoly"
link: "https://jacob.gold/posts/dont-let-fear-drive-us-into-a-government-enforced-ai-oligopoly"
source: "Jake Gold"
domain: "jacob.gold"
source_type: "community"
collector: "hackernews"
date: "2026-12-19T21:58:28Z"
published_date: "2026-12-19"
collected_at: "2026-12-20T13:03:02Z"
authors: ["jacobgold"]
language: "en"
summary: "Don't let Anthropic's fear drive us into a government-enforced AI oligopoly\nYesterday Anthropic co-founder Sam McCandlish announced that starting with the next version of Opus, Anthropic will block people from using it to do LLM pretraining research.\nOne thing getting almost no attention in this debate is Anthropic’s own admission that they can’t reliably protect their model weights from foreign…"
tags: []
orgs: ["Anthropic", "OpenAI", "Google"]
topics: ["models & research", "policy & regulation", "chips & infrastructure", "safety & ethics"]
content_source: "fulltext"
word_count: 560
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50970628"
score: 23
comments: 1
community: "Hacker News"
---

# Don't let Anthropic's fear drive us into a government-enforced AI oligopoly

Jake Gold · jacobgold · 2026-12-19

Don't let Anthropic's fear drive us into a government-enforced AI oligopoly
Yesterday Anthropic co-founder Sam McCandlish announced that starting with the next version of Opus, Anthropic will block people from using it to do LLM pretraining research.
One thing getting almost no attention in this debate is Anthropic’s own admission that they can’t reliably protect their model weights from foreign state actors. I wrote a post about this in June.
On December 10, Anthropic published Updating the alignment and AI R&D risk assessments from our August Risk Report. They’d started requiring highly restricted computing clusters for their most capable models, but their assessment of model weight security hadn’t changed.
It’s reasonable to assess that foreign state actors are almost certainly stealing model weights from Anthropic, OpenAI, Google and other frontier AI companies, even before the models are released.
Anthropic claims safety has been a priority since the beginning, but they went public in November before having secured their compute infrastructure against state actors.
There are good technical reasons to believe encrypting the weights won’t stop determined state actors from stealing them. It certainly won’t prevent the theft of training code, internal research notes or experimental results, and a breakthrough only has to leak from one company.
Model weights fit on a USB drive
For a state actor or sophisticated insider, stealing model weights is like taking candy from a baby.
A frontier model is a directory of files small enough to fit on a single USB drive. To serve a model, Anthropic and OpenAI copy those files onto GPU servers in third-party data centers all over the world.
Here’s an example of what a directory of model weights might look like:
ai@gpu-asia-483721:~/Claude-Mythos/weights$ ls -lh
total 2.1T
-rw-r--r-- 1 ai ai 4.0K Dec  1 09:12 config.json
-rw-r--r-- 1 ai ai  16G Dec  1 09:12 model-00001-of-00128.safetensors
-rw-r--r-- 1 ai ai  16G Dec  1 09:12 model-00002-of-00128.safetensors
...
-rw-r--r-- 1 ai ai  16G Dec  1 09:18 model-00128-of-00128.safetensors
-rw-r--r-- 1 ai ai 512K Dec  1 09:18 model.safetensors.index.json
-rw-r--r-- 1 ai ai  12K Dec  1 09:18 tokenizer_config.json
Let’s be brave, not fearful
One response to AI is to adopt Anthropic’s fear-based framing and beg the U.S. government to decide which handful of $100T tech companies get to control the world’s supply of AI.
I think we should be brave and go in the complete opposite direction. As counterintuitive as it sounds, we should require AI companies to release their model weights into the public domain before they sell access to a frontier model or put it into production themselves.
- We need copyright reform because AI models are, at some very real level, a novel compression algorithm which subverts outdated copyright laws.1
- We need open access to level the playing field so a handful of companies don’t control everything.
- We need to slow down the frontier race by eliminating commercial AI model monopolies that fuel the gold rush mentality of investors.
Requiring AI model companies to release their weights wouldn’t solve everything. If the same handful of companies end up owning all the GPUs, we’ve still got an oligopoly.
We may also decide there’s a limit to how much compute any one company should have.
- When computers changed what it meant to make a copy, we updated the legal definition of a copy in Section 101 of the Copyright Act of 1976. ↩︎
