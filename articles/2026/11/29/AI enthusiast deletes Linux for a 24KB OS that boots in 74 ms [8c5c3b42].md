---
id: "8c5c3b42d42afd42"
title: "AI enthusiast deletes Linux for a 24KB OS that boots in 74 ms"
url: "https://tomshardware.com/tech-industry/artificial-intelligence/ai-enthusiast-deletes-linux-to-run-qwen3-on-a-24kb-pure-x86-64-assembly-os-28-000-times-smaller-than-model-system-boots-in-74-milliseconds-runs-llms-up-to-54-percent-faster"
link: "https://tomshardware.com/tech-industry/artificial-intelligence/ai-enthusiast-deletes-linux-to-run-qwen3-on-a-24kb-pure-x86-64-assembly-os-28-000-times-smaller-than-model-system-boots-in-74-milliseconds-runs-llms-up-to-54-percent-faster"
source: "Tom's Hardware"
domain: "tomshardware.com"
source_type: "community"
collector: "hackernews"
date: "2026-11-29T02:49:46Z"
published_date: "2026-11-29"
collected_at: "2026-11-29T13:03:47Z"
authors: ["qtqtqt"]
language: "en"
summary: "AI enthusiast deletes Linux for a 24KB pure assembly OS that boots in 74 milliseconds — bare-metal Qwen3 setup is 28,000 times smaller than standard model, runs up to 54% faster than llama.cpp\nIs your OS getting in the way of your computing? Rebalance your resource use.\nAn intrepid developer has deleted their Linux OS and coded a tiny assembly language bare-metal bootable alternative to run…"
tags: []
orgs: ["Google", "AMD"]
topics: ["search & media"]
content_source: "fulltext"
word_count: 620
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50684534"
score: 27
comments: 8
community: "Hacker News"
---

# AI enthusiast deletes Linux for a 24KB OS that boots in 74 ms

Tom's Hardware · qtqtqt · 2026-11-29

AI enthusiast deletes Linux for a 24KB pure assembly OS that boots in 74 milliseconds — bare-metal Qwen3 setup is 28,000 times smaller than standard model, runs up to 54% faster than llama.cpp
Is your OS getting in the way of your computing? Rebalance your resource use.
An intrepid developer has deleted their Linux OS and coded a tiny assembly language bare-metal bootable alternative to run LLMs. The result is a super-fast standalone system that starts in milliseconds and runs LLMs up to 54% faster. Moreover, Alexey Fateev, AKA alesha-pro on GitHub, has shared his Bare-Metal Bootable Qwen3-0.6B OS in 24 KB of Pure Assembly for other enthusiasts to code-tweak and test.
The compact size of this Multiboot OS binary (asm-llm-os.elf) is remarkable. Weighing in at just 24KB (24,252 bytes), it makes modern operating systems seem gargantuan. However, one must remember that the legendary Commodore 64 worked off a smaller 20KB ROM, which included not only the kernel but also a BASIC interpreter and a character generator.
Fateev says that his Multiboot OS with modern SMP support was written from scratch without Linux, Windows, C, Rust, or libc. Users interact with the new OS via its support for 80x25 character color VGA displays, PS/2 keyboards, and serial communications. Such is the purposeful efficiency of this hand-written NASM assembly language project that it can boot in 74-94 milliseconds directly to its multi-turn chat interface. You're ready to chat with your LLM in the blink of an eye.
While the OS and its carefully honed UI use only a tiny portion of the computer's resources, the OS loads Qwen3-0.6B Q8_0, which weighs in at 649MB. That's something of a lightweight LLM, as many of you will be aware, but it is roughly 28,000 times bigger than the OS that references it. That's good, as you bought your computer to run applications and games – not for running an OS – didn't you?
Turning to performance, this is another area where Fateev's standalone asm-llm-os.elf excels. In some head-to-head benchmarks of the compact new OS vs. the previous Linux install running the same LLM via llama.cpp, the pure assembly-coded OS was up to 54% faster. On the dev's AMD EPYC 7642 system, "4 threads hit 78.89 tok/s vs 51.08 (+54%)." That is the best result, and therefore highlighted, but is not a crazy outlier figure, with even the most modest performance uplift charted at +31% (when using 16 threads).
If you are interested in testing this project, Fateev has shared the full MIT source, ISO builder, and a setup guide at github.com/alesha-pro/llm.asm. Also, if bare-metal operation isn't required, you can test out the Linux-hosted version, which delivers the same basic asm-llm inference binary in just 14KB. That's because 10KB can be saved by removing the code required to boot the system, initialize the processor, keyboard, and monitor I/O, etc.
Download the Tom's Hardware app for up-to-the-minute updates on iOS and Android. Also follow Tom's Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.
Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.
Mark Tyson is a news editor at Tom's Hardware. He enjoys covering the full breadth of PC tech; from business and semiconductor design to products approaching the edge of reason.
- Razzi16 Hugo Nabais said:It's impossible for the OS overhead to be 54% running an LLM. Something is fishy.Running a GUI takes a LOT of resources, plus the OS is extremely stripped-down, it wouldn't include any of the myriad of background services normally running, it may not even have any network capabilities or checking USB ports since he mentioned using a PS/2 keyboard.
Not impossible. Reply
