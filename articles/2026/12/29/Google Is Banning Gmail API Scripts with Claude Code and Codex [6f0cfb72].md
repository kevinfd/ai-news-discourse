---
id: "6f0cfb720befce59"
title: "Google Is Banning Gmail API Scripts with Claude Code and Codex"
url: "https://developers.google.com/workspace/guides/quota-usage-tiers"
link: "https://developers.google.com/workspace/guides/quota-usage-tiers"
source: "Google for Developers"
domain: "developers.google.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-29T20:59:12Z"
published_date: "2026-12-29"
collected_at: "2026-12-30T13:03:40Z"
authors: ["jtrn"]
language: "en"
summary: "As AI agents experience rapid growth—generating increasing demand for Google Workspace services and new data risks—Google Workspace aims to meet our performance, safety, security, and privacy commitments by providing enhanced visibility and control over how AI agents and developer tools access and use Google Workspace data. To support this goal while fostering innovation, Google Workspace uses a…"
tags: []
orgs: ["Google", "Anthropic"]
topics: ["agents & coding", "chips & infrastructure", "models & research", "policy & regulation"]
content_source: "fulltext"
word_count: 2568
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51109874"
score: 16
comments: 5
community: "Hacker News"
---

# Google Is Banning Gmail API Scripts with Claude Code and Codex

Google for Developers · jtrn · 2026-12-29

As AI agents experience rapid growth—generating increasing demand for Google Workspace services and new data risks—Google Workspace aims to meet our performance, safety, security, and privacy commitments by providing enhanced visibility and control over how AI agents and developer tools access and use Google Workspace data. To support this goal while fostering innovation, Google Workspace uses a standardized tiering model across Google Workspace APIs and Model Context Protocol (MCP) servers.
We expect that less than 1% of active Google Workspace developers will need to move beyond the Standard Tier, ensuring the vast majority of our community can continue to build at no cost.
Rollout roadmap and key dates
The standardized tiering and pricing model rolls out across the following milestones, starting with the Gmail API, Google Calendar API, and Google Drive API (including their corresponding MCP servers, with additional data access mechanisms updated similarly over time):
Standardized tiering and pricing model
To support high-volume apps and AI agents—including Google Workspace MCP servers—while safeguarding user data and platform stability, Google Workspace uses a standardized tiering and pricing model for Google Workspace APIs.
These adjustments are designed to align with typical usage patterns for common use cases, helping uphold the performance, safety, security, and privacy commitments that Google Workspace users and customers expect.
For governing terms and AI agent requirements, see Google Workspace developer policy and Google terms.
Usage tiers
The standardized model defines certain usage tiers for Cloud projects:
- Standard Tier: Enforces published usage limits on projects and is available at no cost across Google Workspace APIs and MCP servers, with no Google Cloud Billing account or credit card required at enablement or to get started. This tier is enabled by default for any new Google Cloud project and is the default tier for all existing projects unless a developer opts in to the Scaled Tier. Across GA Google Workspace MCP servers (Gmail, Calendar, Drive, Docs, Sheets, Slides, Chat, and Tasks), the Standard Tier is capped at 5,000 requests per day, per project, per product (in addition to per-minute rate limits). Unlike single API calls, some MCP tools count as multiple requests because they make multiple API calls. For the current list of multi-request tools, see Multi-request MCP tools. For per-tool daily request counts, see each product's MCP quota guide in the API usage and quotas table. Starting April 1, 2027, REST API projects operating under standard limits keep running as they do today. Submitting additional quota requests isn't possible on the Standard Tier. To request higher per-project REST API or MCP server quotas, enroll in the Scaled Tier with a linked billing account or attest to the internal-use exception for eligible internal projects. Usage on the Standard Tier never produces a charge on a Google Cloud bill, and daily billing thresholds aren't relevant. If a Cloud project on the Standard Tier exceeds its standard usage quotas, the API or MCP server throttles requests until the quota window resets. 
  - Standard Tier with internal-use exception:
