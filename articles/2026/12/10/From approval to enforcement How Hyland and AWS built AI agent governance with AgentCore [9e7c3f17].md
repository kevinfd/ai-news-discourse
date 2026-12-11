---
id: "9e7c3f17fae9b712"
title: "From approval to enforcement: How Hyland and AWS built AI agent governance with AgentCore"
url: "https://aws.amazon.com/blogs/machine-learning/from-approval-to-enforcement-how-hyland-and-aws-built-ai-agent-governance-with-agentcore"
link: "https://aws.amazon.com/blogs/machine-learning/from-approval-to-enforcement-how-hyland-and-aws-built-ai-agent-governance-with-agentcore"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-10T17:02:23Z"
published_date: "2026-12-10"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Gilbert V Lepadatu"]
language: "en"
summary: "Building an AI agent is getting more streamlined. Governing one is not. Who approved this agent? What is it allowed to reach? Who can pause it, and who can stop it for good? And when the agent changes, does the approval still hold? \n The answers matter because agents act. They summarize case records, sort incoming cases, and route documents, often with no person checking each step. Approval…"
tags: ["Advanced (300)", "Amazon Bedrock AgentCore", "Customer Solutions"]
orgs: ["Amazon"]
topics: ["agents & coding", "policy & regulation"]
content_source: "fulltext"
word_count: 2941
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# From approval to enforcement: How Hyland and AWS built AI agent governance with AgentCore

AWS Machine Learning Blog · Gilbert V Lepadatu · 2026-12-10

Artificial Intelligence
From approval to enforcement: How Hyland and AWS built AI agent governance with AgentCore
Building an AI agent is getting more streamlined. Governing one is not. Who approved this agent? What is it allowed to reach? Who can pause it, and who can stop it for good? And when the agent changes, does the approval still hold?
The answers matter because agents act. They summarize case records, sort incoming cases, and route documents, often with no person checking each step. Approval means little if nothing enforces it when the agent acts.
As Hyland, a content intelligence company, brings AI agents to its customers, it wanted those answers built in from the start. Hyland and Amazon Web Services (AWS) worked together to design, build, and test a prototype on Amazon Bedrock AgentCore, the service to build, connect, and optimize AI agents at scale with any framework and any model. In the prototype, AgentCore provided the enforcement points. AgentCore Gateway, a capability of Amazon Bedrock AgentCore, supplied the two checkpoints, a small interceptor function at each verified the agent’s approval, and Policy in Amazon Bedrock AgentCore (Policy in AgentCore) decided whether each call could run.
A person’s sign-in can’t answer those questions. It says who the person is, not which agent is acting on their behalf, or whether anyone approved what that agent is doing. So, the prototype gives each agent version a passport: a signed document that names the version, lists what it might do, and records who approved it.
An agent acts by calling tools, the services it uses to do its work, such as reading a record. Two checkpoints check the passport on every call: one before the agent starts, and one before it uses a tool. Both sit outside the agent’s own code, so the checks don’t depend on the agent’s behavior. After a version is stopped or its passport expires, both refuse its new calls.
In this post, we show what a passport is, how a call passes both checkpoints, and how a passport goes from a draft to active use. We show how stopping a version works, and why we made each design choice. Then we cover what the prototype showed, and how to apply the pattern to your own agents, including what to add before production.
The challenge: Governing agents before they act
Good governance for agents starts with a few plain needs, and the Hyland team heard them from its customers. The Hyland team set out its requirements in plain terms with Hyland Control Tower, part of the Content Innovation Cloud. Each agent needs a document of its own, not only an entry in a log. A review committee approves each agent from a printable description, and nothing is valid before that approval. Operators need the option to pause an agent, stopping it for now and resuming it later, for a variety of reasons. A pause is different from a revoke, which stops an agent for good.
The rules an agent runs under must match what was approved, and an administrator shouldn’t be able to change them quietly afterward. Every change must leave a record. Anyone, including an outside checker, needs to be able to confirm that a passport hasn’t been altered.
Standards for governing AI agents were still being written when Hyland began this work. So Hyland and AWS turned those needs into 11 checks of their own. The prototype counted as done only when all 11 passed. Figure 1 shows which checks tested for each need.
Here is each check:
- Someone else approves.
- What was approved is what goes live.
- Bad passports are refused.
- Pause, resume, and revoke work at both checkpoints.
- A change that stops halfway is caught.
- Every change is logged.
- Versions run side by side.
- No borrowing.
- Wrong setup or wrong signer is refused.
- It holds up under use.
- Refusals explain themselves.
        “We wanted agents held to the same standard as the people who build them. Each version gets approved by someone other than its builder, its permissions are written down, and an operator can stop it quickly. Running the prototype in our own account against checks we agreed up front showed us this can work.”
