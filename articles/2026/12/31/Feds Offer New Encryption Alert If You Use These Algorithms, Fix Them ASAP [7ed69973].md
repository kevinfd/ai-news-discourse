---
id: "7ed69973a37ec589"
title: "Feds Offer New Encryption Alert: If You Use These Algorithms, Fix Them ASAP"
url: "https://pcmag.com/news/feds-offer-new-encryption-alert-if-you-use-these-algorithms-fix-them-asap"
link: "https://pcmag.com/news/feds-offer-new-encryption-alert-if-you-use-these-algorithms-fix-them-asap"
source: "PCMag"
domain: "pcmag.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-31T18:59:10Z"
published_date: "2026-12-31"
collected_at: "2027-01-01T13:03:21Z"
authors: ["Rob Pegoraro"]
language: "en"
summary: "According to 'additional detailed guidance' from the NSA, CISA, and NIST, web encryption seems reasonably secure for now, but certain cryptocurrency systems may face a more immediate threat."
tags: []
orgs: ["US government", "Google", "Apple", "OpenAI", "Anthropic", "Meta", "Microsoft"]
topics: ["policy & regulation"]
content_source: "fulltext"
word_count: 682
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Feds Offer New Encryption Alert: If You Use These Algorithms, Fix Them ASAP

PCMag · Rob Pegoraro · 2026-12-31

Four weeks after posting direct but not terribly detailed guidance to accelerate improvements in online encryption, the federal government's security professionals renewed that call—and this time, nobody can accuse them of vagueposting.
A Wednesday joint statement from the Cybersecurity and Infrastructure Security Agency (CISA), the National Institute of Standards and Technology (NIST), and the National Security Agency (NSA) provided "additional detailed guidance" on four categories of encryption that most need to be replaced by post-quantum cryptography (PQC).
"We are advising that the following cryptographic algorithms should be migrated to PQC on an accelerated timeline to ensure the security of sensitive information," the statement says. Those categories are:
- DSA (Digital Signature Algorithm)
- Older forms of Diffie-Hellman encryption "such as IKE groups 22, 23 and 24";
- Elliptic curve pairing-based cryptography
- Elliptic-curve cryptography based on prime-field curves "other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)"
The government judges the first three as most in need of replacement or at least additional defense. "DSA, the deprecated Diffie-Hellman groups, and pairing-based cryptography are the most vulnerable and should be mitigated immediately by configuring or updating to approved cryptography, implementing other compensating controls which eliminate exposure to adversary attack, and/or adding layers of protection until full configuration or updates can be implemented," the statement reads.
It uses slightly less-urgent language for the last category: "Elliptic curve cryptography should be quickly transitioned in accordance with NSA's CSA and guidance from NIST and CISA."
That last type of encryption is also the most widely used, but researchers had already suggested it was among the subjects of the NSA's Dec. 2 advisory. That statement cited research by unnamed AI firms, and days later, Anthropic and OpenAI identified themselves as the sources—revealing potentially exploitable flaws in "some cryptographic systems currently in use."
The day after the NSA's post, Google and Mozilla announced plans to accelerate ongoing transitions to PQC encryption between sites and their Chrome and Firefox browsers by deprecating P-256 elliptic-curve encryption in early 2027. Microsoft posted a similar announcement about its Edge browser on Dec. 4, and Apple confirmed its own plan to retire P-256 in Safari with a Dec. 9 GitHub code commit.
Post-quantum cryptography replaces the algorithms behind current encryption standards with more complex equations that should resist the more-powerful processing promised by quantum computers—once they exit laboratories and deliver more reliable output.
Cloudflare's PQC-transition stats already show that 73% of human browser traffic crossing the web-reliability firm's network uses post-quantum encryption, while 40% of origin servers (PCMag.com, a Cloudflare customer, is among them) are post-quantum ready.
But while we apparently don't need to worry about a new tool breaking encryption everywhere—the key plot point of the hacker-caper flick Sneakers—individual sectors may have more to fear. In particular, some cryptocurrency tokens and platforms seem to face near-term risks.
In a helpful thread on X breaking down the new advisory, Johns Hopkins University cryptography Professor Matthew Green observed that "a lot of the cryptocurrency space" relies on pairing-based cryptography, name-checking the likes of the decentralized blockchain Ethereum, the cryptocurrency mixer Tornado Cash, and privacy-optimized cryptocurrency Zcash.
At the end of that thread, Green urges everyone else in online security not to sleep on the government's new warning, noting that the parties involved chose to post it the day before New Year's Eve rather than wait until after the holidays. "It cannot have been easy for anyone to put this together," he wrote. "Someone is trying very hard to tell us something. Ignore it if you want, but don't blame me."
About Our Expert
Rob Pegoraro writes about interesting problems and possibilities in computers, gadgets, apps, services, telecom, and other things that beep or blink. He’s covered such developments as the evolution of the cell phone from 1G to 5G, the fall and rise of Apple, Google’s growth from obscure Yahoo rival to verb status, and the transformation of social media from CompuServe forums to Facebook’s billions of users. Pegoraro has met most of the founders of the internet and once received a single-word email reply from Steve Jobs.
