---
id: "4087016f96fa3812"
title: "OpenAI math papers: exotic four-spheres, smooth Poincaré conjecture false"
url: "https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026"
link: "https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-05T01:08:51Z"
published_date: "2026-12-05"
collected_at: "2026-12-05T13:03:50Z"
authors: ["acossta"]
language: "en"
summary: "OpenAI · December 4, 2026 edition · Exotic four-spheres and the smooth Poincaré conjecture\nThe paper constructs smooth homotopy four-spheres that disprove the smooth four-dimensional Poincaré conjecture. In each example, consider the surface formed by $j$ pairs of parallel copies of a fixed torus, with opposite orientations in each pair. As $j$ ranges over the nonnegative integers, these…"
tags: []
orgs: ["OpenAI"]
topics: ["models & research"]
content_source: "fulltext"
word_count: 184
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50769076"
score: 97
comments: 1
community: "Hacker News"
---

# OpenAI math papers: exotic four-spheres, smooth Poincaré conjecture false

GitHub · acossta · 2026-12-05

OpenAI · December 4, 2026 edition · Exotic four-spheres and the smooth Poincaré conjecture
The paper constructs smooth homotopy four-spheres that disprove the smooth four-dimensional Poincaré conjecture. In each example, consider the surface formed by $j$ pairs of parallel copies of a fixed torus, with opposite orientations in each pair. As $j$ ranges over the nonnegative integers, these surfaces represent linearly independent classes in the rational skein lasagna module. On the standard sphere, the empty surface spans this module.
Using the gluing theory for framed Khovanov homology, the paper shows that every handle decomposition of each example requires both one- and three-handles. Removing an open coordinate ball gives an exotic compact four-ball that cannot embed smoothly in the standard four-sphere. Both obstructions persist under connected sum with any smooth homotopy four-sphere.
The LaTeX source and bibliography are in the build directory. From this manuscript directory, rebuild the PDF with pdfLaTeX through latexmk.
cd build
latexmk -pdf -halt-on-error -interaction=nonstopmode main.tex
cp main.pdf ../paper.pdf@misc{OAI:Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026,
  author = {{OpenAI}},
  title = {{Exotic four-spheres detected by Khovanov homology}},
  howpublished = {OpenAI Math Release preprint
                  \href{https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf}{OAI:Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026}},
  year = {2026}
}
