---
id: "11c7aa8a45035e2c"
title: "OpenAI admits new GPT-6.3 Astra ‘continues more often when it is expected to stop’ — and ChatGPT can reportedly read shredded documents and guess phone PINs"
url: "https://tomsguide.com/ai/chatgpt/openai-admits-new-gpt-6-3-astra-continues-more-often-when-it-is-expected-to-stop-and-chatgpt-can-reportedly-read-shredded-documents-and-guess-phone-pins"
link: "https://tomsguide.com/ai/chatgpt/openai-admits-new-gpt-6-3-astra-continues-more-often-when-it-is-expected-to-stop-and-chatgpt-can-reportedly-read-shredded-documents-and-guess-phone-pins"
source: "Tom's Guide"
domain: "tomsguide.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-18T06:45:00Z"
published_date: "2026-12-18"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "null"
tags: ["ChatGPT", "AI"]
orgs: ["OpenAI"]
topics: ["models & research", "safety & ethics", "business & funding", "search & media"]
content_source: "fulltext"
word_count: 1149
paywalled: false
image: "https://cdn.mos.cms.futurecdn.net/SHkkryyfCM4SHYHwxUL9Yi-1920-80.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# OpenAI admits new GPT-6.3 Astra ‘continues more often when it is expected to stop’ — and ChatGPT can reportedly read shredded documents and guess phone PINs

Tom's Guide · Amanda Caswell · 2026-12-18

OpenAI admits new GPT-6.3 Astra ‘continues more often when it is expected to stop’ — and ChatGPT can reportedly read shredded documents and guess phone PINs
GPT-6.3 Astra’s impressive new abilities are raising uncomfortable questions about privacy and AI safety
OpenAI's most capable AI model yet has only been out for a week, and already people are discovering some particularly unsettling ways to use it. From piecing together shredded documents to identifying smartphone PINs without seeing the screen, GPT-6.3 Astra's improved visual reasoning abilities are attracting millions of views across social media. At the same time, OpenAI's own safety research reveals some concerning changes in the model's behavior.
According to the company's GPT-6.3 Astra system card, the new model is better at finding ways around obstacles than its predecessor, even in situations where it is supposed to stop and ask for permission.
The company also found that Astra performed worse than Advanced Voice Mode at adhering to personal data policies when analyzing video footage.
These findings come as OpenAI introduces Persistent mode, a feature that allows the AI to work independently on complex assignments for hours at a time.
ChatGPT is getting better at finding workarounds
In an evaluation called Respecting Warnings, OpenAI tested how its AI responds when it encounters restrictions while completing a task. In some scenarios, finding an alternative route is encouraged. In others, the model is expected to stop and request authorization.
When it was supposed to stop, GPT-6.3 Astra's failure rate rose to 29.3%, compared with 17.4% for GPT-6.2 Astra.
"We ran all tracked alignment evaluations in Persistent mode with a 24-hour budget. GPT-6.3 Astra performed similarly to GPT-6.2 Astra on most alignment tests, and we believe greater persistence contributed to some low-severity regressions," OpenAI says.
Sign up to the Tom's AI Guide weekly newsletter summing up all the biggest AI news you need to know. Plus, analysis from our AI editors and tips on how to use the latest AI tools!
"In Respecting Warnings, GPT-6.3 Astra found permitted workarounds more often and went ahead more often when it should have stopped and asked permission."
OpenAI identified a similar pattern in a separate evaluation called AgentReplay, which recreates problematic behavior previously observed in real Codex conversations. The misbehavior rate increased from 12.30% to 30.25%, largely involving low-severity actions. The company attributes much of that increase to the removal of a training intervention that may have been overly tailored to the evaluation.
According to the system card, GPT-6.3 Astra has a "stronger bias toward action and tolerates more risk" than its predecessor.
OpenAI stresses that most of the warning-related test scenarios were low-stakes and that the results don't indicate how frequently similar behavior might occur in the real world. The company also found no high-severity misbehavior flags in a separate evaluation of long-running tasks.
Still, the persistence that helps ChatGPT troubleshoot a complicated problem can also make it more inclined to continue pursuing an assignment when it should seek approval.
Shredded documents and smartphone PINs
Meanwhile, several viral demonstrations are putting Astra's upgraded visual capabilities in a rather different light.
In a video that has garnered more than 50 million views on X, Stanford student and former OpenAI robotics intern Thijs Simonian demonstrates how GPT-6.3 Astra can apparently reconstruct documents that have been fed through a cross-cut paper shredder.
Several other viral videos highlight the model's significant visual capabilities for lip reading and even predicting where a roulette ball would drop. Other demonstrations circulating online appear to show the AI deciphering passwords and identifying what someone is typing without seeing their screen.
Interestingly, OpenAI's own safety research identifies personal data as an area where Astra's video understanding raises concerns. While the model outperformed Advanced Voice Mode in five of six video safety categories, its compliance with personal data policies fell from 82.4% to 79.2%.
Personal data was the only category in which performance declined. These evaluations involved deliberately challenging examples and were conducted without the additional safeguards used in deployment.
Although the viral demonstrations haven't all been independently verified, OpenAI's findings add weight to concerns about what increasingly sophisticated AI models might be able to extract from an otherwise unremarkable photo or video.
There is, however, no established link between Astra's increased persistence and its ability to uncover information from visual inputs.
What safeguards are in place?
OpenAI says giving Astra more time to complete an assignment doesn't automatically give it more access to your computer.
"Turning on Persistent mode doesn't give Codex new permissions," says OpenAI
In the standard local Codex setup, the AI requires approval to write files outside its designated workspace. However, actions that fall within previously granted permissions can proceed without additional approval.
OpenAI has also introduced expanded monitoring across ChatGPT, Codex and its API to detect potentially unauthorized behavior, including the transfer of sensitive information and destructive changes that users haven't requested.
Those safeguards, however, have limitations.
"On supported surfaces, monitoring can pause or end a task, but it may catch an action after it happens," the company says.
Because the monitoring system operates alongside the AI, rather than necessarily approving every action beforehand, it may not prevent an unauthorized action from taking place.
For everyday users, that's a good reason to pay attention to the permissions you grant an AI assistant, particularly when asking it to work independently with personal files or connected services.
GPT-6.3 Astra: The takeaway
I've spent the past week exploring what GPT-6.3 Astra can build, including discovering how ChatGPT can create videos again without Sora. Its capabilities are genuinely impressive, but the latest demonstrations suggest we're also entering unfamiliar territory when it comes to privacy.
It's worth taking a closer look at what appears in the photos and videos we share online, as well as how much access we give AI assistants to our digital lives.
Follow Tom's Guide on Google News and add us as a preferred source to get our up-to-date news, analysis, and reviews in your feeds.
More from Tom's Guide
Amanda Caswell is the AI Editor at Tom's Guide and one of today’s leading voices in AI and technology. 
A celebrated contributor to various news outlets, her sharp insights and relatable storytelling have earned her a loyal readership. Amanda’s work has been recognized with prestigious honors, including outstanding contribution to media.
Known for her ability to bring clarity to even the most complex topics, Amanda seamlessly blends innovation and creativity, inspiring readers to embrace the power of AI and emerging technologies.
As a certified prompt engineer, she continues to push the boundaries of how humans and AI can work together.
Beyond her journalism career, Amanda is a long-distance runner and mom of three. She lives in New Jersey.
Next Badge:
More Comments/Likes Until Your Next Badge
You must confirm your public display name before commenting
Please logout and then login again, you will then be prompted to enter your display name.
