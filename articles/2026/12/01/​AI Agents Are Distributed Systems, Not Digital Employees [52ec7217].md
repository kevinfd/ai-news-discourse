---
id: "52ec7217e64c80de"
title: "​AI Agents Are Distributed Systems, Not Digital Employees"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/01/ai-agents-are-distributed-systems-not-digital-employees"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/01/ai-agents-are-distributed-systems-not-digital-employees"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-01T11:45:00Z"
published_date: "2026-12-01"
collected_at: "2026-12-01T13:06:57Z"
authors: ["Akhilesh Sharma, Forbes Councils Member"]
language: "en"
summary: "Agents are probabilistic decision systems with access to enterprise state, not miniature employees."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["US government"]
topics: ["agents & coding", "models & research", "policy & regulation"]
content_source: "fulltext"
word_count: 1020
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b073629b071f4518138d60b/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# ​AI Agents Are Distributed Systems, Not Digital Employees

Forbes · Akhilesh Sharma, Forbes Councils Member · 2026-12-01

Akhilesh Sharma, Founder & CEO, A3logics—20+ years in digital transformation, AI & EDI. Firsthand insight into AI-augmented workplaces.
Enterprise AI has acquired a seductive metaphor: the digital employee. Agents receive roles, managers and identities before entering workflows once handled by people. The metaphor makes unfamiliar technology legible. It also conceals what the technology is.
People interpret norms, question ambiguity, exercise judgment and accept responsibility. Agents may imitate those behaviors, but they cannot assume a duty to the enterprise.
If an agent rejects a claim, changes customer coverage or modifies production code, the organization—not the model—must answer to customers, regulators and boards. The challenge is not to make machines resemble colleagues. It is to engineer the boundaries around systems that can reason and act.
Agents are probabilistic decision systems with access to enterprise state, not miniature employees.
Natural-language instructions are not controls.
A prompt influences machine behavior. It does not enforce enterprise policy.
Telling an agent, “Do not transmit an enrollment file containing unresolved errors,” may shape its response. A production control would make transmission impossible until an independent validation service confirms that every required condition has been met.
Agents can select tools, sequence tasks and adapt plans. A model may appear compliant while creating an unacceptable outcome through ambiguous context, stale information or an unexpected tool interaction.
NIST’s 2026 Design Tenets for Agent Identity Management Systems draw an important distinction: Policy enforcement should be separated from model reasoning, and consequential access decisions should be deterministic.
Models may recommend. Systems must permit.
A prompt is not a policy engine.
Govern the state an agent can change.
Enterprises often begin with a persona: “You are an experienced benefits specialist.” That may improve interaction, but it says little about what the system can safely alter.
An execution specification should define:
• Preconditions: What must be true before execution begins?
• Permitted Changes: Which records, transactions or systems may be altered?
• Evidence: What must support a proposed action?
• Independent Checks: Which rules must another service validate?
• Resource Envelope: How much money, compute, time or activity may one task consume?
• Stop Conditions: Which conflicts, omissions or anomalies end execution?
• Verification: How will the system confirm the intended outcome?
• Recovery: What happens if only part of an action succeeds?
• Ownership: Which leaders own the consequences?
These conditions should become schemas, policy services, transaction rules, tests and telemetry. The purpose is not to describe an agent convincingly. It is to constrain the enterprise state the system can create.
Separate reasoning from execution.
Consider an agent supporting healthcare enrollment. It may interpret an EDI 834 file, map member information, identify a missing dependent relationship code and propose a correction.
But the corrected transaction should pass through deterministic validation that checks required segments, member and group identifiers, effective dates, coverage tiers, transaction counts and carrier-specific rules before transmission.
The agent can reason about an exception. It cannot reason its way around a failed validation or authorize itself to transmit the file anyway.
This separation lets the enterprise change the model, prompt or orchestration framework without moving the boundary of permissible action. The control plane remains authoritative while the intelligence layer evolves.
A multi-agent ‘team’ is still a distributed system.
The workforce metaphor becomes less useful when agents coordinate with other agents.
An intake agent may parse an enrollment file. An eligibility agent compares member records. A mapping agent translates the transaction, while an exception agent investigates discrepancies. It sounds like a department. Architecturally, it is a distributed system—and distributed systems fail in nonhuman ways.
Messages arrive twice. Updates are processed out of order. Agents act on different versions of a member record. A task times out after a carrier accepts the file. One agent retries a transaction another has completed.
No reporting line will solve those problems.
Multi-agent environments need correlation identifiers, explicit message schemas, idempotent operations, versioned state, transaction boundaries, timeouts, circuit breakers and reconciliation. They must distinguish between a failed task and one whose result is merely unknown.
When agents conflict, the answer is not a more elaborate organizational chart. It is better systems engineering.
Replace performance language with behavioral proof.
People improve through coaching. Software earns greater production scope through evidence.
Before entering consequential workflows, an agent should face normal cases, adversarial inputs, malformed files, missing information, conflicting rules, tool failures and changing conditions. New models and prompts should run in shadow mode or canary deployments before broader release.
NIST’s 2026 report on the challenges of monitoring deployed AI systems notes that model variability, real-world conditions and unforeseen outputs make post-deployment monitoring essential.
Enterprises should measure unintended state changes, false corrections, rejected transactions, policy blocks, recovery time, human overrides and behavioral drift, not merely completed tasks.
Preserve human ownership without putting humans everywhere.
Rejecting the workforce metaphor does not require a person to approve every action. That would turn autonomy into an expensive notification system.
Routine, reversible and validated actions can proceed automatically. Ambiguous, novel or irreversible actions may require human judgment. What cannot vary is ownership.
A business leader must remain accountable for outcomes. A technical owner must remain responsible for system behavior, controls and recovery. Risk, security and compliance teams must be able to inspect those controls.
The agent can execute work. It cannot own the outcome.
Governance needs the language of systems.
The “digital employee” story makes agentic AI easier to explain and sell. It makes the technology harder to govern precisely.
Agents do not join cultures, understand fiduciary duty or carry institutional accountability. They operate through models, data, tools, credentials, APIs and infrastructure. Their failures are software, data, control and organizational failures, not personnel matters.
Enterprises should treat agents as powerful, nondeterministic systems: capable of planning, but surrounded by deterministic controls; capable of taking action, but unable to authorize themselves; capable of producing value, but never capable of carrying responsibility.
The future of agentic AI will not be secured by writing better descriptions of what software should be.
It will be secured by engineering what software can do.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
