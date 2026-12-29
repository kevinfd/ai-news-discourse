---
id: "b1e95f538e73bb64"
title: "Show HN: Kalino – A 10 MB open-source alternative to OpenAI Skydive"
url: "https://github.com/anycua/kalino"
link: "https://github.com/anycua/kalino"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-28T20:35:45Z"
published_date: "2026-12-28"
collected_at: "2026-12-29T13:03:43Z"
authors: ["unikcc"]
language: "en"
summary: "Hi HN, two weeks ago, OpenAI released Skydive. It's really powerful and amazing, I think.\nBut it's also expensive. Even people like my friends with a 500 USD plan cannot use it freely. I tried some open-source alternatives, but found they had different problems, so I decided to develop my own. After several days and nights of development on Kalino, I finished a version I thought was pretty good…"
tags: []
orgs: ["OpenAI", "Apple"]
topics: ["models & research", "products & launches", "agents & coding", "search & media"]
content_source: "fulltext"
word_count: 603
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51093831"
score: 20
comments: 2
community: "Hacker News"
---

# Show HN: Kalino – A 10 MB open-source alternative to OpenAI Skydive

GitHub · unikcc · 2026-12-28

English · 简体中文
News · Quick start · Leaderboard · Use cases · Options
Kalino is the open-source Skydive: a voice agent for your computer. Say what you want, and it clicks, types and opens things while you watch. It ranks #1 among open-source Skydive alternatives in SkyBench.
- 🎉 2026-12-28 We released Kalino 0.2.2, with an app window on macOS and Linux and refined engineering. It's faster and more accurate.
- 🏆 2026-12-27 Kalino ranks #1 among open-source Skydive alternatives on both macOS and Linux in SkyBench! 🎉
- 🎉 2026-12-25 We released Kalino 0.2.1. It's faster, more accurate, and can run longer sequences of steps in one go.
- 🎬 2026-12-25 We uploaded a demo video to YouTube, 👉 see Kalino in action.
- 🎉 2026-12-23 We released Kalino 0.2.0, rebuilt in Rust, with Windows support.
- 🎉 2026-12-21 We released Kalino 0.1.0 on PyPI for macOS and Linux, with your ChatGPT plan, an API key or your own server.
- 🌐 2026-12-21 We opened heykalino.com, with the docs.
Kalino runs on Linux (x86_64 and arm64, in an X11 session), on macOS 15+ with Apple silicon, and on Windows (x64). It is one compiled program, with its desktop agent and its speech recognition beside it.
Install it with uv and start it:
uv tool install kalino
kalino
Without uv, one line installs it, and then you run kalino. On Linux or macOS:
curl -LsSf https://heykalino.com/install.sh | sh
kalino
If the terminal cannot find kalino, open a new one and run it there.
On Windows, in PowerShell or cmd:
powershell -ExecutionPolicy ByPass -c "irm https://heykalino.com/install.ps1 | iex"
To install the program into a folder of your choice, in PowerShell:
$env:KALINO_INSTALL_DIR='D:\Kalino'; irm https://heykalino.com/install.ps1 | iex
Then, in a new terminal:
kalino
On a Mac, Kalino is an app in Applications (the installer puts it there): open it like any other app, or run kalino, which opens it. Talk or type in its window, where its settings are too. On Linux, kalino opens the same window where the desktop has WebKitGTK. On Windows, Kalino runs in the terminal, with an icon in the tray.
The first start asks which model to use: your ChatGPT plan, an API key or your own server. It also downloads the voice models (about 1 GB, once), and on a Mac it waits while you grant Kalino four permissions: Screen Recording, Accessibility, Input Monitoring and Microphone. Then just speak. On a Mac, tap Right Command to stop listening, twice to listen again.
Your API keys and your ChatGPT sign-in are kept in two files in Kalino's folder, keys.json and chatgpt.json in ~/.kalino (on Windows %LOCALAPPDATA%\Kalino) or the folder KALINO_HOME names, and only you can read them.
To switch how you sign in, or to log out:
kalino login
kalino logout
The SkyBench leaderboard on December 27, 2026. Perfect scores are ordered by time.
Kalino works in your apps as you would, by clicking and typing. Change the request halfway and it re-plans at once. Say "wait" and it stops. It asks before it sends, deletes or pays.
Kalino listens while it works, so you can change your mind halfway.
Speech is always recognized on your computer, whichever model you use, so your voice never leaves it. When you also run the model yourself, on your own GPU or server, the screenshots, the names of the controls on the screen and your words stay with you too; through an API, they go to that provider. A record of each session stays on your computer for 14 days, in Kalino's runs folder (Settings can move it). More in the docs.
Apache-2.0
