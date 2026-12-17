---
id: "d5ca6c7f293e4a95"
title: "TypeSafe AI Releases Jev 1.16 Decision Model With 24-Month Support"
url: "https://marktechpost.com/2026/12/17/typesafe-ai-jev-1-16-decision-model-long-term-support"
link: "https://marktechpost.com/2026/12/17/typesafe-ai-jev-1-16-decision-model-long-term-support"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-17T09:25:17Z"
published_date: "2026-12-17"
collected_at: "2026-12-17T13:03:29Z"
authors: ["Michal Sutter"]
language: "en"
summary: "TypeSafe AI just released the Jev 1.16 decision model . Jev 1.16 is a decision model from TypeSafe AI that returns typed answers with probabilities, not generated text. It is the company’s 1st long-term support release, guaranteed for 24 months. \n\n TL;DR \n\n Size: Context is 64K tokens per request by default, 262K opt-in . \n\n Runs on: TypeSafe’s hosted API, so no local GPU is needed. \n\n…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Decision Models", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model"]
orgs: ["Google", "Hugging Face", "Perplexity"]
topics: ["models & research", "products & launches", "chips & infrastructure", "agents & coding"]
content_source: "summary"
word_count: 699
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# TypeSafe AI Releases Jev 1.16 Decision Model With 24-Month Support

MarkTechPost · Michal Sutter · 2026-12-17

TypeSafe AI just released the Jev 1.16 decision model . Jev 1.16 is a decision model from TypeSafe AI that returns typed answers with probabilities, not generated text. It is the company’s 1st long-term support release, guaranteed for 24 months. 

 TL;DR 

 Size: Context is 64K tokens per request by default, 262K opt-in . 

 Runs on: TypeSafe’s hosted API, so no local GPU is needed. 

 Performance: 4th of 6 decision models on accuracy, and the fastest , in 1 small independent test. 

 Best score: 96.4% on 280 held-out support tickets , up from 94.6% on Jev 1.14. 

 Worst score: 69% on a conflicting-memo test at about 171K tokens . 

 What is Jev 1.16 and how does it work? 

 Jev reads a state, answers fixed questions about it, and returns probabilities your code can act on. The state can be text, JSON or PNG and JPEG images . TypeSafe calls this class of model System One . 

 Developers define the answer space with 4 question types : 

 Choice: picks 1 option from a set. 

 Score: returns a value on a scale. 

 Noul: returns a yes/no probability. 

 Box: returns a bounding box in an image. 

 Jev does not write replies or explain its reasoning. Your code compares the probability with a threshold, then acts or escalates. 

 What does LTSafe long-term support guarantee? 

 LTSafe models get at least 12 months’ notice before retirement. Jev 1.16 adds a guaranteed 24-month lifespan on top. 

 Aliases behave differently. jev-latest still points to Jev 1.14, while jev-preview points to 1.16 . Pin the versioned ID to get the guarantee. 

 TypeSafe expects to issue deprecation notices for 1.13 and 1.14 within a month . Its changelog states that neither is deprecated with this release . 

&&&

 How does Jev 1.16 compare with Gemini Decision 2, Decider v1.3 and d1.3-ultra? 

 Jev 1.16 trades some accuracy for latency and a published support window. Decider v1.3 is the only open-weight option here. 

 Feature Jev 1.16 Gemini Decision 2 Perplexity Decider v1.3 Liquid d1.3-ultra Released Dec 16, 2026 Dec 15, 2026 Nov 12, 2026 Nov 27, 2026 Parameters Not disclosed Not disclosed 26.1B Not disclosed Weights and license Closed API Hosted API Open, Apache 2.0 Closed Max context 64K default, 262K opt-in 256K 262K 65.5K Inputs Text, images Text, images, audio, video, PDF Text, images Text, images Input price per 1M tokens $0.021 until Dec 31, then $0.042 $0.10 $0.02 $0.042 Sulat test: correct of 264 223 234 230 227 Sulat test: median latency 107 ms 184 ms 116 ms 160 ms 

 How can developers deploy Jev 1.16? 

 Jev 1.16 is available through TypeSafe’s API, Vercel AI Gateway and OpenRouter . Output tokens are free. 

 Copy Code Copied Use a different Browser import { experimental_decide as decide } from 'ai';

const { answers } = await decide({
 model: 'typesafe-ai/jev-1.16.0',
 state: 'I was billed twice. Please reverse the extra charge.',
 questions: {
 refund: { type: 'boolean', instructions: 'Is the customer asking for a refund?' },
 },
}); 

 The release also adds production controls : 

 Workspaces: up to 100 per organization, each with its own rate and spend limits. 

 Compliance: HIPAA support, with BAAs and SSO on enterprise plans. 

 US-only endpoint: api.us.typesafe.ai , at a 10% token premium. 

 Key Takeaways 

 Jev 1.16 is guaranteed through at least December 16, 2028. 

 It was the fastest of 6 decision models tested, but ranked 4th on accuracy. 

 Long-context conflict handling improved sharply over Jev 1.14. 

 Retune confidence thresholds before migrating from 1.13 or 1.14. 

 The $0.021 input price doubles to $0.042 on January 1, 2027. 

 Check out the launch post , model docs and changelog . For background, see our earlier coverage of Lyria 3 . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post TypeSafe AI Releases Jev 1.16 Decision Model With 24-Month Support appeared first on MarkTechPost .
