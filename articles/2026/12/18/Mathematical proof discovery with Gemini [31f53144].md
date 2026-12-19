---
id: "31f53144efefb1cc"
title: "Mathematical proof discovery with Gemini"
url: "https://research.google/blog/mathematical-proof-discovery-with-gemini"
link: "https://research.google/blog/mathematical-proof-discovery-with-gemini"
source: "Google Research"
domain: "research.google"
source_type: "research"
collector: "rss"
date: "2026-12-18T19:40:00Z"
published_date: "2026-12-18"
collected_at: "2026-12-19T13:03:05Z"
authors: []
language: "en"
summary: "Algorithms & Theory"
tags: ["Algorithms & Theory", "Machine Intelligence"]
orgs: ["Google"]
topics: ["models & research", "chips & infrastructure", "health & science"]
content_source: "fulltext"
word_count: 1407
paywalled: false
image: "https://storage.googleapis.com/gweb-research2023-media/original_images/Open_Graph.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Mathematical proof discovery with Gemini

Google Research · 2026-12-18

December 18, 2026
Aranyak Mehta for the Cogentic Team, Google Research
As AI plays a growing role in mathematical research—increasingly contributing to open problems across the field—we share several recent milestones across number theory, algorithmic economics, game theory, learning theory, combinatorics, and complexity.
AI is playing a growing role in mathematical research, increasingly contributing to open research problems across the field. In this blog post, we share several recent research milestones from our team and internal and external domain experts using Gemini models, including Gemini 4 Argon, Gemini 4 Carbon, and Gemini 4 Neon.
With Cogentic, our multi-agent system built with Gemini, we have made substantial progress on several problems across theoretical computer science and pure mathematics. We share a selected set of results from over the past few months here:
- Cohen–Lenstra heuristics (Oε(X1/4+ε) → exactly 2): Class groups trace back to Gauss's Disquisitiones Arithmeticae (1801) and measure how unique prime factorization fails in larger number systems. In 1984, Cohen and Lenstra predicted their average behavior, though almost none of those predictions have been proved. Working with number theorist Carlo Pagano, our system built with Gemini proved the first new exact case since 1971, pinning down a key average (5-torsion) to exactly 2 and bounding how much a second case (3-torsion) can vary.
- Integer factoring & discrete logarithms (LN[1/2] → LN[1/3]): How fast can a whole number be split into its prime factors? The best provable running time had been stuck at LN[1/2] since 1992, whereas the well-known Number Field Sieve is heuristically believed to run in time LN[1/3]. Gemini closed this longstanding theoretical proof gap by giving the first proven algorithm matching this LN[1/3] exponent – albeit much slower than existing factoring methods in practice. It also gives the first subexponential deterministic algorithm (LN[3/4]), and breaks a 12-year theoretical barrier for discrete logarithms in small-characteristic finite fields (nO(log n) → no(log n)).
- Approximate Nash equilibrium (1/3 → 1/5): John Nash proved in 1950 that equilibria always exist, but computing one is known to be computationally hard. Many researchers have since worked on computing approximate equilibria efficiently, yet the best polynomial-time guarantee had only reached ⅓ (and very recently ~0.31). Gemini found an algorithm to compute a 1/5-approximate equilibrium of any two-player game in polynomial time, the largest improvement in nearly 20 years.
- Slow convergence of fictitious play (T−1/3 → T−Θ(1/√N)): Proposed by George Brown and proved to converge by Julia Robinson in 1951, fictitious play is a classic model of players learning an equilibrium by reacting to their opponent's past play. Yet since Samuel Karlin's 1959 conjecture, researchers couldn't settle how quickly it converges. Gemini proved that convergence degrades dramatically as games grow, taking exponentially more rounds to reach equilibrium (concurrent with work by Abernethy, Lazarsfeld, and Wibisono).
- Erdős–Hajnal conjecture for all paths (P5 → All Pk): Ramsey's theorem guarantees a logarithmic clique or independent set in every graph; in 1977, Paul Erdős and András Hajnal conjectured that excluding any fixed induced subgraph makes this exponentially larger (polynomial). Yet little is known—even the 5-vertex path (P5) was only solved in 2023. Gemini first proved P6 (verified by Junehyuk Jung and Joonkyung Lee). While pursuing the general case, we learned Tung H. Nguyen had proved all paths, and Gemini independently proved all Pk—plus spiders, birds, sawtooths, brooms, and small trees.
- Graph edge reconstruction (Ω(n log n) → 1000n): Imagine deleting one connection at a time from a network and handing someone the resulting deck of partial graphs—can they uniquely rebuild the original? Frank Harary conjectured in 1964 that the answer is always yes, making it one of graph theory's most famous open puzzles. For nearly half a century, Vladimír Müller's 1977 bound meant general reconstruction was only guaranteed for graphs with at least Ω(n log n) edges. Gemini breaks this 49-year-old density barrier and proves that graphs with as few as linearly many edges can be uniquely reconstructed.
- Breaking the square-root barrier for log-rank (√r → r1/2 − ε): Posed by László Lovász and Michael Saks in 1988, the log-rank conjecture is one of the central open problems in theoretical computer science—asking whether the minimum number of bits two parties must exchange to compute a Boolean function is fundamentally determined by the matrix rank r of its truth table. For years, progress stalled at the square-root barrier, which was first reached up to a log factor by Shachar Lovett (O(√r log r), 2014/2016) and tightened to O(√r) by Benny Sudakov and István Tomon (2023). Gemini broke this √r barrier by improving the exponent to ½ - ε for a small epsilon.
- Polynomial sample compression for VC classes (O(d2 · 2d) → O(d2 log2 d)): Inspired by Occam's razor—the idea that simpler explanations generalize better—Nick Littlestone and Manfred Warmuth introduced sample compression in 1986: if a learning rule can be reconstructed from just a few key training examples, it is guaranteed to generalize. Sally Floyd and Warmuth (1995) conjectured that the number of examples needed should scale linearly with a class's VC dimension d. Moran and Yehudayoff (2016) gave the first general bound depending only on VC dimension d, though it was exponential in d. Gemini breaks through to a near-quadratic O(d2 log2 d) bound, settling the polynomial version of their conjecture.
We invite the research community to explore our ongoing catalog of results on our website.
Frontier large language models can already produce impressive mathematical insights in a single response. Yet anyone who has worked on an open research problem knows that a single flash of intuition is rarely enough to reach a complete, rigorous proof. Real mathematical research is a long-horizon, iterative process: researchers explore competing conjectures in parallel, test promising lemmas against potential counterexamples, hit dead ends, record what failed and why, and gradually assemble verified stepping stones into a coherent proof.
The results mentioned above were powered by Cogentic – a multi-agent system we introduced in our earlier paper “Cogentic: Multi-Agent Orchestration for Automated Proof Discovery”. Starting from nothing more than a problem statement, Cogentic coordinates specialized AI agents to discover, stress-test, refine, and formalize research-level proofs across mathematics and theoretical computer science.
We designed Cogentic around how human research groups actually operate: dividing work among complementary roles rather than asking a single agent to do everything at once. Over the past few months, built with Gemini models, Cogentic has progressed from solving narrower open questions in the authors' own areas of expertise—ones that had resisted our own efforts—to breaking decades-old barriers across number theory, combinatorics, game theory, and learning theory. These results are either verified by human experts or formally machine-checked end-to-end in Lean 4.
Automating proof search only advances science if the resulting mathematics is trustworthy, transparent, and readable by the broader community. Three practices guide our releases:
- Formal verification wherever possible: By pairing natural-language discovery with automated Lean 4 formalization, we eliminate subtle hidden gaps and make verification mechanical.
- Human-readable exposition: Machine-checked certificates verify correctness, but mathematics advances through understanding. Cogentic produces the final papers which have been very readable on their own. We also work with domain experts to write clear, community-standard expositions alongside formal proofs. Even in its initial wave, Cogentic's raw outputs were coherent and readable on their own; domain experts verified every step and added framing and exposition for publication. For example, in the case of the result on Sample Compression, we were fortunate to have Manfred Warmuth and Shay Moran as colleagues; Warmuth originally proposed the conjecture and Moran was an author of the previous result.
- Clear scholarly attribution: When our systems independently rediscover or follow up on concurrent human work—as with Tung H. Nguyen's proof of Erdős–Hajnal for all paths or concurrent results on fictitious play and deterministic factoring—we communicate directly with the authors and credit prior work explicitly.
Cogentic team: Yang Cai, Vineet Gupta, Yanchen Jiang, Christopher Liaw, Aranyak Mehta, Grigoris Velegkas, and Di Wang.
This work has benefited greatly from the support of many colleagues along the way. We warmly thank Michael Brenner, Corinna Cortes, Anupam Gupta, Guru Guruganesh, Kaylie Hausknecht, Junehyuk Jung, Robin Kothari, Joonkyung Lee, Thang Luong, James Manyika, Yossi Matias, Shay Moran, Renato Paes Leme, Carlo Pagano, Anand Patel, Junyang Shen, Manfred Warmuth, Manzil Zaheer, Mingfei Zhao, and Weiqiang Zheng, for close collaborations on individual results, useful discussions, and feedback.
Finally, all credit to the Gemini team for building the highly capable models that made this work possible.
  ×
