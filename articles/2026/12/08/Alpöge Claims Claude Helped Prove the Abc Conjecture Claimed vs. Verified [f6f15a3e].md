---
id: "f6f15a3ec3bc57c6"
title: "Alpöge Claims Claude Helped Prove the Abc Conjecture: Claimed vs. Verified"
url: "https://explainx.ai/blog/levent-alpoge-abc-conjecture-vojta-claude-lean-statements-only-claimed-vs-verified-december-2026"
link: "https://explainx.ai/blog/levent-alpoge-abc-conjecture-vojta-claude-lean-statements-only-claimed-vs-verified-december-2026"
source: "AISOLO Technologies Private Limited"
domain: "explainx.ai"
source_type: "community"
collector: "hackernews"
date: "2026-12-08T04:07:12Z"
published_date: "2026-12-08"
collected_at: "2026-12-08T13:03:58Z"
authors: ["hackthemack"]
language: "en"
summary: "Levent Alpöge, a mathematician at Anthropic, said on December 8, 2026 that he and an unnamed colleague obtained a set of major number theory results \"heavily heavily using Claude\": the abc conjecture over number fields, effective Roth, effective Mordell, and Vojta's conjecture. The public material is reportedly only theorem statements in Lean, with every proof replaced by a placeholder. So the…"
tags: []
orgs: ["Anthropic", "OpenAI"]
topics: ["products & launches", "models & research", "search & media", "business & funding"]
content_source: "fulltext"
word_count: 1430
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50804112"
score: 15
comments: 5
community: "Hacker News"
---

# Alpöge Claims Claude Helped Prove the Abc Conjecture: Claimed vs. Verified

AISOLO Technologies Private Limited · hackthemack · 2026-12-08

