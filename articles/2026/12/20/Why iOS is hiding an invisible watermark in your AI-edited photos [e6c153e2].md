---
id: "e6c153e29d1ebe8e"
title: "Why iOS is hiding an invisible watermark in your AI-edited photos"
url: "https://engadget.com/2345278/why-ios-27-hides-invisible-watermark-ai-photos"
link: "https://engadget.com/2345278/why-ios-27-hides-invisible-watermark-ai-photos"
source: "Engadget"
domain: "engadget.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-20T22:00:00Z"
published_date: "2026-12-20"
collected_at: "2026-12-21T13:04:54Z"
authors: ["Thomas Godwin", "staff@engadget.com (Thomas Godwin)"]
language: "en"
summary: "Apple's AI photo tools may be leaving an invisible mark on your pictures, even after small edits. Here's what it means and how you can find it."
tags: ["Apple"]
orgs: ["Google", "Apple", "OpenAI", "Nvidia"]
topics: []
content_source: "fulltext"
word_count: 514
paywalled: false
image: "https://www.engadget.com/img/gallery/why-ios-is-hiding-an-invisible-watermark-in-your-ai-edited-photos/l-intro-1796846069.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Why iOS is hiding an invisible watermark in your AI-edited photos

Engadget · Thomas Godwin, staff@engadget.com (Thomas Godwin) · 2026-12-20

Why iOS is hiding an invisible watermark in your AI-edited photos
Apple quietly started tagging some edited photos, and you can check yours for free.
While iOS is hiding invisible SynthID watermarks in some images, Apple is pretty straightforward about it on its support page. Most iPhone owners don't spend their days reading Apple support pages, though, so if this is your first time using Apple's AI image tools, you probably had no idea until now. The SynthID watermark started with iOS 27.2 and applies to images created or edited with Clean Up, Extend, Spatial Reframing, Image Playground and Image Wand. The purpose is to identify AI-generated images, but that's not always possible or as clear-cut as it sounds (more on that below).
The watermark isn't exclusive to images generated from scratch in Image Playground. It also goes onto real photos in your library if you edit them with any of those tools. Removing a photobomber from the background, for instance, can earn you a watermark. Ordinary edits like cropping or adjusting color won't add one.
How it works and how to check
SynthID comes from Google DeepMind, not Apple. It adds an invisible digital watermark to an image the moment it's created, and Google says it doesn't alter the image's quality. Apple backs that up on its own support page, which says the watermark doesn't change how the image looks. You won't see the watermark while scrolling through your photos, and neither will anyone you send an image to. The only way to find it is with a SynthID detector.
SynthID.com is Google's detector, and it's free for anyone to use. Go to the site, upload a photo you suspect has a SynthID watermark and follow the on-screen steps. Gemini, Search and Chrome can also check for watermarks when asked. The point of the watermark is to help people tell AI images from real ones, though some people take issue with it showing up after a small, irrelevant edit.
Can you get rid of a SynthID watermark?
AI can weaken them, but watermarks have a habit of fighting back. According to Google, SynthID is designed to resist cropping, filters and lossy compression, which are all common when you share a photo. In other words, a screenshot or a run through a photo editor probably won't get rid of it. That durability matters because people try to strip watermarks. One method is a re-generation attack, where another model rebuilds the image from scratch.
Watermarks also don't differentiate between a tiny edit and a fully AI-generated photo, and a positive check won't tell you which one you're looking at. To SynthID, a removed object or person is no different from a fully generated scene. A photo that comes back clean isn't necessarily real, either. Google's detector checks for content from Google and its partners, like OpenAI, NVIDIA and Kakao. Images made with other tools, or ones where the mark has been stripped, may show no watermark at all. Tools can help you flag edits, but none of them can certify that a photo is real.
