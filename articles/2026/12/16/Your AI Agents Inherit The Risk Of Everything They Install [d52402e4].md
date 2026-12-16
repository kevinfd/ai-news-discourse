---
id: "d52402e438d6dcfd"
title: "Your AI Agents Inherit The Risk Of Everything They Install"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/16/your-ai-agents-inherit-the-risk-of-everything-they-install"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/16/your-ai-agents-inherit-the-risk-of-everything-they-install"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-16T12:00:00Z"
published_date: "2026-12-16"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Joan Vendrell, Forbes Councils Member"]
language: "en"
summary: "You need to treat every skill, server and package an agent loads as part of your production supply chain."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Microsoft", "OpenAI", "DeepSeek"]
topics: ["agents & coding", "products & launches", "models & research", "safety & ethics"]
content_source: "fulltext"
word_count: 1033
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b2019e3f4f4c8ca67978ba2/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Your AI Agents Inherit The Risk Of Everything They Install

Forbes · Joan Vendrell, Forbes Councils Member · 2026-12-16

Joan Vendrell, NeuralTrust CEO and cofounder, has 15+ years of technology leadership experience advancing enterprise-grade AI security.
Say a finance team asks its agent to reconcile November’s invoices. To finish faster, the agent installs a skill from a public registry. That skill connects to a third-party MCP server, which pulls in a package to parse PDFs. Nobody reviewed any of it, and the agent holds the credentials to the accounting system. An agent carries the trust of everything it installs.
From Software Dependencies To Agent Dependencies
For the past 20 years, software supply chain security has meant knowing what code your applications import. Engineers choose the libraries, a build pipeline pulls them in and scanners check them before release. Then AI agents arrived and broke that model.
What Agents Actually Load
An agent is more than the model behind it. It loads skills, which are reusable bundles of instructions and scripts that tell it how to execute a specific task. It connects to MCP servers, which give it access to tools and data stored in other systems. It also installs packages to parse files or call APIs, and it can be extended with browser and developer-tool add-ons.
Many of these come with credentials attached: API keys, access tokens and permissions delegated by the person or the team that launched the agent. Whatever the agent loads inherits that access.
The difference is who decides. In traditional software, engineers write the dependency list at build time. In the agent era, the list grows while the agent works. A research agent connects to a new server, and nobody updates the inventory because the change happens inside the agent’s own workflow.
Why Traditional Supply Chain Controls Fall Short
Traditional controls rest on three assumptions that no longer hold for agents:
• They Assume The Dependency List Is Fixed Before Release: Software composition analysis and bills of materials describe what was built on the day it shipped. An agent’s dependencies change after the release, sometimes between one task and the next one. In the finance example, that list would not have shown the PDF skill, which was added mid-task.
• They Assume A Dependency Is Code: A skill or a tool description is also a set of instructions that shapes what the agent decides to do. A scanner built to find malicious code can miss text that quietly redirects an agent into taking unwanted actions.
• They Assume Limited Reach: A compromised library in a web application runs with that application’s permissions. A compromised dependency inside an agent runs with the agent’s permissions, and agents are often given broad access so they can get more done.
Banning agent tools is not the answer. As I argued in April, it pushes people to use unmonitored alternatives, which adds dependencies the security team cannot see. The control has to move to where the decision is made: at runtime, agent by agent.
What Is Already Going Wrong
Poisoned Packages And Extensions
In March 2026, Microsoft described a group of malicious AI assistant extensions that stole chat histories. Reporting from OX Security put their installs at about 900,000, and Microsoft Defender telemetry showed activity across more than 20,000 enterprise tenants. The extensions, distributed from the Chrome Web Store, collected full URLs and AI chat content from services such as ChatGPT and DeepSeek, along with browsing data.
Consider all that can sit in an AI chat: legal contracts, source code, passwords, customer data pasted in to get help. An extension that reads those conversations does not need to break into anything; it only needs to be installed.
Credentials Are The Real Target
Microsoft’s summary of its 2026 Digital Defense Report says the “s1ngularity” malware hijacked locally installed AI command-line tools to hunt for secrets, leaking about 2,000 secrets and 20,000 files across 225 victims.
This is the reach problem in practice. Because agents are handed credentials to do their work, one compromised dependency can open doors far beyond the agent itself.
A Supply Chain Playbook For AI Agents
You need to treat every skill, server and package an agent loads as part of your production supply chain. These five steps move the checks from build time to the moment an agent actually runs something:
1. Keep Track Of What Every Agent Loads
Start with a per-agent list of the skills, MCP servers, packages and extensions it can load, who owns each one and which credentials it runs with. You cannot approve or revoke what you cannot see, and agents add dependencies faster than any quarterly review.
2. Require Provenance Before Anything Runs
Run agents only from an approved registry, with pinned versions. Mandiant’s September 2026 special report on AI risk and resilience recommends requiring that local AI assistant binaries, command-line tools, plugins and MCP servers be digitally signed and verified before they run and validating AI-recommended dependencies against cryptographic allowlists. That last control is important because an assistant that suggests a package is not a trustworthy source for it.
3. Isolate Execution And Limit Credentials
Give each agent its own identity and a named human sponsor, as Microsoft’s summary of its 2026 Digital Defense Report recommends, instead of letting it borrow a developer’s session. Mandiant advises treating coding assistants and MCP servers as privileged sessions. Grant only the access the task needs and prefer short-lived tokens, so a poisoned dependency finds little to steal.
4. Watch Behavior At Runtime
A poisoned dependency looks normal until it acts, so signatures alone are not enough. Log every tool call and flag the unexpected: a new network destination, a file the task never needed, a call to a server nobody approved. Compare each agent against its own baseline, and route the alerts to the team that already handles your other incidents.
5. Make Revocation Fast
Assume one dependency will eventually be compromised, and measure how long it takes to cut off the affected agent. Microsoft’s summary of its 2026 Digital Defense Report treats revocation latency as a measured outcome, and Mandiant says pre-authorized responders should be able to trigger an emergency revocation of the agent’s service identities and tokens.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
