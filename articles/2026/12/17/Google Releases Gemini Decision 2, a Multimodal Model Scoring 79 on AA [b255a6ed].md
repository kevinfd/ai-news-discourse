---
id: "b255a6ed5b2d3ef2"
title: "Google Releases Gemini Decision 2, a Multimodal Model Scoring 79 on AA"
url: "https://marktechpost.com/2026/12/16/google-gemini-decision-2-multimodal-decision-model"
link: "https://marktechpost.com/2026/12/16/google-gemini-decision-2-multimodal-decision-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-17T01:08:19Z"
published_date: "2026-12-17"
collected_at: "2026-12-17T13:03:29Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Google has released Gemini Decision 2 , a decision model that scores fixed options instead of writing text. It natively reads text, images, audio, video and PDFs . Each answer comes back as a probability your code can branch on. For developers, that means routing, grading and policy checks with no output-token bill. \n\n TL;DR \n\n Size: Context is 262,144 tokens . \n\n Runs on: Google-hosted API…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Decision Models", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model"]
orgs: ["Google", "Perplexity", "Amazon", "Hugging Face"]
topics: ["models & research", "products & launches", "policy & regulation", "agents & coding"]
content_source: "summary"
word_count: 766
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google Releases Gemini Decision 2, a Multimodal Model Scoring 79 on AA

MarkTechPost · Asif Razzaq · 2026-12-17

Google has released Gemini Decision 2 , a decision model that scores fixed options instead of writing text. It natively reads text, images, audio, video and PDFs . Each answer comes back as a probability your code can branch on. For developers, that means routing, grading and policy checks with no output-token bill. 

 TL;DR 

 Size: Context is 262,144 tokens . 

 Runs on: Google-hosted API only. 

 Performance: 79 on the Artificial Analysis Decision Index , against a median of 68. 

 Best: 79 on AA-Omniscience-Decision, 13 points above the next model in Google’s table . 

 Worst: 42.3% on MMSI-Bench, its lowest accuracy score, although it still leads that row. 

 Bottom line, best: Broad native multimodal input at 123 ms per benchmark task. 

 Bottom line, worst: $341 per 1M benchmark tasks , against a $137 median. 

 What is Gemini Decision 2? 

 Gemini Decision 2 is a multimodal decision model from Google that returns calibrated probabilities for predefined answers. 

 Google team states that the API has already scored more than 30 billion decisions . YouTube uses it to judge content quality signals. Google Shopping uses it to select offers. 

 How does the Gemini Decisions API work? 

 You send 1 shared input plus typed questions. The model scores every option in a single pass and generates 0 output tokens. The docs define 3 question types: 

 noul: a yes/no question that returns the probability of yes. 

 choice: picks from 2 to 255 options, with probabilities that sum to 1. 

 score: grades against an ordered rubric. Google recommends 2 to 10 levels. 

 A request can carry up to 1,000 questions, and they never attend to each other. Shared input is billed once per request . Each question adds tokens for its own instructions. 

 Copy Code Copied Use a different Browser from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
r = client.decisions.create(
 model="gemini-decision-2",
 input="Checkout fails with error 502 since this morning.",
 questions={
 "urgent": {"type": "noul", "instructions": "Is this ticket urgent?"},
 },
)
print(r.answers["urgent"].noul) 

 How does Gemini Decision 2 perform on benchmarks? 

 It leads 9 of 12 rows in Google’s own table . Those figures are self-reported, apart from the Artificial Analysis rows. 

 Multimodal: 70.9% on MMMU-Pro, against 61.8% for Liquid d1.3-ultra. 

 Long context: 64.0% on LongBench v2, against 61.0% for Perplexity Decider v1.3. 

 Video: 84.0% on Video-MME, with no rival scores listed. 

 It loses 3 rows. Liquid wins RewardBench 2 (85.5% to 84.0%) and When2Call (92.9% to 91.8%). Perplexity wins Amazon ESCI (62.8% to 61.6%). 

 How does it compare with other decision models? 

 Feature Gemini Decision 2 GLiDE v1.3 Liquid d1.3-ultra Perplexity Decider v1.3 TypeSafe Jev 1.14 Access Hosted API Hosted API Hosted API API and open weights Hosted API Context 262,144 66K 65,536 per question 256K 64K, opt-in 262K Inputs Text, image, audio, video, PDF Text, image Text, image, audio Text, image Text, image Decision Index 79 79 76 70 66 Time per task 123 ms 351 ms 191 ms 289 ms 92 ms Cost per 1M tasks $341 $142 $133 $68 $156 Input price per 1M $0.10 $0.04 $0.042 $0.02 $0.042 

 TypeSafe shipped Jev 1.16 on December 16, 1 day after Google’s launch. It is not in either comparison. 

 How much does Gemini Decision 2 cost, and where can you use it? 

 Gemini Decision 2 costs $0.10 per 1M input tokens and $0 for output , the same as Decision 1. A free tier covers prototyping, but Google may use that data to improve its products . 

 It is live in Google AI Studio through the v1beta Decisions API. Google Cloud serves it in Preview . 

 Key Takeaways 

 Gemini Decision 2 scores 79 on the Decision Index, up 13 points. 

 It takes text, images, audio, video and PDFs in 1 request. 

 Pricing holds at $0.10 per 1M input tokens, with $0 output. 

 GLiDE v1.3 matches the index score at 42% of the task cost. 

 Retune Decision 1 thresholds before you switch the model code. 

 Check out the launch post , the model page and the Decisions API docs . For background, see our earlier coverage of Lyria 3 . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Google Releases Gemini Decision 2, a Multimodal Model Scoring 79 on AA appeared first on MarkTechPost .
