---
id: "6ebbf833348997d3"
title: "Salesforce open-weight AI model that turns spoken requests into actions"
url: "https://siliconangle.com/2026/12/03/salesforce-open-weight-ai-model-that-turns-spoken-requests-into-actions"
link: "https://siliconangle.com/2026/12/03/salesforce-open-weight-ai-model-that-turns-spoken-requests-into-actions"
source: "SiliconANGLE"
domain: "siliconangle.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-03T10:19:00Z"
published_date: "2026-12-03"
collected_at: "2026-12-04T13:04:28Z"
authors: ["Paul Gillin"]
language: "en"
summary: "On Scale AI Inc.’s Audio MultiChallenge benchmark, which tests models’ ability to follow instructions across multiple conversational exchanges involving background noise, interruptions and irregular ..."
tags: []
orgs: ["Salesforce", "Amazon", "Scale AI", "OpenAI", "Google", "Meta", "Hugging Face"]
topics: ["models & research", "agents & coding", "products & launches", "business & funding"]
content_source: "fulltext"
word_count: 609
paywalled: false
image: "http://www.bing.com/th?id=ONUT.lw0OsCsEYLOo2daogGTjXA&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Salesforce open-weight AI model that turns spoken requests into actions

SiliconANGLE · Paul Gillin · 2026-12-03

Salesforce releases open-weight AI model that turns spoken requests into actions
Salesforce Inc. today released an open-weight artificial intelligence model that combines speech recognition, reasoning and agentic tool use, enabling developers to build voice-powered applications that go beyond responding to spoken instructions to acting on them.
Called SOV-Omni-1-Mini, the model is available on Hugging Face under the permissive Apache 2.0 license, which allows enterprises to deploy and customize it on infrastructure they control without relying on a third-party AI service.
The 31.4 billion-parameter model combines a speech encoder with Google LLC’s 31 billion-parameter Gemma 4 language model. Salesforce said the integrated architecture differs from conventional voice AI systems that use separate models to convert speech into text and then interpret its meaning. Separating those functions can result in information being lost as data passes between models.
The company is targeting two principal use cases:
- Speech-to-action, in which users issue spoken instructions and the model determines the steps necessary to complete a task, invokes the appropriate software tools and executes the request. For example, a salesperson could update a customer relationship management record without touching a keyboard, for example.
- Conversational speech-to-speech interaction, such as a customer service agent handling a billing dispute over the phone. Salesforce said the model can interpret each turn of a conversation and formulate responses that a separate text-to-speech model delivers. Salesforce is providing developers with an initial software framework for assembling those components into a working voice agent.
Salesforce said SOV-Omni-1-Mini ranks first among open-weight models on three industry benchmarks and second on a fourth.
On Scale AI Inc.’s Audio MultiChallenge benchmark, which tests models’ ability to follow instructions across multiple conversational exchanges involving background noise, interruptions and irregular speech patterns, the model successfully completed nearly 60% of conversations, ranking fifth among all models tested.
It scored 97% on Artificial Analysis Inc.’s Big Bench Audio test, which measures reasoning capabilities using spoken rather than written input. That exceeded the scores of OpenAI’s GPT-Live-1 and GPT-Realtime-2.1 models in the configurations cited by Salesforce.
SOV-Omni-1-Mini also resolved 44.9% of scenarios on Artificial Analysis’ τ-Voice 2.0 benchmark, which evaluates AI agents’ ability to address simulated customer service issues in the airline, retail and telecommunications industries. That ranked the model first among open-weight alternatives but 12th overall.
The release expands Salesforce’s sovereign AI model portfolio following last month’s introduction of SOV-Transcribe-1, an open-weight speech recognition model.
Open-weight models give organizations greater control over where sensitive conversations and customer information are processed, a consideration for businesses operating in regulated industries or jurisdictions with strict data sovereignty requirements.
Salesforce identified customer service, scheduling and routine business workflows as potential applications but didn’t specify the hardware requirements for running the model.
Image: SiliconANGLE/Meta AI
A message from John Furrier, co-founder of SiliconANGLE:
Support our mission to keep content open and free by engaging with theCUBE community. Join theCUBE’s Alumni Trust Network, where technology leaders connect, share intelligence and create opportunities.
- 15M+ viewers of theCUBE videos, powering conversations across AI, cloud, cybersecurity and more
- 11.4k+ theCUBE alumni — Connect with more than 11,400 tech and business leaders shaping the future through a unique trusted-based network
Are you an AWS customer? Support SiliconANGLE financially by buying your AWS services from our Marketplace portal page and links: https://siliconangle.com/aws-marketplace/
About SiliconANGLE Media
Founded by tech visionaries John Furrier and Dave Vellante, SiliconANGLE Media has built a dynamic ecosystem of industry-leading digital media brands that reach 15+ million elite tech professionals. Our new proprietary theCUBE AI Video Cloud is breaking ground in audience interaction, leveraging theCUBEai.com neural network to help technology companies make data-driven decisions and stay at the forefront of industry conversations.
