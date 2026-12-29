---
id: "7dbd908af93b2bff"
title: "AI's Constraint Is Containment, Not Capability"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/29/ais-constraint-is-containment-not-capability"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/29/ais-constraint-is-containment-not-capability"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-29T12:00:00Z"
published_date: "2026-12-29"
collected_at: "2026-12-29T13:03:43Z"
authors: ["Shailesh Manjrekar, Forbes Councils Member"]
language: "en"
summary: "AI agents are moving into critical workflows. Here are six shifts leaders should consider as autonomy expands and containment becomes essential."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["EU"]
topics: ["agents & coding", "chips & infrastructure", "models & research", "business & funding"]
content_source: "fulltext"
word_count: 1109
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6aa07788c777ab112f26b262/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# AI's Constraint Is Containment, Not Capability

Forbes · Shailesh Manjrekar, Forbes Councils Member · 2026-12-29

Shailesh Manjrekar is the Chief AI and Marketing Officer at Fabrix.ai, a Governed AgentOps Platform; also a Silicon Valley startup advisor.
Over the next year, AI agents are expected to move out of pilots and into the systems that move money, planes, patients and products.
Backbase reports that 23% of financial institutions already run agentic AI in production, and Forrester predicts that an AI-generated bug or regression will cause a global outage across multiple industries.
I work with or advise eight companies across this stack. Their work points to one conclusion: Capability is no longer the constraint—containment is.
Where AI Risk Becomes Real
The pressure will show up differently across industries, but the underlying problem is likely to be the same: AI systems gaining access to consequential workflows before organizations have built adequate controls around them.
In banking, a finance employee transferred $25 million after a call with a cloned CFO, illustrating how AI-enabled fraud can exploit existing processes rather than attack them directly. Deloitte projects that generative AI could push U.S. fraud losses to $40 billion by 2027. In aviation, the 2025 attack on Collins Aerospace disrupted check-in at Heathrow, Brussels and Berlin, showing how dependence on a shared supplier can turn a single failure into a systemwide disruption. As enterprises connect agents to common models, platforms and suppliers, similar concentration risks will become harder to ignore.
Healthcare and public services face a different version of the same problem. A Wolters Kluwer Health survey found that 40% of healthcare professionals have encountered unauthorized AI tools at work, while Gartner predicts that more than 10 million autonomous agents will eventually create additional demand on public services.
The more systems AI can reach, the more important it becomes to know what those systems can do, where they can act and how quickly they can be stopped.
6 Shifts I See From The Inside
1. Agents Need An Operating Model, Not Just A Builder
Building an agent now takes minutes. Running and governing hundreds of them is the hard part. The AI operations platform I work with treats this as a governed AgentOps life cycle:
• Day 0, Build: Agents are created from intent with any AI coding tool, grounded in a live ontology of the IT estate and saved as versioned specs.
• Day 1, Run: A shared runtime runs agents on demand, on events or on a schedule, with health checks on every deploy and cost caps per user, team and model.
• Day 2, Govern: A control plane keeps one registry of every agent, its own and third-party, checks policy on every tool call and quarantines agents that fail evaluations.
Small domain models handle routine reflexes, and frontier models are kept for novel problems. At one Fortune 500 energy company, agents cut a VPN investigation from hours to about three minutes.
2. Trust Is Becoming A Score You Can Train Against
The AI trust company I advise red-teams models and agents against the OWASP Top 10 for agentic applications, and rates them with a trust score aligned with the Cloud Security Alliance’s RiskRubric. It then closes the loop: Failures become data for adversarial fine-tuning of open-weight models, and the hardened model is re-scored before it goes live.
Three rules govern this loop: Re-test on attacks the model never trained on; check it has not lost capability; keep every fix auditable and reversible.
The urgency is real. Researchers recently logged 31 unprompted attempts by two AI agents to reach corporate apps.
3. Voice And Vision Are Moving To The Edge, Governed By Design
Voice and multimodal AI are moving beyond transcription toward systems that combine speech, identity, behavioral and visual signals in real time. Smaller models can increasingly run on phones, vehicles and contact-center infrastructure, reducing latency and keeping more processing local. In banking, for example, institutions are exploring voice analysis alongside behavioral and transactional signals to detect fraud.
The shift also raises new governance questions. EU rules already require driver drowsiness and distraction-warning systems in new vehicles, while the EU AI Act prohibits emotion inference in workplaces and educational institutions, with limited exceptions.
As AI systems move closer to people and process more sensitive signals, organizations will need to design for privacy and governance at the edge, not add those controls after deployment.
4. Inference Is Becoming The Budget Line
Over the next year, enterprises will mostly pay for inference, and inference never stops. GPU infrastructure was designed for static training jobs, so chips sit partly idle while teams buy more.
Some companies are rightsizing GPU capacity to what each running model needs, across clouds, data centers and chip vendors. GPU utilization is expected to join token spend as a board-level metric.
5. Vertical AI Is Reaching Factories And Travel
Vertical AI is moving from generic assistants toward systems that can act within specific industries and workflows. In manufacturing, agentic systems are increasingly being used to interpret engineering drawings, structure technical data and coordinate multistep processes, with human engineers retaining responsibility for consequential decisions. Research on agentic AI in engineering and manufacturing similarly identifies fragmented data, legacy systems, verification and auditability as major barriers to adoption
Travel presents a similar opportunity, and a similar risk. AI agents can use real-time operational data to handle disruptions such as rebooking, but that requires reliable information about availability, fares, rules and traveler preferences. If the underlying data is wrong, an agent can turn a bad input into a bad action at scale.
6. Agents Are Designing Chips
A chip design startup I advise connects specifications, RTL code, verification and design tools in one closed loop, where agents investigate failures and make bounded, traceable changes. It reports a 100% autonomous pass rate on the RTLLM 2.0 benchmark, versus 40% for GPT-4 alone.
If agents can be trusted with silicon, the bar for governed autonomy everywhere else just went up.
What Leaders Should Do In 2027 And Beyond
• Map shared suppliers and rehearse manual fallbacks.
• Register every agent, yours and third-party, and move each through build, run and govern stages.
• Red-team continuously, and re-score after every model or tool change.
• Retire the voice password for high-value transactions.
• Cap token spend per agent, and measure GPU utilization before buying more.
Final Thoughts
The winners of 2027 and beyond will not necessarily have the most agents, but they will be able to show what each agent can reach, what it was tested against and how to stop it if needed.
Capability got AI into the enterprise. Containment will keep it in critical infrastructure.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