Google Workspace customers can also designate projects as
"Internal-use exception" and request higher per-project REST API and
MCP server usage quotas without switching to the Scaled Tier. This
exception applies only to projects used by users within the same
Google Workspace organization. Except for inbound migrations
into Google Workspace, projects must not share their API or MCP
access directly with third-party services. For internal agentic use
cases, customers aren't required to use MCP and can choose to use REST
APIs, MCP servers, or the Google Workspace command-line
interface, gwscli. Enrolling
requires Google Workspace super
administrator
privileges and a Cloud project that uses an internal OAuth
audience, service accounts, or both, with no external OAuth consent
screen or external OAuth clients. For full eligibility requirements,
see Turn on the internal-use
exception.
- Scaled Tier: This tier provides faster, scaled access for developers,
production apps, and AI agents using MCP or gwscli that require
large-scale, high-volume data processing beyond Standard Tier quotas.
Available for the Gmail API, Calendar API, and
Drive API and for GA Google Workspace MCP servers. Scaled
Tier MCP billing currently applies to the Gmail,
Calendar, and Drive MCP servers. You must select the Scaled Tier for the
whole Cloud project, not on a per-API or per-MCP basis.
Enrolling requires linking a Google Cloud Billing account that's
active and in good standing, and you must hold both the
resourcemanager.projects.createBillingAssignment permission on the
Cloud project and the billing.resourceAssociations.create permission on the linked billing account. For more information, see
Required permissions.
Prices are quoted across four separate billing tier buckets: Light, Medium, Plus, and Premium. The Drive API and its MCP server use all four buckets, whereas the Gmail API and its MCP server use Light, Medium, and Premium. All requests to the Calendar API and its MCP server use the Plus bucket. Pricing is based on each operation's resource intensity, complexity, and payload size. Allowances and billing behavior differ between REST APIs and MCP servers when Scaled Tier billing takes effect on April 1, 2027: 
  - REST APIs: Daily billing thresholds (no-charge allowances) are defined for each REST API and billing tier bucket. Operations within a bucket only begin counting as billable requests after daily traffic exceeds that bucket's independent daily no-charge allowance.
  - MCP servers (pay from first request): Switching from the Standard Tier to the Scaled Tier removes free MCP allowances. For the Gmail, Calendar, and Drive MCP servers, Scaled Tier usage has no daily no-charge allowance, so charges apply from the first successful MCP request. Enrolling doesn't automatically raise your quota limits—you must submit a quota increase request if your project requires higher quotas.
