---
id: "000e0b9b4ff449a0"
title: "AI found a weakness in internet security. Here’s what it means for your privacy"
url: "https://fastcompany.com/91656399/ai-encryption-weakness-internet-security-privacy?partner=rss"
link: "https://fastcompany.com/91656399/ai-encryption-weakness-internet-security-privacy?partner=rss"
source: "Fast Company"
domain: "fastcompany.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-14T17:58:03Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["The Conversation"]
language: "en"
summary: "Anthropic researchers using artificial intelligence found a weakness in the math that underlies widely used cryptography in October 2026, according to a report in The New York Times. OpenAI researchers largely reproduced the finding in November, the paper’s sources said. The math, elliptic curve cryptography , helps secure websites and authorize payments. \n\n Anthropic and OpenAI confirmed that…"
tags: ["Tech"]
orgs: ["OpenAI", "Anthropic"]
topics: ["health & science", "models & research"]
content_source: "fulltext"
word_count: 336
paywalled: false
image: "https://images.fastcompany.com/image/upload/w_1280,q_auto,f_auto,fl_lossy/f_webp,q_auto,c_fit/wp-cms-2/2026/12/p-91656399-AI-foudn-weakness-in-online-security-and-what-it-means-for-digital-safety.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# AI found a weakness in internet security. Here’s what it means for your privacy

Fast Company · The Conversation · 2026-12-14

Anthropic researchers using artificial intelligence found a weakness in the math that underlies widely used cryptography in October 2026, according to a report in The New York Times. OpenAI researchers largely reproduced the finding in November, the paper’s sources said. The math, elliptic curve cryptography, helps secure websites and authorize payments.
Anthropic and OpenAI confirmed that researchers using unreleased AI models found a vulnerability, but they didn’t specify the nature of the vulnerability. They briefed American officials, including from the National Security Agency and consulted them about what to disclose. They haven’t named any specifics or published their methods. This means that organizations can’t tell from that account whether their web portals and online communications use the affected math or how much computing power an attack would require.
The AI companies say that there is no immediate threat to the public, but the news added urgency to recent calls by the NSA and other government entities for organizations to upgrade the security of their online communications.
I’m a computer scientist who studies security and privacy. In my view, an aspect of that urgency is the threat posed by future AI models. An encrypted message could be recorded today and decrypted months or years from now.
Consider a hospital’s patient portal. An encrypted medical record can stay sensitive for decades. That’s why hospitals and other institutions have reason to act today.
How encryption keeps communications private
When you open a lab result on your phone, how does your browser know it has reached your hospital? What keeps someone listening in on the network from reading along? The answer is public key cryptography, which uses a pair of mathematical “keys,” one public and one private, to lock and unlock digital information.
Before showing you data, your browser checks a digital certificate linking your hospital’s website to a public key. The website uses the matching private key to make a digital signature that your browser can verify. Anyone can check the signature, but making it requires the private key.
