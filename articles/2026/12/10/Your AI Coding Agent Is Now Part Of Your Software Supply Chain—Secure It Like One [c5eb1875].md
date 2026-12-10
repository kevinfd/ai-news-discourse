---
id: "c5eb187548a78eb2"
title: "Your AI Coding Agent Is Now Part Of Your Software Supply Chain—Secure It Like One"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/10/your-ai-coding-agent-is-now-part-of-your-software-supply-chain-secure-it-like-one"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/10/your-ai-coding-agent-is-now-part-of-your-software-supply-chain-secure-it-like-one"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-10T13:00:00Z"
published_date: "2026-12-10"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Jamshir Qureshi, Forbes Councils Member"]
language: "en"
summary: "AI will keep making developers faster, and that’s a good thing. Speed without verification only means compromises arrive sooner."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Hugging Face", "EU", "US government"]
topics: ["agents & coding", "models & research", "policy & regulation", "chips & infrastructure"]
content_source: "fulltext"
word_count: 1006
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b1848469ef4f1043b35ab3f/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Your AI Coding Agent Is Now Part Of Your Software Supply Chain—Secure It Like One

Forbes · Jamshir Qureshi, Forbes Councils Member · 2026-12-10

Jamshir Qureshi, MUFG Bank Ltd.
For most of the past decade, software supply chain security boiled down to one question: Can we trust the code we didn’t write? Open-source libraries, container base images and third-party build tools formed the attack surface. The compromise involving SolarWinds in 2020 and the near-miss XZ Utils backdoor in 2024 taught the industry that attackers would rather poison a trusted upstream source than break through a hardened front door.
That question now has a second half: Can we trust the code our machines wrote for us?
AI coding assistants and autonomous agents now suggest dependencies, write infrastructure-as-code, open pull requests and, in some pipelines, merge them. Models pulled from public hubs run within production services. Each of these is a new supplier. Most organizations haven’t onboarded any of them as a single supplier.
Three New Links In The Chain
1. AI-Suggested Dependencies
Large language models sometimes recommend packages that don’t exist. A 2024 study led by researchers at the University of Texas at San Antonio measured how often code-generating models hallucinate package names. Attackers can register those names and wait for a developer or an agent to install them. The attack has been nicknamed “slopsquatting.” Typosquatting required a human to make an error. This version only needs a model to be confidently wrong.
2. Model Artifacts As Executable Code
A model file isn’t just data. Some common serialization formats can execute code when the file is loaded. In 2024, JFrog’s security researchers reported finding about 100 malicious models on Hugging Face, including one whose payload opened a reverse shell to the attacker. If your team downloads a model the way it once downloaded a random npm package, it has recreated the problem the industry spent years fixing.
3. Agents With Pipeline Privileges
An agent that can open pull requests, edit CI/CD configuration or call cloud APIs holds credentials. Prompt injection, which OWASP ranks as a top risk for LLM applications, means instructions planted in a README, an issue comment or a web page can turn that agent against its owner. The attacker never has to touch your network. They only have to influence what your agent reads.
Why DevSecOps Has To Absorb This, Not Bolt It On
The instinct is to create a separate “AI security” review. In my experience in regulated financial environments, separate review lanes become the slow lane, and teams route around them. The better path is to extend the controls the pipeline already enforces so that AI-generated artifacts are held to the same evidence standard as human-written ones.
The principle is simple: Nothing reaches production on trust. Everything reaches production on evidence. Here’s what that looks like in practice:
Treating Provenance As Nonnegotiable, Regardless Of The Author
Frameworks such as SLSA and tools such as Sigstore have made it practical to sign build outputs and attest to how they were produced. Extend those attestations to record whether a code, configuration or dependency change came from a human, an assistant or an autonomous agent. Then write deployment policy based on that record.
For example, an agent-authored change to an IAM policy should require a named human approver before it’s eligible to deploy.
Verifying At The Gate, Not Just At Commit
Many organizations sign code at commit time and then lose the thread through build, packaging and deployment. The gap between “what we reviewed” and “what we run” is exactly where supply chain attacks occur. Admission controls in Kubernetes and cloud deployment services should reject any image or artifact whose signature and attestations can’t be verified end to end.
Pinning And Allowlisting What AI Can Pull In
Route all dependency resolution through an internal registry or proxy. If an assistant suggests a package not on the approved list, the build should fail rather than trigger a silent install. The same applies to models: prefer safer formats such as safetensors, scan model files before loading them and maintain an inventory. Teams that already maintain a software bill of materials should extend it to cover models and datasets.
Giving Agents Least Privilege And Short-Lived Credentials
An agent that drafts code doesn’t need merge rights. An agent that reads tickets doesn’t need production secrets. Scope tokens to the task, expire them quickly and log every action the agent takes as if it were a contractor with temporary badge access.
Assuming Untrusted Input
Treat anything an agent reads from outside your trust boundary (including web pages, issues, documentation and third-party responses) as user input in a web application. Sandbox the agent’s tools, limit what it can execute and require confirmation for actions that change state.
The Already-Running Regulatory Clock
This isn’t only an engineering concern. NIST’s Secure Software Development Framework (SP 800-218), CISA’s Secure by Design initiative and the EU’s Cyber Resilience Act all shift accountability for software security to the producer. None of them excuses a vulnerability because an AI wrote the vulnerable line.
For banks, insurers and other regulated institutions, auditors will increasingly make a simple demand: Show me how you know this artifact is what you approved. Organizations that can answer with signed, machine-checkable evidence will pass that review. Those that answer with a process document and good intentions will struggle.
Where To Start Monday Morning
Leaders don’t need to rebuild their pipelines to make progress. Three moves deliver most of the value:
1. Inventory your AI suppliers. List every assistant, agent and externally sourced model that touches code or infrastructure along with the permissions each one holds.
2. Close the commit-to-deploy gap. Ensure signatures and attestations are verified at deployment, not just created at build time.
3. Label AI authorship. Start recording which changes were AI-generated. You can’t write policy for what you can’t see.
AI will keep making developers faster, and that’s a good thing. Speed without verification only means compromises arrive sooner. The organizations that come out ahead will be the ones that, early and deliberately, decide that every contributor to their software is a supplier who has to show their work, including those that never sleep.
