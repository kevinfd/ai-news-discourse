---
id: "cdef79e1a209bba9"
title: "Forget the hyperbole. Here's what Anthropic's encryption paper really means."
url: "https://arstechnica.com/security/2026/12/forget-the-hyperbole-heres-what-anthropics-encryption-paper-really-means"
link: "https://arstechnica.com/security/2026/12/forget-the-hyperbole-heres-what-anthropics-encryption-paper-really-means"
source: "Ars Technica"
domain: "arstechnica.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-01T19:17:08Z"
published_date: "2026-12-01"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Dan Goodin"]
language: "en"
summary: "Over the weekend, much of the security world was in a tizzy over the possibility that an AI-assisted research paper describing a new encryption attack meant \" It’s the End of the World as We Know It .\" Now that the paper has been published, another song comes to mind: \" Is That All There Is ?\" \n The unwarranted fear was stoked by hyperbolic headlines and social media posts suggesting a…"
tags: ["AI", "Biz & IT", "Features", "Security", "Anthropic", "lattices", "post quantum cryptography"]
orgs: ["Anthropic", "Google"]
topics: ["models & research", "search & media"]
content_source: "fulltext"
word_count: 361
paywalled: false
image: "https://cdn.arstechnica.net/wp-content/uploads/2026/12/quantum-cryptography-1152x648.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Forget the hyperbole. Here's what Anthropic's encryption paper really means.

Ars Technica · Dan Goodin · 2026-12-01

Over the weekend, much of the security world was in a tizzy over the possibility that an AI-assisted research paper describing a new encryption attack meant “It’s the End of the World as We Know It.” Now that the paper has been published, another song comes to mind: “Is That All There Is?”
The unwarranted fear was stoked by hyperbolic headlines and social media posts suggesting a then-forthcoming paper, drafted with the help of Anthropic AI models, would reveal a practical method for defeating the cryptography systems the world relies on today. Once it was finally released, the paper described nothing of the sort. Instead, it describes a wildly theoretical attack against a form of post-quantum cryptography known as MLWE, short for module learning with errors. MLWE forms the basis of two current PQC standards: ML-KEM and ML-DSA.
Important, but not for the reasons we were told
To appreciate just how fantastical the attack is, consider this: when applied to ML-KEM-512—the weakest form of ML-KEM—the algorithm produces intermediate mathematical problems with more than 210,400, or roughly 103,131, dimensions. Each dimension represents an independent coordinate in the mathematical space being analyzed.
For perspective, the observable universe is estimated to contain roughly 1080 atoms. The requirements for breaking ML-DSA are equally impractical. A panel of researchers said that the cost of 21,000 quantum operations required for an attack “would be far below its cost for the smallest parameter sets (ML-KEM-512 and ML-DSA-44).”
In practical terms, that means the algorithm poses zero danger. If Anthropic had been looking for a way to distract the world from its less-than-spectacular IPO two weeks ago, the pre-announcement of the paper succeeded brilliantly.
“If you had an ML-KEM public key you wanted to break, and infinite compute and time available, you could try every possible private key and you would be done a lot faster than with the Anthropic attack (the end of the universe would catch up with you in either case, but compared to each other, the Anthropic one still takes an eternity),” Sophie Schmieg, a PQC expert at Google, told Ars. “That’s why I’m saying the paper should not have gone through the press cycle.”
