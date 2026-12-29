---
id: "6d30b833ec75d5da"
title: "Check if Claude Desktop's hidden device check ran on your computer"
url: "https://github.com/LayoutXML/Umber-Finch-check"
link: "https://github.com/LayoutXML/Umber-Finch-check"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-28T20:36:56Z"
published_date: "2026-12-28"
collected_at: "2026-12-29T13:03:43Z"
authors: ["prototo3"]
language: "en"
summary: "Did Claude Desktop's hidden device check run on your computer?\nMade by Rokas, who is also making Nopular, a free daily game launching on 10 January.\nIn December 2026, LiteLoaderCC found an encrypted module called Umber Finch inside Claude Desktop. Anthropic's servers could unlock it after you signed in, and it could then collect details about your computer. An Anthropic engineer said it was a…"
tags: []
orgs: ["Anthropic"]
topics: ["products & launches", "jobs & society"]
content_source: "fulltext"
word_count: 1113
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51093851"
score: 1019
comments: 342
community: "Hacker News"
---

# Check if Claude Desktop's hidden device check ran on your computer

GitHub · prototo3 · 2026-12-28

Did Claude Desktop's hidden device check run on your computer?
Made by Rokas, who is also making Nopular, a free daily game launching on 10 January.
In December 2026, LiteLoaderCC found an encrypted module called Umber Finch inside Claude Desktop. Anthropic's servers could unlock it after you signed in, and it could then collect details about your computer. An Anthropic engineer said it was a test on some accounts to catch account farms and resellers, that it didn't read chats, and that it has been turned off. Version 20.3155.2 removed it.
This script reads the records Claude Desktop saved on your computer and searches its logs for the line written when the module starts. It then tells you how far the check got: no trace, started, activated, or report accepted by the server. It also lists which affected versions appear in your logs, and when.
Download umber_finch_check.py, read it, then run it with Python 3.9 or newer:
python3 umber_finch_check.py
The script only reads files and doesn't use the network.
The module shipped between 15 and 28 December 2026, in four series: 19.28495.x, 19.39161.0 to 19.39161.7, 19.56994.x, and 20.3155.0 and 20.3155.1. It was removed in 19.39161.8 and 20.3155.2. 20.5529.0 for Windows is also reported to contain it (#7), so a higher number doesn't always mean it's gone. Having one of these versions doesn't mean the check ran.
Sources: SteamDB and ZeroTB looked inside the installers for each series, XenoSpectrum and AI Game Dev traced the first version, and LiteLoaderCC confirmed the removal in 20.3155.2.
This only applies to the Claude Desktop app. If you only use Claude Code in a terminal, which keeps its files in ~/.claude, there's nothing for this script to check.
The app keeps small records in its data folder and writes a log line when it starts the module. The data folder is:
- macOS: ~/Library/Application Support/Claude
- Windows: %LOCALAPPDATA%\Claude-Data or %APPDATA%\Claude, depending on the version
- Linux: ~/.config/Claude
These come from the JavaScript in the macOS builds of the six versions listed below. The only code that starts the module is behind the check for the server's key. The third record is only saved once the final request succeeds.
The script also shows the last saved value of the remote switch (4002574122), which the app keeps in a file called fcache. This is only for information and doesn't affect the result, because Claude overwrites the file and it only shows the most recent value. The script finds out whether the switch was on for you in the past by checking umber-finch.json, which the app only writes when the switch is on for your account.
Finding nothing isn't proof that nothing happened. Logs get rotated and records can be deleted. The server also doesn't always ask for the values stored in the second and third records, so a missing file doesn't rule out a report.
The app logs the same "worker forked" line for its other helpers. If your logs cover an affected version and show other helpers starting in that period, but not this one, it probably didn't run then. The script tells you whether your logs are good enough to say that.
I downloaded the six main affected macOS versions and used Claude to read the code in app.asar, without running the apps.
Uptodown lists the same hashes for 20.3155.1 and 19.39161.4.
In all six versions, the code shows:
- the names of the three records, where they're saved, and when each one is written
- that only one place starts the module, and it stops early if the server hasn't sent a key
- that starting the module logs [umber-finch] worker forked, using the same code that logs the app's other helpers
- that umber-finch-3.json is only saved after the final request succeeds
- that the remote switch is saved in fcache, and which value the app reads to decide if it's on
On my Mac, the logs did show other helpers starting while I had an affected version, so that kind of line does get logged in practice.
- It found no trace on my Mac. People have reported that it found the check ran on their computers, including on macOS (#2) and Windows (#1). In both of those, the file and log times match what the code does. I can't verify these reports independently.
- I didn't run the old app or watch it create these records. What they mean comes from reading the code.
- I've only run it on a Mac. Other people have run it on Windows and Linux (#5). I haven't read the code of an affected Windows or Linux build.
- I haven't read the code of minor builds such as 19.28495.0, 19.39161.0 or 20.3155.0.
- It can't tell you what was in a report.
If it finds something on your computer, please open an issue with the output. Remove your username from the paths first, and don't post the record files themselves, because they can contain keys and a hash of your account ID.
python3 -m unittest
Run this from the project folder. On Windows, use py instead of python3. The tests use made-up files, and you don't need them to use the script.
This script builds on other people's research:
- LiteLoaderCC and WildVariable found the check, decrypted the module and made it public. Their detailed report also describes some of the local records and the remote switch.
- B1anYu audited the app's telemetry and described all three local records.
- Kingy AI matched the module on a Mac to the Windows one, and looked for signs that it had run there.
- Sulat traced the module back to a Linux release from 15 December.
Thanks also to the people who helped test and improve the script:
- MatthewPDingle and DeltaCorvi tested it on Windows and helped fix it there.
- KingNeville reported another affected version.
- ablears, shshshEBAS, jimmykl, romanboy, copperlynx, NPap0 and everyone else who shared their results in the issues.
If I've missed someone, please open an issue.
- BleepingComputer: Anthropic removes Claude app system scanner after privacy backlash
- Tom's Hardware: Anthropic disables hidden Claude Desktop device-inspection test
- The Next Web: Anthropic removes a hidden Claude check that scanned some computers
- Decrypt: Users find 'spyware' in Claude Desktop. Anthropic calls it a test
- XDA: People are accusing Claude of spying on their computers
- Hacker News discussion
This project isn't affiliated with Anthropic.
Everyone gets the same daily question. Give a popular answer and you're out, so you dodge the obvious one. So does everyone else.
It's free and launches on Sunday 10 January. Get early access to play before then.
