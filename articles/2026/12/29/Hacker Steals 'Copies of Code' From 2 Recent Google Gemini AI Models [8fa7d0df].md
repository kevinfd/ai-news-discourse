---
id: "8fa7d0df6dbdcafb"
title: "Hacker Steals 'Copies of Code' From 2 Recent Google Gemini AI Models"
url: "https://pcmag.com/news/hacker-steals-copies-of-code-from-2-recent-google-gemini-ai-models"
link: "https://pcmag.com/news/hacker-steals-copies-of-code-from-2-recent-google-gemini-ai-models"
source: "PCMag"
domain: "pcmag.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-29T19:51:21Z"
published_date: "2026-12-29"
collected_at: "2026-12-30T13:03:40Z"
authors: ["Rob Pegoraro"]
language: "en"
summary: "Google says the attacker exploited a 'vulnerability involving an employee credential' to access code for Gemini 4 Hydrogen and Gemini 4 Carbon, but it offered no further details."
tags: []
orgs: ["Google", "China", "Meta", "Apple", "US government"]
topics: ["models & research", "agents & coding", "jobs & society", "chips & infrastructure"]
content_source: "fulltext"
word_count: 674
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Hacker Steals 'Copies of Code' From 2 Recent Google Gemini AI Models

PCMag · Rob Pegoraro · 2026-12-29

Unspecified attackers helped themselves to a Christmas present of code from two of Google's more recent AI models, the company reported in a Tuesday blog post.
"On December 24 and 25, 2026, Google experienced a cyber intrusion into a standalone cloud testing environment hosting Gemini models," wrote Heather Adkins, VP of security engineering, and Chris Betz, CISO of Google Cloud. "The attacker exploited a vulnerability involving an employee credential to obtain copies of code from versions of two widely available AI models — Gemini 4 Hydrogen and Gemini 4 Carbon."
Google unveiled the former in mid-November, describing it as optimized for "speed and efficiency for everyday coding and agentic workflows"; it shipped the latter in late October as a frontier model with "state-of-the-art cybersecurity and long horizon capabilities."
Google's post cites "no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data" or access to "our unreleased, next-generation offerings."
The biggest mystery in this brief post is how the attacker compromised a Googler's login. Google made USB security keys mandatory for employee access in 2017. A year later, the company told cybersecurity journalist Brian Krebs that it had seen zero "reported or confirmed account takeovers" among employees since requiring those keys, which, like passkeys, can't be fooled by phishing scams.
Google's press office did not respond to a query sent Tuesday morning about whether that success record had persisted since 2018.
The kill chains in account compromises have become much more devious since then, sometimes even fooling developers working at security firms. In December, the password-manager service 1Password reported that one of its developers fell prey to an elaborate scam that began with a fake job interview. A "live coding challenge" then allowed the attacker to use malicious code to traverse from the 1Password employee's personal PC to a second Linux device that was not running the company's full security tooling.
1Password reported that the rest of its security defenses worked against what it deemed an AI-assisted attack, with no compromise to the end-to-end encrypted vaults of customers. The cryptocurrency firm Binance was not so lucky against a similar attack, with North Korean attackers looting $6.3 billion from that exchange.
The other mystery in Google's post is what the attackers did take, with many observers highlighting that its description didn't mention model weights, the numerical parameters fed into a model that help it to approximate human intelligence.
Google shipped Hydrogen and Carbon as closed-weight models that customers must rent, while users can download and run open-weights models (to be distinguished from fully open-source models) on their own hardware. Exfiltrating the weights of those two models would open up many possibilities–bad possibilities if, say, Hydrogen's information-security capabilities wind up improving Chinese AI-attack tools.
The White House has already accused Chinese attackers of stealing US AI models through various forms of cloning and cheating. Google's post says the company has observed similar attempts "to access, distill, or exfiltrate code of AI models from Google and other AI companies." The Trump administration, however, also encouraged the development of open-weights AI models in last year's AI Action Plan.
In July, Google CEO Sundar Pichai joined a growing debate over potential open-weights security risks by saying that the company had benefited from and contributed to open-source development and had made open-weights models available from its DeepMind subsidiary.
We imagine that Pichai would have different things to say about somebody else, perhaps somebody else speaking Mandarin, taking one of Google's closed-weight AI models and making it open-weight.
About Our Expert
Rob Pegoraro writes about interesting problems and possibilities in computers, gadgets, apps, services, telecom, and other things that beep or blink. He’s covered such developments as the evolution of the cell phone from 1G to 5G, the fall and rise of Apple, Google’s growth from obscure Yahoo rival to verb status, and the transformation of social media from CompuServe forums to Facebook’s billions of users. Pegoraro has met most of the founders of the internet and once received a single-word email reply from Steve Jobs.
