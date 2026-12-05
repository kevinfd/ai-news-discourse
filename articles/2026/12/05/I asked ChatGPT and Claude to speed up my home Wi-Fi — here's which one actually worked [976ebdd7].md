---
id: "976ebdd7e610c679"
title: "I asked ChatGPT and Claude to speed up my home Wi-Fi — here's which one actually worked"
url: "https://tomsguide.com/ai/i-asked-chatgpt-and-claude-to-speed-up-my-home-wi-fi-heres-which-one-actually-worked"
link: "https://tomsguide.com/ai/i-asked-chatgpt-and-claude-to-speed-up-my-home-wi-fi-heres-which-one-actually-worked"
source: "Tom's Guide"
domain: "tomsguide.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-05T07:15:00Z"
published_date: "2026-12-05"
collected_at: "2026-12-05T13:03:50Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "null"
tags: ["AI"]
orgs: ["OpenAI", "Anthropic"]
topics: ["agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 1979
paywalled: false
image: "https://cdn.mos.cms.futurecdn.net/do66t2PGfMHDkbACAxJRik-1920-80.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# I asked ChatGPT and Claude to speed up my home Wi-Fi — here's which one actually worked

Tom's Guide · Amanda Caswell · 2026-12-05

I asked ChatGPT and Claude to speed up my home Wi-Fi — here's which one actually worked
I tested two coding agents to improve my home's Wi-Fi
I work from home, so having fast Wi-Fi is crucial. Until recently, whenever my Wi-Fi slowed, I did what most people do: restart the router, move a little closer to it and hope for the best. I rarely ventured into my router’s settings, partly because I don't know which ones are worth changing and partly because the last thing I want to do is knock my entire family offline. My Fortnite-playing tween would lose it!
But with AI tools now capable of running commands, navigating browsers and troubleshooting technical problems, I wondered whether I could put them to work on my home network instead.
I decided to give ChatGPT and Claude the same assignment: investigate my AT&T Wi-Fi connection, figure out what's slowing it down or even completely drop, and make it faster without spending a penny on new equipment or upgrading my internet plan.
Rather than simply asking each chatbot for generic Wi-Fi troubleshooting tips, I wanted to see how much of the technical work each could handle for me, from running network diagnostics to identifying potentially problematic router settings.
Here's how I set up each AI tool, along with the prompt you can use to try this experiment yourself.
How to give AI access to your Wi-Fi router
There are several ways you can do this, but for this experiment, I'm using the AI companies' coding tools rather than their regular chatbots. Although these tools are primarily designed for software development, their ability to execute commands on a computer makes them useful for troubleshooting everything from sluggish laptops and smart TVs to unreliable internet connections.
The first thing you'll need is your router's IP address. On my AT&T gateway, I can access the administration page by typing it into my browser. Your address may be different depending on your internet provider and equipment.
Sign up to the Tom's AI Guide weekly newsletter summing up all the biggest AI news you need to know. Plus, analysis from our AI editors and tips on how to use the latest AI tools!
If you're using Windows, open Command Prompt, type ipconfig and look for the Default Gateway address under your wireless network connection. On a Mac, open System Settings, select Wi-Fi, click Details next to your connected network and select TCP/IP to find your router's address.
Before you begin, take screenshots of your original router settings, keeping any passwords or access codes private. You'll want a record of what everything looked like before making changes.
How to set up ChatGPT
For ChatGPT, I used Codex, OpenAI's coding agent, which is accessible through the ChatGPT desktop app. Unlike a regular ChatGPT conversation, a local Codex session can execute commands on your computer and investigate your network connection.
Download the ChatGPT desktop app for Windows or Mac.
Sign in to your ChatGPT account.
Select Codex and start a local session in a new, empty folder.
Open your router's administration page in your browser.
Enter the Wi-Fi optimization prompt below and approve the necessary diagnostic commands.
Make sure you're running Codex locally rather than delegating the task to the cloud, since the agent needs to investigate the network your computer is actually connected to
How to set up Claude
Anthropic's Claude Code is another option for investigating your home network. It also has a Chrome integration, which could come in handy when navigating a router's administration page.
Download the Claude desktop app.
Sign in and select the Code tab.
Start a local session using a new, empty folder.
For browser interaction, follow Anthropic's Claude Code for Chrome setup instructions.
Open your router's administration page and enter the same optimization prompt.
The Chrome integration is particularly interesting for this experiment because it potentially allows Claude to navigate the router's settings rather than simply telling you which menus to open
The prompt I used
Whichever agent you choose, use this prompt. I used it for all three:
Act as my home Wi-Fi optimization engineer. Your goal is to improve my Wi-Fi speed, reliability and coverage without purchasing new equipment or upgrading my internet plan.
My router is accessible at [IP address]. Identify its model and investigate my current network configuration, including wireless channel congestion, interference, signal strength, channel width, frequency bands, band steering and potential bandwidth bottlenecks.
Run initial network performance tests and determine whether the problem is with my internet connection, wireless network or individual device.
Identify settings that could improve performance and explain why you recommend changing them. Prioritize changes that are likely to produce measurable improvements.
Ask for my permission before making any changes and retest performance after each approved adjustment.
If you cannot access a setting directly, walk me through changing it myself.
Do not change my Wi-Fi name or password, disable security features, modify firewall settings, expose my router to the internet or perform a factory reset. Do not collect or transmit passwords or other sensitive network information. Let me enter any necessary access codes myself.
How I tested each AI
Internet speeds fluctuate throughout the day, particularly in a busy household like mine, so a single speed test isn't going to tell me whether an AI has genuinely improved my Wi-Fi.
I ran speed tests before and after each AI's adjustments and recording the median download speed, upload speed and latency. I also tested from the same locations around my house to see whether any changes improved coverage in rooms farther away from the router.
Since I have AT&T, I used the company's Smart Home Manager app to compare the speed reaching my router with the speed reaching my device. That helped me determine whether the bottleneck is my internet service or the wireless connection itself. 
Between each AI's attempt, I restored my original router settings so that ChatGPT, Claude and Gemini each get a chance to solve the same problem.
Claude figured out I might be trying to fix the wrong thing
Claude surprised me almost immediately. Rather than diving into my router's settings and suggesting I switch Wi-Fi channels, it ran network diagnostics and came back with an entirely different theory about what was slowing down my internet.
According to its analysis, data travels from my laptop to my router in about 5 milliseconds, even under load. It's the journey from my router to the internet where Claude observed substantially higher latency.
Based on several clues, including my IPv6 address and the results of its network diagnostics, Claude suspected I was using AT&T's fixed-wireless internet service rather than fiber.
What impressed me most was Claude's willingness to tell me what not to change. It recommended leaving my Wi-Fi channels, channel width and band steering alone, reasoning that adjusting those settings was unlikely to deliver a meaningful improvement given the diagnostic results.
Claude did run into a roadblock when it attempted to access my router's administration page. Its browser rejected the gateway's self-signed security certificate, and rather than attempting to bypass it, Claude explained the limitation and asked me to access the page myself, which I ended up doing.
Once I had accessed it manually the agent gave me a list of recommendations ranked by their expected impact, along with specific cellular signal measurements it wanted me to retrieve so it could continue investigating.
ChatGPT gave me homework
After my experience with Claude, I was eager to see whether ChatGPT could uncover something else about my internet connection. Instead, I hit a roadblock almost immediately.
At first, ChatGPT couldn't establish a connection with my AT&T gateway from its environment, which meant it couldn't independently verify my router model or collect meaningful data about my Wi-Fi performance.
Rather than speculate about what might be slowing down my connection, ChatGPT gave me a series of tasks to complete myself. These included running speed tests through AT&T's Smart Home Manager app, retrieving information from my router's administration page and executing commands in Windows PowerShell.
Instead of doing a bunch of manual work, I made sure that I was indeed, running ChatGPT locally. If you run into this snag, I encourage you to double-check. It was, so I re-prompted. On the second try, ChatGPT uncovered many of the same local network clues.
But for me, the real test was whether it could connect those separate data points into a coherent diagnosis — such as recognizing a fixed-wireless setup where cellular reception, rather than Wi-Fi settings, is the true bottleneck.
Yet ChatGPT required me to sort out local execution environments and sandbox permissions before it could inspect the network, making that usability barrier a significant drawback, especially since most consumers shouldn't have to troubleshoot an AI's permissions just to troubleshoot their Wi-Fi.
To its credit, ChatGPT explained how comparing the speed reaching my router with the speed reaching individual devices could help isolate the problem. It was also particularly mindful of privacy, advising me against sharing screenshots that might inadvertently reveal sensitive network information.
ChatGPT even provided a table explaining which problems it would investigate depending on my speed test results. If my phone performed well but my laptop struggled in the same location, for example, it would focus on my laptop rather than my router.
The advice was useful, but there was a noticeable difference in the experience. Claude had already collected enough information to develop a theory about my connection, while ChatGPT needed me to gather that information for it.
For someone who wants AI to take the technical work off their hands, that extra work really matters.
The results
The results from my test show a modest but measurable improvement in download speeds without purchasing new equipment or upgrading the internet plan. It's clear that my device's average download speed jumped from 95 Mbps to 107 Mbps, an improvement of nearly 13%, while the download speed measured at my router increased by approximately 9%. And while this isn't a lot, it is something that's already noticeable. 
If you try this, I recommend running several tests becaues improvement may vary. Internet speeds naturally fluctuate, but from my experiment, there was modest improvement, which, in my opinion, is better than nothing!
Bottom line
I was not expecting this experiment to be so easy and Claude made it practically effortless. Thanks to this test I have now accessed the fiber service. Interestingly enough, we have only had AT&T for about a month and had I not run this test, I wouldn't have even known that I was using AT&T's fixed-wireless internet service rather than fiber. 
If your internet is dragging lately, I highly recommend giving this experiment a try. Both agents can help, but my test proved Claude will do most of the heavy lifting for you.
Follow Tom's Guide on Google News and add us as a preferred source to get our up-to-date news, analysis, and reviews in your feeds.
More from Tom's Guide
Amanda Caswell is the AI Editor at Tom's Guide and one of today’s leading voices in AI and technology. 
A celebrated contributor to various news outlets, her sharp insights and relatable storytelling have earned her a loyal readership. Amanda’s work has been recognized with prestigious honors, including outstanding contribution to media.
Known for her ability to bring clarity to even the most complex topics, Amanda seamlessly blends innovation and creativity, inspiring readers to embrace the power of AI and emerging technologies.
As a certified prompt engineer, she continues to push the boundaries of how humans and AI can work together.
Beyond her journalism career, Amanda is a long-distance runner and mom of three. She lives in New Jersey.
Next Badge:
More Comments/Likes Until Your Next Badge
You must confirm your public display name before commenting
Please logout and then login again, you will then be prompted to enter your display name.
