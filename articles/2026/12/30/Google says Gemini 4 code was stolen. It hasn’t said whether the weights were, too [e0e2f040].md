---
id: "e0e2f0409e9ffb4d"
title: "Google says Gemini 4 code was stolen. It hasn’t said whether the weights were, too."
url: "https://thenewstack.io/google-gemini-code-theft"
link: "https://thenewstack.io/google-gemini-code-theft"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-30T13:30:00Z"
published_date: "2026-12-30"
collected_at: "2026-12-31T13:03:24Z"
authors: ["Steven J. Vaughan-Nichols"]
language: "en"
summary: "Twas the night before Christmas. No, really it was! When somewhere at Google, security went wildly wrong. There may not have been a mouse stirring, but a hacker was, and managed to get into a standalone cloud testing environment and made off with code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon . \n\n What Google has confirmed \n\n In a Dec. 29 blog post, Heather Adkins , Google’s VP of…"
tags: ["AI", "AI Infrastructure", "Large Language Models", "Security"]
orgs: ["Google", "US government"]
topics: ["models & research", "chips & infrastructure"]
content_source: "summary"
word_count: 869
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google says Gemini 4 code was stolen. It hasn’t said whether the weights were, too.

The New Stack · Steven J. Vaughan-Nichols · 2026-12-30

Twas the night before Christmas. No, really it was! When somewhere at Google, security went wildly wrong. There may not have been a mouse stirring, but a hacker was, and managed to get into a standalone cloud testing environment and made off with code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon . 

 What Google has confirmed 

 In a Dec. 29 blog post, Heather Adkins , Google’s VP of security engineering, and Chris Betz , Google Cloud’s CISO, said the intrusion happened on December 24 and 25. The attacker “exploited a vulnerability involving an employee credential” to walk into what one presumes should have been a top-security test system. 

 The attacker “exploited a vulnerability involving an employee credential” to walk into what one presumes should have been a top-security test system. 

 Google’s parent company, Alphabet, reported the breach to the SEC as a material cybersecurity incident. Neither the filing nor the blog post says whether the hacker got the weights, the numerical values that encode what a model learned during training. 

 Adkins and Betz wrote, “Our security teams blocked the attacker’s access to the testing environment. There are no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data. We have seen no indication that the perpetrator accessed our other models — including our unreleased, next-generation offerings. Our products and operations continue to operate normally. We are working with law enforcement to investigate the incident and identify the attacker.” 

 That’s nice, but shutting the barn door after the horse is already out isn’t a good look. 

 Of course, this isn’t the first, nor the last, time someone’s tried to grab copies of proprietary LLMs. As Google notes, we’ve seen numerous “attempts to access, distill, or exfiltrate code of AI models from Google and other AI companies.” 

 “To counter these attack campaigns, we combine automated detection, anti-distillation sampling, and rapid account enforcement with the layered controls of Google’s Secure AI Framework (SAIF),” the Google team continues. As of now, Google hasn’t said which defenses, if any, protected the test environment. 

 “The most advanced AI in the world can still sit behind a vulnerable identity control.” — Kevin Surace, CEO of TokenCore. 

 As Kevin Surace, CEO of TokenCore , an identity and access management (IAM) company, told The New Stack in an emailed comment, “The most advanced AI in the world can still sit behind a vulnerable identity control.” 

 He continued, “Google hasn’t disclosed exactly how that credential was exploited.” 

 A vulnerable employee credential 

 Indeed, annoyingly, Google has said very little indeed about what actually happened. Was it something as simple as, as Surace speculates, “using traditional MFA and phone-based passkeys [which] are not acceptable identity protection in today’s AI environment” 

 Ramy Rahman, senior principal solutions engineer at ArmorCode , an AI security company, found that puzzling as well. 

 In an e-mail, he told The New Stack that “It’s surprising that an employee credential was involved in a breach of this nature. If a company with Google’s security maturity and resources can experience this, it reinforces the reality that even the best-run security programs are susceptible to the fundamental asymmetry of cybersecurity: An attacker only needs to be right once.”  

 We also don’t know exactly what was snatched. As Juan Andres Guerrero-Saade , a distinguished fellow at SentinelOne , told Reuters, if we assume “‘model code’ refers to their inferencing stack or surrounding systems, this isn’t all that worrying. If it’s opaque shorthand for ‘model weights,’ then that’s a different level of concern altogether.” 

 You think? Guerrero-Saade called those “ the crown jewels of the AI trade. “ 

 Code versus model weights 

 The code alone may not get the attacker very far, though. A person familiar with the investigation told the Financial Times that it would be “hard” to recreate either model from it. The paper also reports that the FBI is now on the case. 

 Rahman added, “Depending on what was stolen, attackers could reverse engineer security safeguards, identify previously unknown vulnerabilities, or gain insight into proprietary AI architecture. If model weights were also compromised, adversaries could potentially operate modified models without Google’s safeguards or oversight.” 

 He continued, “The concern isn’t just intellectual property theft, but how that intellectual property could be weaponized to accelerate future cyberattacks, espionage and other malicious activities.” Since Carbon is Google’s flagship LLM for state-of-the-art security , that’s especially worrying.  

 Who’s securing AI infrastructure? 

 It also underlines that no matter how secure an AI LLM claims to be, if someone can just walk in with an employee’s ID and start poking around, it doesn’t matter how sturdy the LLM is. After all, if you leave a window open, it doesn’t matter how strong the door lock is.  

 As Rahman observed,  “Google has an extraordinary number of security resources at its disposal within its own ecosystem, from Mandiant and VirusTotal to threat intelligence, security operations, cloud security and governance. Despite having access to some of the industry’s most sophisticated security capabilities, this still happened. That should put us all on notice.” 

 Yes, yes, it should.  
 The post Google says Gemini 4 code was stolen. It hasn’t said whether the weights were, too. appeared first on The New Stack .
