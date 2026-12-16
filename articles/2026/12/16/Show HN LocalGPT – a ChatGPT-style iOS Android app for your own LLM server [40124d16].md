---
id: "40124d16157869f7"
title: "Show HN: LocalGPT – a ChatGPT-style iOS/Android app for your own LLM server"
url: "https://github.com/yazinsai/localgpt"
link: "https://github.com/yazinsai/localgpt"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-16T04:35:52Z"
published_date: "2026-12-16"
collected_at: "2026-12-16T13:03:53Z"
authors: ["yazinsai"]
language: "en"
summary: "Chat on iOS and Android. Run the model on your own computer.\nInstall on iPhone via TestFlight · Download Android APK · Download gateway · Setup guide\nI built localGPT because I wanted the ChatGPT experience on my phone with a model running on my own hardware.\nIf you already use Ollama, llama.cpp, LM Studio, or vLLM, you're ready to connect. Other OpenAI-compatible servers work too.\n- Install…"
tags: []
orgs: ["OpenAI"]
topics: ["models & research", "products & launches", "search & media"]
content_source: "fulltext"
word_count: 566
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50914919"
score: 28
comments: 9
community: "Hacker News"
---

# Show HN: LocalGPT – a ChatGPT-style iOS/Android app for your own LLM server

GitHub · yazinsai · 2026-12-16

Chat on iOS and Android. Run the model on your own computer.
Install on iPhone via TestFlight · Download Android APK · Download gateway · Setup guide
I built localGPT because I wanted the ChatGPT experience on my phone with a model running on my own hardware.
If you already use Ollama, llama.cpp, LM Studio, or vLLM, you're ready to connect. Other OpenAI-compatible servers work too.
- Install localGPT on your phone. 
  - iOS · On your iPhone, open the public beta invitation and follow the steps to install TestFlight and localGPT. You can also build from source with Xcode.
  - Android · Download the signed APK for ARM64 phones running Android 7 or newer.
- On your computer, start your model server and load a model. Download the gateway and unzip it. Open a terminal in the extracted localGPT folder or the root of this repository.
- Run the installer with Python 3.9 or newer and a POSIX shell. ./install.sh The installer finds your model server and asks how your phone will reach it. Choose Tailscale or your own HTTPS address for encryption. Plain HTTP on Wi-Fi exposes messages and credentials to anyone who can intercept the traffic.
- Open localGPT and tap Scan QR code. Scan the code in your terminal, or tap Paste pairing link. If prompted, tap Connect. Choose a model and tap Save and start chatting.
Try asking "Write a haiku about a computer humming at home." That's the prompt in the screenshots above.
Already have a server URL?
Skip the gateway. Enter the address your phone can reach, such as http://192.168.1.5:11434, and an API key if required. A trailing /v1 is fine. Tap Connect to see the available models.
Use Settings → Connection to test, change, or remove the connection. The app keeps the key in the iOS Keychain or Android secure storage and sends it only to that server.
Need a new code or help reconnecting?
Each code works once and expires after 10 minutes. Run ./install.sh pair for a fresh code. After restarting your computer, start your model server and run ./install.sh start to bring the gateway back online.
See the gateway guide for custom addresses, API keys, and device revocation.
- Talk hands-free. Dictate a question, listen to a reply, or start a voice call.
- Work with files. Summarize a PDF, ask about a photo with a vision model, or copy code from a streaming reply.
- Find a conversation. Organize chats in folders and search their full text. Memory and Reference past chats are off by default.
- Keep a chat separate. Hold New chat for two seconds. Private chats stay out of regular search and memory learning. Your model server still receives the messages.
Both platforms use the same gateway. See iOS limits for background replies, voice calls and sharing.
You only need a model server to chat. You can add optional services for web search, image generation, Python, and more. External services receive the requests you send them.
Build the Android app · Build the iPhone app · Run the tests · Explore the source
Found a bug? Open an issue with your Android or iOS version, model server, and steps to reproduce it. Leave out keys, pairing links, and private messages. See Privacy for where your data goes.
MIT. The bundled Inter and JetBrains Mono fonts use the SIL Open Font License.
