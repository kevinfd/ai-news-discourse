---
id: "38eb6d9ac8bfcb46"
title: "This Android 17 privacy feature protects your AI activity, but only for some users"
url: "https://engadget.com/2340242/android-17-privacy-feature-only-for-some-users-ai-seal"
link: "https://engadget.com/2340242/android-17-privacy-feature-only-for-some-users-ai-seal"
source: "Engadget"
domain: "engadget.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-15T16:15:00Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Luke James", "staff@engadget.com (Luke James)"]
language: "en"
summary: "AI seal locks personal AI data in a hardware vault."
tags: ["AI", "Google", "Cybersecurity"]
orgs: ["Google", "Apple", "OpenAI", "Anthropic"]
topics: ["chips & infrastructure", "agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 852
paywalled: false
image: "https://www.engadget.com/img/gallery/this-android-17-privacy-feature-protects-your-ai-activity-but-only-for-some-users/l-intro-1796766540.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# This Android 17 privacy feature protects your AI activity, but only for some users

Engadget · Luke James, staff@engadget.com (Luke James) · 2026-12-15

This Android 17 privacy feature protects your AI activity, but only for some users
AI seal locks personal AI data in a hardware vault.
Google's AI seal, which it calls Android's "next-gen enclave for on-device AI," is the space where your phone's AI software is supposed to keep everything it knows about you. Information from emails, messages, calendars and even what you get up to across apps is locked away in a part of the phone unreachable by Android, with Google saying it remains that way even if the OS is compromised. Google announced AI seal in May alongside its new Android 17 and Gemini Intelligence features, the latter of which can act on your behalf and handle multi-step tasks. Like always, there's a catch: Gemini Intelligence only runs on phones with 12GB of RAM or more.
That unfortunately excludes Google's Pixel 10a, which has just 8GB of RAM. When Gemini Intelligence came to the Pixel 10 series in early November, the 10a was left out of the update (even though the phone's price had already increased by $100 to $599). Additionally, on phones that do meet the RAM requirement for the full Gemini Intelligence suite, AI seal will only protect what stays on the device. Plenty of Gemini features are processed off-device, on Google's servers, no matter how much memory you have in-hand.
What is AI seal?
AI seal is partially built on the protected Kernel Virtual Machine hypervisor. This is essentially a management system that sits underneath the OS and blocks off some of the phone's memory, meaning Android can't read it. Within that space, Google says it plans to host three things: protected local databases, on-device inference and AI agents. Meaning, AI seal will eventually hold your personal information alongside the AI models that read it and the AI agents that act on it.
Google has given the example of an assistant checking your schedule and summarizing it inside a vault. From there, only the final summary gets handed back to Android. For now, Google is just rolling out the protected local database, with the models and agents still on its to-do list. The company also hasn't said which phones will feature AI seal yet, and the only silicon with confirmed support at the time of writing is MediaTek's Dimensity 9600 Pro, with Qualcomm's Snapdragon chips to follow.
Meanwhile, Gemini Intelligence requires a qualifying processor, 12GB of RAM or more, and support for Google's on-device Gemini Nano models. The Pixel 10a has the same Tensor G4 chip and 8GB of RAM as the Pixel 9a, a combination that Android Central found can't run Google's main Gemini Nano models. That consequentially rules out on-device features like notification summaries and Pixel Screenshots, but Google has filled some of the gaps with cloud-based features like Gemini Live. Interestingly, every Pixel since the Pixel 6 supports the visualization framework that AI seal is built on. At least on paper, the 10a's problem is insufficient memory rather than security hardware; Google promises it'll be updated until 2033 but hasn't said whether any Gemini Intelligence features will reach it in that time.
What AI seal doesn't cover
Whenever you ask the Gemini app something, that conversation is handled on Google's servers, where AI seal can't protect it. According to Google's Gemini privacy hub, your Gemini activity is kept for 18 months by default, and even with Keep Activity switched off, chats stick around for 72 hours. Screen automation, which can direct Gemini to order food or book rides for you, takes screenshots of what's showing in the app while it works, and if your History is on, these can be accessed by trained Google employees for review and improvement purposes. On the Pixel 10 and Galaxy S26, those tasks play out in a virtual window on your phone, but whatever happens in that window is also processed in the cloud, out of AI seal's purview.
Google does have a more private way of handling that kind of cloud processing. Private AI Compute, which launched in November 2025, runs Gemini models on sealed servers that Google says even it can't access. The system works much like Apple's Private Cloud Compute, where your iPhone checks that Apple's servers are running unaltered code before it sends anything. It's not yet known whether screen automation uses Private AI Compute.
Otherwise, the general advice is to assume that AI services like ChatGPT, Claude and Gemini offer near-zero privacy. There are multiple open, legal channels to your chat records, whether they're accessed by a company or investigative agency. Local AI models that run through tools like Ollama keep everything on your computer, but they're nowhere near as capable.
AI seal in Android 17 protects the data that your phone's AI features keep on-device, as long as your phone qualifies, while anything you send to Gemini falls under Google's cloud policies instead. Google says it'll soon add a view to Android's Privacy Dashboard showing which AI assistants were active and which apps they used in the past 24 hours, and you can already turn off individual Gemini Intelligence features as you prefer.
