---
id: "387e9364dd0db1c0"
title: "Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore"
url: "https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore"
link: "https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-24T01:38:04Z"
published_date: "2026-12-24"
collected_at: "2026-12-24T13:03:37Z"
authors: ["Dhanil Parwani"]
language: "en"
summary: "If your security team already uses a provider to catch prompt injection, sensitive data, and harmful content, you might want to apply those checks to your AI agents. The hard part is getting that provider in front of every agent. Each provider has its own API, credentials, result format, and retry behavior. When each agent calls a provider on its own, you repeat the integration work for every…"
tags: ["Advanced (300)", "Amazon Bedrock AgentCore", "Announcements"]
orgs: ["Amazon"]
topics: ["policy & regulation", "agents & coding", "safety & ethics", "products & launches"]
content_source: "fulltext"
word_count: 2637
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore

AWS Machine Learning Blog · Dhanil Parwani · 2026-12-24

Artificial Intelligence
Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore
If your security team already uses a provider to catch prompt injection, sensitive data, and harmful content, you might want to apply those checks to your AI agents. The hard part is getting that provider in front of every agent. Each provider has its own API, credentials, result format, and retry behavior. When each agent calls a provider on its own, you repeat the integration work for every agent, and you have no single place to apply policy or to see why an action was allowed or denied.
In June 2026, we announced support for Amazon Bedrock Guardrails in AgentCore policy, a capability of Amazon Bedrock AgentCore and pre-announced support for third-party guardrail providers. At AWS re:Invent 2026, we announced the general availability of third-party guardrails in policy in Amazon Bedrock AgentCore. With third-party guardrails, you can apply security checks from providers that you already use to prompts, model responses, and tool interactions. AgentCore policy then makes a consistent allow or deny decision before selected agent actions proceed.
At launch, you can use five providers: Check Point AI Guardrails, Netskope AI Guardrails, Rubrik Agent Cloud, SentinelOne Prompt Security, and Zscaler AI Guard. We also pre-announced planned support for CrowdStrike.
In this post, we explain how third-party guardrails work, walk through registering a provider and applying a provider profile, and share considerations for production deployments.
How third-party guardrails work
You can use security checks from supported providers in your AgentCore policies. You define the controls in the policy engine associated with your AgentCore gateway, a capability of Amazon Bedrock AgentCore. The controls apply to requests routed through the gateway that match the actions and data paths named in your policies.
You register a provider using your existing provider license and configure its API credentials through AgentCore Identity. Each provider then appears in your policies under its own namespace. You can invoke individual detectors and define thresholds in the policy, or invoke a profile already managed by your security team on the provider console.
When a request matches a policy, AgentCore sends the selected content to the provider. The provider performs detection and returns results. AgentCore policy evaluates those results and applies the policy decision. Detection can be probabilistic, but enforcement is deterministic.
Figure 1 shows the request flow. A user or client app sends a request to AgentCore gateway, which sends governed requests to the associated policy engine. AgentCore policy invokes the configured Amazon Bedrock Guardrails and third-party provider checks and evaluates the results against your Cedar policies. Based on that evaluation, it allows the request, denies it, or suppresses or redacts the output. Allowed requests reach the gateway target, such as an agent on AgentCore runtime. AgentCore Identity stores the provider API keys, and policy decisions are recorded in AgentCore Observability and Amazon CloudWatch. If a provider cannot be reached, times out, rejects the credentials, or returns an error, the request is denied.
AgentCore publishes policy metrics to Amazon CloudWatch. In enforce mode, when gateway tracing is enabled, policy spans include the authorization decision, determining policies, policy engine mode, and total and per-provider guardrail latency.
Third-party guardrails in AgentCore policy have three main benefits:
- Use the providers you already operate. Your security team keeps using the providers, detector categories, and profiles that it already tunes, instead of re-creating them for each agent.
- Create one deterministic enforcement point. AgentCore policy evaluates results from Amazon Bedrock Guardrails, third-party providers, and other policy conditions to make one consistent allow or deny decision, with centralized visibility into the outcome.
- Keep enforcement outside the agent. Checks run through AgentCore policy for governed traffic through your AgentCore gateway. This removes provider integration code from individual agents and is designed to help prevent the agent from changing the policy decision.
Use cases
You can use third-party guardrails in the following ways:
- Apply one AI security policy across the agent teams behind your gateway. Instead of each agent team integrating your security provider on its own, your security team applies its existing provider profile once in AgentCore policy.
- Help stop prompt injection before a governed action proceeds. Deny requests that contain likely prompt injection, jailbreak attempts, or harmful content before the agent calls tools or reaches data.
- Keep regulated data out of responses. For workloads in industries such as financial services and healthcare, withhold responses that contain personal data before they reach the caller. You can also combine a provider check with Amazon Bedrock Guardrails for your most sensitive data.
Example scenario
Consider an example of a customer support agent on Amazon Bedrock AgentCore runtime behind an AgentCore gateway. The security team already maintains a profile with its guardrail provider that defines what’s allowed in prompts across the company’s AI applications. It wants the support agent to follow the same profile, without adding provider code to the agent. In the walkthrough, you register the provider and write a forbid policy that applies that profile to matching prompts routed through the AgentCore gateway target.
Prerequisites
To complete the walkthrough, you need:
- An AWS account with permission to create and manage AgentCore gateways, policy engines, policies, and API key credential providers in AgentCore Identity.
- An AgentCore gateway with an AgentCore runtime target.
- A policy engine associated with the gateway or permission to create and associate one.
- An active license and API credentials for the third-party guardrail provider you plan to use.
- The provider profile ID if you plan to use an existing provider profile.
- A gateway execution role with permission to retrieve the provider credentials.
- A gateway in an AWS Region where third-party guardrails are supported.
If you are new to AgentCore policy, see AgentCore policy in the Amazon Bedrock AgentCore Developer Guide before beginning the walkthrough.
Walkthrough
The walkthrough has three steps: register a provider, write a policy, and test the policy before you enforce it. The Step 1, 2, and 3 labels in Figure 1 show where each step applies in the request flow.
Step 1: Register a provider
Guardrail providers are registered with a policy engine associated with your AgentCore gateway. If your gateway already has a policy engine, register the provider with that engine. Otherwise, choose Create policy engine. Each gateway can be associated with only one policy engine.
Choose Associate Gateway, select your gateway, then select Emits logs only as the enforcement mode. In this mode, AgentCore evaluates each request without blocking it and the CloudWatch policy metrics count how many requests would have been allowed or denied. Open your policy engine and, in the Guardrail providers section, choose Register guardrail provider.
Figure 2 shows the Guardrail providers section of a policy engine. Amazon Bedrock Guardrails (provided by default) is the only provider listed, and the Register guardrail provider button is at the top right of the section.
On the registration page, shown in Figure 3, configure the following:
- Provider: Select one of the supported providers.
- API key: Select or create an API key credential provider from AgentCore Identity. If you haven’t stored the key yet, choose create new. ou can also store the key as your own AWS Secrets Manager secret, tagged BedrockAgentCoreThirdPartyGuardrailsSecret.
- Detection endpoint: Use the provider default when available. If your provider requires a tenant-specific endpoint, enter the URL supplied by the provider. See the Third-party guardrail reference for each provider’s endpoint rules.
Tip: AgentCore validates the API key during registration. The gateway execution role must also have permission to access the credential. For the permission policy and the AWS Command Line Interface (AWS CLI) and SDK steps, see Register a third-party guardrail provider.
Step 2: Write the policy
You can reference individual provider checks or an existing provider profile. This example uses a profile.
AgentCore policy is deny by default, so a forbid policy only restricts access that a permit policy already grants. If your policy engine doesn’t already permit calls to the agent, add a baseline permit for the same gateway and target first, as shown in the following example.
Because this example permit applies to every principal, Strict validation might flag it. For this walkthrough, create the permit in Permissive validation mode. In production, scope the permit to the principals that can invoke the agent.
Next, in your policy engine, choose Add policies. You can author a policy with Prompt, Form, or Code. This walkthrough uses Code so that you can paste the following statement. Name the policy (this example uses deny_profile_violations), paste the statement, and choose Add. With the permit in place, the forbid policy passes the default Strict validation mode.
This policy sends the prompt to your provider for evaluation against your security team’s profile, and denies the request when the provider doesn’t allow it.
Replace:
- <TargetName> with the name of the gateway target.
- <gateway-arn> with the ARN of the associated gateway.
- <Namespace> with the provider namespace.
- <profile> with the profile ID expected by the provider.
Figure 4 shows the forbid policy in the AgentCore policy editor. The policy uses the Code option, and Strict validation mode is selected because the baseline permit already exists.
The following table shows the exact profile check and prompt injection check for each of the five launch providers. Use the profile check in the earlier policy, or use the prompt injection check to deny likely prompt injection and jailbreak attempts instead.
The profile value is a Check Point project ID, a Netskope AI Guardrails profile name, a Rubrik Agent Cloud policy UUID, a Prompt Security policy name, or a Zscaler AI Guard user, for which Zscaler applies its own policy.
Note: Each provider offers different guardrail checks, categories, result formats, and configuration options. Review your provider’s documentation and the Third-party guardrail reference before you design your policies. To combine provider results with Amazon Bedrock Guardrails in the same policy, see Guardrails in policies.
Step 3: Test and monitor
Check the decisions your policy makes before you enforce it.
- Start with Emits logs only. The policy engine evaluates each request against your policies without enforcing the decision.
- Send a mix of prompts: benign ones, ones your profile should block, and and edge cases (prompts that partly match, or come close to matching, a rule in your profile).
- Check the decision counts. On the CloudWatch console, the AllowDecisions and DenyDecisions policy metrics, with Mode set to LOG_ONLY, show how many requests the policy would have allowed or denied. Compare the deny count with the number of prompts that you expected your profile to block. Emits logs only mode doesn’t add per-request policy details to traces.
Tip: Edge cases are where your profile is most likely to need tuning. If the deny count is higher or lower than you expect, adjust the profile on the provider’s console. Because the policy calls the profile, you don’t need to change the policy itself. Repeat the test until the counts match what you expect, then change the gateway association to Enable enforcement.
After you enable enforcement, open GenAI Observability on the CloudWatch console, choose the Traces tab, and select a trace. The AgentCore.Policy.AuthorizeAction span shows the policy decision, the policy engine mode, the policies that determined the decision, and the guardrail latency for each provider. For detection details, such as which check flagged the prompt and why, see your provider’s documentation or console for the observability options it offers.
With enforcement on, a prompt that your profile doesn’t allow is denied before it reaches the agent, and the caller receives an HTTP 403 response that names the policy that denied the request:
Figure 5 shows the trace for the denied request in GenAI Observability. The AgentCore.Policy.AuthorizeAction span shows the policy decision as Deny and the policy engine mode as Enforced.
In the span’s attributes, the authorization decision is DENY and the determining policies list only deny_profile_violations:
An empty mismatched_policies list confirms that the policy references tools on the gateway that the engine is associated with.
Clean up
To avoid ongoing charges, delete only the resources that you created for this walkthrough and no longer need:
- The policies.
- The provider configurations and their stored credentials.
- The policy engine, gateway, and AgentCore runtime agent, if you created them only for testing.
Design considerations
As you move from the walkthrough to production, consider the following.
Choose between provider profiles and individual detectors by who owns the tuning. Use a provider profile when your security team already manages detection rules and thresholds on the provider console. Use individual detectors when you want thresholds and categories defined and reviewed directly within policies in AgentCore.
Plan for provider availability and latency. Provider checks run synchronously, so they add latency to each request that they apply to. Checks also fail closed: if the provider can’t be reached, rejects the API key, or returns an error, the request is denied. Scope each check to specific actions and data paths, and track provider latency and errors in CloudWatch.
Review the content sent to providers. AgentCore sends the content referenced by your policy to the selected provider. Review the provider data handling terms and configure policies to send only the content required for evaluation. Some checks evaluate input only, and some evaluate tool calls. See the Third-party guardrail reference for each check that you use.
Account for streamed responses. Streamed responses can trigger multiple provider evaluations as output is generated. This can affect latency, provider rate limits, and provider charges. Test representative response sizes and traffic volumes before enabling enforcement in production.
Launch partners
We worked with the following partners at launch. They’re listed in alphabetical order.
Check Point
Check Point AI Guardrails integrates with Amazon Bedrock AgentCore as a third-party guardrail, detecting jailbreak attempts, indirect prompt injection in tool responses, sensitive data exposure, and harmful content.
Netskope
With the integration between Amazon Bedrock AgentCore and Netskope AI Guardrails, joint customers can deploy and manage dual-gate (deterministic and semantic) agentic AI governance across the decision-to-execution path.
Rubrik
Rubrik Agent Cloud integrates with Amazon Bedrock AgentCore by adding intent-aware signals to customers’ Amazon Bedrock AgentCore policies, helping security teams approve agents for production alongside the controls they already use.
SentinelOne
SentinelOne brings SentinelOne Prompt Security checks to Amazon Bedrock AgentCore, including prompt injection detection, sensitive data exposure, and data loss prevention.
Zscaler
Zscaler AI Guard is now a supported guardrail provider for Amazon Bedrock AgentCore policy. Its detectors can govern what customers’ AgentCore agents do, with no changes to the agents themselves and no separate policy to set up in AI Guard.
Note: Partner statements represent their own views and claims. AWS does not independently verify partner performance metrics.
Availability and pricing
Third-party guardrails are available now in every AWS Region where AgentCore policy is supported, except AWS GovCloud (US). AgentCore policy charges apply to authorization requests, and Amazon Bedrock Guardrails charges apply when those checks are invoked. See Amazon Bedrock AgentCore pricing for details. Third-party guardrails are bring your own license (BYOL), and provider usage is subject to your agreement with the provider. If you don’t have a license, check with your provider for licensing and purchasing options. Some providers offer their products through AWS Marketplace.
Conclusion
Third-party guardrails bring the security providers that your teams already trust into AgentCore policy. In this post, you registered a provider, applied an existing provider profile to matching requests routed through an AgentCore gateway, and enabled enforcement. The provider performs detection, while AgentCore policy makes the final allow or deny decision outside the agent’s code. You can review policy decisions and provider latency in AgentCore Observability and CloudWatch.
To get started, see Third-party guardrail providers and Guardrails in policies in the AgentCore Developer Guide. Contact your provider to confirm that your account and license support the AgentCore integration.
