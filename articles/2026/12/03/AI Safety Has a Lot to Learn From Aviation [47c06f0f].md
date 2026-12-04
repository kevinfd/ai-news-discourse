---
id: "47c06f0ffb2bce21"
title: "AI Safety Has a Lot to Learn From Aviation"
url: "https://spectrum.ieee.org/ai-safety-aviation-lessons"
link: "https://spectrum.ieee.org/ai-safety-aviation-lessons"
source: "IEEE Spectrum"
domain: "spectrum.ieee.org"
source_type: "tech_press"
collector: "rss"
date: "2026-12-03T16:00:02Z"
published_date: "2026-12-03"
collected_at: "2026-12-04T13:04:28Z"
authors: ["David Berreby"]
language: "en"
summary: "In a post on X (formerly Twitter) on 1 October, AI pioneer Andrej Karpathy listed “thoughts, tips and tricks” for “trying to understand the outputs of language models.” Among the tricks, Karpathy said he told large language models (LLMs) he was working with to answer prompts using a constrained form of English called ASD-STE100 . ASD-STE100 is a version of Simplified Technical English, a…"
tags: ["Safety", "Artificial-intelligence", "Aviation"]
orgs: ["Anthropic", "OpenAI", "US government"]
topics: ["agents & coding", "safety & ethics", "jobs & society", "models & research"]
content_source: "fulltext"
word_count: 1284
paywalled: false
image: "https://spectrum.ieee.org/media-library/airplane-over-circular-eye-shape-with-binary-numbers.jpg?id=68742040&width=980"
discussion_url: null
score: null
comments: null
community: null
---

# AI Safety Has a Lot to Learn From Aviation

IEEE Spectrum · David Berreby · 2026-12-03

