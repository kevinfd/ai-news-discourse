---
id: "4ab762b8e3ff42a8"
title: "5 Fun Projects to Build Over the Holiday Break (Claude Code + Local Models)"
url: "https://kdnuggets.com/5-fun-projects-to-build-over-the-holiday-break-claude-code-local-models"
link: "https://kdnuggets.com/5-fun-projects-to-build-over-the-holiday-break-claude-code-local-models"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-24T13:00:00Z"
published_date: "2026-12-24"
collected_at: "2026-12-24T13:03:37Z"
authors: ["Kanwal Mehreen"]
language: "en"
summary: "What can you build with Claude Code over the holidays? How about your own AI podcast generator, investment research team, or murder mystery game? Here are 5 fun projects to try during the break."
tags: []
orgs: ["Anthropic", "Alibaba", "US government"]
topics: ["models & research", "agents & coding", "search & media", "products & launches"]
content_source: "fulltext"
word_count: 1085
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/5-Fun-Projects-to-Build-Over-the-Holiday-Break-Claude-Code-Local-Models.png"
discussion_url: null
score: null
comments: null
community: null
---

# 5 Fun Projects to Build Over the Holiday Break (Claude Code + Local Models)

KDnuggets · Kanwal Mehreen · 2026-12-24

5 Fun Projects to Build Over the Holiday Break (Claude Code + Local Models)
What can you build with Claude Code over the holidays? How about your own AI podcast generator, investment research team, or murder mystery game? Here are 5 fun projects to try during the break.
Introduction
This year, one of our most popular series was "5 Fun Projects," which you can find on my author profile here. So we thought, why not end the year with a holiday edition? Something you can work on during the break instead of your usual projects. For this one, all you need is Claude Code and local AI models. You can use either Ollama or LM Studio. So, let's get started.
1. Turn Any Article Into a Podcast
A lot of people prefer listening to content rather than reading it because it's just more convenient. You might also be familiar with NotebookLM's Audio Overview feature, and this project is similar. To make a local version, you can use Claude Code to build a simple application that takes articles or PDFs as input. Use a local large language model (LLM) like Qwen to turn the content into a conversation between two podcast hosts, Kokoro to generate their voices, and FFmpeg to combine the audio clips. You can literally build it as a web app or even a browser extension, with options to customize voices, podcast length, language, conversation style, and more.
Resources:
- Build a NotebookLM-style audio overview using local models (YouTube tutorial)
- Open Podcast (GitHub project using Ollama and Kokoro)
2. Build a Multi-Agent AI Investment Research System
With 2027 around the corner, I have noticed that more people are taking an interest in managing their finances and investing, but getting started can be exhausting. There are financial statements, company news, historical prices, and so much more to go through. So, why not build your own team of AI financial analysts?
Use Claude Code and LangGraph to build agents that analyze financial statements, historical prices, and company news. You can have one agent take a bullish position and another argue against it. Then bring in a risk analyst to review both sides and prepare a final report. You can use the same local model with different prompts for each agent and access financial filings through SEC EDGAR. To make it more interesting, add backtesting using historical data or paper trading so you can test strategies without risking real money. Keep it educational rather than using it to trade real money : ))
Resources:
- Build a multi-agent investment research application with Ollama, LangGraph, and Streamlit (YouTube tutorial)
- TradingAgents (multi-agent financial research framework)
- AI Hedge Fund (backtesting and paper-trading inspiration)
- Fiduciary Qwen3 4B GGUF (a finance-focused local model to experiment with)
3. Build an AI-Powered Real-World Scavenger Hunt
I wanted to include at least one project that gets you out of your chair XD
How about building a game that asks you to find random objects around your house? Like a scavenger hunt, but with an AI judge. Use Claude Code to build an app that captures images with OpenCV or a browser camera API, sends them to a local vision model, and awards points when the model verifies that the challenge has been completed. You can run Moondream or Qwen3-VL locally using Ollama (ollama run qwen3-vl:4b). Follow Ollama's vision documentation for image inputs. Add timed rounds, harder challenges, multiplayer scoring, and retries for incorrect model predictions.
Resources:
- Building a local AI vision agent with OpenCV, Ollama, and Gemma (YouTube tutorial)
- Local vision model application with Ollama and Streamlit (GitHub starter project)
4. Build an Automated Educational Video Studio
Sometimes a short animation makes a complex concept much easier to understand. So, here's an idea. What if you could enter a topic like "gradient descent" and get a complete animated educational video?
Use Claude Code to build a pipeline where a local LLM generates the script and scene descriptions, Kokoro generates narration, Whisper produces subtitles, and FFmpeg assembles everything. For animations, use Manim for mathematical concepts (a community-maintained version of the animation engine behind 3Blue1Brown's videos), HyperFrames for HTML-based motion graphics, or Remotion for React-based videos. Start with a short explainer and predefined scene templates, then automate template selection and review the generated content for accuracy.
Resources:
- Making motion videos with Claude Code and HyperFrames (YouTube tutorial)
- Explainer Video (Claude Code skill for narrated educational animations)
- Claude Video Skills (local rendering and voiceover workflow)
5. Build a Local Large Language Model Detective Game
I wanted to end this series with something that is both fun and educational. My husband loves murder mysteries, and I know a lot of people enjoy solving them too. So, why not build your own?
Build a murder mystery game where players interrogate AI-powered suspects, present evidence, and look for contradictions. Use Claude Code to generate a game with separate agents for each suspect, giving them different personalities, motives, private memories, and alibis. A single local LLM can play all the characters using different system prompts. Keep the actual solution in a hidden database so the mystery remains consistent. Start with a text-based Streamlit or Gradio application, then add procedurally generated cases, an interactive evidence board, suspect pressure meters, and voices using Kokoro or Piper.
Resources:
- Alibi (AI interrogation game featuring individual suspect personalities and pressure mechanics)
- AI Detective Game (interactive AI-generated murder mystery)
- Dynamic non-player character dialogue using local LLMs and text-to-speech (YouTube tutorial)
Wrapping Up
I tried to include a bit of everything in this list. You can play around with speech and vision models, experiment with multi-agent workflows, or build something completely different like your own detective game. And you don't have to build everything from scratch.
If you're short on time, just pick whichever project sounds the most fun to you. Hopefully, by the end of the holiday break, you'll have something interesting to share rather than just another AI wrapper.
Happy building, and happy holidays!
 
Kanwal Mehreen is a machine learning engineer and a technical writer with a profound passion for data science and the intersection of AI with medicine. She co-authored the ebook "Maximizing Productivity with ChatGPT". As a Google Generation Scholar 2022 for APAC, she champions diversity and academic excellence. She's also recognized as a Teradata Diversity in Tech Scholar, Mitacs Globalink Research Scholar, and Harvard WeCode Scholar. Kanwal is an ardent advocate for change, having founded FEMCodes to empower women in STEM fields.
