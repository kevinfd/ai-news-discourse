---
id: "c8727fde89f74470"
title: "Show HN: AI tools that run in browser via WebGPU with no uploads"
url: "https://offlaneai.com"
link: "https://offlaneai.com"
source: "OfflaneAI"
domain: "offlaneai.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-04T20:58:12Z"
published_date: "2026-12-04"
collected_at: "2026-12-05T13:03:50Z"
authors: ["MykhailoSailor"]
language: "en"
summary: "Hi HN. I work at sea on merchant ships and I have been faced with the problem with slow internet on ships, and in that moment the idea came to me, to create a tool which will be possible to use on board and which will help me a lot to do my work much more quickly. For this tools I do not need expensive servers, everything works in my browser. There are fifty free tools for photos, video, audio…"
tags: []
orgs: ["Alibaba"]
topics: ["models & research", "chips & infrastructure", "jobs & society"]
content_source: "fulltext"
word_count: 689
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50766754"
score: 34
comments: 17
community: "Hacker News"
---

# Show HN: AI tools that run in browser via WebGPU with no uploads

OfflaneAI · MykhailoSailor · 2026-12-04

What is on this site
OfflaneAI is a collection of 50 free tools that do their work inside a browser tab. 18 of them use a neural network and carry the AI badge on their cards. The other 32 are ordinary programs, such as converters, editors and recorders, and need no model at all.
What happens when you open a tool
Tools without a model
The page loads its program code and is ready. Converting, cropping, trimming and compressing start as soon as you add a file.
AI tools
The first run downloads a model file and shows a progress bar. Sizes range from about 25 MB for a portrait cut-out model to about 650 MB for the language model behind the writing tools. The browser keeps the file in its cache, so the next run skips the download. Most AI tools have their own model, so a new tool usually means one more download.
After the first load
Pages you have opened and the models they fetched stay on your device, and those tools then work without a connection. Clearing the browsing data for this site removes the models; they download again when needed.
Why speed differs from device to device
A model runs on the graphics chip through WebGPU. Where the browser offers no WebGPU, it runs on the processor through WebAssembly: the result is the same or close to it, the waiting time is longer. A badge in the page header shows which of the two is in use.
- Laptop or desktop with a current Chrome or Edge. The quickest setup.
- Phones and tablets. Everything works except the screen recorder, because phone browsers cannot capture the screen. AI tools are slower and memory is tighter; keep the screen on and the tab in front until the job is done.
- Older devices. Where a tool offers a choice of models, take the smaller one.
Where to start in each group
Photos & images
The background remover cuts out people, products and objects to a transparent PNG. The image resizer has presets for social networks, and the image compressor shrinks photos for e-mail and the web.
Audio & voice
Speech to text turns recordings and videos into text or subtitle files. Video to MP3 extracts a soundtrack, and the vocal remover separates the voice from the music.
Video
The video compressor shrinks a phone clip to fit e-mail and messengers. Automatic subtitles recognise the speech and add the captions to the video.
Text & documents
PDF tools merge files, extract pages and convert between PDF and images. Image to text (OCR) reads scans and screenshots, and the AI summarizer condenses long articles and transcripts.
Everyday utilities
The QR code generator makes codes and reads existing ones.
Limits you should expect
- Long videos with AI. Removing a video background means running a model on the frames: about 4–10 minutes per minute of video on a laptop graphics card. The tool shows an estimate before it starts. Plain trimming, converting and compressing are much quicker, because no model is involved.
- Heavy models on old phones. A large model may not fit in memory. Tools fall back to a lighter model or to the processor where they can; the job takes longer.
- Small language models. The summarizer, paraphrasing tool and grammar checker run models far smaller than cloud assistants. They handle everyday text but slip on names, numbers and nuance, so check the output.
- The first download. Several hundred megabytes is a lot for mobile data. Do the first run on Wi-Fi.
- No history. A result exists only in the tab until you download it.
Who makes it
OfflaneAI is an independent project, built and maintained by one person. It is not affiliated with the authors of the models it uses.
The models and libraries are publicly available and released under licences that allow commercial use, mostly Apache-2.0, MIT and BSD. Among them are Whisper for speech recognition, ISNet and MODNet for cut-outs, Real-ESRGAN for upscaling and Qwen for the writing tools. The About page lists every one with its author and licence.
