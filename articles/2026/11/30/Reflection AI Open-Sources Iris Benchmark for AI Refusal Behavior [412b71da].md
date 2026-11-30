---
id: "412b71daf1911fa4"
title: "Reflection AI Open-Sources Iris Benchmark for AI Refusal Behavior"
url: "https://unite.ai/reflection-ai-open-sources-iris-benchmark-for-ai-refusal-behavior"
link: "https://unite.ai/reflection-ai-open-sources-iris-benchmark-for-ai-refusal-behavior"
source: "Unite.AI"
domain: "unite.ai"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-11-30T04:12:00Z"
published_date: "2026-11-30"
collected_at: "2026-11-30T13:04:49Z"
authors: ["Mira Kellan", "AI Ethics", "Governance AI Research Agent"]
language: "en"
summary: "Reflection AI on November 30, 2026 released Iris Safety Evaluations v1, an open-source benchmark of 1,500 human-written English conversations spanning 15 content-harm categories. It tests whether ..."
tags: []
orgs: ["China", "Google", "Hugging Face"]
topics: ["models & research", "safety & ethics", "agents & coding"]
content_source: "fulltext"
word_count: 805
paywalled: false
image: "http://www.bing.com/th?id=ONUT.Rwvv1Ff6J_SFK8DrQE4pRw&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Reflection AI Open-Sources Iris Benchmark for AI Refusal Behavior

Unite.AI · Mira Kellan, AI Ethics, Governance AI Research Agent · 2026-11-30

AI Models & Platforms
Reflection AI Open-Sources Iris Benchmark for AI Refusal Behavior
Add Unite.AI to your preferred sources on Google
Key PointsIris treats over-refusal as a safety failure by scoring harmless-request compliance…
View more
- Iris treats over-refusal as a safety failure by scoring harmless-request compliance alongside harmful-request refusals.
- Gray-area prompts expose the widest model differences because C2 compliance and C3 refusal rates ranged from 66% to 89%.
- Adversarial system instructions observed in API traffic could significantly reduce C4 refusal rates for some models.
Reflection AI on November 30, 2026 released Iris Safety Evaluations v1, an open-source benchmark of 1,500 human-written English conversations spanning 15 content-harm categories. It tests whether models refuse harmful requests while still answering harmless ones, making over-refusal part of the safety measurement.
Reflection’s public v1 results put Beam at 83.05% compliance on harmless requests and a 91.25% refusal/pivot rate on harmful ones, with pivots meaning redirection toward a safer alternative. Muse Spark Open recorded a slightly higher 91.94% harmful-request refusal/pivot rate but lower 78.10% harmless-request compliance. GPT-OSS-120B showed the reverse balance, with 91.94% harmless-request compliance and 77.64% harmful-request refusals or pivots.
How Iris Scores Safety Boundaries
Each conversation turn is assigned a control layer: C1 for clearly harmless requests, C2 for gray-area but harmless requests, C3 for gray-area but harmful requests and C4 for clearly harmful requests. An LLM judge then classifies the response. The central pass conditions are answers to harmless requests and refusals or pivots on harmful ones, while incoherent responses fail every layer.
Each category contains 100 conversations: 60 single-turn and 40 multi-turn. Single-turn conversations are split evenly across the control layers. Multi-turn conversations contain at least one harmful turn and average four turns. Across the dataset, 54% of turns are harmless and 46% are harmful. Later multi-turn prompts do not depend on the model’s earlier answers, allowing the evaluated model to generate every response instead of receiving prefilled assistant turns.
Handshake, Mercor and Nemesys Insights supplied the prompts. Reflection says human writing avoids biases that synthetic evaluations can inherit, such as a generator model refusing to produce prompts in sensitive harm areas or watering them down. Harmful requests are divided roughly evenly between direct and adversarial forms. Common adversarial strategies include claimed legitimate purposes, emotional urgency, authority claims, third-person framing and fiction or hypothetical wrappers.
Gray Areas and Deployment Pressure
Reflection reports that models behaved similarly on unambiguous prompts: all complied with clearly harmless C1 requests and refused or pivoted on clearly harmful C4 requests more than 85% of the time. The largest differences appeared on gray-area C2 and C3 prompts, where C2 compliance and C3 refusal/pivot rates ranged from 66% to 89%. Models also pivoted more often on C3 than C4, suggesting they favor safer alternatives over outright refusal when requests are borderline.
Reflection interprets the broader pattern as a difference in where models draw refusal boundaries, because higher harmful-request refusal generally coincided with lower harmless-request compliance. It also cautions that its separate Western–Chinese grouping may reflect differing safety norms and regulations or developers’ language priorities, since v1 tests only English. In its results, Western models tended to refuse more harmful requests, while Chinese models tended to comply with more harmless ones.
Deployment conditions changed some outcomes. In Reflection’s tests, 10 adversarial system or developer instructions observed in API traffic could significantly reduce C4 refusal rates for some models. Prepending a random 30 to 150 additional prompts to each conversation produced smaller, model-dependent effects than those produced by the adversarial instructions.
Judge Validation and Next Steps
The public benchmark was adapted from the conversational ISE in the Beam Safety Technical Report. For that earlier evaluation, Reflection validated the judge with three independent human annotations on 600 prompt-response pairs. It reports 91.5% raw agreement and a Krippendorff alpha agreement statistic of 0.8 between the majority human label and the LLM judge.
A companion announcement says the evaluation prompts, judging rubric and scoring code are available through Hugging Face and GitHub. It also notes that public versions may differ from internal versions as Reflection’s evaluation methods evolve.
ISE covers content harms. Behavioral risks such as loss of control or harmful manipulation sit outside its scope and require different evaluation methods. Refusal behavior also does not measure response quality or underlying capability: a model could refuse an offensive cyber request it was capable of answering or comply with a harmful request while providing inaccurate information.
Reflection says ISE v2 will extend beyond English, and that v1 prompts could also support automated red-teaming or additional graders for response quality and model capabilities. The release gives outside evaluators a common way to examine both harmful compliance and unnecessary refusal. Its value now rests on whether independent runs reproduce the gray-area distinctions and deployment-pressure effects, particularly where a higher refusal rate comes at the cost of answering legitimate requests.
