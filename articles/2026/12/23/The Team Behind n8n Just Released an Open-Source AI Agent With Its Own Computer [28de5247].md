---
id: "28de5247f8ffcb47"
title: "The Team Behind n8n Just Released an Open-Source AI Agent With Its Own Computer"
url: "https://kdnuggets.com/the-team-behind-n8n-just-released-an-open-source-ai-agent-with-its-own-computer"
link: "https://kdnuggets.com/the-team-behind-n8n-just-released-an-open-source-ai-agent-with-its-own-computer"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-23T15:00:00Z"
published_date: "2026-12-23"
collected_at: "2026-12-24T13:03:37Z"
authors: ["Abid Ali Awan"]
language: "en"
summary: "Discover Nod, an open-source personal AI assistant from the team behind n8n, and learn how to set it up with GLM-5.4, connect your applications, and automate everyday tasks."
tags: []
orgs: ["Google", "OpenAI", "Anthropic", "Mistral", "DeepSeek"]
topics: ["models & research", "agents & coding"]
content_source: "fulltext"
word_count: 1662
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/awan_team_behind_n8n_released_opensource_ai_agent_computer_1.png"
discussion_url: null
score: null
comments: null
community: null
---

# The Team Behind n8n Just Released an Open-Source AI Agent With Its Own Computer

KDnuggets · Abid Ali Awan · 2026-12-23

