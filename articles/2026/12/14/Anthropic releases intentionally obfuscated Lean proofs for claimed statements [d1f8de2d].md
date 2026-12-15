---
id: "d1f8de2d41e6558f"
title: "Anthropic releases intentionally obfuscated Lean proofs for claimed statements"
url: "https://math.mit.edu/~drew/alpoge-anon-claude"
link: "https://math.mit.edu/~drew/alpoge-anon-claude"
source: "math.mit.edu"
domain: "math.mit.edu"
source_type: "community"
collector: "hackernews"
date: "2026-12-14T20:58:22Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["spootydooty"]
language: "en"
summary: "Verification of the Alpöge–Anonymous–Claude Lean proofs\nIndependent checks of the 15 Lean projects received on 12 December 2026, against the 41 statements published on 7 December (statements_only.tar.gz)\nAndrew Sutherland (MIT), checks run with Claude Code. Page last updated 2026-12-14 16:28 UTC. All checks have finished.\nEach project is built in a sandbox and its theorems are compared with the…"
tags: []
orgs: ["Anthropic"]
topics: []
content_source: "fulltext"
word_count: 307
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50899093"
score: 121
comments: 97
community: "Hacker News"
---

# Anthropic releases intentionally obfuscated Lean proofs for claimed statements

math.mit.edu · spootydooty · 2026-12-14

Verification of the Alpöge–Anonymous–Claude Lean proofs
Independent checks of the 15 Lean projects received on 12 December 2026, against the 41 statements published on 7 December (statements_only.tar.gz)
Andrew Sutherland (MIT), checks run with Claude Code. Page last updated 2026-12-14 16:28 UTC. All checks have finished.
Each project is built in a sandbox and its theorems are compared with the published statements and rechecked by several independent proof checkers. Results, logs and exports are posted here as they become available. Together the 15 projects come to 100,327 modules and 14,577,554 lines of Lean, on top of Mathlib.
Related: bridges from the published abc and ERH statements to the corresponding statements of Formal Conjectures; RFC 3161 timestamps of the logs, the inputs and the export hashes, taken on 13 December 2026.
The Lean source, exactly as we received and checked it: 14 tarballs (225 MB), with their hashes.
Summary
- The statements are the 41 Lean files Alpöge published on 7 December 2026: statements_only.tar.gz (sha256 8320c39d8c43ba74…). Each project page shows the statements it proves and links our copy of each file.
- All 41 published statements are proved in these projects: each has one or more theorems in the proofs whose statement is the published statement or, for 15 of them, its named parts.
- 41 of 41 statements pass every check that has finished, none fails a check. For every target the comparison with the published statement passes, the proof depends only on Lean’s three standard axioms, and Lean’s kernel accepts it.
- Some checkers reached limits of their own on some targets (step budgets, recursion or stack depth), without rejecting anything; each project page says which and what gets past them.
- These checks show that Lean accepts proofs of the published statements. Whether those statements say what is intended is a separate question, not settled here.
