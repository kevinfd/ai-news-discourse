---
id: "a1f8023fea98a0f8"
title: "Happy Linux 7.4 release to all who celebrate: What’s inside"
url: "https://zdnet.com/tech/linux-7-4-release-torvalds"
link: "https://zdnet.com/tech/linux-7-4-release-torvalds"
source: "ZDNet"
domain: "zdnet.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-21T13:35:56Z"
published_date: "2026-12-21"
collected_at: "2026-12-22T13:03:44Z"
authors: ["Steven Vaughan-Nichols"]
language: "en"
summary: "Linus Torvalds has released the new, extra-large Linux 7.4 kernel. Now he wants maintainers to take the holidays off."
tags: ["Linux"]
orgs: ["Apple", "Google", "Intel"]
topics: ["products & launches", "chips & infrastructure", "agents & coding"]
content_source: "fulltext"
word_count: 853
paywalled: false
image: "https://www.zdnet.com/wp-content/uploads/sites/3/Linux-7.4-release-holidays-penguin.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Happy Linux 7.4 release to all who celebrate: What’s inside

ZDNet · Steven Vaughan-Nichols · 2026-12-21

ZDNET’s power user brief
- As Linus hoped, we have a fresh new Linux kernel under our Christmas tree.
- Linux 7.4 includes early support for Apple M4 and A18 chips.
- With that done, Torvalds wants developers to take some time off until the new year.
The Linux 7.4 kernel is here, bringing early Apple M4 and A18 Pro support and replacing Google’s C-based Android Binder driver with Rust. On Dec. 20, via the Linux Kernel Mailing List (LKML), Linus Torvalds announced that the eagerly anticipated release has arrived.
“A pretty big final week to cap off a big release (and not surprisingly, linux-next implies that the next release will be big too),” he wrote. “Nothing particularly scary, just ‘more of the same’, so no reason to delay the 7.4 release.”
Also: 3 lightweight Linux desktops for beginners with older PCs – plus a bonus pick
More from ZDNET
AI, for better or worse, brought in nearly 24,000 non-merge changesets from nearly 3,500 contributors, and more than 1,000 of them were first-time contributors. The merge window alone pulled in almost 19,800 commits, the largest in kernel history.
Linux 7.4 arrives right on time
The Linux 7.4 release landed on the date Torvalds had signaled for weeks. As I reported when he shipped 7.4-rc6, he’d said then that “if everything continues normally, 7.4 will be released just before Xmas.” A week later, with rc7, he wrote, “So we’re still on track.”
Such smooth sailing hasn’t always been the case. Post-holiday releases, such as February 2026’s Linux 6.19 and January 2024’s Linux 6.7, were both delayed for a week. Still, that’s nothing like 2018’s Linux 4.15 release, which had to cope with Intel’s disastrous Meltdown and Spectre security foul-up and was delayed by three weeks.
Also: Linus Torvalds’ advice for US devs: ‘Ignore that LLM noise’ until at least 2027
Torvalds said the final week “was dominated by drivers (networking and gpu as usual)” and some late KVM fixes and related self-tests. “But there’s various random noise elsewhere too.” In other words, it’s been business as usual.
As Torvalds wrote, “there’s nothing particularly surprising here. And that obviously includes the ‘it’s not surprising at all that it’s a big rc7.'” He also said he suspected “the vast majority” of its small fixes “were for things that were pointed out by various AI tooling.” He added that he hadn’t tried to do the stats, so readers should take that “with a grain of salt.”
What’s new in Linux 7.4
Linux 7.4 includes initial Apple M4 and A18 Pro-based MacBook Neo support. However, the Apple support is bare-bones. You can boot to a console, and that’s about it. Most features and the GPU still won’t work. Give it time: Full M4 and A18 support will come, but not anytime soon.
Apple, as usual, doesn’t support Linux development on its M and A processors at all. So you can blame Apple, not the hard-working Asahi Linux developers who manually reverse-engineer Apple’s chips. The recent Gravity Linux fork, however, uses AI to speed up the process. It has made more progress in getting Linux to run on M4 processors, but we’re still a long way from running work-ready Linux on M4 hardware.
Also: Want to run lightweight local AI? This Linux distro requires no GPU
Google’s C implementation of the Android Binder driver is also gone. The Rust version is now the only one. This is the first time a major Linux subsystem written in C was replaced wholesale by a Rust equivalent.
In addition, the new kernel adds support for lazy preemption and proxy execution in sched_ext schedulers, the steal-time-based governor for virtual-machine scheduling, improved loop verification for BPF programs, the TCP ROCCET congestion-control algorithm, and many fixes.
Attention Linux kernel developers: Take some time off
Looking ahead, the merge window for the next Linux kernel 7.5 opens Monday, Dec. 21. But don’t rush to get your pull requests in until the new year. Torvalds really wants to take time off. As he wrote in the 7.4 release, “Everybody should take a few weeks off, and my own timing will be ‘in between holiday stuff. We’ll see how that all goes.”
He’d been saying this for a while this holiday season, and maintainers seem, he said, to largely do what he asked.
Also: 7 simple Linux tweaks I always make on new laptops – and why
“I’m happy to report that a lot of people really have sent in a lot of the pull requests early as asked for. I’ve got about a hundred pull requests already pending in my mailbox, but I’ll be merging them randomly.”
So take some time off. Torvalds is, and you should too.
The bottom line for Linux power users
Android developers are, for now, the people most affected by Linux 7.4. They’ll need to start getting up to speed on Rust. Eventually — and I don’t mean anytime soon — Linux-on-Mac fans will finally get Linux running properly on Apple’s latest silicon. It’s possible AI could cut that time down considerably, but even with AI, reverse-engineering closed hardware is never easy.