For more information, see Turn on the Scaled Tier.
To learn more about usage tiers, quotas, and pricing, see Understand Google Workspace API and MCP server pricing and billing tiers.
Monitor usage, estimate costs, and manage tiers
The Google Workspace section of the Google Cloud console provides three tabs to help you evaluate your Cloud project's API usage, estimate monthly costs, and manage your usage tier for the Gmail API, Calendar API, and Drive API and GA Google Workspace MCP servers:
- Dashboard tab: Displays 1-day, 7-day, and 30-day projected API usage, modeled throttling impact (Low, Medium, or High), average per-project and per-user quota usage, Drive API egress, and the projected per-project and per-user throttling errors based on the Standard Tier. From this tab, you can also enroll in the Scaled Tier or switch from the Scaled Tier.
- Cost estimator tab: Calculates estimated 30-day billable costs, REST API daily no-charge allowances, Scaled Tier Gmail, Calendar, and Drive MCP costs (priced from the first request), and volume discounts for your current project or across multiple projects using copied CSV usage data.
- Project billing usage
tab: Displays 30-day
successful (2xx) API request and MCP tool call volume categorized by
API or MCP service. You can also copy daily usage records as CSV to combine
usage across multiple Cloud projects on the same billing account.
Required permissions
The following table lists the permissions required for each quota monitoring and tier management action in the Google Cloud console:
Tier and billing policies
When managing your Cloud project's usage tier and quotas, keep the following details in mind:
- Requesting a quota increase: For REST APIs, tiering applies only to the Gmail API, Calendar API, and Drive API at this time. For MCP, tiering applies across GA Google Workspace MCP servers, including Gmail, Calendar, Drive, Docs, Sheets, Slides, Chat, and Tasks. Submitting quota increase requests isn't possible on the Standard Tier. To request higher per-project REST API or MCP quotas, such as exceeding 5,000 MCP requests per day, per project, per product, enroll your Cloud project in the Scaled Tier with a linked Google Cloud Billing account or turn on the Standard Tier with internal-use exception for eligible internal projects. This enrollment is required even before billing enforcement starts on April 1, 2027. Limits apply to internal-use exception quota increases. After enrolling, submit a quota increase request. Google won't enforce billing for Scaled Tier usage before April 1, 2027.
- Daily billing thresholds and billing entities: Daily no-charge allowances apply only to REST APIs on the Scaled Tier, where charges apply only after a daily billing threshold is reached each day for a billing entity (the linked Google Cloud Billing account). By contrast, switching to the Scaled Tier removes free MCP allowances, and Gmail, Calendar, and Drive MCP usage has no daily no-charge allowance (billed from the first request starting April 1, 2027). On the Standard Tier, usage never produces a charge on a Google Cloud bill. For more information, see Understand Google Workspace API and MCP server pricing and billing tiers.
- Volume pricing: Scaled Tier pricing is based on usage volume, and organizations with high expected REST API or MCP usage might be eligible for programmatic volume pricing (evaluated on separate tracks for REST APIs and MCP servers).
- Sporadic and seasonal REST API usage spikes: Because REST API daily billing thresholds reset every 24 hours at midnight Pacific Time (PT), REST API apps that experience temporary traffic surges (due to Black Friday ecommerce sales or semester course enrollment, for example) don't incur ongoing monthly minimums. If your REST API traffic exceeds its daily no-charge allowance only once or twice a year, you're billed solely for the overage consumed on those specific days.
- Whole-project tier selection: You must enroll in the Scaled Tier for the whole Cloud project, not on a per-API or per-MCP basis. When you enroll a project in the Scaled Tier, the tier applies across all supported REST APIs and MCP servers in that project—removing the free Standard Tier MCP allowance for that project.
- MCP requirement and direct REST API limits for AI agents: External AI
agents or similar access tools must use Google Workspace MCP
servers or the Google Workspace command-line
interface, gwscli, which calls
Google Workspace MCP servers, to obtain data from
Google Workspace APIs. For setup steps, see Configure the
Google Workspace MCP
servers. Starting February 1,
2027, external AI agents or similar access tools that call
Google Workspace REST APIs directly instead of MCP are limited to
Standard Tier quotas, regardless of the tier selected. To obtain higher
quotas for external agentic use, switch to MCP or gwscli and enroll in
the Scaled Tier.
Internal agentic use cases aren't required to use MCP. For eligible
internal projects, customers can choose whether to use
Google Workspace REST APIs, MCP servers, or gwscli, and can
request higher per-project REST API and MCP server quotas under the
internal-use exception.
- MCP server quotas: Standard and Scaled Tier quota rules apply across
GA Google Workspace MCP servers (gmailmcp.googleapis.com, calendarmcp.googleapis.com, drivemcp.googleapis.com, docsmcp.googleapis.com, sheetsmcp.googleapis.com, slidesmcp.googleapis.com, chatmcp.googleapis.com, and tasksmcp.googleapis.com), while Scaled Tier MCP billing currently covers
the Gmail, Calendar, and Drive
MCP servers:
  - No billing account on Standard: Enabling and using MCP servers on the Standard Tier requires no Google Cloud Billing account and is capped at 5,000 requests per day, per project, per product.
  - Higher quotas and Scaled billing: Requesting higher per-project MCP quotas requires turning on the internal-use exception for eligible internal projects or opting in to the Scaled Tier with a billing account, and then submitting a quota increase request. On the Scaled Tier, free MCP allowances are removed, and starting April 1, 2027, Gmail, Calendar, and Drive MCP usage is billed from the first request.
  - Multi-request tools: Unlike single API calls, some MCP tools count as multiple requests because they make multiple API calls. For the current list of multi-request tools across generally available Google Workspace MCP servers, see Multi-request MCP tools. For full per-tool breakdowns, see each product's MCP quota guide in the API usage and quotas table.
