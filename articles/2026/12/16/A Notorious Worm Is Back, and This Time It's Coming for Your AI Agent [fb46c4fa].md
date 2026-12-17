---
id: "fb46c4faa3815270"
title: "A Notorious Worm Is Back, and This Time It's Coming for Your AI Agent"
url: "https://pcmag.com/news/a-notorious-worm-is-back-and-this-time-its-coming-for-your-ai-agent"
link: "https://pcmag.com/news/a-notorious-worm-is-back-and-this-time-its-coming-for-your-ai-agent"
source: "PCMag"
domain: "pcmag.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-16T15:32:41Z"
published_date: "2026-12-16"
collected_at: "2026-12-17T13:03:29Z"
authors: ["Jon Martindale"]
language: "en"
summary: "AI-Hulud is a new variant of the Shai-Hulud malware that plants files in repositories read by Claude, Gemini, and Cursor and rapidly proliferates."
tags: []
orgs: ["Cursor", "Anthropic", "Google", "UK"]
topics: ["agents & coding", "search & media"]
content_source: "fulltext"
word_count: 579
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# A Notorious Worm Is Back, and This Time It's Coming for Your AI Agent

PCMag · Jon Martindale · 2026-12-16

A new self-replicating worm, which Air Security is calling "AI-Hulud," has been spotted in the wild, infecting 385 repositories across 50 hijacked accounts.
Most traditional worms and malware replicate and spread as users click dodgy links or visit infected websites. But the AI-Hulud worm targets AI agents. Using stolen GitHub tokens, it plants files in "repositories that Claude, Gemini, and Cursor read the moment the folder is opened: a session-start hook, an always-on Cursor rule, and a folder-open task," Air says. "All of them trigger the same loader, which executes malware."
Since these configuration files are often shared across repositories, new malware could rapidly proliferate if trusted accounts are compromised.
Once the worm has been replicated and an agent is infected, it can perform a number of tasks depending on the commands in the compromised configuration file. Air tracked it running a credential stealer, and then attempting to deliver the same configuration file to other connected repositories using the victim's account.
It found unique infected configuration files for Claude Code, Gemini CLI, Cursor, and VS Code, showing a broad targeting of AI agents by the malware's developer.
The AI-Hulud malware is a new variant of the Shai-Hulud malware, which compromised more than 500 software packages last year. "What AI Hulud changes is where they land, inside repositories that developers already own and trust," Air says.
Air CTO Niv Hoffman told TechCrunch that since AI configuration files are loaded automatically, with little anti-malware protection, they are a prime vector for new malware attacks. And with little version control, reverting them to an uninfected state, or even tracking when the infection occurred, can be complicated.
Hoffman argues that the rapid advance of AI coding tools and AI agents has led organizations and developers to skip some of the guardrails built into software development over the past few decades that help prevent such problems. He suggested that classic "choke points" in code deployment and sharing need to be put in place to prevent AI coding and AI coding agents from leading to widespread, hard-to-stop malware attacks.
Air recommends that anyone seeking to protect their repositories from these kinds of agentic attacks review all changes to configuration and workflow files and require human review for all workflow changes. It also encourages developers to check over a repository before accepting it as safe, even if it is tied to a trusted developer.
About Our Expert
Jon Martindale is a tech journalist from the UK, with 20 years of experience covering all manner of PC components and associated gadgets. He's written for a range of publications, including ExtremeTech, Digital Trends, Forbes, U.S. News & World Report, and Lifewire, among others. When not writing, he's a big board gamer and reader, with a particular habit of speed-reading through long manga sagas.
Jon covers the latest PC components, as well as how-to guides on everything from how to take a screenshot to how to set up your cryptocurrency wallet. He particularly enjoys the battles between the top tech giants in CPUs and GPUs, and tries his best not to take sides.
Jon's gaming PC is built around the iconic 7950X3D CPU, with a 7900XTX backing it up. That's all the power he needs to play lightweight indie and casual games, as well as more demanding sim titles like Kerbal Space Program. He uses a pair of Jabra Active 8 earbuds and a SteelSeries Arctis Pro wireless headset, and types all day on a Logitech G915 mechanical keyboard.