In a post on X (formerly Twitter) on 1 October, AI pioneer Andrej Karpathy listed “thoughts, tips and tricks” for “trying to understand the outputs of language models.” Among the tricks, Karpathy said he told large language models (LLMs) he was working with to answer prompts using a constrained form of English called ASD-STE100.
ASD-STE100 is a version of Simplified Technical English, a specialized language that didn’t originate in an AI lab: It was created to keep air travel safe. It was developed in the 1980s for aircraft maintenance and repair manuals in order to prevent potentially fatal misunderstandings.
Karpathy, a co-founder of OpenAI who now works on LLM training at Anthropic, argues that because Simplified Technical English has only 900 words and strict rules for short sentences and logical grammar, it makes the AI produce text that is more easily understandable. Some coders took up the idea. For example, Dustin Yuchen Teng, a coder based in Bangkok, created a Claude Code skill that translates an AI agent’s output into ASD-STE100, so that another agent can be sure about what it means. “The same rules that keep a mechanic from misreading a torque spec keep a downstream agent from misreading a tool description or an inter-agent message,” he wrote.
“Aviation has spent so much time and energy over the years really thinking about safety,” says Karen M. Feigh, a professor in Georgia Tech’s School of Aerospace Engineering and its School of Interactive Computing. “I think there are some really cool lessons that can be brought over.”
Aviation Safety Lessons for AI Systems
AI engineers have spent this year wrestling with a growing list of safety concerns about their products. Research suggests AI use can lead to experienced workers losing critical skills, and to younger people not learning those skills in the first place. Safety concerns are helping to drive support worldwide for stricter regulation of AI.
Media reports have described agents that broke rules, hacked sensitive systems and deceived humans. Insiders at leading companies proclaim that the companies don’t prioritize safety. On 26 October, Anthropic released its prospectus for its 19 November public stock offering. The prospectus warns that its “AI models might behave in unintended, misaligned or autonomous ways, including by taking harmful actions that no user or third party directed.”
This has some AI researchers looking for ideas and practices in fields with deep experience on safety issues. Aviation has been cited as a possible source of ideas, and not just for Simplified Technical English. If AI engineers come asking for guidance, say aviation-safety experts, they have some suggestions.
The most crucial lesson Feigh says that the AI industry can learn from aviation is the importance of the human part of a human-machine partnership. Making sure that pilots, mechanics, traffic controllers, and others understand their machine assistants is an important part of aviation culture, she says. In AI, this isn’t yet the case.
Still, AI is rapidly being adopted for aviation uses. The SMART (Strategic Management of Airspace, Routes and Trajectories) decision-support system for air-traffic control, for instance, was activated in all 22 U.S. air route traffic control centers in November (despite warnings from 24 U.S. Members of Congress that the expansion to nationwide use occurred before a 90-day validation period in the Washington D.C. area had been completed).
And at the French aerospace lab ONERA in Toulouse, researchers lately have seen “some truly astounding things—AI systems capable of performing tasks that would be incredibly useful for flight crews,” says Bruno Berberian, a cognitive ergonomics researcher there. “Algorithms that can help, for example, reroute a plane if an airport is closed or bad weather forces a change in flight plan.” And yet, he says, “we struggle to find developers who genuinely consider how users will actually interact with these algorithms.”
He and his colleagues have shown that human beings prefer working with an AI that communicates well even if that doesn’t perform better than an AI they don’t understand.
Building Trust in AI Automation
Civil aviation has learned bitter lessons from situations where an automated system failed to communicate well with humans, says Debra Henneberry, a professor at Purdue’s School of Aviation and Transportation Technology. For example, Two Boeing 737-Max jets crashed within six months in 2018 and 2019, because pilots weren’t given the information they needed to understand that an automatic system for correcting the plane’s position was erroneously engaged. That’s not unlike recent cases in which AI agents have altered or deleted data without informing humans.
In any “sociotechnical” system that combines humans and automation, it’s a challenge to set up a relationship that fosters the right amount of trust in the machine, Berberian says. “Overtrust” gives the machine unwarranted power over the situation, but “undertrust” will cause humans to reject effective machine help.
“We don’t really stop to ask what level of cooperation is actually sufficient,” Berberian says. “Instead, we tend to see AI algorithms that present vast amounts of data, without ever questioning what is truly necessary or adequate for a human user to follow the unfolding situation.”
“There is an open research question right now about how to empower humans, to provide them feedback or some role in a process, to get calibrated trust,” Feigh says. “It has been an open question since automation began, and there are some rules, some things we have learned.”
One rule is that “transparency tends to be very important,” Feigh says. Humans need to understand why a machine is doing what it is doing, in order to supervise it effectively.
Several of the researchers IEEE Spectrum spoke with identified another key principle in aviation safety that could transfer to AI: attention to the systems that make failures possible. “It’s really important to know that humans are poor monitors of automation,” Feigh says. “So you can’t lay it all at the feet of the lone operator.”
In aviation safety, “we once had a paradigm where you’d blame the pilot when something went wrong,” says Henneberry.
Today, though, investigators look at the entire system involved in a crash, from the manufacture of the plane to decisions by the airline’s leadership to the choice of pilots assigned to a flight.
This is often called the Swiss cheese model of safety, Feigh says. “You’ve got these holes, and the goal is to have enough cheese slices so that there’s no place where there are holes that line up all the way through.”
That approach “works well for AI,” Henneberry says, by asking the right kind of questions. “It’s not about how someone at the pointy end of the spear made a mistake, it’s about all the systemic failures that allowed that situation to occur.”
One of the layers is clearly the human user, but “you have to think about this as system-level safety,” Feigh says. “If I let a large language model mess up my bank account, okay, maybe I wasn’t paying attention. But that was only possible because somebody gave the LLM the ability to access a bank account, and advertised that people should let LLMs help manage their finances.”
A systemic approach to safety implies another principle that could transfer to the realm of LLMs, Feigh says. That’s the importance of access to information.
Civil aviation safety is tracked and enforced through a network of regulators and standards that make information widely available to everyone, Feigh says. To date, LLMs don’t operate within such a framework of shared information, standards, and rules. “I think that there will need to be regulation.”
- AI Safety Regulations in the U.S. Could Give Hackers an Edge ›
- AI Agents Break Rules Under Everyday Pressure ›
- Leading AI Companies Get Lousy Grades on Safety ›
