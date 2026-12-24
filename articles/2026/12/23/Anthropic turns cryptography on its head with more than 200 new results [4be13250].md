---
id: "4be13250bfb6ec07"
title: "Anthropic turns cryptography on its head with more than 200 new results"
url: "https://scientificamerican.com/article/anthropic-turns-cryptography-on-its-head-with-more-than-200-new-results"
link: "https://scientificamerican.com/article/anthropic-turns-cryptography-on-its-head-with-more-than-200-new-results"
source: "Scientific American"
domain: "scientificamerican.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-23T17:45:00Z"
published_date: "2026-12-23"
collected_at: "2026-12-24T13:03:37Z"
authors: ["Peter Hall"]
language: "en"
summary: "The 222 papers span all areas of theoretical cryptography"
tags: []
orgs: ["Anthropic", "OpenAI"]
topics: ["models & research", "health & science", "search & media"]
content_source: "fulltext"
word_count: 534
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Anthropic turns cryptography on its head with more than 200 new results

Scientific American · Peter Hall · 2026-12-23

Cryptographers got a surprise present—or, depending on your outlook, a lump of coal—for the holidays this year. Yesterday the artificial intelligence company Anthropic dumped 222 manuscripts spanning cryptography and theoretical computer science, with many of them greatly improving on the state of the art.
Encryption is all about building off of difficult math problems. The new results touch many different areas of cryptography, from harnessing new math problems with encryption schemes to building new relationships between lattices, a special kind of math problem that cryptographers believe will be tricky for quantum computers. The drop also contains new verifications and code in the mathematical language of Lean, as well as algorithms for problems that are not directly related to cryptographic schemes.
All in all, this is a huge set of results for the theory of security, though the practical effect of any of the findings on existing encryption schemes is limited. Paper 18 in the drop, for instance, builds an encryption scheme with keys that would be at least 1122^2^2^2^42,000 bits long (yes, those are each an extra exponent), an unfathomably large number that is exponentially larger than the number of atoms in the universe. As much as previous AI-generated cryptographic results were criticized for being unrealistic, some of these are a leap beyond even that.
On supporting science journalism
Notably, Anthropic claims to have new constructions of indistinguishability obfuscation (iO), a notoriously powerful but complicated cryptographic paradigm that essentially allows someone to hide the exact manner in which a piece of code works. The paradigm has had a tumultuous history in cryptography: iO was discounted as too good to be true by many for years until 2020, when a group of researchers managed to build it from four carefully picked assumptions, bringing it closer than ever to reality. Anthropic claims it has reduced that number to one well-understood problem.
The results are largely not practical; instead they map out new theoretical ground for cryptographers to explore. Even with these caveats, many of the findings would have easily merited high-profile publications in the field in a pre-AI world.
Around 60 of the results concern public-key cryptography, the kind of encryption behind online banking and encrypted messaging. Many of the new papers construct public-key cryptography from new assumptions, which University of California, Los Angeles, professor Amit Sahai says is “amazingly good news for postquantum, post-AI cryptography,” meaning new cryptography techniques that could protect against the abilities of quantum computers and AI.
Recently the safety of cryptographic systems has come into question after OpenAI and Anthropic disclosed results to the U.S. government about breakthroughs that their models unearthed. While none of the groups involved has confirmed the cause for alarm, those results likely were related to encryption schemes based on elliptic curves, a special kind of equation that is used by encryption schemes such as the ones employed by Bitcoin.
Anthropic’s newly dropped papers are all credited only to Claude, the company’s AI model, and Anthropic warns that they are largely unpolished manuscripts. Still, it’s becoming increasingly clear that the future of theoretical research will be built using these machines. “This is the beginning of a new era in cryptographic exploration, powered by AI systems,” Sahai says.
