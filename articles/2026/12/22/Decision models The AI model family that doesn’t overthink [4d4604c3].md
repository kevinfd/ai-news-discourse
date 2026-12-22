---
id: "4d4604c3e4a26ea3"
title: "Decision models: The AI model family that doesn’t overthink"
url: "https://computerworld.com/article/4264402/decision-models-the-ai-model-family-that-doesnt-overthink.html"
link: "https://computerworld.com/article/4264402/decision-models-the-ai-model-family-that-doesnt-overthink.html"
source: "Computerworld"
domain: "computerworld.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-22T05:05:00Z"
published_date: "2026-12-22"
collected_at: "2026-12-22T13:03:44Z"
authors: ["Agam Shah"]
language: "en"
summary: "Designed around how humans make simple decisions, decision models are cheaper and more efficient than LLMs, but they come with their own risks."
tags: []
orgs: ["Google", "Nvidia"]
topics: ["models & research", "chips & infrastructure", "business & funding", "agents & coding"]
content_source: "fulltext"
word_count: 883
paywalled: false
image: "http://www.bing.com/th?id=ONUT.dG34m1SMFUG8bZwGbXdnDA&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Decision models: The AI model family that doesn’t overthink

Computerworld · Agam Shah · 2026-12-22

Designed around how humans make simple decisions, decision models are cheaper and more efficient than LLMs, but they come with their own risks.
Interest is growing in a new set of AI models that reach logical decisions without overthinking or drawing out queries.
Decision models burst onto the scene a few months ago, and Google and Nvidia both announced new decision models last week. Decision models made up 21% of model requests on OpenRouter, which connects users and models, in the week of October 26.
“Though the category is only weeks old, decision models now get more requests than any modality other than text models,” OpenRouter said in an October trends report.
Decision models are slimmer than LLMs and designed around how humans make simple decisions. The output is small, often just one token. This makes them cheaper and more efficient than LLMs, which could take longer and not provide decisive answers. The output could be yes-or-no, multiple-choice, or scoring questions, such as whether to approve or deny a request, and gives a probability score for each possible answer.
Decision models could be used on routine workflows like claims intake, invoice matching, and ticket triage without incurring frontier-LLM prices, said Deepak Seth, senior director analyst at Gartner.
Like humans, a decision model draws on input — which could be text, images, audio, video, or documents — to approve or deny a task, pick which department gets a support ticket, or judge whether a document is useful.
For example, AI recruiting firm Jack and Jill used TypeSafe’s Jev, which was released in September, to score job application candidates. The firm cut costs by 88% after switching from Google’s Gemini 3.1 Flash Lite, TypeSafe said in a case study.
Google’s Gemini Decision 2, released last week, takes input in the form of text, images, videos, audio or PDFs, as well as fixed questions, but responds with the probability scores for various answers to each query.
“You can ask hundreds of yes/no, multiple-choice, or rubric-scoring questions against one shared input in milliseconds,” Google said in a blog post on December 15.
Google is using Decision 2 to evaluate content quality on YouTube, while Google Shopping is using the model to improve the shopping experience, preferring competitively priced offers over listings with high shipping fees or higher total prices, Google said.
Nvidia last week released a downloadable open-source decision model called Nemotron 3.5 Decision. The 8-billion-parameter model shares architectural similarities with LLMs, with data coming in and generating an answer as output.
The model is “a small, quick helper that makes decisions much more efficiently,” said Joey Conway, senior director for open models at Nvidia.
The output can be as short as one word or one token.
“That’s one reason it’s so fast and also very cost- and compute-efficient,” Conway said, adding, “It doesn’t take as much memory as a larger language model.”
Nemotron 3.5 Decision won’t be able to answer open-ended questions, as it’s designed for much narrower use cases. “Anything without a set of options to choose from — say, two, five or ten — still needs to go to a large language model. This picks up the simpler tasks,” Conway said.
Artificial Analysis ranks Nemotron 3.5 Decision as a leading open decision model under 10 billion parameters, and grades it equally to the closed-source Google Gemini Decision 1 and Jev. It is ranked the fourth-fastest decision model behind Celeris 1.1 Decision, Baseten’s Elephant 9B, and TypeSafe’s Jev 1.14.
Enterprise agents are making more independent decisions, such as which tools to call or whether a task is complete. As systems scale, decision models can take over the simpler decisions and reduce the number of decision-making calls made by bigger foundation models, Conway said.
For example, a decision model can scan a query to an agent and help decide if it is secure or insecure. “That can be a flag or signal that informs a more intelligent system, or goes into logs so we can later inspect, refine, and improve,” Conway said.
The open-source Nemotron 3.5 Decision itself was trained on synthetic data. The model can be downloaded, audited, and modified by enterprises to work on their systems.
It is “really quick to post-train and fine-tune, so its decisions become even more accurate for specific use cases,” Conway said.
Newcomers can put decision models like Nemotron in production, watch them make decisions, and compare them against a larger model.
“If they see good results, which most have so far, they move it into production. They then collect scenarios and log things, and use a larger model offline to critique it and find places where post-training can improve accuracy,” Conway said.
Decision models can cut token costs and are a step ahead in AI economics, but IT leaders have to be cautious, Seth said, citing Gartner research notes. “If you deploy decision models as a plug-and-play cost saver without structural governance, you will scale risk faster than ROI,” Seth said.
Decision models could issue overconfident and underconfident scores, and skew agent actions and business decisions. Decision models could also be vulnerable to prompt injection attacks, Seth said.
“CIOs should start with bounded, low-risk workflows, assign named owners, and keep humans in the loop, because ‘the algorithm said so’ is an abdication, not a defensible decision,” Seth said.
