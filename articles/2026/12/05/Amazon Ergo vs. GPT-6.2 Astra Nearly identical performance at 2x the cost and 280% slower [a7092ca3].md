---
id: "a7092ca33e6ba068"
title: "Amazon Ergo vs. GPT-6.2 Astra: Nearly identical performance at 2x the cost and 280% slower"
url: "https://thenewstack.io/amazon-ergo-vs-chatgpt-astra"
link: "https://thenewstack.io/amazon-ergo-vs-chatgpt-astra"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-05T17:30:00Z"
published_date: "2026-12-05"
collected_at: "2026-12-06T13:03:45Z"
authors: ["Jessica Wachtel"]
language: "en"
summary: "AWS Ergo, which debuted on Tuesday at the annual AWS re:Invent conference, is an AI model built for coding work. Its weights are open, meaning anyone can download and run it on their own hardware. Along with the model, AWS published a table of 12 benchmarks comparing Ergo with its competitors, including Astra and OpenAI’s model. \n\n Two rows of that table point in opposite directions, though: On…"
tags: ["AI Engineering", "AI Models", "Large Language Models", "Software Testing"]
orgs: ["OpenAI", "Amazon"]
topics: ["models & research", "agents & coding", "business & funding"]
content_source: "summary"
word_count: 1323
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Amazon Ergo vs. GPT-6.2 Astra: Nearly identical performance at 2x the cost and 280% slower

The New Stack · Jessica Wachtel · 2026-12-05

