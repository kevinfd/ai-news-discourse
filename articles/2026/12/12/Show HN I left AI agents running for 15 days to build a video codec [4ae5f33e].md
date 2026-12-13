---
id: "4ae5f33e4eda642b"
title: "Show HN: I left AI agents running for 15 days to build a video codec"
url: "https://cribbinsb.github.io/nanocodec"
link: "https://cribbinsb.github.io/nanocodec"
source: "cribbinsb.github.io"
domain: "cribbinsb.github.io"
source_type: "community"
collector: "hackernews"
date: "2026-12-12T16:36:49Z"
published_date: "2026-12-12"
collected_at: "2026-12-13T13:04:28Z"
authors: ["bernandocribben"]
language: "en"
summary: "Compression, side by side.\nOne source, two versions. See the detail, measure the difference.\nExperimental demo, provided as is; it grants no patent licence. Runs locally in WebAssembly; built on open-source codec work, with thanks, by AI coding agents. Credits, licences, patents and disclaimers · Clip credits\nThis browser has no WebAssembly SIMD, so the codecs run their scalar build: the same…"
tags: []
orgs: []
topics: ["agents & coding"]
content_source: "fulltext"
word_count: 236
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50866957"
score: 20
comments: 2
community: "Hacker News"
---

# Show HN: I left AI agents running for 15 days to build a video codec

cribbinsb.github.io · bernandocribben · 2026-12-12

Compression, side by side.
One source, two versions. See the detail, measure the difference.
Experimental demo, provided as is; it grants no patent licence. Runs locally in WebAssembly; built on open-source codec work, with thanks, by AI coding agents. Credits, licences, patents and disclaimers · Clip credits
This browser has no WebAssembly SIMD, so the codecs run their scalar build: the same pictures, several times slower. Current Chrome, Edge, Firefox and Safari (16.4 or later) have it.
How to read this comparison +
Real pixels, real bitstreams
Each version is nanocodec encoding live in your browser, a stream pre-encoded offline by a reference encoder (x264, x265, Kvazaar, openh264, SVT-AV1, libaom or libvpx) with the same command and encoder build as on the results pages (CBR, a 1 s buffer, a key frame every 150 frames, one thread), or the original source uncompressed; every coded version is decoded here by nanocodec’s Rust decoder in WebAssembly. Quality is PSNR-YUV against the exact source frame each version was given, not a perceptual score, and speed is browser wall time. The exact command of every version is under its picture. How the published results are measured, and the reference encoders’ versions and settings: the method page; how each preset compares: the results.
Your files stay here
Video and camera frames are processed locally. Downloads contain the real compressed stream: IVF for AV1/VP9/AV2, Annex-B for H.264/HEVC/VVC, at most 16 MiB each.
