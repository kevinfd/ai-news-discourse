---
id: "fe5519906ba7b931"
title: "Show HN: Uncraq: Put Humpty Dumpty back together with AI in the browser"
url: "https://omalled.com/projects/apps/uncraq"
link: "https://omalled.com/projects/apps/uncraq"
source: "omalled.com"
domain: "omalled.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-29T00:28:19Z"
published_date: "2026-12-29"
collected_at: "2026-12-29T13:03:43Z"
authors: ["omalled"]
language: "en"
summary: "I trained a 29M parameter model to remove cracks from old paintings like the Mona Lisa, which has a lot of cracks. Despite being a small model, it works pretty well. On the Mona Lisa and the Girl with the Pearl Earring, it even outperforms models like OpenAI's Image 2.6 models, which struggle to remove only the craquelure and leave the rest of the painting untouched. You can try it with WebGPU…"
tags: []
orgs: ["OpenAI"]
topics: ["models & research", "jobs & society"]
content_source: "fulltext"
word_count: 676
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51096951"
score: 12
comments: 2
community: "Hacker News"
---

# Show HN: Uncraq: Put Humpty Dumpty back together with AI in the browser

omalled.com · omalled · 2026-12-29

Craquelure is the network of cracks that form in a painting as it ages. Uncraq can run in your browser right now to reduce craquelure while keeping other fine details. It's like putting Humpty Dumpty back together again. Try it above with your favorite old painting.
You can overdo it when restoring a painting
Restoring a painting needs to strike a balance between fixing problems, maintaining the original work, and not making problems worse. Physical restorations can exacerbate craquelure (see this discussion of the craquelure in the Girl with the Pearl Earring). This makes digital restoration appealing. I tried removing the craquelure from the Mona Lisa using OpenAI’s GPT‑Image‑2.6 Flare and Sunburst models with a simple prompt:
“Remove the craquelure from this image but leave it otherwise unchanged.”
Flare (shown below in comparison to Uncraq) performed much better than Sunburst, but did more than just removed cracks. It also removed fine brush details and feels more like a recreation than a restoration to me.
OpenAI's Flare makes broad edits that appear unrelated to craquelure, removing brush strokes as an example.
Uncraq is a small machine learning model
Uncraq is a machine learning model that digitally removes craquelure from images of paintings. To make Uncraq, I finetuned NAFNet, which is a small machine learning model that can remove noise and blur from images. Using a small model allowed me to do this in a couple days on an old MacBook Air. NAFNet by itself was not good at removing craquelure. Instead it seems to soften the cracks while add a blur to the image that removes fine detail. Uncraq does a better job of both removing the craquelure and preserving the fine details like the embroidery at the neckline of Mona Lisa's dress.
NAFNet blurs the brush strokes in the Vermeer and blurs the embroidery in the Mona Lisa.
Training data is the key
I'd love to have a bunch of before and after pictures of paintings that have aged five hundred years. That would be a great training dataset which could undo more than craquelure. But, the camera was only invented about two hundred years ago and high quality photography is much newer. Further, if we had an original high quality image of the Mona Lisa and other old paintings, this project would be pointless. As a substitute for the ideal dataset, I extracted craquelure patterns from old paintings and imposed those patterns on recent paintings with little or no craquelure. Then, Uncraq was trained to undo that process. Examples of an original painting, the extracted craquelure, and imposing on an image without craquelure is below. Getting more variety of crack patterns into the data was critical to making the model generalize. GPT 6.3 Astra was extremely helpful with gathering data, implementing ideas, etc.
Uncraq generalizes
Getting a variety of crack patterns into the training data was the biggest driver of performance improvements. A lot of my work focused on the Mona Lisa and the Girl with the Pearl Earring and I included crack patterns extracted from those images in the training process. Below are three images that were not involved in creating Uncraq. I'd say the model does well on the first two but struggles to remove the craquelure on the third. If you find an image where Uncraq performs poorly, please send it to me so I can improve the model.
Image credits and software
Leonardo da Vinci, Mona Lisa, Musée du Louvre, C2RMF. Johannes Vermeer, Girl with a Pearl Earring, Mauritshuis. Generative comparisons use my saved OpenAI image edits.
Eye detail from Jacob (2011) by Jan Mikulka. The crop and simulated crack variations are shared under CC BY-SA 4.0. Historic crack details courtesy of the National Gallery of Art, Washington.
Johannes Vermeer, Study of a Young Woman and Hans Memling, Portrait of an Old Man, The Metropolitan Museum of Art, CC0. Petrus Christus, Portrait of a Young Girl, public domain.
Uncraq uses NAFNet with ONNX Runtime Web and third-party software. The browser downloads 16-bit weights and uses 32-bit arithmetic on WebGPU or WebAssembly.
