---
id: "80359feb32eb91f4"
title: "No, the Riemann hypothesis proof is not ‘alien math’"
url: "https://scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math"
link: "https://scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math"
source: "Scientific American"
domain: "scientificamerican.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-08T17:00:00Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Joseph Howlett"]
language: "en"
summary: "Despite reports of “alien math” that no human understands, the math community’s lively efforts to make sense of the proof are already well underway"
tags: []
orgs: ["Anthropic"]
topics: ["models & research", "business & funding", "agents & coding"]
content_source: "fulltext"
word_count: 755
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# No, the Riemann hypothesis proof is not ‘alien math’

Scientific American · Joseph Howlett · 2026-12-08

In the weeks after artificial intelligence helped to claim the ultimate math trophy, solving the Riemann hypothesis, mathematicians have wasted no time in studying the enormous proof it produced.
In a lively worldwide collaboration hosted on an online chat server, top experts immediately began sharing their efforts—with the help of their own AI agents—to make sense of the proof Anthropic employee Levent Alpöge posted to his website on November 20. Less than a month later they’ve already managed to sketch the broad mathematical contours of how the proof works. (In the meantime, however, Alpöge has claimed an even more transformative proof of the Riemann hypothesis—along with dozens of other solutions to famous open problems.)
“There had been speculation that we might get an AI-generated proof that was completely alien and incomprehensible to humans,” says Andrew Sutherland, a mathematician at the Massachusetts Institute of Technology. “We are not in that scenario.”
On supporting science journalism
A key initial step came when another Anthropic employee, Luke Sernau, managed to greatly reduce the size of Alpöge’s proof. It was originally uploaded as 17 million lines of code in the Lean programming language, which automatically verifies a proof’s every step. Sernau’s reduction is around 76,000 lines, a size that is not unusual for a significant human-generated proof and much easier for experts to parse.
In fact, the Riemann proof’s structure is remarkably simple, when viewed from a bird’s-eye vantage.
The Riemann hypothesis dictates where the prime numbers fall along the number line. It essentially says that they occur according to an intricate, prescribed pattern. No matter how high you count, it claims, you’ll never come across a sudden, aberrant clump of lots of primes. That would break the harmonious pattern of the primes and violate the hypothesis. So if you show that such a clump can never appear, you can prove the hypothesis.
This is essentially what Alpöge and an internal version of Anthropic’s AI model Claude did: they contemplated the biggest possible clump of primes that could occur and then calculated that the clump must, in fact, be very small. Working together, the man-machine duo did this by first devising a kind of “magic number” that could be evenly divided by every prime in the clump. Then came the crucial next step: showing that the magic number itself was not too large.
In fact, the argument coarsely mirrors an 1852 work on prime number theory by the 19th-century Russian mathematician Pafnuty Chebyshev, in which he proved what we would today recognize as a baby version of the Riemann hypothesis. But the finer details of Alpöge’s result—constructing the magic number and showing that it’s sufficiently small to prove the Riemann hypothesis—are where the real gnarly math happens.
“This proof is using all of the human-made mathematics over the last 60 years in number theory,” says Paul Nelson, a mathematician at Aarhus University in Denmark. “I would call it a ‘final boss’ type of proof that brings it all together.”
With the help of AI, Nelson has broken up the proof’s essential ingredients into a long sequence of exercises. The idea is that by doing all the exercises, a mathematician can get a fairly complete grasp of the proof. Nelson himself has only worked through a couple hundred so far—the proof uses human ideas, he says, but with “some kind of ‘alien’ energy going on.”
This emerging picture is different from the one experts had initially gleaned from Alpöge’s four-page “remarks” document, which he uploaded alongside the Lean code. In those comments, Alpöge credited a new Claude-generated proof of one of the pillars of 20th-century mathematics, a theorem by mathematician Pierre Deligne, as the clincher. But that reproof doesn’t seem to be used in the actual Lean code. “It was maybe philosophically motivating,” Nelson says, “but I don't think it’s obviously logically necessary.”
“I don’t really see the connection,” agrees Will Sawin, a mathematician at Princeton University. But it’s common, he adds, for mathematicians to be inspired by some philosophical nugget without that inspiration obviously showing up in their proof’s final form. “It helps that one person to understand and produce something,” Sawin says, “and then the thing they produce, other people will interpret differently.”
Without much clearer explanations from Alpöge, his fellow mathematicians are still left to grapple with the million-dollar question: Who is most responsible for the breakthrough—him or his internal model of Claude? “It’s very hard to know the answer to that,” Sawin says, “because we’re not going to see the conversations he had with the AI.”
