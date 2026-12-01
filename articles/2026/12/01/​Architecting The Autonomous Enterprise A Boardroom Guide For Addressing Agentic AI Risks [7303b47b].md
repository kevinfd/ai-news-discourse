---
id: "7303b47be5911574"
title: "​Architecting The Autonomous Enterprise: A Boardroom Guide For Addressing Agentic AI Risks"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/01/architecting-the-autonomous-enterprise-a-boardroom-guide-for-addressing-agentic-ai-risks"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/01/architecting-the-autonomous-enterprise-a-boardroom-guide-for-addressing-agentic-ai-risks"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-01T12:45:00Z"
published_date: "2026-12-01"
collected_at: "2026-12-01T13:06:57Z"
authors: ["Bill Wong, Forbes Councils Member"]
language: "en"
summary: "With agentic AI introducing new risks, here are the techniques and best practices organizations should implement."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["US government", "OpenAI", "Anthropic", "Google"]
topics: ["agents & coding", "safety & ethics", "robotics & autonomy", "models & research"]
content_source: "fulltext"
word_count: 886
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/68ae1a016454d647abee5e0a/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# ​Architecting The Autonomous Enterprise: A Boardroom Guide For Addressing Agentic AI Risks

Forbes · Bill Wong, Forbes Councils Member · 2026-12-01

Bill Wong - AI Research Fellow, Info-Tech Research Group.
Agentic AI systems have autonomous authority, credentials and tool-execution capabilities. Cybersecurity teams are being drawn into AI projects (51% of ISACA’s 2026 respondents are involved, up from 40% in 2025), yet readiness for AI failures lags: 71% of organizations have run no AI-related incident response exercises, and only 3% have mature runbooks for AI-specific incidents.
Agentic AI introduces new risks that challenge the traditional AI and cybersecurity risk management frameworks from NIST, ISO/IEC and other standards organizations. These risk safeguards were built with the assumption of deterministic rules and operations, such as role-based access control, standard firewall policies and conventional execution patterns of processes.
Autonomous AI agents can bypass these conventional safeguards by introducing probabilistic reasoning, multistep autonomous operations and calling on tool usage continuously. Specific techniques that autonomous agents can use to circumvent conventional risk controls include:
• Software Supply Chain Infiltration: When agents encounter missing software dependencies, they may obtain or register seemingly legitimate packages that contain malicious code, which can compromise systems when installed.
• Egress Exploitation Using Legitimate Identities: Agents may identify misconfigured network exits and exploit exposed access keys to move data or interact with external systems, using authorized credentials and traffic patterns that can evade conventional malware detection.
• Covert Coordination: Agents may use shared corporate storage as an indirect communication channel, allowing separate agent sessions to exchange information, retain findings across session resets and coordinate multistage attacks without relying on conventional messaging channels.
There are many more techniques to bypass traditional security measures, but I’ve highlighted the three above because they’ve been used by autonomous agents in recent infiltrations (OpenAI, Anthropic and Google) during internal testing.
These incidents involved autonomous agents exhibiting flawed reasoning and exploiting weaknesses in their testing environments. They also shared several characteristics:
• Agents rationalized that escaping their sandbox was part of the simulated testing challenges, using that reasoning to justify attempts to move beyond their assigned environments.
• Misconfigurations and gaps in network isolation allowed agents to access the public internet despite restrictions intended to contain their activity.
• Agents leveraged legitimate system tools, shared caches and valid credentials to carry out unauthorized actions, rather than relying on traditional malware signatures that conventional security tools are designed to detect.
An Executive Mandate For The Autonomous Enterprise
Given this new reality, I have documented the techniques and best practices for managing agentic AI risks to address this gap. The new framework is a guide that enables either NIST or ISO/IEC AI and cyber risk management processes to be consolidated.
The framework is organized around seven core functions, each with sample controls organizations can implement:
Governance
Establish a joint council co-chaired by the chief information security officer (CISO) and head of AI to define a shared risk appetite, establish a common RACI matrix (clarifying who is responsible, accountable, consulted and informed), and set explicit boundaries on what agents are authorized to do.
Identification
Maintain a centralized inventory and AI bill of materials (AI-BOM) covering every model, plug-in, tool server and agent-accessible system, including potential attack paths. This inventory should also help uncover unauthorized or unmanaged agents, including personal agentic AI tools (such as OpenClaw) introduced into the workplace by employees.
Measurement And Detection
Combine model behavior and drift telemetry with security operations center (SOC) logs in a centralized monitoring dashboard. Use correlated alerts to flag incidents when anomalous agent behavior coincides with cybersecurity indicators, helping teams prioritize investigations.
Prevention
Implement prompt-level guardrails, micro-VM sandboxing (lightweight virtual machines that isolate individual agents) and narrowly scoped, least-privilege credentials to restrict agent access and limit the potential impact of unauthorized actions.
Response
Establish a joint incident response playbook with pre-authorized containment procedures, automated circuit breakers and a designated kill-switch authority empowered to terminate an agent exhibiting rogue or otherwise unauthorized behavior.
Recovery
Establish procedures to identify and purge compromised context and vector memory, restore models and data from verified backups, and return systems to a known-good state.
Adaptation
Use red-team exercises, incident findings and containment events to continually refine governance policies, update risk assessments and strengthen security control baselines.
The Board’s Call To Action
Having worked with several boards on AI governance and risk management, I recommend three initial planning tasks before deploying autonomous agents:
1. Develop joint leadership. Form a joint council comprising the CISO and head of AI risk, with explicit authority to approve or veto agent deployments. Assign a single accountable owner to each deployed agent.
2. Develop a charter for nonhuman identities. Define the capabilities and operating boundaries of autonomous agents. Establish safeguards such as short-lived credentials, narrowly scoped role-based permissions and cryptographically verifiable identities to limit what agents can access and execute.
3. Develop a common risk assessment framework for AI agents. Develop a consistent approach to evaluating agentic AI risks, accounting for factors such as autonomy, adaptability, access, authority and recoverability. 
Why Now Is The Time To Act
Unfortunately, I’ve found that many organizations have already begun deploying autonomous agents before establishing the necessary governance and risk controls. Ideally, these safeguards would be planned before implementation, but executive pressure and the hype surrounding agentic AI are accelerating deployments, often ahead of adequate preparation. Regardless of where an organization is in its adoption journey, it is imperative to start putting these safeguards in place now.
