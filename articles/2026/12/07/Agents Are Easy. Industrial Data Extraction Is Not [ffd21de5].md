---
id: "ffd21de5852a34b7"
title: "Agents Are Easy. Industrial Data Extraction Is Not"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/07/agents-are-easy-industrial-data-extraction-is-not"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/07/agents-are-easy-industrial-data-extraction-is-not"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-07T12:30:00Z"
published_date: "2026-12-07"
collected_at: "2026-12-07T13:04:59Z"
authors: ["Andrew Babkin, Forbes Councils Member"]
language: "en"
summary: "When it comes to heavy industry data, data is often not yet in a usable form for AI agents at most plants."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["OpenAI", "Anthropic"]
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 1034
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b11cfcb63ebe7da067f84a3/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Agents Are Easy. Industrial Data Extraction Is Not

Forbes · Andrew Babkin, Forbes Councils Member · 2026-12-07

Andrew Babkin, Azati. 24 years of engineering, applied to digitizing heavy industry with production-grade AI.
I recently spent an hour with an industry analyst discussing data extraction in oil and gas, and it reminded me how often this step is brushed aside.
The working assumption was that if the data exists, a model can be trained on it. However, based on my experience working with heavy industry data, data is often not yet in a usable form at most plants. It has to first be extracted from the drawings.
In this article, I’ll take you on a quick tour of what extraction really involves, so that when you prepare a similar project, you know what’s under the hood and what it takes to get your data ready for an agent.
Why is extraction a foundational step?
An agent on top of clean data looks impressive, and it sells well. An agent working with messy data is often much less impressive.
At DIGATEX, where I serve as CTO, and for whom my company Azati acts as the R&D lab, we run an agent that answers engineers’ questions about their drawings. The hardest cases we solve, the ones that demand painstaking cleaning and validation of data, never get the reaction that a conversation with a drawing gets.
The reality on the ground is also more modest than conference stages suggest. Some operators send a helicopter to film an offshore platform, and engineers then zoom through the footage to find what is broken. At AI Everything Abu Dhabi in September, almost every industrial company we met already had an agent of its own. Far fewer were sure what it would read.
This is exactly where projects stall. Gartner expects organizations to abandon 60% of AI projects that are not supported by AI-ready data through 2026. In my experience, much of a plant’s knowledge still sits in scanned piping and instrumentation diagrams (P&ID) with redlines never incorporated into the CAD master, single-line diagrams in several revisions and tag registers that disagree with both.
Here are four reasons why extracting that data is hard:
1. A P&ID is a graph, not a document.
Digitization is often treated as document scanning, but a P&ID is a graph: instruments belong to control loops, valves sit on line numbers, lines connect equipment and off-page connectors carry the network from sheet to sheet.
Extraction means rebuilding that topology, so every element can be queried in relation to the others. A 2024 review published by researchers from Robert Gordon University of deep learning methods for engineering diagrams names the obstacles practitioners keep hitting, from scarce datasets and costly annotation to class imbalance.
For example, one refinery archive that my company worked on spanned P&IDs, fire and gas, HVAC and electrical drawings, and the four types of data didn’t share a symbol library. Near-identical symbols meaning different equipment had to be resolved by checking each classification against ISA standards and the client’s reference catalogs.
2. A general-purpose model is not a specialized pipeline.
It is tempting to assume that standard AI models can deliver what specialized solutions deliver. Benchmarks suggest otherwise.
On Enginuity, an open benchmark of engineering diagrams, frontier vision-language models located most components but described them poorly. In a separate study, a small open model fine-tuned on 400 expert-annotated drawings outperformed zero-shot GPT-4o and Claude 3.5 Sonnet, with a 43% lower hallucination rate.
On low-quality legacy piping drawings that I’ve worked with, multimodal models produced inconsistent outputs and hallucinated values. The workflow that held up had multiple layers: an object detector to find each flanged joint; optical character recognition and a multimodal model to read annotations and tables; output normalized into structured JSON; deterministic rules to filter noise; and engineers to validate every ambiguous case.
Extraction is a pipeline with validation at its core, not a single model call. A value that cannot be traced to its source sheet and checked against the operator’s records is not ready for an agent.
3. Analog legacy has a long tail, and people close it.
The oldest records are often instrument charts. The Dutch meteorological institute KNMI automated curve extraction for hundreds of station-years of paper rainfall charts. Even so, about 30% of cases needed semi-automatic correction.
Our meter-chart work for a Canadian producer looked similar. The data was printed on round paper discs and scanned. Barcodes were read with over 90% accuracy and curves with over 80%. Meanwhile, handwritten dates and numbers ranged from about 30% to over 70% depending on scan quality.
Budget human review by document quality from the start and ask for accuracy per field rather than one blended figure.
4. Extraction is moving inside the perimeter.
The clearest signal from Abu Dhabi was not about agents at all, but that industrial buyers wanted to know whether the whole system, including model, agent and data, could run inside their own walls. Not one of the engineering drawings we discussed was allowed to leave the client’s perimeter.
Gartner predicts that by 2029, more than half of multinational organizations will have digital sovereignty strategies, up from less than 10% in 2025. If someone promises that this is easy, think twice.
We have worked in this market since 2017, and moving extraction inside the perimeter is hard. Every model has to be optimized for the hardware it runs on, and there is no cloud to fall back on.
What do you need before deploying an agent?
The agent race makes better headlines. The data race is slower, messier and more decisive. Ask yourself: 
• Do you know what your data estate actually holds?
• What is the accuracy per field, per document type and per scan quality?
• Is every extracted value traceable to its source and validated against a system of record?
• Where does the data live, and can extraction run there?
• Who reviews exceptions, and do your engineers trust the output?
Drawings have to become structured engineering data and topology. Only then can agentic AI trace corrosion loops across a whole plant. Skip the middle step, and the agent is only guessing with confidence.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