- Google Cloud Support fee exclusions: If you're a Google Cloud Support customer, Google Workspace APIs are excluded from the support variable fee calculation until at least December 2027. Google will communicate any changes with at least 90 days' notice.
- Switching from the Scaled Tier: A user can switch from the Scaled Tier at any time on the Dashboard tab. Within 24 hours of opting out (or unlinking the Cloud project's billing account), the Cloud project reverts to the Standard Tier and any previously approved quota overrides are removed. For more information, see Required permissions.
What you need to do
Complete the following steps to prepare your Cloud projects for upcoming policy and enforcement milestones:
- Review terms: Review the Google Workspace API Billing Terms and the new Workspace AI Tools Addendum before it takes effect on February 1, 2027, along with the Google APIs Terms of Service and Google Workspace user data and developer policy.
- Check tool usage: Check whether your Cloud projects use
external AI agents or similar access tools to obtain
Google Workspace data. If so, plan to switch from calling REST APIs
directly to Google Workspace MCP servers or gwscli before
February 1, 2027. Internal agentic use cases aren't required to switch to
MCP and can choose to use REST APIs, MCP servers, or gwscli. For setup
instructions, see Configure the Google Workspace MCP
servers and Use the
Google Workspace command-line
interface.
- Check usage levels: Open the Dashboard and Cost estimator tabs in the Google Cloud console to evaluate each Cloud project's usage against Standard Tier rate limits and review estimated costs. If every Cloud project is within Standard Tier limits (including up to 5,000 MCP requests per day, per project, per product), you don't need to change tiers.
- Manage projects exceeding Standard limits: If your Cloud project exceeds Standard Tier limits or requires higher quotas, complete one of the following options and submit a quota increase request on the Quotas & System Limits page: 
  - Internal-use exception: For per-project REST API or MCP server quotas on eligible internal organizational projects, including internal agentic use cases, have a Google Workspace super administrator turn on the internal-use exception.
  - Scaled Tier: Have an administrator or user with the required project and billing permissions link an active Google Cloud Billing account and turn on the Scaled Tier. To locate principals with billing permissions, see Find a Billing Account Administrator.
- Maintain existing limits: If your Cloud projects already have higher usage limits, complete the same steps in the preceding item before April 1, 2027 to maintain them.
Google Workspace developer policy and Google terms
Working with Google Workspace agent tools and APIs is subject to the following terms and policies:
- Google APIs Terms of Service
- Google Workspace API Billing Terms
- Google Workspace user data and developer policy
- Workspace AI Tools Addendum,
effective February 1, 2027, which includes:
  - Requiring Google Workspace MCP servers or the
Google Workspace command-line interface, gwscli, when
external AI agents or similar access tools obtain data from
Google Workspace APIs. Internal agentic use cases aren't required to
use MCP and can choose to use REST APIs, MCP servers, or gwscli.
  - Prohibiting the use of AI agents and other access tools for activities that could raise security risks, including storing certain data derived from Google Workspace APIs for extended periods of time or using AI agents to scrape Google Workspace APIs.
  - A disclaimer regarding harms potentially caused by using third-party AI agents or other tools to access Google Workspace services through APIs or other access points.
Google might require verification, such as in the form of an audit, of adherence to user data policies.