Levent Alpöge, a mathematician at Anthropic, said on December 8, 2026 that he and an unnamed colleague obtained a set of major number theory results "heavily heavily using Claude": the abc conjecture over number fields, effective Roth, effective Mordell, and Vojta's conjecture. The public material is reportedly only theorem statements in Lean, with every proof replaced by a placeholder. So the abc conjecture proof is a claim today, not a verified result.
This post lays out what Alpöge posted, what has been released, what outside parties have said so far, and how you can check progress yourself. It builds on our earlier coverage of his Riemann Hypothesis claim, where the proof code did exist and the community certified it.
Quick reference: claimed vs verified
What Alpöge posted
The primary source is a post on Alpöge's X account. It opens: "a couple days after grh an anonymous-for-now colleague and i obtained the following heavily heavily using Claude." It then lists numbered results: abc (over number fields, uniform, optimal to first order, Szpiro), effective Roth (subspace), effective Mordell (Shafarevich), and Vojta. The list continues beyond these four; see his account for the complete text.
"grh" is the generalized Riemann Hypothesis, the claim he made on November 20. The wording matters: he says "obtained," not "proved and verified," and he says the work leaned on Claude, not that Anthropic released a model result.
Secondary coverage, from The Defiant, i10x and KuCoin News, adds details that are not in the visible part of the post:
- Effective Zilber-Pink among the listed results.
- A new proof of the extended Riemann Hypothesis, with Artin and Dedekind.
- A release of 41 Lean files, 7,424 lines, with theorem statements only (KuCoin News).
- A statement that the key new definition is withheld because Alpöge fears rivals could rebuild the proofs with top models (KuCoin News).
Treat those as reported, not confirmed. The outlets are secondary. The Defiant says only that the linked files, per alphaXiv, "contain theorem statements, not full proofs."
What the abc conjecture is, and why it is a big deal
The abc conjecture, proposed in the 1980s by Joseph Oesterlé and David Masser, links addition and multiplication of whole numbers. Take coprime integers a, b and c with a plus b equal to c. The conjecture says that c is rarely much larger than the product of the distinct primes dividing a, b and c (the "radical").
Why it matters: many results follow from it. Elkies showed in 1991 that abc implies Mordell's conjecture, which Faltings proved in 1983 by other means (see the abc conjecture overview). Vojta's height inequality for curves implies abc. Szpiro's conjecture is a close relative. The word "effective" means a result gives an explicit bound on the solutions, not only that there are finitely many. Making Mordell effective would be a major step, since Faltings' proof does not give such a bound.
As background, the mainstream view is that abc is open. Shinichi Mochizuki posted a claimed proof in 2012, and the community has not accepted it. A proof that came from a Lean-checked pipeline would be a very different kind of claim, which is why people are watching.
What "statements only" means in Lean
A chain of proof steps ending in a green check, standing in for how Lean checks an abc conjecture proof
Lean is a proof assistant. You state a theorem, then supply a proof that the Lean kernel checks step by step. If you write sorry in place of a proof, Lean accepts the file but flags the gap.
That gives a clean test for this claim:
- A file with the theorem statement and sorry shows the statement is well formed. It says nothing about truth.
- The statement can still be wrong in ways that matter, for example if a definition quietly makes it easy. Readers must check that Lean's definition of "abc over number fields" matches the real one.
- Only a build with no sorry and no extra axioms counts as a checked proof.
Alpöge's package is described as a timestamp or table of contents: a public commitment to exactly what he says he will prove. That is a fair move in a priority race, but it is not evidence of the proofs. Our Riemann Hypothesis coverage shows why the second step matters: critics there questioned whether definitions in the Lean code were substantive, even after the build compiled.
How this differs from the November Riemann claim
On November 20 Alpöge released a Lean proof of roughly 17 million lines. By reports in our earlier coverage, the Lean and Mathlib communities certified it on November 21. Mathematicians quoted by Nature were split on the write-up: Andrew Granville said Alpöge should have taken time to prepare a clearer account, while James Maynard said he suspected the proof would turn out to be correct. The Register reported that Alpöge himself called the model-generated 250,000-page written proof "slop" while the Lean code stood as the checkable artifact. See Nature and The Register.
The new claim differs in four ways:
Our earlier posts on the Lean-certified GRH proof, the WSJ profile on release timing and the Navier-Stokes blowup claim with Buckmaster track how those earlier claims moved from announcement to checking.
Why withhold the key definition?
Alpöge reportedly said that once the core definition is public, "everything falls into place," and that he worries rivals could use top models to reproduce the results. That is a real tension in AI-assisted research. Open release lets the community check quickly. Staged release protects priority.
It also leaves readers with an honest limit: until the definition and proofs appear, nobody outside the team can test whether the statements are correct, whether the definitions are sound, or whether the claim holds at all. Reports also say he admitted the package still has "junk code." Those are his words as reported by secondary outlets.
Context: AI and open math in the same week
This claim lands in a busy stretch. OpenAI published exotic four-sphere results tied to the smooth Poincaré conjecture, and Nature has since run a report on that work. Alexandr Wang's essay on superintelligence and the Riemann proof and Yudkowsky's canary argument show how fast the debate is moving. For a broader map of problems agents are attacking, see Left to Solve.
The pattern across these stories is the same: claims arrive on social media first, artifacts second, expert verdicts last. The only durable signal is a build anyone can run.
How to check this claim yourself
Puzzle pieces locking around a green seal, showing an independent Lean build confirming a claimed proof
- Read Alpöge's post on X and note the exact list of results. Compare it to later coverage, which may add items he did not list.
- When he publishes the files, look for the string sorry and for any new axiom lines. Either one means the proof is not complete.
- Read the main theorem statements and the definitions they depend on. Ask whether "abc over number fields" in the code matches the textbook statement, including how the radical and heights are defined.
- Watch the Lean community Zulip and Mathlib channels for independent builds, as happened on November 21 for the Riemann claim.
- Wait for named number theorists to comment. Nature and Science covered the Riemann case within days.
- Check for an Anthropic statement. We found none for this claim.
What it means for what you build or pay
If you build with AI for research, the practical lesson is the proof-checker loop. Models can produce volume; Lean produces a yes or no. Teams using Claude or other agents for formal work should keep sorry counts, axiom lists and statement audits in their review checklist. If you are learning how agents work on hard problems, our AI builder workshop covers the verification habits that carry over.
For readers outside math, nothing in the released material changes any product today, because no proof has been published.
What is still open
- Whether any proof exists beyond statements, and when it will be released.
- Whether the definitions are the standard ones.
- Who the colleague is, and what Claude did versus what humans did.
- Whether Anthropic comments on the claim.
- Whether outside number theorists find errors or confirm.
We will add an update here if Alpöge publishes proofs or experts respond.
Related reading
Details are accurate as of December 8, 2026. The claim is one researcher's, reported by secondary outlets; check his account and the Lean community for updates.
