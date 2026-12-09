---
id: "4d32c7957c00462e"
title: "Who Is Accountable When AI Writes Code For A Regulated Device?"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/09/who-is-accountable-when-ai-writes-code-for-a-regulated-device"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/09/who-is-accountable-when-ai-writes-code-for-a-regulated-device"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-09T11:45:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Dmitriy Stepanov, Forbes Councils Member"]
language: "en"
summary: "Most teams use AI to write code faster, leaving behind the mostly under-resourced verification process."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Meta"]
topics: ["policy & regulation", "models & research", "safety & ethics", "agents & coding"]
content_source: "fulltext"
word_count: 878
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6848362609df89b83dde24b5/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Who Is Accountable When AI Writes Code For A Regulated Device?

Forbes · Dmitriy Stepanov, Forbes Councils Member · 2026-12-09

Dmitriy Stepanov is Co-founder, CTO, CAIO, and Business Process Automation Expert at Glorium Technologies.
Medical device manufacturers recognize AI’s potential to improve development and reduce repetitive engineering work. The conversations today are more practical, exploring where AI assistance belongs in the life cycle, how to verify its output and who is responsible for a defect an assistant introduced.
The FDA’s Quality Management System Regulation—incorporating ISO 13485:2016 and IEC 62304—requires the manufacturer to prove that its software came out of a controlled process. The requirements must be traced to code. The code must be verified by review and test. And risks must be managed. The regulations consider the assistant as a tool inside the process. Therefore, the accountable party remains the person who accepted its output and the organization that released it.
Fifteen years ago, on a project for a medical device manufacturer, our engineering team assumed design controls required a waterfall process. Compliance pointed out that neither our SOPs nor ISO 13485 said so. The standards did not dictate the project methodology back then, and they do not dictate the project tools now. What has changed is the volume of code entering the process. Most teams use AI to write code faster, leaving behind the mostly under-resourced verification process. The way to keep accountability provable is to reverse that: Use AI to strengthen verification.
Five Layers Of Accountability, And None Of Them Is The Tool
Under design controls, five roles share responsibility for software: top management, the manufacturer of record, quality and regulatory affairs, engineering and project management, and the engineer and reviewer who write and approve each change. An assistant can draft code or a review, but it cannot sign. If any layer signs off without real verification, the gap is there for an inspector to find.
The FDA’s December 2024 warning letter to Xoran Technologies cited a CT scanner software update verified only by system-level testing, skipping the unit and integration testing the firm’s own procedures required, and asked whether code coverage had been commensurate with risk. The case predates AI coding, but it sets the standard: Verification depth must match the change.
The Answer: Point AI At Verification
The evidence for AI in verification is consistently positive. In a controlled experiment, researchers found that testers with LLM support raised branch coverage from 16% to 26% and found 6.5 defects each, against 3.7 for manual testers. A July 2026 study of 204,673 test files found agent-written tests covered nearly twice the variety of boundary cases as human-written ones. Meta’s TestGen-LLM filters every generated test for build, reliability and coverage gain before an engineer sees it, and engineers accepted 73% of what passed. In our own regulated healthcare engagements, AI-assisted testing adds 10% to 30% coverage over an established human suite, mostly in boundary conditions and error paths nobody had time for.
Validating The AI Tool Itself
The FDA’s Computer Software Assurance guidance states that software used in the quality system must be validated for its intended use. The same rule applies to AI tools, with three differences:
• The Unit Of Validation: Instead of validating the vendor, you must validate its configuration: model version, prompts and harness that runs it.
• What You Measure: Because the model is not deterministic, validation is not a single pass-or-fail run but a measured error rate on a benchmark built from the manufacturer’s own code and requirements, rerun on every configuration change.
• The Acceptable Error Rate: It depends on what catches the errors. Rates model risk by influence and decision consequence. A test generator whose output must compile, pass and raise coverage before a human sees it has low influence: The harness discards a hallucinated test, so a high raw error rate is tolerable. A model that summarizes a change for the reviewer of record has strong influence, and its error rate must be low and tracked.
What To Write Into The Procedure Now
AI doesn’t require a new quality system, but it adds load to every part of the existing one. Each update below goes to the role that already owns that part:
• Top Management: Fund verification in proportion to the volume of code AI now produces.
• Manufacturer Of Record: Audit periodically that the steps below are followed, including by contractors.
• Quality And Regulatory Affairs: Set an AI-use policy scaled to safety class, validate each AI tool configuration and record AI involvement in the change record.
• Engineering And Project Management: Make AI-generated tests and first-pass review standard steps and add a test-strength measure.
• Engineer And Reviewer: Be able to explain what each change does and why it is safe.
None of this adds a new obligation. It makes the existing ones hold up under more code, so that when an inspector asks how a change was verified, the answer is already in the record.
A Question For Your Team
Take the last 10 changes merged into your regulated codebase: Can the approver explain what changed for each one and show the evidence it was tested to the depth your procedure requires? If the answer is no, the problem isn’t the AI tool. It’s how much you invest in verification. And AI is the most practical way to raise that investment without increasing headcount.
