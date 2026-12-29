---
id: "c538aec0e84cc4d9"
title: "Anthropic removes hidden Claude Desktop module after spyware allegations"
url: "https://cnbctv18.com/technology/anthropic-removes-hidden-claude-desktop-module-after-spyware-allegations-20062038.htm"
link: "https://cnbctv18.com/technology/anthropic-removes-hidden-claude-desktop-module-after-spyware-allegations-20062038.htm"
source: "CNBCTV18"
domain: "cnbctv18.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-28T23:25:00Z"
published_date: "2026-12-28"
collected_at: "2026-12-29T13:03:43Z"
authors: ["CNBCTV"]
language: "en"
summary: "Anthropic removed a hidden device-scanning module from Claude Desktop after user backlash over privacy concerns and unauthorised system data collection."
tags: []
orgs: ["Anthropic"]
topics: ["agents & coding", "products & launches", "policy & regulation"]
content_source: "fulltext"
word_count: 1109
paywalled: false
image: "http://www.bing.com/th?id=ONUT.zBoRaK4IFY74pDYZWjLoqQ&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Anthropic removes hidden Claude Desktop module after spyware allegations

CNBCTV18 · CNBCTV · 2026-12-28

Anthropic removes hidden Claude Desktop module after spyware allegations
- Edited bySudarsanan M
- Published OnDec 29, 2026 | 12:55 IST
- Last Updated OnDec 29, 2026 | 12:55 IST
Anthropic said the device-scanning feature was a limited test to identify fake account networks and people reselling Claude access.
Anthropic has removed a hidden module from its Claude Desktop app after users raised concerns about the software collecting information about their computers without their knowledge. The module, which was found in both Windows and Mac versions, checked several details about a user's device.
People called it spyware, while the company said it was testing a way to identify people misusing Claude accounts.
The issue came to light after a developer investigated the desktop app and its network activity. The developer, known as WJZ_P, said the investigation began after several of their Claude accounts were banned earlier this month.
On Christmas Day, the developer examined the Windows version of Claude Desktop and found an encrypted file named umber-finch.bin. The file was decrypted through Anthropic's servers around 30 seconds after a user logged into the app.
The developer later shared the findings on GitHub. According to the report, the module made 153 system queries when run offline on Windows and generated a report containing 136 fields.
These included details about hardware identifiers, TPM keys, antivirus software, Windows Defender, BitLocker and active network ports. It also checked whether the device was using a virtual machine or proxy. The module counted keyboard and mouse activity over a five-second period, but did not record the actual keys pressed.
Following the backlash, Anthropic removed the module and related code from the Windows and macOS versions of Claude Desktop. The changes were included in version 20.3155.2, released on Monday.
Addy Osmani, an engineer working on Claude Code at Anthropic, confirmed the development in a post on X. "This was a test on some Claude Desktop accounts to help us catch account farms and people who resell access to Claude, which is against our policy. It didn't read your chats and we've turned off the test," Osmani wrote.
This was a test on some Claude Desktop accounts to help us catch account farms and people who resell access to Claude, which is against our policy.
It didn’t read your chats and we’ve turned off the test. We’ll share more about how it works if we decide to make this part of our abuse prevention. — Addy Osmani (@addyosmani) December 27, 2026
In another post, Osmani said he was not involved in introducing the changes and had pushed for the test to be switched off.
"I was not involved in the set of changes here being made, but did push for them to be turned off as soon as I learned about them today. I've asked that we hold a higher bar in the future. Genuinely care about developers having a good experience with us," he wrote.
@RayRaywko @WildVariable01 I was not involved in the set of changes here being made, but did push for them to be turned off as soon as I learned about them today. I've asked that we hold a higher bar in the future. Genuinely care about developers having a good experience with us.
— Addy Osmani (@addyosmani) December 28, 2026
Nadim Kobeissi, director of Symbolic Software, also criticised Anthropic's explanation that the module did not read users' chats. He said checking conversations was not the main concern, as users had already given Claude permission to access them.
"Your conversations with Claude are quite possibly the only thing on your computer that you've explicitly invited Claude to read in the first place!" he wrote.
A developer reverse-engineering Claude Desktop discovered an encrypted module, innocuously codenamed Umber Finch, which Anthropic could remotely unlock approximately thirty seconds after login.
Anthropic would like to reassure you that the encrypted device scanner it shipped inside Claude Desktop didn’t read your conversations with Claude. What’s so absurd about this defense is that your conversations with Claude are quite possibly the only thing on your computer that you’ve explicitly invited Claude to read in the first place! Umber Finch can retrieve your Windows username, unique machine identifier, hardware fingerprint and the date you installed your operating system. It could inventory your CPU, GPU, motherboard, BIOS, hard drives, monitors and audio devices. It could determine whether your screen was locked, how long you’d been idle, whether your laptop was running on battery power and how many keyboard and mouse events occurred inside Claude’s window over a five-second interval, without recording the actual keystrokes. It could inspect your antivirus status, disk encryption, Secure Boot configuration and, for reasons that remain a source of considerable personal fascination, whether you’d activated Windows. It could enumerate open ports, inspect your DNS and proxy settings and determine whether you’d taken measures to block Anthropic or its tracking infrastructure on your own machine. And, in a particularly damning touch, it could detect the presence of tools you might use to investigate what Claude itself was doing. Consider the asymmetry here. Anthropic had equipped its software to discover whether you were scrutinizing it. You had to reverse-engineer its software to discover that it was scrutinizing you. Following the discovery, Anthropic’s Addy Osmani confirmed that the company had been conducting a limited experiment aimed at detecting account farms and resellers, and that the experiment had since been disabled. He then offered this magnificent specimen of corporate prose: “We’ll share more about how it works if we decide to make this part of our abuse prevention.” If we decide. You’ve already shipped the code. You’ve already conducted the experiment. You’ve already made somebody’s personal computer a participant in it. And apparently, whether those people are entitled to a fuller explanation of what you did depends on whether you decide you’d like to do it again. This is the company that has made an entire corporate identity out of its supposedly exceptional commitment to safety, transparency and the responsible exercise of technological power. The company that publishes elaborate treatises on the dangers of autonomous systems pursuing objectives their operators neither understand nor explicitly authorized. Perhaps, before undertaking the formidable intellectual challenge of aligning artificial superintelligence with human values, Anthropic might devote an afternoon to aligning its fucking desktop application with the reasonable expectations of the person who owns the computer. — Nadim Kobeissi (@kaepora) December 28, 2026
"It could determine whether your screen was locked, how long you’d been idle, whether your laptop was running on battery power and how many keyboard and mouse events occurred inside Claude’s window over a five-second interval, without recording the actual keystrokes," Kobeissi added.
