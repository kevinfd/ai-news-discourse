---
id: "1718d8664132d383"
title: "OpenAI's proof of the rank conjecture of Birch and Swinnerton-Dyer for EC over ℚ"
url: "https://github.com/openai/math/tree/82134501e62799757b9ca899d24403885c3dd1bf/preprints/The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026"
link: "https://github.com/openai/math/tree/82134501e62799757b9ca899d24403885c3dd1bf/preprints/The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-20T01:22:26Z"
published_date: "2026-12-20"
collected_at: "2026-12-20T13:03:02Z"
authors: ["rowanb"]
language: "en"
summary: "OpenAI · December 19, 2026 edition · The Birch and Swinnerton-Dyer rank conjecture and Tate–Shafarevich groups\nFor every elliptic curve $E$ over ℚ, the rank of $E(\\mathbb Q)$ equals the order of vanishing of $L(E,s)$ at $s=1$. The paper proves both inequalities separately, using results from the papers on symmetric powers and Tate–Shafarevich groups.\nThe rank equality leaves the leading…"
tags: []
orgs: ["OpenAI"]
topics: ["models & research"]
content_source: "fulltext"
word_count: 170
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50972351"
score: 83
comments: 1
community: "Hacker News"
---

# OpenAI's proof of the rank conjecture of Birch and Swinnerton-Dyer for EC over ℚ

GitHub · rowanb · 2026-12-20

OpenAI · December 19, 2026 edition · The Birch and Swinnerton-Dyer rank conjecture and Tate–Shafarevich groups
For every elliptic curve $E$ over ℚ, the rank of $E(\mathbb Q)$ equals the order of vanishing of $L(E,s)$ at $s=1$. The paper proves both inequalities separately, using results from the papers on symmetric powers and Tate–Shafarevich groups.
The rank equality leaves the leading coefficient undetermined in general. See the earlier paper on low Selmer corank for the full formula in coranks zero and one, and the Tate conjecture paper for the full formula over global function fields.
See the Lean guide for the scope of the formalization.
The LaTeX source includes the bibliography. The build uses glyphtounicode-cmr.tex from the TeX Live pdfx package. From this manuscript directory, rebuild the PDF with pdfLaTeX through latexmk.
cd build
latexmk -pdf -halt-on-error -interaction=nonstopmode main.tex
cp main.pdf ../paper.pdf@misc{OAI:The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026,
  author = {{OpenAI}},
  title = {{The rank conjecture of Birch and Swinnerton-Dyer for elliptic curves over $\mathbb Q$}},
  howpublished = {OpenAI Math Release preprint
                  \href{https://github.com/openai/math/blob/main/preprints/The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026/paper.pdf}{OAI:The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026}},
  year = {2026}
}
