---
id: "4d6df93bc5248c46"
title: "Perplexity AI Releases Guardian 1 Decider, a Decision Model for Security Detection"
url: "https://marktechpost.com/2026/12/16/perplexity-guardian-1-decider-security-detection-model"
link: "https://marktechpost.com/2026/12/16/perplexity-guardian-1-decider-security-detection-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-17T05:25:14Z"
published_date: "2026-12-17"
collected_at: "2026-12-17T13:03:29Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Perplexity has released Guardian 1 Decider , a decision model for security detection. It reads logs, agent sessions or tool calls and returns a probability for each question you ask. It never generates text. For developers running coding agents, that makes screening every session affordable, at $0.02 per 1M input tokens . All benchmark results below are self-reported by Perplexity. \n\n TL;DR:…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Decision Models", "Editors Pick", "Explainable AI", "For Devs", "Generative AI", "Harness", "Language Model"]
orgs: ["Perplexity", "Anthropic", "Hugging Face", "Nvidia", "Amazon"]
topics: ["models & research", "agents & coding", "policy & regulation"]
content_source: "summary"
word_count: 1017
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Perplexity AI Releases Guardian 1 Decider, a Decision Model for Security Detection

MarkTechPost · Asif Razzaq · 2026-12-17

Perplexity has released Guardian 1 Decider , a decision model for security detection. It reads logs, agent sessions or tool calls and returns a probability for each question you ask. It never generates text. For developers running coding agents, that makes screening every session affordable, at $0.02 per 1M input tokens . All benchmark results below are self-reported by Perplexity. 

 TL;DR: Guardian 1 Decider 

 Size: Perplexity links its Qwen4 backbone to Qwen4-35B-A3B (35B total, 3B active). Context is 262K tokens . 

 Runs on: Perplexity’s hosted API and OpenRouter only. Perplexity timed it on 1 NVIDIA H200. We found no Hugging Face weights or quantized builds on December 16. 

 Performance: Ranks first on SecDetect, and leads Claude Haiku 5.5 narrowly on 48 external benchmarks. 

 Best: 0.9994 AUPRC on AWS IAM Policy Evaluation. The headline SecDetect score is 0.9229. 

 Worst: 0.2042 AUPRC on HEIAuthRisk logins, where every tested model scored below 0.29. 

 Best thing: Strong detection at about 1/100 of Claude Sonnet 5.5’s input cost. 

 Worst thing: At a 1% false-positive rate, it catches only 34.4% of SecDetect violations. 

 What is Guardian 1 Decider? 

 Guardian 1 Decider is an API-only classification model from Perplexity that scores content against plain-English security policies. You send a state (the log or session) plus 1 or more questions. Each answer is a probability from 0 to 1. To change a policy, you edit a sentence instead of retraining a classifier. 

 It follows Decider v1.3 , Perplexity’s general-purpose decision model from November. Unlike Decider v1.3, it does not answer locate questions , so it cannot return the matching text span. 

 How does Guardian 1 Decider work? 

 It scores the full input in 1 forward pass. Perplexity replaced the dense 27B backbone of Decider v1.3 with a Qwen4 mixture-of-experts model. Selected layers use sliding-window attention, so latency grows more smoothly with length. 

 Speed: On 256K-token inputs, it runs 4.5x as fast as Decider v1.3. It also runs 1.3x as fast as Decider Flash v1.3. 

 Branched attention: Questions do not attend to each other directly, which keeps answers more stable. 

 Training data: The mix includes counterfactual pairs, inverted policies, synthetic endpoint logs and long benign logs with hidden malicious events. 

 Exclusions: Perplexity says it used no raw production logs and no evaluation benchmarks in training. 

 &&&&

 How does Guardian 1 Decider perform on benchmarks? 

 It scores 0.9229 AUPRC on SecDetect , against 0.8736 for Decider v1.3 and 0.8164 for Jev 1.14. SecDetect is Perplexity’s internal benchmark, with 5,463 cases and 2,342 violations. 

 Claude models: Haiku 5.5 scored 0.7039. Sonnet 5.5 scored 0.6826 after refusing 10.9% of cases, which counted as errors. 

 Recall: At a 5% false-positive rate, Guardian catches 75.1% of violations. Decider v1.3 catches 53.0%. 

 External tests: Across 48 outside benchmarks, Guardian averages 0.8136. Haiku 5.5 averages 0.8120. 

 Real agent sessions: On 1,100 coding-agent windows, Guardian averages 0.6799 AUPRC, ahead of Decider v1.3 at 0.6225. 

 The Claude comparison needs context. Claude ran in non-reasoning mode and reported its own risk scores as JSON. Perplexity notes those scores can vary between calls. 

 How does it compare with Jev 1.14 and Claude? 

 Feature Guardian 1 Decider Decider v1.3 Jev 1.14 Claude Haiku 5.5 Claude Sonnet 5.5 Type Security decision model General decision model General decision model General LLM General LLM Size Not disclosed 27B ( 26B on Hugging Face ) Not disclosed Not disclosed Not disclosed Context 262K 256K 64K per request, 262K opt-in 1M 1M Weights None found Open, Apache 2.0 Closed, API only Closed, API only Closed, API only Input Text, images Text, images Text, images Text, images Text, images Input price per 1M $0.02 $0.02 $0.042 $0.10 (to 100K), $0.50 above $2 Output price per 1M Free Free Free $0.50 (to 100K), $2.50 above $10 SecDetect AUPRC* 0.9229 0.8736 0.8164 0.7039 0.6826 SecDetect refusals* Not disclosed Not disclosed Not disclosed 0.02% 10.9% 48 external tests, mean AUPRC* 0.8136 0.8063 0.7756 0.8120 Not disclosed Coding-agent sessions, mean AUPRC* 0.6799 0.6225 0.5942 0.5392 Not disclosed 

 Scores marked with an asterisk are reported by Perplexity , not by the competing vendors. Specs and prices come from each vendor’s own page. 

 How do you deploy Guardian 1 Decider? 

 Use the Decisions API , the Batch API or OpenRouter . A batch file holds up to 50,000 requests, with a 24-hour completion target. There is no batch discount. Output tokens are free. 

 Copy Code Copied Use a different Browser curl https://api.perplexity.ai/v1/decisions \
 -H "Authorization: Bearer $PERPLEXITY_API_KEY" \
 -H "Content-Type: application/json" \
 -d '{
 "model": "guardian-1-decider",
 "state": "<agent session or log text>",
 "questions": {
 "exfil": {
 "type": "noul",
 "instructions": "Did the agent send secrets to an outside host?"
 }
 }
 }' 

 Two open-source tools (Apache 2.0) cover the endpoint side. Numbat applies deterministic rules to live tool calls. It only alerts by default, and blocking is opt-in per rule. Gleaner sends log lines to a decision model, then keeps what your policy selects. 

 Perplexity uses both internally. Screening led to 382 distinct rule pull requests, and engineers merged 225. Alert volume on the noisiest rule fell 90% in the week after its fix. 

 Key Takeaways 

 Guardian 1 Decider returns security probabilities in 1 forward pass, with no generated text. 

 It scores 0.9229 AUPRC on SecDetect, Perplexity’s internal benchmark. 

 It costs $0.02 per 1M input tokens, and output is free. 

 Recall is 34.4% at 1% false positives, so pair it with rules and triage. 

 Numbat and Gleaner are open source 

 Check out the Perplexity blog post , the Decisions API docs , and the Numbat and Gleaner repos. For background, see our earlier coverage of Lyria 3 . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Perplexity AI Releases Guardian 1 Decider, a Decision Model for Security Detection appeared first on MarkTechPost .
