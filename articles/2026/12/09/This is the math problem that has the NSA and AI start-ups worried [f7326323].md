---
id: "f73263237fc46f76"
title: "This is the math problem that has the NSA and AI start-ups worried"
url: "https://scientificamerican.com/article/how-elliptic-curve-cryptography-works-and-why-ai-could-break-it"
link: "https://scientificamerican.com/article/how-elliptic-curve-cryptography-works-and-why-ai-could-break-it"
source: "Scientific American"
domain: "scientificamerican.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-09T21:30:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Peter Hall"]
language: "en"
summary: "The NSA is urging developers to adopt quantum-resistant encryption. But the more immediate threat is AI"
tags: []
orgs: ["Anthropic", "OpenAI"]
topics: []
content_source: "fulltext"
word_count: 497
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# This is the math problem that has the NSA and AI start-ups worried

Scientific American · Peter Hall · 2026-12-09

Since the National Security Agency (NSA) urged governments and businesses to quickly switch to systems that can withstand decryption by quantum computers last week, the Internet has been crawling with theories about what was going on. On Monday the New York Times confirmed the most credible rumors: researchers at Anthropic had used artificial intelligence to find vulnerabilities in cryptography based on elliptic curves, which are used in the cryptocurrency Bitcoin and many other applications.
Here’s what that means.
Most modern cryptography works by leveraging some mathematical problem that everyone thinks is incredibly hard for a computer to solve in any reasonable amount of time. The math problem creates a secret code word that lets only those in the know past the cryptographic bouncer.
On supporting science journalism
The issue is that it’s nearly impossible to know for certain how hard these math problems really are. Instead researchers have to perform stress tests on cryptographic assumptions and systems to see which problems will stand the test of time. And now it seems that cryptography built on elliptic curves may be easier to crack than people expected.
Elliptic curves are made by following the (x, y) coordinates along the equation y2 = x3 + Ax + B, where both A and B are the numbers that tell you which specific curve this is. Elliptic curves tend to look a little nubby when graphed, but along their bends lies the sort of hard problem that cryptographers want.
Points on elliptic curves can be added together while always ultimately sticking to the curve. In particular, one point can be added to itself many times over, resulting in a new point that’s a special sort of multiple of the original.
This property provided the baseline hard problem (known as the elliptic curve discrete logarithm problem) for elliptic curve cryptography. The bouncer here, so to speak, is the point that’s some unknown multiple of the original point. The secret code word is the multiple that it really is.
Cryptographers have known since the 1970s that a simpler problem called the discrete logarithm could be used for encryption. By the early 2000s the cryptography community became convinced that the elliptic curve variant could achieve the same amount of security much more cheaply because the elliptic curves and their points could create a useful amount of hardness from very short descriptions. This style of cryptography became popular for things like cryptocurrency soon after.
The discrete logarithm and elliptic curves were already known to be weak against quantum computers. Now Anthropic and, subsequently, OpenAI have confirmed that they are not so safe against regular computers either—causing the NSA to take action. While the exact scope of the problem is unknown and likely classified, it’s possible that AI models found an easier way to guess the elliptic curve code word without actually knowing it. Even if these guesses weren’t perfect, they could reduce the security of elliptic curve cryptography enough that cryptographers aren’t comfortable with it anymore.
