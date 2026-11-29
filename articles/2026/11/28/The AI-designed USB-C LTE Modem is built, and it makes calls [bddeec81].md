---
id: "bddeec819ad45b5d"
title: "The AI-designed USB-C LTE Modem is built, and it makes calls"
url: "https://koppar.ai/blog/lte-modem-bring-up"
link: "https://koppar.ai/blog/lte-modem-bring-up"
source: "Koppar"
domain: "koppar.ai"
source_type: "community"
collector: "hackernews"
date: "2026-11-28T14:06:19Z"
published_date: "2026-11-28"
collected_at: "2026-11-29T13:03:47Z"
authors: ["abijahkaj"]
language: "en"
summary: "All posts\nWe built the LTE modem: it registers on 4G, texts and makes calls\nThe LTE modem Koppar designed from a one-page spec has been built and brought up. It registers on 4G, sends texts and makes calls, and AI agents on the RealPCB benchmark are graded against its layout.\nIn October we published a 4-layer USB-C LTE modem that Koppar designed from a one-page spec: a Quectel EC25-EUX, an…"
tags: []
orgs: []
topics: ["models & research", "agents & coding", "products & launches", "chips & infrastructure"]
content_source: "fulltext"
word_count: 988
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50677822"
score: 47
comments: 38
community: "Hacker News"
---

# The AI-designed USB-C LTE Modem is built, and it makes calls

Koppar · abijahkaj · 2026-11-28

All posts
We built the LTE modem: it registers on 4G, texts and makes calls
The LTE modem Koppar designed from a one-page spec has been built and brought up. It registers on 4G, sends texts and makes calls, and AI agents on the RealPCB benchmark are graded against its layout.
In October we published a 4-layer USB-C LTE modem that Koppar designed from a one-page spec: a Quectel EC25-EUX, an RP2040 acting as a USB sound card for the call audio, a USB hub and a 3.8 V buck, on an 85 × 65 mm board. It reached the front page of Hacker News, and the questions there were fair ones: would it ever be built, and would it work if it were?
It has been built, and it works. The board came back from JLCPCB assembled. We soldered the modules on by hand, and board 2 now works end to end: plugged into a Mac, it registers on the network, sends and receives texts, and places and answers calls with the audio on the computer’s microphone and speakers.
What we tested
The board first, without the module, on 10 and 11 November:
Then with the EC25-EUX fitted and a nano-SIM in, up to 22 November:
To use it every day we wrote Koppar Phone, a menu-bar app for macOS: texts, calls on the computer’s microphone and speakers, voicemail for the calls you miss, and the network in detail. It is in the repository with the firmware and a command line for macOS and Linux.
What went wrong
- The module, soldered by hand. Both boards needed a second soldering pass on the EC25. Board 1’s module now starts but doesn’t show up on USB: its USB pins (69 to 71) need reflowing. Next time the assembler places the module, or we ship a stencil for a hot plate.
- No recovery pads. The design review added pads for the RP2040’s bootloader, SWD and the module’s USB_BOOT, but the boards of this order were made from an export taken before they were added. To force the RP2040’s bootloader we bridged two pins of the flash chip with tweezers while plugging in.
- A warm reset behind the hub. The RP2040 sometimes failed to come back on USB after a warm reset, a known erratum of the chip. The firmware now updates itself over USB and works around it: 22 updates in a row, each back on its own in 5 to 20 s.
- A library bug. The USB stack that ships with the Pico SDK froze the board the second time the computer opened an audio stream. A newer version fixed it.
- Pulling the cable. Rev B cuts the module’s power the moment USB goes away, possibly in the middle of a write to its flash. The software now switches the module off cleanly before you unplug, and before the Mac shuts down. The board itself should hold its power up for a few seconds.
What Koppar did, and what a person did
Koppar designed the board from the spec: the schematic, the parts, the placement and the routing. It passed every check Koppar runs before release. A review against the datasheets then found 12 problems those checks don’t look for, from 35 Ω antenna feeds to a SIM socket facing into the board. Every one was fixed before ordering, and the copper was redrawn by hand. That is the board that works. The design review post has the list, and what we changed in Koppar because of it.
Bring-up adds to that list. Rev C wants real BOOT and RESET buttons, test pads at the module’s control pins, a “module on” LED, a way to sense the cable being pulled, and signed firmware updates. Today Koppar adds test points and recovery pads only when the spec asks for them, so this spec should have asked. The full list is in REV-C.md.
The reference in an AI benchmark
Esuna Labs picked this board for RealPCB, their benchmark of AI agents
laying out real production circuit boards. It is one of the 20 open-hardware example boards in
their repository (task pcb-6b4cc11f313f), and one of four they ran every
model on and show on the benchmark’s page.
Each agent gets the board with its 115 free parts unplaced and nothing routed, and two hours alone in KiCad. Its layout passes only if it is rule-clean and, on every quality measure the grader takes (decoupling loops, the buck’s switch node, ground under the signals, the crystals), no worse than the layout the board’s engineer released by more than a margin. On this board, that released layout is ours: rev B, the one on the desk above. The grader’s reference figures are its 271 vias and its 4.1 mm from the buck to its inductor.
Six frontier models ran it, each at its highest reasoning effort in its lab’s own agent:
Five of the six could not lay it out as well as the board we shipped, including both models at the top of the benchmark’s leaderboard. And they started from the parts and their connections. Koppar started from a one-page spec.
Build one
The design is open hardware (CERN-OHL-P-2.0). The repository has the KiCad project, the Gerbers, the JLCPCB assembly files, the firmware, the host software and the build notes: Koppar-AI/koppar-lte-modem. The EC25 is not on JLCPCB’s assembly line: deselect it when you order, then solder it yourself or send one for the assembler to place. Power it from a USB-C port that gives 3 A.
Sources
- The test results: README and REVIEW.md, “Bring-up results”
- What to change next: REV-C.md
- The October thread: Hacker News
- The benchmark: RealPCB, Esuna Labs (the runs on this board, in the
board picker under the page’s replay) and esunalabs/realpcb
(tasks/pcb-6b4cc11f313f: the task, the grader and its reference figures)
Describe the circuit. Get the board.
See what Koppar does
