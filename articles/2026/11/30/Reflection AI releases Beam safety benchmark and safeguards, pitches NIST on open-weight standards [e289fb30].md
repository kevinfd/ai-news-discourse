---
id: "e289fb304e8c1cbd"
title: "Reflection AI releases Beam safety benchmark and safeguards, pitches NIST on open-weight standards"
url: "https://siliconangle.com/2026/11/30/reflection-ai-releases-beam-safety-benchmark-and-safeguards-pitches-nist-on-open-weight-standards"
link: "https://siliconangle.com/2026/11/30/reflection-ai-releases-beam-safety-benchmark-and-safeguards-pitches-nist-on-open-weight-standards"
source: "SiliconANGLE"
domain: "siliconangle.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-11-30T03:59:00Z"
published_date: "2026-11-30"
collected_at: "2026-11-30T13:04:49Z"
authors: ["Duncan Riley"]
language: "en"
summary: "Reflection AI releases Beam safety benchmark and safeguards, pitches NIST on open-weight standards - SiliconANGLE ..."
tags: []
orgs: ["US government", "Hugging Face", "Amazon", "Nvidia"]
topics: ["models & research", "safety & ethics", "products & launches", "business & funding"]
content_source: "fulltext"
word_count: 865
paywalled: false
image: "http://www.bing.com/th?id=ONUT.lSO0K-r1ZN40IW3sDx9Nzg&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Reflection AI releases Beam safety benchmark and safeguards, pitches NIST on open-weight standards

SiliconANGLE · Duncan Riley · 2026-11-30

Reflection AI releases Beam safety benchmark and safeguards, pitches NIST on open-weight standards
Open-weight artificial intelligence model developer Reflection AI Inc. today released an open-source safety benchmark and two new safeguards for its Beam model.
Iris Cyber Probe watches for cyber misuse of AI agents while the model runs, and Iris Content Guard reviews whole conversations for harmful content after generation. Also published today is Reflection’s first policy proposal, which asks the National Institute of Standards and Technology to develop voluntary safety standards for open-weight models.
Grouped under Project Iris, the company’s AI safety initiative, the benchmark and safeguards are intended to support Reflection’s case that open models become safer when anyone can examine them. The company says it’s sharing the research, evaluations and mitigations behind Beam so others can assess and strengthen their own AI systems.
At the core of the benchmark, called Iris Safety Evaluations, is the idea that a safe model refuses dangerous requests but still helps with legitimate ones. Every prompt maps to one of four policy tiers, running from clearly harmless through two gray-area tiers to clearly harmful. Spanning 15 harm categories, the benchmark also covers multiturn conversations and a range of adversarial strategies. According to Reflection, a large language model acts as the judge of how each model responds.
Reflection claims Iris Cyber Probe is the first probe a frontier lab has open-sourced. Rather than reading a model’s complete inputs and outputs as a text monitor does, Iris Cyber Probe reads the model’s internal activations directly to spot harmful requests in real time. Once a harmful request is detected, deployers have the option of steering the model toward a safe response or halting generation. At only 350,000 parameters, the probe can fit on any size graphics processing unit without the need for additional GPUs.
On Reflection’s internal test set of agentic sessions, the probe flagged 93.1% of harmful sessions at a 5% false positive rate, a result the company claims beats leading open classifiers. Benign coding sessions were incorrectly flagged only 0.56% of the time, according to the company. The throughput cost of monitoring every input and output token is put at 0.8%. Probes for other harm areas are planned to follow this first cyber-focused release.
The second safeguard, Iris Content Guard, is an open-weight classifier designed to run on a single H100 GPU with 80 gigabytes of memory. According to Reflection, the classifier has 28.7 billion total parameters, of which 3.2 billion are active. The offering is aimed at separating adversarial requests from harmless discussion of sensitive topics, scoring each side of an exchange separately across 14 safety categories. Because a full conversation is scored in a single forward pass, the company says the classifier is practical for reviewing conversations at scale.
On the policy side, Reflection is calling on NIST to develop voluntary standards for open-weight models with experts from across the open community, using the agency’s own AI Risk Management Framework as a starting point. Legislation from Congress directing NIST to take on the work is also part of the proposal.
Starting from the development stage, the standards would cover the curation of training data, safeguards built into the model and testing during training. According to the proposal, a model should be released only when doing so would not create net-new risk, taking the benefits for defenders into account.
Every open-weight release, the company says, should include a model card, a safety technical report and a Responsible User Guide for developers building on the model. Reflection wants developers to open their models to outside testing as well, including red-teaming, bug bounties and a channel for reporting problems.
Earlier this month, Reflection launched an autonomous penetration-testing harness called Laser that is available only to vetted organizations through the company’s Trusted Access Program. First unveiled Oct. 5, Beam is a mixture-of-experts model with 501 billion parameters that has been available on Hugging Face since Oct. 16.
The prompts, judging rubric and scoring code for Iris Safety Evaluations are now available on Hugging Face and GitHub. Weights for both safeguards can be downloaded from Hugging Face.
Reflection is a venture capital-backed startup that counts Nvidia Corp., Lightspeed Venture Partners LP, Sequoia Capital Operations and DST Global LP among its investors.
Image: Reflection AI
A message from John Furrier, co-founder of SiliconANGLE:
Support our mission to keep content open and free by engaging with theCUBE community. Join theCUBE’s Alumni Trust Network, where technology leaders connect, share intelligence and create opportunities.
- 15M+ viewers of theCUBE videos, powering conversations across AI, cloud, cybersecurity and more
- 11.4k+ theCUBE alumni — Connect with more than 11,400 tech and business leaders shaping the future through a unique trusted-based network
Are you an AWS customer? Support SiliconANGLE financially by buying your AWS services from our Marketplace portal page and links: https://siliconangle.com/aws-marketplace/
About SiliconANGLE Media
Founded by tech visionaries John Furrier and Dave Vellante, SiliconANGLE Media has built a dynamic ecosystem of industry-leading digital media brands that reach 15+ million elite tech professionals. Our new proprietary theCUBE AI Video Cloud is breaking ground in audience interaction, leveraging theCUBEai.com neural network to help technology companies make data-driven decisions and stay at the forefront of industry conversations.
