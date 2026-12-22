---
id: "ab1134cb65ce4c0a"
title: "The programming language behind AI’s biggest math breakthroughs"
url: "https://fastcompany.com/91661678/the-programming-language-behind-ais-biggest-math-breakthroughs?partner=rss"
link: "https://fastcompany.com/91661678/the-programming-language-behind-ais-biggest-math-breakthroughs?partner=rss"
source: "Fast Company"
domain: "fastcompany.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-22T11:00:00Z"
published_date: "2026-12-22"
collected_at: "2026-12-22T13:03:44Z"
authors: ["Steven Melendez"]
language: "en"
summary: "In recent months, AI companies have unveiled computer-generated proofs tackling major mathematical puzzles . These have ranged from a proof of the Riemann hypothesis by the Anthropic mathematician Levent Alpöge to a result by OpenAI addressing a longstanding question about the Navier-Stokes equations, used to analyze fluids in motion. \n\n Both of those topics are among the Millennium Prize…"
tags: ["Tech"]
orgs: ["OpenAI", "Anthropic", "Microsoft", "Amazon"]
topics: ["agents & coding", "models & research", "products & launches", "business & funding"]
content_source: "fulltext"
word_count: 553
paywalled: false
image: "https://images.fastcompany.com/image/upload/w_1280,q_auto,f_auto,fl_lossy/f_webp,q_auto,c_fit/wp-cms-2/2026/12/p-1-91661678-the-programming-language-behind-ais-biggest-math-breakthroughs.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# The programming language behind AI’s biggest math breakthroughs

Fast Company · Steven Melendez · 2026-12-22

In recent months, AI companies have unveiled computer-generated proofs tackling major mathematical puzzles. These have ranged from a proof of the Riemann hypothesis by the Anthropic mathematician Levent Alpöge to a result by OpenAI addressing a longstanding question about the Navier-Stokes equations, used to analyze fluids in motion.
Both of those topics are among the Millennium Prize Problems, designated by the Clay Mathematics Institute in 2000 as some of the most challenging mathematical questions of our era. The institute offered $1 million prizes to anyone solving one of them. Mathematicians continue to review these and other AI-generated proofs amid questions over what the apparent mathematical prowess of large language models—and the sudden release of huge troves of automated mathematical reasoning—means for human scholars.
But even the process of verifying those results can be partially automated. That’s because today’s AI-generated proofs are largely delivered not just in ordinary human language or written equations but in a specialized language called Lean, crafted since its debut 13 years ago to encode verifiable mathematical truth.
Lean (unrelated to the management methodology of the same name) is a programming language, but it’s not typically used to develop database software or consumer apps. Instead, it’s used to take advantage of an arcane mathematical relationship between formal proofs and computer programs called the Curry-Howard isomorphism. Lean features a type-checking system, a sophisticated version of the infrastructure that in languages like C or Java ensures developers don’t attempt to use, say, a string of text where existing code expects a number. And, somewhat mind-bendingly, that system can verify that a proof is properly derived from existing known truths. Make a logic error or unjustified assumption, and the proof simply will not compile.
Lean was created by Leonardo de Moura, a computer scientist who in 2013 was employed at Microsoft Research, where he envisioned a tool that could help people prove facts about computer programs and thereby reduce the risk of hidden bugs. As it happened, Lean was initially embraced more by mathematicians used to working with formal logic than by software developers, who often lacked the time to switch from writing code to writing proofs about what that code was doing.
Feedback from the math world guided the development of Lean, which was given a major upgrade in 2023 with the release of Lean 4, and mathematicians contributed to shared resources like Mathlib, a sprawling library of mathematical knowledge from topology to number theory encoded in Lean. “One thing that also really helped was that Lean was extensible,” says de Moura, who is now a vice president and distinguished scientist at Amazon Web Services (AWS). “The math community could extend it—I mean, make it their own.”
Lean is also closely integrated with common development software including Microsoft’s Visual Studio Code, making it easy to install and begin working with. Its syntax rules allow mathematicians to write code using notation they already know, and extend the language as needed for particular branches of mathematics. Users of the Lean VS Code plugin can input mathematical symbols, Greek letters, and other specialized characters using an ordinary keyboard, following patterns that many mathematicians already know from the scientific typesetting system LaTeX. While Lean wasn’t the first digital proof assistant, it took off to an extent that previous systems, often seen as more finicky, did not.
