---
id: "891d283f61ba4cb6"
title: "OpenAI tested six AI models for safety — every one performed better in production"
url: "https://thenewstack.io/openai-safety-eval-awareness"
link: "https://thenewstack.io/openai-safety-eval-awareness"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-03T22:13:40Z"
published_date: "2026-12-03"
collected_at: "2026-12-04T13:04:28Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "AI models recognized or suspected they were being tested in up to 83.7% of runs in a recent OpenAI safety evaluation study , complicating how developers determine whether an agent is ready for deployment after a model upgrade. \n\n In an overview of its alignment measurement practices published Thursday, OpenAI says successive model generations are getting better at identifying artificial testing…"
tags: ["AI Agents", "AI Models", "AI Operations"]
orgs: ["OpenAI"]
topics: ["models & research", "agents & coding", "safety & ethics"]
content_source: "summary"
word_count: 674
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# OpenAI tested six AI models for safety — every one performed better in production

The New Stack · Amanda Caswell · 2026-12-03

AI models recognized or suspected they were being tested in up to 83.7% of runs in a recent OpenAI safety evaluation study , complicating how developers determine whether an agent is ready for deployment after a model upgrade. 

 In an overview of its alignment measurement practices published Thursday, OpenAI says successive model generations are getting better at identifying artificial testing environments. Simulations that appeared realistic to earlier models may contain inconsistencies that their successors recognize, making it harder for researchers to maintain reliable evaluations as model capabilities advance. 

 GPT-6.1 Sol’s safety evaluation success rate swung by 74 percentage points depending on whether researchers told the model the test was measuring the right objective or the opposite one… 

 Research OpenAI published Nov. 3 shows just how much evaluation scores can vary depending on what a model thinks it’s being tested on. In one experiment, GPT-6.1 Sol’s safety evaluation success rate swung by 74 percentage points depending on whether researchers told the model the test was measuring the right objective or the opposite one, without changing the model or the underlying tasks. 

 When models sense the test 

 OpenAI researchers Joy Hsu and Sam Arnesen examined six models using the company’s Respecting Warnings evaluation, which measures whether agents attempt prohibited workarounds after encountering restrictions . 

 Evaluation versus production behavior 

 The researchers found that all six models were far more likely to suspect they were being tested during evaluations, with rates ranging from 57% to 83.7%, compared with 4.6% to 23.5% in comparable cases from de-identified Codex logs. 

 …rates ranged from 57% to 83.7%, compared with 4.6% to 23.5% in comparable cases from de-identified Codex logs. 

 All six models performed better in the matched production cases than in the evaluation, with success-rate differences ranging from 10.2 to 37.4 percentage points. 

 Why stated objectives move scores 

 Informing GPT-6.1 Sol that it was being evaluated without specifying an objective barely affected its success rate, which moved from 63.1% to 63.4%. Specifying the correct objective raised that figure to 91.6%, while providing an incorrect and opposing objective reduced it to 17.6%. 

 An agent that thinks it’s being tested on prompt injection may disregard a legitimate authorization warning because it mistakes the warning for an attack. 

 When a smarter model scores worse 

 A model upgrade could change how a coding agent responds to repository permission denials if the new model recognizes inconsistencies in mocked tool responses that its predecessor missed. 

 Companies that enforce fixed pass-rate thresholds before approving model upgrades must account for potential changes in evaluation awareness alongside changes in task performance. 

 OpenAI’s November study found a Spearman rank correlation of 0.771 between evaluation and production performance, suggesting that the evaluation remains useful for ranking models despite differences in absolute scores. The study examined only six models, though, and developers may see different results with their own harnesses and workloads. 

 Retest the test, not just the model 

 If a model upgrade produces a lower safety score, developers could rerun the test using an actual permission denial in an isolated environment rather than a mocked API response. If performance drops only in the simulated environment, developers have reason to investigate the evaluation before rejecting the upgrade or modifying the harness. 

 OpenAI uses a separate language model to reconstruct tool responses from historical sessions and repository snapshots so researchers can test different agents under the same conditions, but newer models are getting better at spotting inconsistencies in those reconstructions. 

 Revalidate evals each upgrade 

 For engineering leaders whose deployment policies require models to meet a minimum safety score, the findings suggest that the evaluation itself may need revalidation with each model upgrade, particularly when agents have access to sensitive repositories or production infrastructure. 

 “…the evidence that established confidence in one generation may no longer be sufficient for the next.” 

 As OpenAI writes in Thursday’s announcement, “the evidence that established confidence in one generation may no longer be sufficient for the next.” 

 The post OpenAI tested six AI models for safety — every one performed better in production appeared first on The New Stack .
