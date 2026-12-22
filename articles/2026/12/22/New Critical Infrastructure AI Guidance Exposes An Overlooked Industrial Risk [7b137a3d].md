---
id: "7b137a3d829914a8"
title: "New Critical Infrastructure AI Guidance Exposes An Overlooked Industrial Risk"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/22/new-critical-infrastructure-ai-guidance-exposes-an-overlooked-industrial-risk"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/22/new-critical-infrastructure-ai-guidance-exposes-an-overlooked-industrial-risk"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-22T12:00:00Z"
published_date: "2026-12-22"
collected_at: "2026-12-22T13:03:44Z"
authors: ["Gregory Shahnovsky, Forbes Councils Member"]
language: "en"
summary: "An AI model can be functioning correctly while the overall industrial AI application is producing the wrong result."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["US government"]
topics: ["models & research", "chips & infrastructure", "policy & regulation", "safety & ethics"]
content_source: "fulltext"
word_count: 1020
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b29634d15bcaeaa6203da85/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# New Critical Infrastructure AI Guidance Exposes An Overlooked Industrial Risk

Forbes · Gregory Shahnovsky, Forbes Councils Member · 2026-12-22

Gregory Shahnovsky is CEO of Modcon Systems, specializing in process analytics and AI-driven optimization for complex industrial operations.
As regulators and standards bodies examine the risks of AI in critical infrastructure, process industries face a fundamental challenge: How can AI make trustworthy decisions when its understanding of physical reality may be incomplete?
Artificial intelligence is moving into environments where incorrect decisions can have physical consequences. Refineries, chemical plants, hydrogen facilities, power systems and other critical infrastructure operators are beginning to use AI not only to analyze historical data, but also to recommend set point changes and optimize complex industrial processes.
This transition has attracted increasing attention from the U.S. National Institute of Standards and Technology (NIST). Their recent discussion draft, dated November 2026, introduced proposed practices for managing automated and AI-enabled systems in critical infrastructure and other high-consequence applications.
These developments are significant. They suggest that the conversation is shifting from what industrial AI can achieve toward how its behavior should be validated, controlled and investigated when something goes wrong.
The new profile remains voluntary guidance under development and not binding regulation yet. However, it raises important questions that industrial operators and AI developers would be unwise to ignore.
One of the most important is also one of the least discussed: Can an AI system be trusted if the measurements describing the physical process are not trustworthy?
Looking Beyond Algorithm Performance
NIST’s emerging guidance takes a broader view of AI risk than conventional model accuracy. The November discussion draft examines system validity, robustness, resilience, independent operational safeguards, human oversight, data provenance and incident investigation.
A particularly important concern is that an AI system validated for one operating environment may behave incorrectly when conditions change.
The NIST draft also recognizes that individual parameters may remain within acceptable limits while their combination represents an unexpected condition. This is precisely why conventional alarm monitoring and statistical model validation may not provide sufficient assurance for industrial AI.
The central issue is no longer simply whether an algorithm produces accurate predictions under test conditions. It is whether the complete system remains reliable when equipment, measurements, feedstocks and operating conditions change.
The Measurement Problem Behind Industrial AI
Most industrial AI applications rely on data collected from distributed control systems, historians and field instrumentation. These systems provide extensive measurements of temperature, pressure, flow, equipment status and energy consumption. However, they do not necessarily describe the chemical composition or physical properties of the material being processed.
Consider a crude distillation unit. Two different crude blends may enter at identical flow rates, temperatures and pressures while having different density, viscosity and boiling characteristics. Their distillation characteristics, energy requirements and economically optimal operating conditions may therefore differ significantly.
An AI model using conventional instrumentation alone may not fully recognize the difference.
In natural gas processing or hydrogen production, operational measurements cannot replace direct information about gas chemical composition, calorific value or oxygen contamination.
These are examples of why online process analyzers are important to trustworthy industrial AI. They provide information about the actual material being processed, rather than relying entirely on indirect operating measurements.
Yet process analyzers introduce their own requirements for measurement integrity. An AI model may receive a perfectly plausible measurement that is nevertheless incorrect. The algorithm can then produce a recommendation that is mathematically consistent with its inputs but physically inappropriate for the plant.
This is not necessarily an algorithm failure. It is a failure of the complete measurement and decision-making system.
The recommendation may be internally consistent with the model. However, the resulting operating changes could increase energy use, disturb product quality or move the process closer to equipment constraints.
This scenario illustrates an important distinction: An AI model can be functioning correctly while the overall industrial AI application is producing the wrong result.
NIST’s emphasis on end-to-end validation is particularly relevant. Trustworthiness requires evaluating the entire chain, from physical measurement through model inference to operational consequences.
Why Independent Safeguards Are Essential
The NIST discussion draft emphasizes independent operational boundaries. An AI system should not be the sole authority deciding whether its recommendations are safe.
In industrial applications, optimization must remain subject to established equipment and process constraints. Digital twins and physics-informed models can help evaluate recommendations against thermodynamics and expected process behavior, but they cannot automatically replace independently engineered protection systems.
This is particularly important for deep reinforcement learning. Such methods may identify better operating strategies, but unrestricted experimentation is unacceptable in live industrial plants.
A practical architecture places AI intelligence above existing DCS, APC and RTO systems, with independent safeguards and appropriate operator oversight.
Why AI Must Know When It Cannot Be Trusted
NIST also highlights the importance of recognizing conditions outside a model’s validated operating range.
Unexpected feedstock composition, degraded sensors, equipment deterioration or unfamiliar operating modes may invalidate previously reliable predictions. Under these conditions, an AI system should reduce its authority, request operator review or revert to a validated operating strategy.
Continuous learning does not eliminate this requirement. Model updates must be assessed against established safety and performance criteria before deployment.
The Challenge Of AI Incident Investigation
NIST’s November 2026 incident-management work raises another important question: Can investigators reconstruct why an AI recommendation was made?
Traditional investigations examine instrument readings, control actions and operator decisions. AI adds model versions, training assumptions, data quality and automated decision paths.
Industrial systems need records that connect AI recommendations with the measurements, operating constraints and approvals behind them. Without this traceability, distinguishing sensor errors from model failures or incorrect operating decisions may become difficult.
The Real Test Of Industrial AI
NIST’s recent activities point toward a more demanding approach to industrial AI assurance: one that considers the physical process, measurements, models, operational safeguards and human decisions as a complete system.
The real test of industrial AI is not simply whether it predicts accurately. It is whether its measurements can be verified, its behavior explained, its operating limits independently enforced and its decisions held accountable.
That is what will turn industrial AI from promising technology into dependable critical infrastructure intelligence.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
