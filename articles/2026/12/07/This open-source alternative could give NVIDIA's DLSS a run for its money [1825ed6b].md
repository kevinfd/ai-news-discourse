---
id: "1825ed6bf3b54aba"
title: "This open-source alternative could give NVIDIA's DLSS a run for its money"
url: "https://engadget.com/2334455/nvidia-dlss-open-source-alternative-apex-compute"
link: "https://engadget.com/2334455/nvidia-dlss-open-source-alternative-apex-compute"
source: "Engadget"
domain: "engadget.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-07T00:00:00Z"
published_date: "2026-12-07"
collected_at: "2026-12-07T13:04:59Z"
authors: ["Robin Bea", "staff@engadget.com (Robin Bea)"]
language: "en"
summary: "NVIDIA's DLSS is generally the gold standard for AI-powered upscaling and frame generation, but this new open-source rival is gunning for its crown."
tags: ["PC Gaming"]
orgs: ["Nvidia", "AMD", "Intel", "Microsoft", "Apple"]
topics: ["chips & infrastructure", "models & research", "products & launches"]
content_source: "fulltext"
word_count: 697
paywalled: false
image: "https://www.engadget.com/img/gallery/this-open-source-alternative-could-give-nvidias-dlss-a-run-for-its-money/l-intro-1795766522.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# This open-source alternative could give NVIDIA's DLSS a run for its money

Engadget · Robin Bea, staff@engadget.com (Robin Bea) · 2026-12-07

This open-source alternative could give NVIDIA's DLSS a run for its money
It works on more than just NVIDIA cards, too.
As games demand more from hardware and PC component costs remain out of control, there's more reason than ever to turn to software solutions to get more out of your machine. NVIDIA's DLSS is a popular AI-based approach to improve performance through upscaling and frame generation, but its reliance on certain NVIDIA RTX GPUs is a major drawback. Alternatives exist — AMD has FSR, Intel offers XeSS and even Microsoft has its own take in the form of Automatic Super Resolution — but the most surprising new competitor has emerged from the relatively unknown company Apex Compute.
Apex Compute claims that its Apex Neural Rendering can deliver better image quality and double NVIDIA DLSS performance. The company plans to release a full open-source suite with upscaling, frame generation and ray reconstruction that won't be limited to specific vendors. While much of that is still in progress, Apex Compute has released a beta version of its frame-generation tech that offers some promise as a DLSS rival, even at this very early stage.
How Apex Neural Rendering compares to DLSS
The Apex Neural Rendering beta, available now on GitHub, runs through OptiScaler, a program that lets DLSS-compatible games use alternative upscalers and frame-generation options. The biggest advantage for users is that it lets ANR run on a range of graphics cards, rather than being tied to one vendor. Apex says its software supports NVIDIA GTX 16- and RTX 20-series cards and newer; AMD GPUs starting with the RX 5000, including the Steam Deck's GPU; Intel Arc A-series and B-series; and Apple silicon M1 and newer. In contrast, DLSS upscaling support starts with RTX 20-series cards, with frame generation and other advanced features requiring RTX 40-series cards. The controversial DLSS 5 is 50-series exclusive for now.
What's even more impressive is how ANR compares to DLSS, especially since it's a beta release from a smaller company. Performance and visual quality will depend on your own hardware and the games you play, but it's roughly equivalent to DLSS performance in some titles. As a side-by-side comparison from Digital Foundry shows, ANR is at least in the same ballpark as DLSS frame generation. That comparison found ANR delivered more frames in Marvel's Spider-Man 2, but slightly fewer in Crimson Desert and Cyberpunk 2077, all running on an NVIDIA GPU.
Quality is a similar story, with ANR causing more artifacts and ghosting in some situations, especially with 2D elements, and less in others. That aligns with what Wccftech found, as well as general user sentiment. While that means ANR isn't a runaway success, it's remarkable that it's even competitive.
ANR is far from the finished article
Right now, DLSS is likely the best option for those who can use it. It's easier to use and will likely produce more consistent results. Plus, NVIDIA's upscaling and ray reconstruction features are available now, while Apex's equivalents aren't out yet.
ANR is much more exciting for those not on DLSS-capable GPUs, but it's not perfect there, either. DLSS-rivaling frame generation on older NVIDIA or modern AMD cards is enticing, but other options exist, too. YouTuber Ancient Gameplays tested ANR against two other OptiScaler solutions (MFG Unlock and AMD NR) in Cyberpunk 2077 running on both NVIDIA and AMD GPUs; they found that ANR produced more artifacts, especially with ray tracing enabled. Frame rates, however, were generally solid. ANR is still in beta, though, and future versions may offer improvements. Thus, while ANR isn't the indisputable winner yet, it's well worth keeping an eye on for anyone seeking a DLSS alternative.
A couple of other considerations: If you're trying to avoid AI in your games at all costs, none of these frame generation techniques fit the bill, since they all rely on machine learning in some form. Secondly, while ANR works on less powerful cards, frame generation tends to work best on hardware already capable of solid frame rates. Think of it as a way to boost a game that's already performing decently to new heights and not a way to make up for poor performance.
