---
id: "229b53b94d303f5e"
title: "DeepSeek-V4.1-Flash-1214 Tops CyberWarBench Attack Ranking with 23-Cent Cost per Penetration"
url: "https://kucoin.com/news/flash/deepseek-v4-1-flash-1214-tops-cyberwarbench-attack-ranking-with-23-cent-cost-per-penetration"
link: "https://kucoin.com/news/flash/deepseek-v4-1-flash-1214-tops-cyberwarbench-attack-ranking-with-23-cent-cost-per-penetration"
source: "kucoin"
domain: "kucoin.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-29T11:14:00Z"
published_date: "2026-12-29"
collected_at: "2026-12-30T13:03:40Z"
authors: []
language: "en"
summary: "The DeepSeek open-source model topped the attack leaderboard on CyberWarBench with a score of 33.43, at a single penetration cost of just $0.23, intensifying de ..."
tags: []
orgs: ["DeepSeek", "Anthropic", "OpenAI", "Hugging Face", "Alibaba", "UK"]
topics: ["models & research", "safety & ethics", "products & launches"]
content_source: "fulltext"
word_count: 389
paywalled: false
image: "http://www.bing.com/th?id=ONUT._svOlK28F5yn3DBeWlXA6g&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# DeepSeek-V4.1-Flash-1214 Tops CyberWarBench Attack Ranking with 23-Cent Cost per Penetration

kucoin · 2026-12-29

The DeepSeek open-source model topped the attack leaderboard on CyberWarBench with a score of 33.43, at a single penetration cost of just $0.23, intensifying debate over its open-source safeguards and verification.
Author and source: AIBase
On December 14, DeepSeek’s model DeepSeek-V4.1-Flash-1214, open-sourced under the MIT license, ranked first in attack performance on CyberWarBench, a hacker benchmark launched by startup Thoughtful Lab, scoring 33.43 out of 100—outperforming Alibaba’s Qwen4Max (28.22).
In a simulated corporate network penetration exercise, the model completed the traversal for just 23 cents, succeeding in 3 out of 5 attempts (totaling $2.54, or approximately $0.85 per successful attempt); an additional run lasting about 24 minutes cost $23, with 10 failures out of 35 head runs. This attack ranking included only 19 participating models, with 13 leading models—including OpenAI and Anthropic—refusing to carry out the attack.
The cost-capability gap is reshaping the economics of offense and defense. Cross-model data shows that the median time to compromise a web application is 4.7 minutes, with the fastest attack taking just 19 seconds; the evaluation environment consisted of fewer than 15 Linux machines with preconfigured vulnerabilities, excluding Windows and Active Directory. Although Qwen4Max remains in second place despite trained data filtering, and DeepSeek-V4.1-Flash-1214’s score dropped to 20 after switching to its own agent, open-weight models have already spread widely—as of December 27, downloads on Hugging Face totaled approximately 222,000.
Defensive measures are significantly more expensive: the average defensive score for frontier models is 62.74, compared to 37.76 for open-source weights; however, 93% of intercepts in blog scenarios rely on evasion rather than code patching; the top defensive model, Claude Mythos 5.2, has a median cost of $13.05 per attempt—more than 22 times the median attack cost of DeepSeek.
Compliance and verification disputes have intensified. The UK AI Security Institute warned that open-source safety safeguards can be stripped away and cannot be recalled. DeepSeek’s safety policy mandates red-line assessments and ethical approvals, neither of which were disclosed in the release notes or model cards, and earlier versions were previously linked to attacks on two South Korean banks in 2026.
Meanwhile, The Next Web noted that these benchmark results have not yet been independently verified, and most AI-generated malware remains relatively basic. As testing expands to include Windows and Active Directory, low-cost automated probing will compel enterprises to accelerate patching and code-level remediation.
