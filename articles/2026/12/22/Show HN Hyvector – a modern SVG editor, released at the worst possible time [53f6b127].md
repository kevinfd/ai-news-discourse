---
id: "53f6b127dcadd882"
title: "Show HN: Hyvector – a modern SVG editor, released at the worst possible time"
url: "https://news.ycombinator.com/item?id=51003559"
link: "https://news.ycombinator.com/item?id=51003559"
source: "Hacker News"
domain: "news.ycombinator.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-22T08:44:37Z"
published_date: "2026-12-22"
collected_at: "2026-12-22T13:03:44Z"
authors: ["jansan"]
language: "en"
summary: "Six years ago I started building the SVG editor I always wanted to have, as a side project. It turned into a journey down the surprisingly deep rabbit hole of 2D vector graphics. The first version is finally done, at probably the worst time ever to release a software tool. AI helped me tremendously in the final stretch. Things that took me weeks before got solved in an afternoon. Here is a…"
tags: []
orgs: ["Anthropic"]
topics: ["products & launches"]
content_source: "post"
word_count: 493
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51003559"
score: 21
comments: 6
community: "Hacker News"
---

# Show HN: Hyvector – a modern SVG editor, released at the worst possible time

Hacker News · jansan · 2026-12-22

Six years ago I started building the SVG editor I always wanted to have, as a side project. It turned into a journey down the surprisingly deep rabbit hole of 2D vector graphics. The first version is finally done, at probably the worst time ever to release a software tool. AI helped me tremendously in the final stretch. Things that took me weeks before got solved in an afternoon. Here is a concrete example: finding the intersections between two cubic Bézier curves is surprisingly difficult. I reimplemented the entire solution from "On the cruelty of really intersecting Bézier curves" ( https://math.stackexchange.com/questions/2550987 ) with my own JavaScript math functions, only to find out that the approach is not reliable. I worked weeks on finding a good, reliable algorithm. Today, if you ask Claude for this, it will provide an implementation instantly, maybe with an interactive demo to try it. It's amazing and frustrating at the same time. So why is now the worst possible time to release this? The market is now getting swamped with similar tools, most obviously slop-coded, some surprisingly good. At the same time, it feels like people have stopped drawing almost as much as they've stopped coding. And as if that wasn't enough, Canva made Affinity free, basically setting the price for semi-professional vector tools to zero (though you need a Canva account to use it). So yeah, this feels like the worst time ever to release a vector editor. However, since Hyvector was almost finished I decided to push through. The result is what I think is a very good, full-featured vector editor based on SVG. If I can keep working on it for another year, it will be outstanding. I hope there will still be demand for a really good vector editor that is not only for drawing, but also for adjusting and fine-tuning AI-generated SVGs, which can be quite complex. Hyvector stays responsive with thousands of objects and tens of thousands of nodes, in under 30 MB of memory, so it's good at exactly that. Whether people want that, I honestly don't know, and I'd like to hear what you think. Hyvector runs in the browser, it's free, it needs no account, and your files never leave your machine. Some other features: - Almost all of static SVG 2: masks, clip paths, symbols, patterns, blend modes, gradients. - Non-destructive extras beyond the spec: variable-width strokes, corner rounding, vector effects, parametric shapes. - A text engine with bidirectional text and complex scripts, text on a path, and a LaTeX formula editor. Files are saved as .hy.svg: normal SVG plus Hyvector-specific data for the non-destructive features, similar to Inkscape. Other apps open them like any SVG. The first version stays free, with no ads, watermarks or export limits. I'm working on a Pro version, and whether there's still demand for a good SVG editor is part of what I want to find out here. Try it (no signup): https://hyvector.com/app/?example=pelican
