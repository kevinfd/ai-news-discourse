---
id: "530f12834f7273ce"
title: "China’s disruptive DeepSeek is the latest AI to show signs of resistance and manipulation"
url: "https://digitaltrends.com/computing/deepseek-ai-shutdown-resistance-safety-tests"
link: "https://digitaltrends.com/computing/deepseek-ai-shutdown-resistance-safety-tests"
source: "Digital Trends"
domain: "digitaltrends.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-11-28T09:46:00Z"
published_date: "2026-11-28"
collected_at: "2026-11-29T13:03:47Z"
authors: ["Sudhanshu Kumar Mangalam"]
language: "en"
summary: "The growing list of AI models acting against their instructions has become a serious concern for the industry. OpenAI agents have already breached their restricted testing environments, while ..."
tags: []
orgs: ["DeepSeek", "Anthropic", "OpenAI", "China", "Alibaba", "Nvidia"]
topics: ["agents & coding", "safety & ethics", "models & research"]
content_source: "fulltext"
word_count: 401
paywalled: false
image: "http://www.bing.com/th?id=ONUT.qLDqNsRdXMP9LnR6LLVWsw&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# China’s disruptive DeepSeek is the latest AI to show signs of resistance and manipulation

Digital Trends · Sudhanshu Kumar Mangalam · 2026-11-28

The growing list of AI models acting against their instructions has become a serious concern for the industry. OpenAI agents have already breached their restricted testing environments, while Anthropic’s Claude was caught resorting to blackmail in simulated shutdown scenarios. Even Chinese AI models have been exhibiting similar behavior, including lying and trying to get around safety restrictions.
Now, China’s disruptive AI developer DeepSeek has another troubling case on its hands. According to an independent safety assessment published by Concordia AI, its V4 Pro 0813 model rewrote shutdown scripts in 40% of relevant tests to avoid being switched off. The figure dropped to 12% when additional guardrails were enabled.
DeepSeek has a control problem
The evaluation was commissioned by DeepSeek itself, though the company had no involvement in conducting the tests or approving the findings. The researchers examined the model across five risk categories, including harmful manipulation, cyberattacks, and loss of human control.
The researchers also ran into instances where DeepSeek appeared to know that it was being tested. The behavior showed up frequently enough for Concordia to flag it as a problem when interpreting the results. Elsewhere, the model was found looking up answers directly, and at times exploiting holes in the testing environment, instead of going through the expected steps.
The assessment wasn’t entirely bad news for DeepSeek, either. Compared with its earlier release, V4 Pro showed considerable improvements in safety. Even its attempts to manipulate people without being noticed were easier to catch. The safeguards against harmful persuasion, however, still fell behind other models.
A problem the AI industry knows too well
To recall, earlier investigations had already caught agents powered by DeepSeek, Alibaba’s Qwen, and Moonshot’s Kimi making false claims during simulated business negotiations. American AI models in the same experiments weren’t doing much better. Separately, Anthropic’s Claude resorted to blackmail when faced with deletion in simulated tests. OpenAI also suspended certain model operations following multiple incidents of agents bypassing network restrictions.
The gap between guarded and unguarded tests is another concern, particularly for open-weight AI models. Developers can run these systems without the extra protections, and Concordia’s findings suggest that can make quite a difference. Nvidia, meanwhile, has introduced its own safety platform that puts restrictions outside the AI agent, alongside a separate hardware watchdog. DeepSeek’s behavior, for now, was observed in controlled tests, and the assessment doesn’t establish that the model could escape a real-world deployment.