— Jamal Kaabi Mofrad, Lead Software Architect, Hyland
Solution overview
As Figure 2 shows, a call passes two checkpoints:
- An application sends a request with its sign-in token, which proves who is calling.
- Gateway A runs on AgentCore Gateway, a capability of Amazon Bedrock AgentCore. It checks the caller and the passport for the agent version before the agent starts.
- The agent runs in AgentCore runtime, a capability of Amazon Bedrock AgentCore that hosts agents. It accepts calls only through Gateway A.
- When the agent wants to use a tool, Gateway B checks the passport again.
- The tool runs only if Gateway B allows it.
The passport records what was approved. An interceptor confirms it is genuine and still usable, and Policy in AgentCore decides whether the call might run. The interceptor is a small piece of code that runs first. It finds the approved passport for this caller and version, verifies it, and refuses the call if the passport can’t be used. It then passes what it confirmed to Policy in AgentCore: the passport, the version, and its terms (what it might do, and for how long).
Policy in AgentCore checks the call against its policies, which are rules written in Cedar, a policy language, and decides whether this exact action might run. Each gateway has its own set of policies, called a policy engine.
A signed passport can’t change, because editing it would break its signature. But whether it might still be used can change after it’s issued. So that status lives in two signed lists beside the passports. A suspension list holds paused passports, which can be resumed, and a revocation list holds revoked ones, which can’t. The interceptor at every checkpoint reads both.
Around that path, each AWS service has one job:
From draft to active
Figure 3 shows the steps from draft to active, and who does each one.
A passport service, built for the prototype, manages the process. An author, the person building the agent version, writes a draft passport for it: which version, which tools, and what it might do. Submitting the draft creates a fixed review packet, a printable summary marked as unsigned and not yet a passport. The approver reviews that packet and must confirm the exact draft and packet they reviewed. If anything changed after the review, the approval is refused.
The approver must also be a different person from the author, whatever roles either of them holds. The approval names the exact draft it covers, how long the passport stays valid, and a reason. If the approver is the author, the service refuses the call. It returns the web’s standard refusal, HTTP 403 (forbidden), with the reason SEPARATION_OF_DUTIES: writing and approving must stay in different hands.
After approval, the passport service signs the passport in the same workflow, with a private key held in AWS Key Management Service (AWS KMS). Only the parts of the service that sign passports and status lists might use that key. The signed passport is stored in AWS Agent Registry as an approved record. Every passport and change log stays in Hyland’s own AWS account. The approver sets how long the passport stays valid, within a limit the organization chooses to match its review cycle.
The passport follows the Verifiable Credentials format, an open standard for signed digital credentials from the World Wide Web Consortium (W3C), the body that sets web standards. So anyone outside the service can confirm it hasn’t been altered, using the public key of the issuer, the service that signed it. Each passport also points to its place on both status lists. Figure 4 shows what a passport holds.
Here is the same sample passport in JSON, a common text format for structured data. It was written for this post. It shows the shape. It leaves out the signature, and the limits on what each tool might be asked, such as which records it might read.
In the JSON, termsVersion goes up each time the approved terms change, such as the dates. Each rule in Policy in AgentCore names the terms version it was written for. When the terms change, rules written for the old version stop applying.
Approved and signed doesn’t mean active. Approval and activation, which switches the version on, are separate steps, and each has its own check. The passport service does not write the rules in Policy in AgentCore itself. A separate component, the rules adapter, writes them into each gateway’s policy engine and makes one test call through each. The service then reads the rules back and checks the adapter’s report. Only when everything matches is the version marked active.
One request: Allowed, paused, refused
Figure 5 follows one request. An application asks a triage agent, one that sorts incoming cases, to summarize a record.
Gateway A checks who issued the sign-in token, and that the token was meant for this gateway. The interceptor looks up which agent version this caller might use, and confirms the request is for that version. It reads that version’s approved passport from AWS Agent Registry.
It checks the signature against the issuer’s public key, which is fixed in the checkpoint’s settings. It checks the dates, and reads both status lists. The passport is neither paused nor revoked, so Policy in AgentCore evaluates the call, and allows the action. The agent calls its tool through Gateway B, which repeats the checks. The application receives an allowed result:
An operator pauses the version. A pause makes two changes. The passport service marks the version on the suspension list and reads the published list back. The rules adapter then adds a forbid rule to Policy in AgentCore at both checkpoints: a Cedar rule that blocks the call even if another rule allows it. Either change refuses new calls on its own, so the pause takes effect as soon as the list is published. The service reads the rules back, and the pause is complete only when both are in place.
The service makes the changes in a set order. If a pause or resume stops halfway, the version stays blocked, not open. If a step is stuck for 15 minutes, someone gets an alert.
The prototype set no target time for a pause. Figure 6 shows the pause step by step, and what it does to work already running.
The same request is sent again. Gateway A reads the passport and both status lists. The status is suspended, so the interceptor refuses the call before Policy in AgentCore evaluates it. The agent does not start. Gateway A returns:
PASSPORT_CONTEXT_UNAVAILABLE is the one refusal code the prototype’s checkpoints use. It means the checkpoint couldn’t confirm a usable passport for this call. The reason says why: SUSPENDED (paused), REVOKED, EXPIRED, or STATUS_STALE (a status list is out of date).
Gateway B also refuses before Policy in AgentCore evaluates the call. It serves tools over the Model Context Protocol (MCP), an open standard that agents use to call tools. So its refusal comes back as an MCP error.
After the version is resumed, the same request is allowed again.
A pause does not cancel work already running. A tool call already in progress can finish, and the next one is refused. Another version of the same agent keeps working.
A revoke is different. It marks the version on the revocation list, and the refusal reason is REVOKED.
Why these safeguards
Figure 7 shows the status-list row as a timeline.
An active passport becomes a permit rule in Policy in AgentCore, a Cedar rule that allows a call. The rules in a gateway’s policy engine can read only four things: who is calling, which action, which gateway, and context.input, the input sent with the call. So the interceptor adds the passport facts to that input, and the rules read them from there. In each rule, principal is the signed-in caller, action is the tool being called, and resource is the gateway.
The following samples are written for this post and show the shape. The gateway names are placeholders. The prototype’s rules also require a hash, a fingerprint, of the approved passport, so they match only that exact document. The samples leave it out.
The forbid rule from a pause names only the passport, its version, and the gateway. It leaves out the terms version on purpose, so it blocks every request for that version, whatever its terms say. In Cedar, a forbid wins over a permit.
This follows AWS best-practice guidance on deciding which tools an agent might call: AgentCore Gateway is where the checks happen, and Policy in AgentCore decides them.
What the prototype showed
The prototype passed all 11 checks.
For the Hyland team, the prototype showed four things:
- A full passport lifecycle can be built from standard parts – The parts are W3C Verifiable Credentials, signed status lists, signing with keys managed in AWS KMS, and Cedar rules in Policy in AgentCore.
- Giving each agent version its own passport works well – A new version is approved like a new agent. Previous versions keep running until their own passport expires or is revoked.
- Checking at two points adds something a single check at the start can’t – Only the second checkpoint can stop a task that is already running.
- Permissions can reach single records – On top of checking that the passport is valid, the passport can limit which records a version might read.
The prototype informs how Hyland thinks about agent governance in Agent Builder. Hyland Agent Builder, part of the Content Innovation Cloud, lets organizations design and deploy AI agents that work with their content and processes.
The prototype isn’t running in production.
Applying the pattern to your agents
Agree what done means before you pick technology. The preceding 11 checks make a good first draft. Write yours down, then run them yourselves. It sounds like paperwork. The Hyland team expects that shared list to be the piece it reuses most, because the list doesn’t depend on any one implementation.
Then decide where checks belong in your own system:
- Check whether your sign-in token can name the agent version. If it can’t, the checkpoint needs a lookup, as it did here. See how AgentCore Gateway checks incoming callers and how its interceptors work.
- Check permissions where the agent touches tools and data, not only where it starts. A tool that an agent can reach directly is outside your rules. See how to put an AWS Lambda tool behind a gateway.
- Name who approves a version, and whether that must be someone other than the author. See Reviewing registry records in AWS Agent Registry.
- Decide how fresh status must be, and what happens when it can’t be read. Refusing is the safer default, but agents stop working while status can’t be read.
- Choose where the change log lives and how long it’s kept. See Locking objects with Object Lock.
Most teams will keep the same core: one signed passport per agent version, approval before use, and checks at the tools and the start. They will also keep pause separate from revoke, and a change log nobody can rewrite.
What changes is the sign-in system, the reviewers, the tools, how customers or departments are kept apart, who holds the signing keys, and where the change log is kept. For example, a document-routing agent might be approved to read and sort documents but not to delete the archive. Its approved description says so, and the rules enforce it.
Before production, add what a prototype can do without:
- Name a team to run it day to day: handling alerts, finishing stuck changes, and replacing keys.
- Protect the rules in Policy in AgentCore from deletion, for example with an AWS Identity and Access Management (IAM) policy that denies deleting them.
- Plan how to replace signing keys. Checkpoints and outside checkers must accept more than one key while the change is under way.
- Keep the change log for as long as your audits need it.
- Support more than one AWS account and AWS Region (a geographic area where AWS runs data centers), if your agents run in more than one.
- Check passports against the W3C standard, and test that other tools that check passports accept yours.
A first try needs one agent and one tool. The Policy getting-started tutorial sets up a gateway, one tool running on AWS Lambda, and Cedar rules. It leaves out sign-in and the passport check, so add those next. Allow a call. Pause the passport and wait until the pause is complete. Send the same request again, and keep the refusal. This post doesn’t include deployable code.
Conclusion
Agents that act for people need what people who act already have: A known identity, approved permissions, and a way to be stopped. A signed passport gives each agent version all three, and each checkpoint enforces them on every call it routes.
        “AI agents are only as trustworthy as the context they’re given and the controls around them. As a leader in content intelligence and automation, Hyland is building both the governed context and human oversight throughout.”
— Jamal Kaabi Mofrad, Lead Software Architect, Hyland
To try the pattern, start with the exercise described earlier. To learn more, see the Amazon Bedrock AgentCore Gateway documentation.
