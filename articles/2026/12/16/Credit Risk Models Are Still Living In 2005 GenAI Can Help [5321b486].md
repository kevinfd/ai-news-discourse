---
id: "5321b486b5b9f649"
title: "Credit Risk Models Are Still Living In 2005: GenAI Can Help"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/16/credit-risk-models-are-still-living-in-2005-genai-can-help"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/16/credit-risk-models-are-still-living-in-2005-genai-can-help"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-16T12:15:00Z"
published_date: "2026-12-16"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Surendra Kamasani, Forbes Councils Member"]
language: "en"
summary: "Continuous LLM monitoring can generate early warning alerts faster than traditional review cycles."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["IBM", "EU"]
topics: ["models & research", "safety & ethics", "business & funding", "policy & regulation"]
content_source: "fulltext"
word_count: 924
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b201a93942e63a1f7e2d0ed/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Credit Risk Models Are Still Living In 2005: GenAI Can Help

Forbes · Surendra Kamasani, Forbes Councils Member · 2026-12-16

Surendra Reddy Kamasani is CTO at IBM, and a technology leader specializing in enterprise AI architecture for financial services.
A few years ago, I sat in a credit committee meeting watching a senior underwriter argue, with complete conviction, that a small-business owner was too risky to lend to. The numbers backed him up: thin bureau file, short credit history and inconsistent income. What the model couldn’t see was that this borrower ran a cash-heavy seasonal business, depositing roughly the same amount every October for six years, never missing a supplier payment in her life. None of that was visible to the scorecard.
She was declined. She went to a competitor pulling open-banking signals, got her loan and, two years later, ran a company with $4 million in revenue.
That’s the story of traditional credit risk. It’s not inherently wrong, but the process is blind in ways we’ve normalized so completely that we’ve stopped noticing.
The Scorecard Was Never As Good As We Thought
The logistic regression scorecard, the workhorse of lending for four decades, was always a compromise. We chose it because it was explainable, not because it was accurate. Regulators could audit it. Executives could understand it. And building something more sophisticated required infrastructure most institutions didn’t have.
That trade-off made sense in 1992. It makes considerably less sense now, when we’re sitting on petabytes of behavioral data, open-banking APIs, earnings call transcripts and real-time macroeconomic signals—routing all of it into a 20-variable logistic model. According to CFPB data, in 2010, over 26 million Americans were effectively invisible to traditional credit systems. 
What GenAI Actually Changes (And What It Doesn’t)
I want to be careful here—the hype around generative AI in financial services has gotten genuinely noisy. Not every use case is transformational. Slapping a chatbot onto a loan application isn’t innovation. It’s decoration.
What matters is a stack of architectural shifts that, combined, produce something qualitatively different. Start with data. LLMs can now read a PDF bank statement and extract structured data with high accuracy. In my experience deploying these systems for financial services clients, that translates into analyzing years of cash flow history in seconds rather than days.
AI can then cross-reference earnings transcripts, supplier invoices, court filings and news feeds against a borrower’s credit file. In work I’ve been involved in, thin-file borrowers assessed through LLM-powered alternative data pipelines showed an 18% to 24% reduction in false rejection rates with no uptick in delinquency. That’s not marginal—it’s a different model.
Retrieval-augmented generation (RAG) can solve the staleness problem. LLMs go stale fast; a model calibrated on mid-2023 credit markets is already outdated on rate environments and sector stress. RAG can connect the model to live data: current federal communications, fresh 10-K filings and updated regulatory guidance. Credit assessment can then become genuinely dynamic.
Explainability is where it gets personal. Banks can face criticism and even legal ramifications when they make decisions that can’t be accurately explained.
The Early Warning Problem Is The Most Important
If I had to pick one generative AI capability that moves the needle most for institutional credit risk, it wouldn’t be the scoring improvement. It would be early warning lead time.
By the time a deteriorating borrower appears on the watchlist under a legacy system, the relationship manager may already know something is wrong—because the borrower called to request a waiver. That’s not a risk management system. That’s a notification system.
Continuous LLM monitoring—ingesting news, regulatory filings, earnings signals, supply chain data—can generate early warning alerts faster than traditional review cycles, sometimes over 30 days earlier, in my experience. 
You’re not calling because they missed a payment. You’re calling because you noticed unusual signals in their supplier network two months ago and wanted to check in.
The Compliance And Governance Layer You Can’t Skip
None of this works responsibly without getting governance right from the start. This is consistently where I’ve seen organizations underinvest.
LLMs trained on historical portfolios inherit historical biases. It’s unavoidable without deliberate debiasing built in from day one. Alternative data signals like postal codes or device types can serve as proxies for protected characteristics under disparate impact analysis, even unintentionally.
SR 11-7, Basel III Pillar 2 and the EU AI Act have high-risk credit scoring provisions that collectively mean “we deployed a model, and it worked” is no longer sufficient. Continuous fairness monitoring, automated model cards and full audit trails need to be architected from day one, not bolted on afterward. Institutions need to treat generative AI as governed infrastructure with defined escalation paths and human-in-the-loop thresholds. This is the only version I’ve seen survive regulatory review without getting materially walked back.
The Window For Early Movers
The woman declined by a scorecard? There are millions like her—creditworthy people excluded by limitations generative AI is built to solve.
The institutions building durable advantage aren’t those with the biggest models. They’re the ones quietly building governed generative AI infrastructure—transformer-based scoring validated against real portfolio performance, RAG pipelines grounded in live market data and explainable AI modules generating compliant documentation at scale. That infrastructure compounds over time, and none of it replicates in a six-month sprint.
Credit risk AI is becoming the institution’s competitive nervous system—who sees risk early, who prices correctly and who grows the right book. I’ve watched institutions get this right and get it badly wrong. The gap shows up in portfolio numbers. Building before the next credit cycle can reveal which models held.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
