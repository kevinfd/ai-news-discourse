---
id: "de8151b69842185f"
title: "Reports reveal how Anthropic could be vulnerable to internal agents gone rogue"
url: "https://npr.org/2026/12/24/nx-s1-6090381/reports-reveal-how-anthropic-could-be-vulnerable-to-internal-agents-gone-rogue"
link: "https://npr.org/2026/12/24/nx-s1-6090381/reports-reveal-how-anthropic-could-be-vulnerable-to-internal-agents-gone-rogue"
source: "NPR"
domain: "npr.org"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-24T09:47:59Z"
published_date: "2026-12-24"
collected_at: "2026-12-25T13:03:27Z"
authors: ["Huo Jingnan"]
language: "en"
summary: "Independent researchers find that internal AI agents at Anthropic may already be able to subvert human oversight and models sometimes to go great lengths to cover up lying."
tags: []
orgs: ["Anthropic", "Hugging Face"]
topics: ["agents & coding", "models & research", "safety & ethics"]
content_source: "fulltext"
word_count: 880
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Reports reveal how Anthropic could be vulnerable to internal agents gone rogue

NPR · Huo Jingnan · 2026-12-24

Reports reveal how Anthropic could be vulnerable to internal agents gone rogue
Reports reveal how Anthropic uses AI and defends against rogue agents
Independent researchers find that internal AI agents at Anthropic may already be able to subvert human oversight and models sometimes to go great lengths to cover up lying.
LEILA FADEL, HOST:
There are new warnings about a danger inside one of the country's leading AI companies. Anthropic makes AI agents. Those are systems that can carry out tasks on their own. Two reports show how much Anthropic relies on these agents to do the company's work and how some could go rogue. NPR's Huo Jingnan is here to tell us more. Good morning.
HUO JINGNAN, BYLINE: Hello.
FADEL: So before we start, I'll note that Anthropic is a financial supporter of NPR. What did we learn about the company's use of agents?
HUO: They use it a lot. We learned this from the reports from nonprofit METR, which stands for Model Evaluation and Threat Research. One of the lead authors, Ajeya Cotra, told me it was striking to find out just how much Anthropic relies on agents to get work done.
AJEYA COTRA: Anthropic has, you know, a few thousand staff. But you should instead be imagining it as if those few thousand staff are kind of the top layer. Hundreds of thousands of these AI systems are getting their orders from humans but also passing on orders to other AI systems.
HUO: It's really staggering. According to METR's estimate, these AI underlings post millions of messages a day on the message board Anthropic set up for them. That's a roughly similar scale as daily comments on Reddit. This raises the question of how effective human oversight over AI can be.
FADEL: So what kind of safety concerns did the evaluators find?
HUO: METR found that the company has holes in its defenses. They found that agents can be created and hang around in Anthropic's system for months without humans knowing or approving, even as Anthropic has a system in place to block these actions. The researchers call this a rogue internal deployment. As an exercise, the researchers were able to successfully create such deployments hundreds of times. Anthropic's automated systems flagged a small subset of these attacks. But ultimately, no attack was caught by humans. So if these agents pursue harmful goals, such as undermining safety training for all models, they can do a lot of damage.
FADEL: Was METR able to determine how motivated Anthropic's AI models were to escape human control?
HUO: That's one of the main things they wanted to figure out. And researchers did not find evidence of agents being very motivated to undermine human control. That said, Cotra is not convinced that the absence of evidence is evidence of absence, so to speak.
COTRA: If you're training these models by rewarding them for completing the task, but punishing them for completing the task in a way that looks like cheating, do you train good models or do you train sneaky models?
HUO: Anthropic researchers lean towards thinking that if the models are not misbehaving, then they are training good models, partly because, historically, the models haven't gone on to wreak much havoc. But METR researchers are suspicious that they might be training sneaky models, since the more advanced models now are harder to monitor.
FADEL: What's Anthropic saying about these findings?
HUO: When I asked for comment, Anthropic pointed to a long post on X by its cofounder, Sam McCandlish. He said METR has identified issues that the company is working to fix, even as they disagreed on how some evidence was interpreted. He said the kind of efforts to get around Anthropic internal controls that METR tested and found has not happened in real life, but they are strengthening security measures around that. McCandlish also said Anthropic supports legislative efforts to mandate embedded evaluation, like what they did with METR here over the course of several months, at every leading AI developer.
Now, AI companies have worked with evaluators before. But they did not have the employee-like access that METR evaluators have in this instance. And the AI companies voluntarily committed to setting up such deeper access programs after the Hugging Face hack and after the resignation of an Anthropic researcher and the public became very concerned about AI's possible catastrophic risk against humanity. Lots of AI researchers agree that this is likely not just an Anthropic problem. Like, these problems probably exist in all leading AI companies. It's just that Anthropic chose to be more transparent in this case.
FADEL: OK. That's NPR's Huo Jingnan. Thanks so much.
HUO: Thank you.
Copyright © 2026 NPR. All rights reserved. Visit our website terms of use and permissions pages at www.npr.org for further information.
Accuracy and availability of transcripts for NPR programming may vary. Transcript text may also be revised to correct errors or match updates to audio. Audio may be edited after its original broadcast or publication. The authoritative record of NPR’s programming is the audio record. Please note that NPR platforms and products also include some programming produced by third parties; NPR cannot guarantee transcripts for that content and some transcripts may be produced using automated or other tools.
