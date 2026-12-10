---
id: "e68ec72b91882bda"
title: "Sovereign AI Is Won Or Lost At Contract Signing: Four Key Terms To Settle"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/10/sovereign-ai-is-won-or-lost-at-contract-signing-four-key-terms-to-settle"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/10/sovereign-ai-is-won-or-lost-at-contract-signing-four-key-terms-to-settle"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-10T11:15:00Z"
published_date: "2026-12-10"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Nikunj Bajaj, Forbes Councils Member"]
language: "en"
summary: "AI procurement now decides what used to be left to engineering: where requests travel, which systems touch sensitive data and what happens when something breaks."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: []
topics: ["policy & regulation", "models & research", "agents & coding", "chips & infrastructure"]
content_source: "fulltext"
word_count: 1005
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6ab6a10227197d4fd406df6a/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Sovereign AI Is Won Or Lost At Contract Signing: Four Key Terms To Settle

Forbes · Nikunj Bajaj, Forbes Councils Member · 2026-12-10

Nikunj Bajaj is co-founder and CEO of TrueFoundry.
Earlier this year, a global wireless carrier set one firm rule for its new AI platform: no multi-tenant SaaS. Its security team also didn’t want the burden of running every component on-premises. The answer was an architecture where data stayed inside the carrier’s own cloud environment, with tenant-specific encryption keys, while management ran separately. The carrier wasn’t only asking where its data would live. It was asking who controls it.
Enterprise AI buyers are used to negotiating where their data will live. Increasingly, they must also determine who controls where that data can go, how infrastructure failures are handled and which protections they can enforce independently.
Consider Europe’s General Data Protection Regulation (GDPR), which gives individuals the conditional right to have personal data erased. Yet a 2026 report from European regulators found persistent difficulties deleting such information from backup systems.
It’s an instructive example of the gap between legal rights and technical reality.
Data residency is now a standard checkbox requirement, but true sovereignty is more complex. A company hosting AI workloads in Europe may still rely on providers in another country, international subcontractors or model routing and agent tool calls that send requests across borders.
Data residency establishes where information is stored or processed. For enterprise buyers, sovereignty means knowing who can access or move it and who can enforce restrictions.
These questions should be settled during contract negotiations, well before the first model or agent goes into production. But a contract term is only as strong as the system that enforces it. The contract defines the rules; the infrastructure has to enforce them at runtime. Here are four areas technology leaders should address before signing.
1. Establish Who Has Legal Authority Over Your Data
Under the U.S. CLOUD Act, covered service providers subject to U.S. jurisdiction can be compelled through legal process to disclose information within their possession, custody or control, even when it’s physically stored overseas.
Data may reside in one jurisdiction but remain subject to another’s legal authority. As AI infrastructure spans providers, subsidiaries and subcontractors, understanding who can be compelled to grant access becomes considerably more complicated. Each additional layer is a place where identity, policy and audit can break down.
Before signing, work with legal counsel to clarify which entities operate the service, which subprocessors can access your data and how the provider handles government requests. Cover notification where legally permitted, governing law, dispute resolution and remedies. These terms won’t remove legal conflicts, but they define your options when one arises.
2. Define What Happens When The System Fails
AI workflows, especially agentic ones, pass through gateways, call multiple models, use external tools and leave logs across several systems. For example, if a model hosted in Germany goes down, a provider might fail over to a backup in the United States, preserving uptime but also violating residency requirements and introducing unintended regulatory risk.
Vendors have good reasons to route flexibly. Sending simple requests to caches and smaller models can sharply cut inference costs, which benefits customers too. Conflict arises when those optimizations override geographic or security restrictions. Buyers should negotiate limits on model routing, regional failover and third-party tool access, and specify how prompts and outputs may be retained or used for model training. They should also confirm which technical controls enforce these restrictions.
Engineers frame this as failing open or failing closed. If no compliant model is available, does traffic go to a noncompliant one or stop? Agree before deployment whether requests are queued, rejected or sent to a person. Staying online at the cost of a regulatory breach isn’t resilience. It’s exposure.
3. Require Visibility You Can Verify
Contract commitments are easier to enforce when you can check compliance yourself. That means seeing which models handle each request, where processing happens, which tools agents call and who has administrative access.
In my experience, governance works best as a continuous feedback loop rather than a periodic sign-off. Teams should be able to observe what’s running, update rules without redeploying and later show exactly which rules applied to a given request.
Ask what logs and audit evidence you’ll receive, which policies you can set yourself and what the vendor can change without your approval. Then ask whether developers can route around the controls, and how much AI traffic bypasses them today. Protections that teams can opt out of aren’t really protections. Audit trails should record which agent acted and for whom, not just which API key was used. Where possible, encode restrictions on models, regions and tools as machine-readable rules, often called policy as code.
4. Preserve The Ability To Leave
Sovereignty also means retaining the ability to change course. With AI evolving rapidly, providers’ pricing, capabilities and infrastructure may shift over a contract’s lifetime. What happens if enterprises need to switch providers or reverse a decision?
AI pricing, capabilities and infrastructure will change over the life of a contract. Reversibility—the ability to undo an architectural decision—takes more than an export button. Enterprises that can’t move workloads lose leverage when a vendor changes terms.
Buyers should negotiate data export rights, verified deletion, transition assistance and clarity on proprietary dependencies. Check whether applications can switch models or infrastructure without major rework, and whether controls work with the identity provider and cloud you already use. Then test these capabilities long before you need them.
The same applies to identity: Controls should work with the identity provider and cloud an enterprise already runs, rather than introducing a new dependency that becomes its own form of lock-in.
Sovereignty Must Survive Contact With Reality
AI procurement now decides what used to be left to engineering: where requests travel, which systems touch sensitive data and what happens when something breaks. Once agents run across models, tools and borders, those choices harden into infrastructure that is hard to undo.
So settle them before you sign. A sovereignty clause your systems can’t enforce is only a suggestion. The contract determines who holds sovereignty. The infrastructure determines whether it holds.