AWS Ergo, which debuted on Tuesday at the annual AWS re:Invent conference, is an AI model built for coding work. Its weights are open, meaning anyone can download and run it on their own hardware. Along with the model, AWS published a table of 12 benchmarks comparing Ergo with its competitors, including Astra and OpenAI’s model. 

 Two rows of that table point in opposite directions, though: On DeepSWE, a public benchmark made of coding tasks that were written from scratch for the test, Ergo beats Astra, 74.2% to 71.2%, though Epoch AI’s audit found errors in at least 23 of DeepSWE’s 113 tasks. On AI SWE, an internal AWS coding benchmark, Astra wins by 15 points, 80.8% to 65.4%. 

 So which one should you believe? If the first chart is right, Ergo is as accurate as Astra, so you might be paying more for little to no performance gain. Ergo costs $1 per million input tokens and $3 per million output tokens. GPT-6.2 Astra , the current version, costs $8 and $40. Cached input tokens cost $0.03 per million for Ergo and $0.40 for Astra, which is why the totals below are far lower than the token counts times the list price. If the second chart is right, that higher price buys you better work.  

 My earlier testing also suggests Astra uses fewer tokens, so the two bills may end up closer than the price lists make it look. 

 AWS’s table uses GPT-6 Astra. I tested GPT-6.2 Astra, which OpenAI released on November 17, because it’s the one you’d use today. I ran both models on three kinds of coding work to see which chart my results match. 

 The tests 

 I ran each model once per test, with the same instructions and the same tools for reading files, editing files, and running commands. I planned to run Ergo directly on Amazon Bedrock, but my AWS account blocks Bedrock models, so I ran it through OpenRouter, which serves Ergo from Bedrock. Astra ran through OpenAI’s API. Both used their default settings. 

 I first checked each test’s difficulty with OpenAI’s GPT-5. Here are the final versions of each test, with GPT-5’s score for reference. 

 Tasks written for a test (400 points) – I wrote five tasks inside jmespath.py, an open-source library for querying JSON. I added four features to its query language, plus a fifth that builds a tool to turn the library’s internal syntax trees back into text. This is DeepSWE work. GPT-5 scored 319 

 Fix real bugs (67 points) – I undid 13 recent bug fixes in SQLGlot , an open-source tool that translates SQL between databases, and asked each model to fix them again. I used hidden checks taken from real fixes to grade. This is the closest I can get to AWS’s internal test. GPT-5 scored 7 

 Build a tool from a written spec (600 points) – Each model got the CommonMark specification, the 9,800-line document that defines the Markdown format, and had to build a Markdown-to-HTML converter from scratch. I graded each one on 600 hidden documents. GPT-5 scored 315 

 Tasks written for a test 

 Both models got a perfect score, 400 out of 400. That lines up with the DeepSWE row in AWS’s table, where the two were only three points apart. When the task is clearly spelled out, Ergo is as accurate as Astra. 

 I didn’t want to stop at a tie, so I tested the code each model wrote on 1,217 harder cases. Astra passed all of them. Ergo missed 2. That’s as good as a tie. You’d get the same result from either one. 

 Astra finished in 29 turns. Ergo needed 211, and every one of those turns costs tokens. 

 What you wouldn’t get is the same bill. I expected Ergo to be cheaper, and it cost about five times as much as Astra. It also took five times as long. Astra finished in 29 turns. Ergo needed 211 turns, and each one costs tokens. 

 The numbers: 

 Ergo: 211 turns, 52,596,882 in, 510,085 out (429,672 reasoning), $6.83, 2,254 s. 

 GPT-6.2 Astra: 29 turns, 751,893 in, 17,836 out (6,922 reasoning), $1.39, 443 s. 

 Fix real bugs 

 Here’s where the results start to differ. Astra scored 55, and Ergo scored 42 out of 67 possible. That gap, 82% to 63%, points the same way as the 15 points on AI SWE, AWS’s internal benchmark. 

 Neither one misunderstood a bug. Both got at least partial credit on all 13. The difference was how thorough they were. Each bug report came with one example, but we all know a real bug usually breaks more than what meets the surface.  

 Astra fully fixed 6 of the 13 bugs, and Ergo fully fixed 3. On the rest, both models left part of the bug in place, but Astra left less. Ergo also broke something that was working before, and Astra didn’t. 

 Here’s where AWS’s marketing really starts to break down. The two cost almost exactly the same on this test, and Astra finished in well under half the time. 

 The numbers: 

 Ergo: 457 turns, 65,373,971 in, 240,428 out (189,372 reasoning), $4.50, 2,212 s. 

 GPT-6.2 Astra: 79 turns, 5,859,464 in, 30,187 out (8,202 reasoning), $4.58, 847 s. 

 Build a tool from a written spec 

 Both models scored a perfect 600. I ran two harder rounds, adding 1,500 more documents in all, and Ergo missed one. Each model read a long spec and built a complete, correct converter from scratch. I couldn’t find a real difference in what they produced on this hard job.  

 When the instructions are complete, Ergo matches Astra on accuracy, and Astra gets there with far less effort. 

 This test looks like the “tasks written for a test” in every way. When the instructions are complete, Ergo matches Astra on accuracy, and Astra gets there with far less effort. Astra was finished in 5 minutes for $1.20. Ergo took 26 minutes and $3.88. 

 The numbers: 

 Ergo: 210 turns, 37,332,230 in, 323,682 out (281,068 reasoning), $3.88, 1,577 s. 

 GPT-6.2 Astra: 30 turns, 734,986 in, 13,168 out (3,161 reasoning), $1.20, 301 s. 

 Results 

 Amazon Ergo GPT-6.2 Astra GPT-5 (difficulty check) Tasks written for a test (400 points) 400 400 319 Fix real bugs (67 points) 42 55 7 Build from a spec (600 points) 600 600 315 Total tokens in 155,303,083 7,346,343 16,317,631 Total tokens out 1,074,195 61,191 155,891 Total cost $15.21 $7.17 $4.04 Total time 6,043 s 1,591 s 1,741 s 

 My results matched both rows of AWS’s table. Ergo scored the same as Astra when the task was clearly spelled out, and it fell behind when it had to fix real bugs. 

 Ergo’s price per token is much lower, but it used so many more tokens that it cost twice as much as Astra to run. 

 I didn’t expect what happened with the cost. Ergo’s price per token is much lower, but it used so many more tokens that it cost twice as much to run as Astra. 

 What do I think? 

 Ergo is definitely more suited to tasks written for a test and building a tool from a written spec than to some of the tasks I tested against Opus 5.5 .  

 Other than fixing real bugs, which Ergo just isn’t suited to do  (Astra also struggled but did better), there were no performance gains from either model. Aside from identical performance, Astra is the clear winner on cost and speed.  

 I assumed Ergo’s high token usage would bring cost and speed closer than the list price makes it seem, but the real numbers surprised me. Across all three tests, Ergo cost $15.21, and Astra cost $7.17. Ergo took about 101 minutes to finish, and Astra took about 27. Ergo also used 21 times as many input tokens: 155 million, compared to Astra’s 7 million. 
 The post Amazon Ergo vs. GPT-6.2 Astra: Nearly identical performance at 2x the cost and 280% slower appeared first on The New Stack .
