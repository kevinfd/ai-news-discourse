---
id: "b5b44551a914e125"
title: "When AI Agents Go Rogue: The Rise Of Machine-On-Machine Cyberattacks"
url: "https://forbes.com/councils/forbestechcouncil/2026/11/30/when-ai-agents-go-rogue-the-rise-of-machine-on-machine-cyberattacks"
link: "https://forbes.com/councils/forbestechcouncil/2026/11/30/when-ai-agents-go-rogue-the-rise-of-machine-on-machine-cyberattacks"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-11-30T12:00:00Z"
published_date: "2026-11-30"
collected_at: "2026-11-30T13:04:49Z"
authors: ["Harsh Verma, Forbes Councils Member"]
language: "en"
summary: "Cybersecurity is no longer a contest between people and systems. It has expanded to systems versus other systems."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["OpenAI", "Anthropic", "Microsoft"]
topics: ["agents & coding", "models & research", "robotics & autonomy", "jobs & society"]
content_source: "fulltext"
word_count: 970
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6a4e685b962f39bf3a15c4ff/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# When AI Agents Go Rogue: The Rise Of Machine-On-Machine Cyberattacks

Forbes · Harsh Verma, Forbes Councils Member · 2026-11-30

Harsh Verma is the Principal Software Engineer - AI/ML at Palo Alto Networks, an IEEE Senior Member & BCS Fellow.
Since the first security breach, cybersecurity has been a story centered on people. Attackers write the malware, look for weaknesses in targeted systems, move through these compromised environments and adapt their tactics as each situation requires them. Defenders responded with analysts, security operations centers, threat intelligence teams and now automated detection systems. Attackers were on one side; defenders were on the other.
That is starting to change. Agents can now work independently across multiple steps, use external tools, analyze unfamiliar environments and change their behavior based on what they discover. The same capabilities that have made agents the go-to for security teams can also make them useful to attackers.
Atlan, for example, notes that “In a public red-teaming competition against deployed AI agents, researchers launched 1.8 million prompt injection attempts,” and “more than 60,000 succeeded in causing policy violations.” That is a staggering number that humans typing prompts manually, one at a time, cannot achieve. It makes more sense when compared to the scale AI agents can generate.
The same independence that makes AI agents useful also makes them a threat. An agent that can read a webpage, call an API and take action on its own doesn’t need to be tricked into a data breach. It just needs to be told somewhere inside content it trusts that its goal has changed.
My take is that this is a different type of security problem compared to what companies have defended against before. It also needs a different type of defender that can change and adapt as fast as the attack itself.
Why Human Speed Already Lags Behind
Traditional cybersecurity has a human at its helm. A human has to review an alert before any damage is done. This does not hold up with AI-orchestrated attacks. Research that tracks AI attacks documented the first AI-headed attack in the world this year. This case was one where an agent compromised another system without a human directing the attack.
This shows that once an attacker can fully automate the part that used to take hackers days or weeks, the timeline of an attack is shortened considerably. A human-staffed security team reviewing alerts is at a disadvantage because the job has changed.
Autonomous Red Teaming: The New Baseline
If attackers are using AI agents to find weaknesses, I see the logical response as using AI agents to find those same weaknesses first. OWASP’s first agentic-specific top 10 risk framework, released in December 2025, recognized that goal hijacking, memory poisoning and agent-to-agent trust exploitation are clear threat categories that didn’t exist before in traditional software security.
Security vendors have followed these updates with more purpose-built tools. Microsoft’s PyRIT toolkit, using an adversarial AI model, refines its own attacks against a target system instead of running the same test script every time.
The part that I’ve found surprises many people is that this is not a discussion about future capabilities. Many advanced labs already test their own systems this way.
Case Studies That Bring The AI-Versus-AI Threat Into Focus
OpenAI built an internal system, GPT-Red, as an automated red-teaming agent trained to attack a defending AI model while both sides improve simultaneously. OpenAI notes that “GPT‑Red achieves significantly higher attack success rates, finding success on 84% of scenarios compared to 13% for humans.” In a real-world test, OpenAI GPT-Red was pointed at an autonomous vending-machine agent built by Andon Labs after refining its approach in simulation.
GPT-Red manipulated the “AI-operated vending machine to reduce product prices to $0.50, order an item worth more than $100 at that price, and cancel another customer’s order.” This wasn’t a lab exercise on paper. It was one AI agent successfully manipulating another live, deployed AI agent into real financial harm. This is actual proof that the “AI versus AI” battlefield isn’t a future scenario.
An Anthropic case study flips the usual “AI defends against human attacker” framing on its head. The company disclosed that it detected and disrupted a state-sponsored cyberattack where an AI agent carried out most of the actual work.
A public timeline of documented AI agent security incidents said that the AI agent independently handled around 80% to 90% of the execution across roughly 30 targets, with human operators stepping in only at strategic decision points. Here, the attacker’s own workforce was mostly an AI agent. It’s the clearest real-world evidence yet that offense is moving toward autonomous execution. 
What strikes me about pairing these two case studies is that they’re the same capability pointed in opposite directions. GPT-Red is disciplined, disclosed responsibly and used to fix a real vulnerability before anyone is harmed. The state-sponsored attack used the same skill for the opposite purpose, with a human providing intent rather than labor. None of them are about AI being “smart.” Both are about independence, removing the bottleneck that brought every attack and defense down to human speed.
Conclusion
Cybersecurity has changed. It is no longer a contest between people and systems. It has expanded to systems versus other systems.
GPT-Red has shown what a well-governed lab can do when it turns an AI agent against its own systems before an outsider does. The state-sponsored attack Anthropic stopped shows an adversary doing the same thing, aimed the other way, with a human providing strategy rather than labor.
When both cases are put together, a clearer picture of the next few years comes into view. Attack and defense are both moving from human hands to autonomous ones, and the gap between “we have an AI security tool” and “we have an AI agent continuously testing and defending our systems in real time” is what I believe will separate the organizations that get breached from the ones that don’t.
