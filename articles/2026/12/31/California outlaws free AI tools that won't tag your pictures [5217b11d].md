---
id: "5217b11db7ee8e25"
title: "California outlaws free AI tools that won't tag your pictures"
url: "https://reclaimthenet.org/california-outlaws-ai-tools-without-image-tagging"
link: "https://reclaimthenet.org/california-outlaws-ai-tools-without-image-tagging"
source: "Reclaim The Net: Free Speech, Privacy, Digital Rights"
domain: "reclaimthenet.org"
source_type: "community"
collector: "hackernews"
date: "2026-12-31T08:00:01Z"
published_date: "2026-12-31"
collected_at: "2026-12-31T13:03:24Z"
authors: ["Brajeshwar"]
language: "en"
summary: "A new law in California that takes effect on January 1 means that any website knowingly offering downloads of AI image, video, and audio makers that do not leave a hidden mark in what they produce must stop doing so.\nA one-liner in AB 853, signed by California Governor Gavin Newsom in October 2025, sums it up: \"A GenAI system hosting platform shall not knowingly make available a GenAI system…"
tags: []
orgs: ["Hugging Face", "Stability AI", "US government"]
topics: ["models & research", "policy & regulation", "search & media"]
content_source: "fulltext"
word_count: 762
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51129875"
score: 130
comments: 39
community: "Hacker News"
---

# California outlaws free AI tools that won't tag your pictures

Reclaim The Net: Free Speech, Privacy, Digital Rights · Brajeshwar · 2026-12-31

A new law in California that takes effect on January 1 means that any website knowingly offering downloads of AI image, video, and audio makers that do not leave a hidden mark in what they produce must stop doing so.
A one-liner in AB 853, signed by California Governor Gavin Newsom in October 2025, sums it up: "A GenAI system hosting platform shall not knowingly make available a GenAI system that does not place disclosures."
The law does not name names, but Hugging Face and GitHub are among the sites that fit the description - any site or app that lets users download "the source code or model weights" of AI models, "regardless of whether the terms of that use include compensation" - meaning free and open source models are also included.
There is no obligation in the law for sites to scan the models they host for this purpose, or any instructions on how they are supposed to know if a model has this capability. The safest thing for them to do is delete any model that does not include the "disclosure."
Another law, SB 1000, signed on September 30, 2026, means that one person with a free image model is now subject to the same rules as a giant. Before that, only systems with more than a million monthly users were covered; now it's anybody who "creates, codes, or otherwise produces" a model that Californians can get their hands on.
The California Initiative for Technology & Democracy, which backed the bill but wanted it amended, was pleased that "all creators of generative AI systems are responsible for maintaining a functioning system to embed latent disclosures."
The information that must be embedded in the model's output includes "the name of the covered provider" - which means the maker of the model, bad news for those who publish their work anonymously or pseudonymously. It also has to contain a time, a date, and "a unique identifier" - which is not explained.
What is clear is that the mark has to be "permanent or extraordinarily difficult to remove or tamper with" - and that it does not have to contain the name of the person using the model.
As ever, there is a stick: $5,000 for each violation.
The legislature knew about the problems before SB 1000 was even signed. The analysis of the Assembly privacy committee from June 16, 2026, said, "As a technology, watermarking is in its infancy," and that the marks "can be stripped from content relatively easily by common screenshotting tools." On the same page, the committee said that the marks can also be faked, by putting an authentic photo through an AI system, which would then falsely mark it as fake.
The result, the committee said, would be "a piece of authentic content that has been incorrectly marked as inauthentic, ready to be posted online to create confusion and sow discord."
State Senator Josh Becker, who introduced SB 1000, shared the sentiment, saying that some methods "aren't yet robust enough to withstand adversarial exploitation."
With open models, which run on the user's own computer, the problem is even more pronounced. For instance, Hugging Face offers free software that can be used to run the popular image model Stable Diffusion XL - and the invisible watermark is just one setting that can be turned on or off.
The law does offer a way out for developers, saying that the obligation to include the mark is valid "to the extent it is technically feasible." However, it does not define this, so it would be up to a court to decide.
Becker's bill had no opposition on file at the June 16 hearing, and the Senate had passed it with a 33-1 vote. It was rushed in as an urgent measure, with the text declaring that being able to verify where content comes from is "paramount to combating misinformation and disinformation."
We previously covered Newsom's December 11 order to state agencies to prepare for shutting down AI models that are deemed dangerous, and the TRACE Act, a bill in Congress that would end anonymous downloads of some open models.
The provision that websites should police downloads of AI models is not the only one that goes into effect on January 1. Social media, search engines, and large messaging services with over 2,000,000 monthly users must now look for these marks in user-uploaded content and display them to other users.
Starting January 1, 2028, new cameras and phones sold in California must, "by default," embed hidden marks in the content they record.
