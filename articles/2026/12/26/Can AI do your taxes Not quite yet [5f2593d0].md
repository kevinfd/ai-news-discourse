---
id: "5f2593d07934284f"
title: "Can AI do your taxes? Not quite yet"
url: "https://blog.colelabs.dev/posts/irs-solving-part1"
link: "https://blog.colelabs.dev/posts/irs-solving-part1"
source: "blog.colelabs.dev"
domain: "blog.colelabs.dev"
source_type: "community"
collector: "hackernews"
date: "2026-12-26T22:49:13Z"
published_date: "2026-12-26"
collected_at: "2026-12-27T13:03:01Z"
authors: ["atcole"]
language: "en"
summary: "Can AI Do My Taxes? Not Quite Yet\nIt's December 2026. AI has just solved some of the hardest problems in Mathematics and Computer Science (The Riemann Hypothesis, VP ≠ VNP), it has potentially helped discover a dwarf planet candidate, and AlphaFold solved protein folding and won a Nobel Prize in the process.\nBut it still can't do your taxes? Why not?\nCan AI Do Your Taxes?\nIt turns out, for a…"
tags: []
orgs: []
topics: ["policy & regulation", "models & research", "health & science"]
content_source: "fulltext"
word_count: 831
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51067754"
score: 30
comments: 62
community: "Hacker News"
---

# Can AI do your taxes? Not quite yet

blog.colelabs.dev · atcole · 2026-12-26

Can AI Do My Taxes? Not Quite Yet
It's December 2026. AI has just solved some of the hardest problems in Mathematics and Computer Science (The Riemann Hypothesis, VP ≠ VNP), it has potentially helped discover a dwarf planet candidate, and AlphaFold solved protein folding and won a Nobel Prize in the process.
But it still can't do your taxes? Why not?
Can AI Do Your Taxes?
It turns out, for a subset of people in the United States, AI can probably do your taxes today! In fact, there is a benchmark just for this right now called TaxCalcBench which has a sample set of 50 mid-complexity returns. But there are several features of taxes and the tax system that make it particularly difficult for us to rely on AI today for all tax returns.
The first, as you can see from the benchmark, is that the top AI on the leaderboard only gets 89.8% of returns correct, and for taxes this is a big problem because how would you know if you are in that 10.2%?! This leads us to our first rule about a system that does your taxes:
- A tax return has to be 100% correct for it to be usable
The next question is, how do you know if it is 100% correct? You might think that you would be able to prove that a return is correct by reading the statute and making some formal verification that it passes the conditions applied by all of the statutes. The problem with doing this for the tax system is that the tax code itself is logically inconsistent! Unlike the math theorems above, there are errors, overlapping rules, and ambiguity in the tax code, and in order to actually prepare a return something (or someone) has to make a decision on those. That brings us to our next two requirements:
- It has to deal with the inherent complexity and ambiguity of the tax code, and the variety and inconsistency of the inputs required in order to fill out a return.
- It has to be verifiably correct, given a certain set of inputs, and show which decisions it made in the face of overlapping regulations and ambiguity
So now we have the reasons why this is a hard math problem. The last part of this equation though is the human element. Most CPAs rely on three things in order to have the information necessary to generate a return: Input documents (W2s, 1099s, etc.), client answers ("Did you have healthcare all year?", "Do you want to file as MFJ or MFS?"), and decisions a CPA might have to make ("Does this home office qualify for a deduction?"). This part AI is actually pretty good at, but dealing with the human element is and has always been hard. This is our last requirement for a system:
- It has to be able to collect and verify the right input information that goes into the return
After all that, I have one final requirement that isn't strictly necessary.
- It should be cheap and quick to calculate
Theoretically, with the other four problems solved, an AI could create a fileable return. If we add this last requirement, it unlocks a lot of new use cases that were previously too expensive to consider such as "what if?" planning, cheap estimates, and policy analysis.
There is an issue we won't solve with LLMs, which is the issue of Regulatory Capture in the tax system. Some companies have lobbied to make it hard and expensive for someone to file their own taxes. The solution today is to print your return and mail it, but I hope that someone else will solve this problem in the future.
What Does A Solution Look Like?
Given these product requirements, here is the solution we have created with OpenReturn.
The diagram can be split into 3 parts:
- An AI, or in our case a two-agent AI system, helps you collect the necessary inputs for filing a return. Those inputs include Tax Documents (W2s, 1099s, etc.), human-provided answers ("Did you have healthcare all year?"), and AI Decisions ("Should I file form 8962?")
- A deterministic engine, takes those inputs and cheaply and quickly generates output forms, and also responds back with missing inputs or required information.
- Formal Verification + Example Returns test the engine itself to check that both the returns are verifiable following the tax code and you can cite the decisions and rules that verify each line of the return.
This gives us the shape of a solution, and the next question is how to build it. In our follow-on posts, I'll describe in greater detail each part of the system and how it works, as well as continue to go into greater detail about everything I've learned about the tax system while building this.
In the meantime, the project is in beta and I would love to have you all try it out!