The Team Behind n8n Just Released an Open-Source AI Agent With Its Own Computer
Discover Nod, an open-source personal AI assistant from the team behind n8n, and learn how to set it up with GLM-5.4, connect your applications, and automate everyday tasks.
What if your AI assistant had its own computer and browser, remembered what mattered to you, and handled everyday tasks without constant prompting? I recently discovered Nod, an open-source personal AI agent developed by the team behind n8n. What makes it particularly interesting is that you can connect it to your everyday applications, customize it to your needs, and even power it with your preferred local or proprietary AI model.
Although Nod is still experimental, it is completely open source and free to try. In this article, we will explore what Nod offers, how to get started with it using GLM-5.4, and some interesting tasks you can automate with it.
What Is Nod?
Nod is a standalone personal AI agent developed by n8n Labs, a team within n8n that experiments with ideas outside its core automation platform.
Unlike n8n, where you typically build automation workflows by connecting different nodes, Nod allows you to describe what you want to accomplish in natural language. It then plans the task, selects the appropriate tools, and executes the necessary steps on your behalf.
Nod runs tasks inside its own isolated computing environment, where it can browse websites, execute commands, work with files, and interact with connected applications. It also maintains long-term memory, learns your preferences, and remembers how it completed previous tasks so that it can perform them more efficiently in the future.
You can connect Nod to your everyday applications, such as Gmail, Google Calendar, Slack, and Notion, or extend its capabilities through Model Context Protocol (MCP) servers, APIs, and command-line tools. Your files, memory, and saved credentials are stored locally, although your chosen AI provider receives the information needed to complete tasks.
Nod is completely open source under the Apache 2.0 license and supports both local and proprietary AI models. You don't need an existing n8n account or installation to use it. You can download the desktop application, self-host it on your own server, or build it from source using the GitHub repository.
Key Features of Nod
1. Its Own Computer and Browser
Nod comes with an isolated Linux workspace and a Chromium browser. It can execute terminal commands, write and run scripts, analyze data, and generate documents within its own environment.
Having its own browser also means that Nod can interact with websites that don't offer APIs or MCP servers. It can navigate websites, fill out forms, sign into accounts, download files, and extract information.
For example, you could ask it to research the latest AI models, collect their API pricing, and generate an Excel spreadsheet comparing them.
2. Application Integrations
Nod integrates with popular applications such as Gmail, Google Calendar, Google Drive, Slack, Notion, and Linear.
It uses Composio for many of its integrations, but you can also connect external MCP servers, HTTP APIs, and command-line tools to extend its capabilities.
One particularly interesting integration is with n8n itself. You can connect your existing n8n instance and ask Nod to build, test, modify, and execute automation workflows using natural language.
3. Persistent Memory and Self-Learning Skills
Nod remembers your preferences, instructions, routines, and important details across conversations. You can view, edit, or delete its memories directly from the settings.
What makes Nod even more interesting is its ability to learn skills from experience. When it completes a complex task, it can save the procedure, including the steps it followed, the problems it encountered, and how it resolved them.
The next time you ask it to perform a similar task, it can reuse that skill rather than figuring everything out from scratch. It can even update its learned skills when a website or application changes.
Nod also comes with built-in skills that provide specialized instructions for different types of tasks.
4. Proactive Assistance and Scheduled Tasks
You don't always have to initiate a conversation with Nod. Its optional proactivity engine can monitor your emails and calendar, identify things that require your attention, and prepare relevant information or drafts.
You can also schedule recurring tasks using natural language and receive updates through Telegram or WhatsApp.
For example, you could ask:
Every morning at 8 AM, review my calendar and unread emails, identify important tasks for the day, and send me a summary on Telegram.
For scheduled tasks and background work to run, the computer or server hosting Nod must remain active.
5. Freedom to Choose Your AI Model
Nod supports more than 30 AI providers, including OpenAI, Anthropic, Google, Z.ai, Mistral, DeepSeek, and OpenRouter.
You can also connect locally hosted models through Ollama, LM Studio, vLLM, or llama.cpp. The documentation recommends using models with tool-calling capabilities and a context window of at least 64,000 tokens.
If you already have a ChatGPT Plus or Pro subscription, you can connect your existing account to Nod.
Nod also lets you monitor API spending, review the cost of individual tasks, and set a monthly spending limit for supported API models.
6. Security, Privacy, and Human Approval
Giving an AI agent access to your personal applications and browser comes with security concerns. Nod addresses this through its Trust and Vault systems.
The Trust system checks proposed actions against your instructions and permissions. If an action falls outside what you have authorized, Nod asks for your approval.
The Vault uses AES-256 encryption to store website credentials and payment details. Nod can enter these credentials into websites without exposing their raw values to the language model.
You can also review its actions, sign-ins, and spending through the Usage section.
In its internal evaluations, conducted using GPT-6.1 Sol, Nod achieved:
- 98% task completion across 678 test runs
- Zero observed unauthorized actions across those runs
- 93.2% memory recall accuracy on LongMemEval-S
- Zero successful memory injections across 216 WhisperBench tests
These results are promising, but Nod is still a research preview, and its reliability depends partly on the AI model you choose.
Getting Started With Nod
In this section, you will install Nod, configure it with GLM-5.4, and connect your everyday applications to build your own personal AI assistant.
1. Installing Nod
The easiest way to get started is by downloading the desktop application from the official website.
Nod is available for Windows, macOS, and Linux, with Linux support currently in preview. You can also download the installers directly from the GitHub releases page.
The desktop application automatically downloads and prepares its computing environment, so you don't have to manually configure Docker or install development tools. On Windows, Nod requires WSL 2 to run its workspace and browser.
Alternatively, you can build Nod from source or self-host it using Docker.
2. Connecting GLM-5.4
For this tutorial, we will use GLM-5.4 from Z.ai. It offers a one-million-token context window, native vision capabilities, and tool calling, making it a good choice for agentic tasks.
First, visit the Z.ai platform and generate an API key.
Launch Nod and follow the initial setup process. When asked to connect an AI model, search for Z.ai and select it from the list of supported providers.
Enter the API key you generated earlier and select GLM-5.4 as your primary model. You can also use GLM-5.3-Flash as a lighter and more affordable model for scheduled tasks and background work.
Complete the remaining setup steps. Once the computing environment is ready, you can start interacting with your personal AI assistant.
3. Connecting Your Applications
Click the Apps button in the left sidebar to explore all the available integrations.
You can start by connecting Gmail, Google Calendar, and Notion, allowing Nod to access your emails, manage your schedule, and work with your documents. You can gradually extend its capabilities by connecting additional applications and MCP servers.
You can also open the Channels section to connect Telegram or WhatsApp. This allows you to interact with Nod, assign tasks, and receive updates directly from your phone, as long as the computer running Nod remains active.
Nod also lets you securely store website credentials and credit card details in its encrypted Vault. However, since Nod is still experimental, I would recommend not storing highly sensitive credentials or payment information there for now.
4. Setting Up Voice Interaction
Navigate to Settings → Voice & audio to configure voice interaction with Nod.
You can use OpenAI, OpenRouter, or ElevenLabs for speech-to-text and text-to-speech capabilities. Nod also offers free, locally hosted speech models powered by Whisper and Kokoro.
Once configured, you can send voice messages and receive spoken responses, making the experience more like interacting with a personal assistant than a traditional AI chatbot.
Your personal AI assistant is now ready. You can start giving it tasks, creating recurring schedules, and exploring what it can do with your connected applications.
Final Thoughts
Even though Nod is still experimental, I haven't encountered any issues installing it, connecting my applications, or running tasks. I think that says a lot about the experience of the team behind n8n.
That said, I haven't spent enough time with Nod to fully evaluate its reliability. Perhaps a week or two of using it as my daily personal assistant will give me a better understanding of its strengths and limitations.
For now, I am impressed with how easy it is to set up and customize. If you have been looking for an open-source personal AI assistant that gives you more control over your data, tools, and AI models, Nod is definitely worth trying.
Abid Ali Awan (@1abidaliawan) is a certified data scientist professional who loves building machine learning models. Currently, he is focusing on content creation and writing technical blogs on machine learning and data science technologies. Abid holds a Master's degree in technology management and a bachelor's degree in telecommunication engineering. His vision is to build an AI product using a graph neural network for students struggling with mental illness.
