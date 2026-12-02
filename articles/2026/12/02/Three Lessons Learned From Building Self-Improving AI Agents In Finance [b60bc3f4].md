---
id: "b60bc3f40030707d"
title: "Three Lessons Learned From Building Self-Improving AI Agents In Finance"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/02/three-lessons-learned-from-building-self-improving-ai-agents-in-finance"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/02/three-lessons-learned-from-building-self-improving-ai-agents-in-finance"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-02T11:30:00Z"
published_date: "2026-12-02"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Mitul Tiwari, Forbes Councils Member"]
language: "en"
summary: "Reliable agent self-improvement depends on measurable traces, meaningful evaluation and a clear definition of what \"correct\" means."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Anthropic"]
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 1064
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/67cf191211d0ca17ea4c0ecd/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Three Lessons Learned From Building Self-Improving AI Agents In Finance

Forbes · Mitul Tiwari, Forbes Councils Member · 2026-12-02

Mitul Tiwari is co-founder and CTO of Numos AI, which builds AI agents for finance teams.
An engineer or coding agent edits a prompt or skill file, tests a few examples and ships the change if the output looks better. That’s still how many AI agent prompts and skills are developed, with no baseline, score or record of what changed.
In finance, that carries real consequences. A faulty journal entry doesn’t fail a build; it posts to the general ledger and may not surface until an audit months later. When an agent’s behavior changes, teams need to know what improved, what regressed and what evidence supports the change. “It looks better” isn’t an answer a controller can give an auditor.
Agent behavior can now be optimized rather than manually rewritten. Anthropic’s research on recursive self-improvement explores how AI can take on increasingly complex engineering and research tasks, including evaluating and improving its own work. But in a finance stack, the central challenge remains defining what a correct outcome looks like. Much of the work beneath that, we’ve been automating.
Why Ad Hoc Agent Logic Falls Short
The traditional approach to writing agent instructions has four structural problems:
1. Behavior lacks provenance.
Forty prompts across six domains may contain instructions added by different people over time. Without a record of why each instruction exists, teams have little basis for deciding what can safely be removed or changed.
2. Improvement is unmeasured.
Revisions are judged against someone’s recollection of how the previous version performed rather than against a consistent baseline or evaluation criteria.
3. Behavior is difficult to isolate and optimize.
When instructions and decision logic are scattered across services, prompt fragments and conditionals, there is no single, accessible object an optimizer can evaluate and improve. You cannot systematically train what you cannot clearly identify.
4. Evaluation data goes unused.
Each agent run produces information about what the agent did, which tools it used and where it went wrong. But simply logging that activity doesn’t make it useful for improvement. Without structured evaluation and actionable feedback, teams lose the opportunity to learn from those failures.
The bottom line: No change made this way is systematic or defensible to the controller who signs the close.
Three Lessons Learned From Optimizing Agent Behavior
Two developments have made agent behavior easier to optimize. First, text optimizers have improved. GEPA showed that text-based optimization can outperform reinforcement learning baselines with far fewer rollouts, without changing model weights.
Second, agent logic has become more self-contained. Instead of being scattered across code, behavior can now be defined in skill documents that capture entire workflows. SkillOpt treats these documents as trainable components while keeping the underlying model frozen.
Here are three lessons I learned from running this in production:
1. The audit trail is the training data.
Every agent run should produce a trace, or trajectory: a structured record of its inputs, intermediate steps, tool calls and actions. This serves both optimization and oversight. An optimizer can use the trace to diagnose failures and identify potential improvements, while a controller can review it to understand why an accrual landed at $40,000 without involving engineering.
The quality of the scorer matters just as much. A binary pass-or-fail metric shows whether an outcome met a requirement but offers little insight into why it failed. For example, our invoice scorer returns the predicted service dates alongside the expected dates and explains any discrepancy. That diagnostic feedback gives the optimizer more useful information for improving its next attempt.
Without consistent traces and meaningful evaluation feedback, teams cannot reliably compare revisions or understand regressions. The audit trail isn’t separate from the improvement process; it’s what makes that process measurable and reviewable.
2. Train prompts and skills instead of writing them.
To test whether an optimizer could identify mistakes independently, we deliberately introduced one into an invoice task. The starting instruction contained a common human error: treating the invoice issue date as the service period. Using only the scorer’s feedback, the optimizer corrected the target dates and derived an additional rule for billing-schedule tables. That rule was more valuable than the score improvement itself: The optimizer uncovered knowledge present in the examples but missing from the instructions.
Start each task with a deliberately weak prompt to give the optimizer room to improve. Then evaluate every run at the individual-example level, not just by its average score. An overall improvement can conceal regressions in specific cases. Keep tasks and evaluation metrics separate, too, so improvements in one area don’t obscure declining performance in another.
3. A loop that can improve itself can also degrade itself.
Our first skill-optimization run targeted an agent’s accounts-payable reply guidelines, evaluated against 64 held-out examples. The first edit addressed six failing cases and improved the score by 36%. The next two edits expanded the document by 50% but lowered performance. The evaluation gate rejected the revision and stopped the run. In other words, a seemingly reasonable change made the agent worse, but the evaluation caught it before it shipped.
This illustrates why safeguards must remain outside the optimizer’s control. The model can decide how to perform a task, but a deterministic layer must define what actions it can take. An agent that drafts a journal entry should not be responsible for approving it, and every action must pass independent verification before reaching a system of record.
Moving Humans Up A Level
Optimize a prompt, and you improve an instruction. Optimize a skill, and you improve a workflow. Optimize the harness and the system can begin improving its own processes. Each level depends on the same foundation: agent traces, reliable evaluation sets and scorers that explain their results.
Anthropic’s research highlights the importance of human judgment in directing increasingly autonomous research. In finance, that judgment takes a more concrete form: grader authorship, or defining what correct means when the evidence is scattered across an ERP, a bank statement and a message from the close lead. Humans establish the criteria; the optimizer helps agents meet them. Anyone can access the same frontier models. What they cannot replicate is your organization’s ability to verify the results.
If your agents could rewrite themselves tonight using nothing but today’s traces, the limiting factor wouldn’t be the optimizer, model or compute. It would be the quality of your definition of “correct”—and whether it’s precise enough for an optimizer to improve against.
