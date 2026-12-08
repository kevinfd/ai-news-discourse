---
id: "287991cd1f09e4d8"
title: "Devin is no longer just a coding agent — now it hacks software, too"
url: "https://thenewstack.io/cognition-devin-red-teaming"
link: "https://thenewstack.io/cognition-devin-red-teaming"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-07T21:27:59Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "Cognition on Monday launched Devin Red Teaming, a managed penetration testing service that uses swarms of autonomous coding agents to find and fix security vulnerabilities in live applications. \n\n Agents that prove the bug \n\n Under the supervision of Cognition’s security researchers, the agents map exposed hosts, exploit vulnerabilities in an authorized environment, and trace them back to the…"
tags: ["AI Agents", "Developer tools", "Security"]
orgs: ["Anthropic", "UK"]
topics: ["agents & coding", "business & funding", "models & research", "products & launches"]
content_source: "summary"
word_count: 698
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Devin is no longer just a coding agent — now it hacks software, too

The New Stack · Amanda Caswell · 2026-12-07

Cognition on Monday launched Devin Red Teaming, a managed penetration testing service that uses swarms of autonomous coding agents to find and fix security vulnerabilities in live applications. 

 Agents that prove the bug 

 Under the supervision of Cognition’s security researchers, the agents map exposed hosts, exploit vulnerabilities in an authorized environment, and trace them back to the source code before generating pull requests with proposed fixes. The service uses a combination of Anthropic’s Claude Mythos, Cognition’s proprietary cybersecurity model and other frontier models. 

 Cognition began offering Mythos-powered scans across large codebases with its October expansion of Devin Security . By testing applications in production, Devin can now uncover vulnerabilities stemming from infrastructure and deployment configurations that a source code scan might miss. 

 “There’s this small window that organizations have to act to reduce their attack surface.” 

 “There’s this small window that organizations have to act to reduce their attack surface,” Jack Cable , head of security products at Cognition, tells Axios , adding that the company has completed assessments in hours that previously would have taken weeks or months. 

 Cable joined Cognition in October through its acquisition of Corridor, the AI code security startup he co-founded with Ashwin Ramaswami. Last week, when Cognition announced it had raised more than $3 billion at a $78 billion valuation , the company disclosed that roughly 20% of Devin sessions already involve security work and that its security scans have grown fivefold over the past two months. 

 Fixes that reach production 

 Engineering teams receive a video replay and reproduction steps for each validated vulnerability, along with a reference to the code responsible. Cognition’s Security Bot consolidates findings that share a root cause and works with the relevant code owners on remediation. Devin can then retest the application once the patch reaches production. 

 During the private beta, which included Parallel, Gumloop, and Pylon, Cognition says it disclosed hundreds of high-severity vulnerabilities through bug bounty and disclosure programs. Some of those discoveries earned payouts from Adobe, Coinbase and Uber, according to Axios. 

 Aashish Kapur, security and infrastructure lead at Pylon, says the agents uncovered subtle vulnerabilities his team hadn’t expected an automated assessment to find. 

 “We didn’t see a single false positive.” 

 “We didn’t see a single false positive,” he says. 

 Devin Red Teaming is generally available, with Cognition offering one free comprehensive assessment per organization through January 2027 as part of its commitment to more than $100 million in free security scans. 

 Inside the cyber model 

 Among the models powering the service is SWE-2.1 Cyber, a security-tuned variant of the model Cognition introduced on Nov. 24 . The company used pure reinforcement learning on Moonshot AI’s open-weight Kimi K3 and gave the cyber variant more permissive safeguards to accommodate authorized offensive security work. 

 SWE-2.1 Cyber scored 80% on ExploitBench compared with SWE-2’s 36.1%, combining flags captured across five attempts per task with a three-hour time limit. Its intended-exploit success rate on ExploitGym increased from 12.1% to 27.3%. 

 Cognition’s canary evaluation detected four sandbox escapes involving previously unknown vulnerabilities. 

 Cognition’s canary evaluation detected four sandbox escapes involving previously unknown vulnerabilities. The company restricts agents’ network access to authorized targets and does not give customers direct access to the underlying cyber models. 

 The pull request backlog 

 The UK’s National Cyber Security Centre reported on Nov. 24 a marked increase in AI-assisted cyberattacks since September, attributing much of the threat to the falling cost of exploiting known vulnerabilities that previously wouldn’t have justified an attacker’s time or resources. 

 With some developers pushing code to production several times a day, Cognition offers recurring penetration tests, though it has yet to publish remediation success rates or comparative results against human testers. 

 Cognition tells The New Stack that its team was unavailable to answer technical questions before publication. 

 Security fixes that span multiple services or require extensive regression testing will add to an already growing backlog of agent-generated pull requests. The engineering hours spent getting those patches into production may prove a better measure of Devin Red Teaming’s effectiveness than the number of vulnerabilities it discovers. 
 The post Devin is no longer just a coding agent — now it hacks software, too appeared first on The New Stack .
