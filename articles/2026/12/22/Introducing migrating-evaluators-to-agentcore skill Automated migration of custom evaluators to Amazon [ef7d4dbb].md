---
id: "ef7d4dbb02720c08"
title: "Introducing migrating-evaluators-to-agentcore skill: Automated migration of custom evaluators to Amazon Bedrock AgentCore"
url: "https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore"
link: "https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-22T16:48:34Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["Darren Wang"]
language: "en"
summary: "Amazon Bedrock AgentCore Evaluations , a capability of Amazon Bedrock AgentCore, supports four kinds of evaluators: built-in evaluators, managed third-party evaluators from open-source libraries such as DeepEval, custom LLM-as-a-Judge, and custom code-based evaluators. When built-in or managed third-party evaluators cover the agent behavior you care about, use them directly. But what makes an…"
tags: ["Amazon Bedrock AgentCore", "Announcements", "Intermediate (200)"]
orgs: ["Amazon", "Anthropic"]
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 2642
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Introducing migrating-evaluators-to-agentcore skill: Automated migration of custom evaluators to Amazon Bedrock AgentCore

AWS Machine Learning Blog · Darren Wang · 2026-12-22

Artificial Intelligence
Introducing migrating-evaluators-to-agentcore skill: Automated migration of custom evaluators to Amazon Bedrock AgentCore
Amazon Bedrock AgentCore Evaluations, a capability of Amazon Bedrock AgentCore, supports four kinds of evaluators: built-in evaluators, managed third-party evaluators from open-source libraries such as DeepEval, custom LLM-as-a-Judge, and custom code-based evaluators. When built-in or managed third-party evaluators cover the agent behavior you care about, use them directly. But what makes an agent good or bad varies widely from one use case to the next. Agentic applications often embed domain knowledge and best practices that generic metrics can’t capture, so many teams build highly customized evaluators of their own. AgentCore Evaluations hosts these as custom LLM-as-a-Judge or custom code-based evaluators, and the AgentCore Python SDK and CLI provide the building blocks to create them. What remains is the last mile from your existing evaluation script to those building blocks, which comes down to a few details for each evaluator:
- Choosing the evaluator type – Decide whether each evaluator fits custom LLM-as-a-Judge or a code-based evaluator. A multi-step judge forced into a single prompt scores differently.
- Matching the input format – AgentCore evaluators read OpenTelemetry (OTel) session spans, such as those emitted by AWS Distro for OpenTelemetry (ADOT) instrumentation. The context, reference answer, and tool calls each have a defined place, and a field in the wrong place changes the score without an error.
- Packaging code-based evaluators – An AWS Lambda evaluator needs the library and its dependencies at the right versions, and the expected handler signature.
- Corner-cutting under pressure – In our experiments, when deployment fails repeatedly, coding agents approximate complex evaluators with simpler built-ins or single-prompt judges to save time and tokens, silently dropping logic you need.
Across the long tail of evaluators a mature team accumulates, that last mile adds up.
The migrating-evaluators-to-agentcore skill, available in Agent Toolkit for AWS, covers that last mile. It works together with AgentCore Evaluations: AgentCore hosts and runs your evaluators, and the skill brings the ones you already have onto it with the AgentCore Python SDK and CLI, then verifies each migration against your original scores. The skill works across agent frameworks, and it can add OpenTelemetry instrumentation to an agent that has none. To evaluate live traffic with AgentCore Evaluations, your agent emits OpenTelemetry or OpenInference traces.
In this post, you learn how to set up the migration skill and prepare your existing evaluation scripts, migrate evaluators to three AgentCore deployment paths (built-in evaluators, custom LLM-as-a-Judge, and custom code-based evaluators), validate migrated evaluators against baseline scores, and apply best practices for reliable evaluator migration.
Prerequisites
Before you begin, you need the following:
- Python 3.12 or later, Node.js 20 or later, uv, and the AgentCore CLI installed in your environment.
- An existing evaluation script with one or more custom evaluators (written from scratch or built on an evaluation library).
- AWS credentials with permissions to create AgentCore evaluators, AWS Lambda functions, AWS Identity and Access Management (IAM) roles, AWS CloudFormation stacks, and Amazon Simple Storage Service (Amazon S3) objects, and to invoke Amazon Bedrock model inference.
- The migrating-evaluators-to-agentcore skill from Agent Toolkit for AWS, installed in your coding agent.
- Basic familiarity with AI agent evaluation concepts (test cases, ground truth, scoring functions).
- A coding agent environment like Kiro or Claude Code.
The skill checks these at the start of each migration and suggests fixes for anything missing.
What makes the skill different
The migrating-evaluators-to-agentcore skill works alongside AgentCore Evaluations, not in place of any part of it. It orchestrates Bedrock AgentCore Python SDK, AgentCore CLI, and Strands tooling to carry each evaluator across, and it checks its own work: every migration ends with a per-metric comparison against your original scores.
- Agent-driven orchestration – The skill guides coding agents through the complete migration workflow: mapping evaluators to deployment paths, generating Lambda handlers and adapters, packaging with AWS Cloud Development Kit (AWS CDK), and validating against baseline scores.
- Automatic span conversion – The generated client script includes a span converter: code that converts each test case into OpenTelemetry (OTel) session spans in the shape AgentCore evaluators accept, so you never hand-build span JSON. After your evaluators are deployed, online evaluation reads your agent’s OTel traces directly from Amazon CloudWatch. The conversion is only needed when you score your own test cases, which you can rerun whenever you like.
- Built for custom evaluators – The skill migrates evaluators you wrote from scratch, as well as evaluators built on DeepEval, Phoenix, RAGAS,and Strands Evals, handling the library-specific quirks of each. The skill keeps each evaluator’s own logic, so the migrated evaluator scores like your original and not like a similarly named catalog evaluator. Strands Evals named evaluators map to the matching AgentCore built-in evaluators. Phoenix classifiers and Strands OutputEvaluator rubrics become custom LLM-as-a-Judge evaluators that use your prompt. DeepEval and RAGAS metrics run the library’s own code in a custom code-based evaluator on Lambda, with your configuration and judge model. If the managed version of a metric is what you want, use it directly instead. The migrated evaluators work across agent frameworks. For online evaluation, your agent needs to emit OpenTelemetry or OpenInference traces.
We validated the skill on an internal benchmark, consisting of 47 migration tasks and 89 distinct custom metrics. To test how well the skill generalizes, the metrics span evaluators built on four evaluation libraries (Strands Evals, Phoenix, DeepEval, RAGAS) as well as evaluators written without any library, and run against diverse agent implementations (Strands, LangGraph, LlamaIndex, CrewAI, AutoGen, Anthropic SDK, and so on). The target metric was Session Success Rate (SSR): per-evaluator success within one agent session (1 hour or less) with no significant score difference before- and after-migration.
The internal experiments demonstrated that coding agents using the migrating-evaluators-to-agentcore skill outperform no-skill baselines by +45–53 percent absolute SSR, plus 3× cheaper cost per successful migration. The skill effect (about 50 percent improvement) dominates agent differences and instruction detail variations.
How the migration skill works
The skill executes a four-stage pipeline. Map classifies evaluators to deployment paths (built-in, LLM-as-a-Judge, or Lambda) and aligns metric keys. Generate produces Lambda handlers for complex evaluators and a self-sufficient client script. Deploy packages evaluators using Amazon Bedrock AgentCore Python SDK and CLI and verifies dependencies. Validate runs migrated evaluators against baseline with no significant score difference.
Your workflow follows three steps: prepare your local evaluation script, invoke the skill through a coding agent, then validate the migrated evaluation workflow.
Getting started
The following sections walk you through each step of the migration workflow, from preparing your local evaluation script to validating the migrated evaluators.
Step 1: Prepare your evaluation script
The skill expects a runnable local evaluation, that can be a single Python script, or several scripts in a folder, as long as the coding agent can find the evaluators and the inputs they run on. The example below applies three DeepEval evaluators, none of which is in the managed DeepEval catalog of AgentCore Evaluations, to a set of single-turn test cases:
In this example, RefundPolicyCompliance is a GEval metric: you write the criteria, and DeepEval uses an LLM to turn them into evaluation steps and score each reply against them. PatternMatchMetric and ToolCorrectnessMetric are deterministic checks. None of the three is in the managed DeepEval catalog, and the refund rubric in particular is specific to your policy. If a metric you use is also in the managed catalog, such as Bias or TaskCompletion, you can use ThirdParty.DeepEval.Bias directly. Migrate it with the skill when you need your own judge model, configuration, or library version.
Step 2: Invoke the skill through a coding agent
With your baseline script ready, copy the entire folder of the migrating-evaluators-to-agentcore skill into your coding agent’s skills directory (for example .kiro/skills/ for Kiro or .claude/skills/ for Claude Code), and make sure your AWS credentials are available in the environment where the agent runs. Both agents load a skill automatically when your request matches its description. You can also invoke it directly by typing its name as a slash command, followed by your request:
The skill guides the coding agent through the migration workflow:
- Map: Classifies all three metrics as custom code-based evaluators. Each one runs DeepEval’s own metric code inside AWS Lambda through the DeepEval adapter in the Bedrock AgentCore Python SDK, so the migrated scores come from the same logic as your baseline. The rubric in RefundPolicyCompliance is carried over as you wrote it.
- Generate: Creates one Lambda handler per metric and the client script baseline_evaluation_agentcore.py, which converts each test case into OpenTelemetry session spans and calls the deployed evaluators.
- Deploy: Generates and runs a deployment script that verifies dependencies, deploys the Lambda evaluators with the AgentCore CLI, and smoke-tests each one.
- Validate: Runs baseline_evaluation_agentcore.py and compares each metric’s mean score against the baseline.
Step 3: Validate migrated evaluators
After migration completes, the migrated script reports the divergence of each metric’s mean score from the baseline, and exits with an error if any metric exceeds 0.1:
The skill also writes scores_before.json and scores_after.json with per-case and mean scores, a summary.json with the source evaluators, the AgentCore evaluators they became, and the per-metric divergence, and evaluation_requests.jsonl, a record of every evaluation request sent, so you can re-score a case without re-running the migration.
The core of baseline_evaluation_agentcore.py looks like the following simplified excerpt:
Choose clear-cut test cases for validation
To confirm a migration worked, the skill runs the same test cases through your original evaluator and the migrated one, and checks that each metric’s mean score agrees within 0.1. These cases test the migration, not your evaluator: the question is whether the migrated evaluator still gives the same answer, not whether it judges hard cases well. The test cases come from your own evaluation script, and the skill never adds, rewrites, or drops one to make divergence look smaller. Two properties of your cases decide whether the check is reliable, so they are yours to get right.
- Prefer clear-cut cases – A case near your evaluator’s pass/fail boundary can score differently on two runs of the same evaluator, because large language model (LLM) judges are nondeterministic there. That difference shows up as divergence even when the migration is correct. In our experiments, a Phoenix hallucination evaluator scored the agent’s answer to “Recommend a romantic hotel in Paris” as hallucinated on one run and factual on the next. The agent described hotels as “romantic”, which the reference data didn’t support, and whether that counts as hallucination is debatable. A clear-cut case such as “What hotels in New York have breakfast included?” scored the same on every run. Save borderline cases for testing the evaluator itself, not the migration.
- Use enough cases per evaluator – For a binary or near-binary metric, one flipped score moves the mean by 1/n: 0.5 with 2 cases, 0.25 with 4, 0.2 with 5, and 0.1 with 10. Because the check allows a divergence of 0.1, a single flip fails it on its own with fewer than about 10 cases. Use at least 5 cases per evaluator, and about 10 or more for binary metrics where you can. Metrics with a multi-point scale move in smaller steps and tolerate fewer cases. If your set is too small to measure reliably, the skill reports that as a finding. It doesn’t add cases for you.
Beyond these two, you generally should not need to hand-tune deployment parameters, write custom handlers, or reformat traces. Those are exactly the responsibilities the skill takes on, and reaching for them manually is usually a sign the original agents, traces, or evaluators are themselves buggy.
If divergence does exceed 0.1, the skill diagnoses the cause (a structural handler bug, a deployment-path mismatch, or genuine LLM nondeterminism on a borderline case) and reports it. Borderline-input divergence is surfaced as a suggestion for you to review, while true handler bugs are fixed automatically.
Integration with continuous evaluation workflows
The span converter the skill generates becomes a permanent part of your evaluation workflow. It lives in the self-sufficient client script (baseline_evaluation_agentcore.py in this example), which depends only on the bedrock_agentcore package and your agent framework. You can rerun it before each release, for example from a continuous integration (CI) pipeline, to score your test cases with the deployed evaluators through the same span converter every time. For a live agent, the script captures the agent’s spans once into traces.json, so you can rescore without rerunning the agent.
Migrated evaluators are regular AgentCore evaluators, so you can use their IDs anywhere AgentCore Evaluations accepts an evaluator ID: on-demand evaluation, batch evaluation, and online evaluation of live traffic. For online evaluation, your agent sends its OpenTelemetry traces to Amazon CloudWatch and the service reads the spans from there, so you don’t need the span converter there. The following example adds a migrated evaluator to an online evaluation configuration alongside a built-in evaluator:
The service samples 10% of your agent’s sessions and scores each one with both evaluators. Live traffic has no reference answers, so evaluators that need ground truth, such as tool_correctness in this example (it compares against expected tools), belong in batch evaluation over your test set, which you can run before each release with the same evaluator IDs.
Best practices for evaluator migration
The following practices help you get the most out of the migration skill across development and production workflows:
- Start with evaluators that need no Lambda – Migrate Strands Evals and Phoenix evaluators first. They map to built-in evaluators and LLM-as-a-Judge, so you validate the end-to-end workflow without Lambda packaging. Then move on to DeepEval and RAGAS metrics and fully custom code, which deploy as Lambda evaluators.
- Use at least 5 clear-cut test cases per evaluator – The skill validates migrations by comparing deployed evaluator scores against baseline local scores. Use enough test cases (at least 5, and about 10 or more for binary metrics) to make the per-metric mean stable against LLM nondeterminism, so comparisons are meaningful.
- Review generated artifacts before deploying to production – Inspect Lambda handlers, LLM-as-a-Judge prompts, and the generated client script to understand what the skill generated. This builds confidence and catches edge cases specific to your evaluation domain.
- Monitor score divergence in production – Track whether migrated evaluators maintain score consistency with baseline over time. Divergence drift signals either LLM version changes or bugs in the migration that were masked by insufficient test coverage.
- Iterate on migration failures using the skill feedback – When migration fails, the skill reports the specific failure mode (deploy failure, validation failure, approximation of the original evaluator) and suggested fixes. Apply these fixes to your baseline script or deployment configuration, then retry.
- Complement automated migration with targeted validation – While the skill handles the engineering lift, you remain responsible for verifying that migrated evaluators produce semantically correct scores. Spot-check evaluator outputs on edge cases from your domain.
Conclusion
AgentCore Evaluations gives you a managed home for built-in, third-party, and custom evaluators. The migrating-evaluators-to-agentcore skill is the last mile that brings the custom evaluators you already have into it, typically in one coding agent session per migration, with a check that each one still scores like the original. Together they let you run your full evaluation suite on a managed service while you stay focused on improving your agents.
Next steps
Start migrating your evaluators today. Install the skill:
To continue exploring the migration skill and AgentCore Evaluations, take these next steps:
- Read the skill documentation to explore all configuration options and troubleshooting guidance.
- Explore Amazon Bedrock AgentCore for the managed evaluation service that hosts your migrated evaluators.
- Learn about Bedrock AgentCore Python SDK and AgentCore CLI for deeper customization.
- Open an issue on the Agent Toolkit for AWS GitHub repository to ask questions or share feedback.
