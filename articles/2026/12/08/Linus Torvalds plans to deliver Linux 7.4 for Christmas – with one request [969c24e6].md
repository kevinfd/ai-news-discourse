---
id: "969c24e600a3c744"
title: "Linus Torvalds plans to deliver Linux 7.4 for Christmas – with one request"
url: "https://zdnet.com/linux/linus-torvalds-on-linux-kernel-7-4"
link: "https://zdnet.com/linux/linus-torvalds-on-linux-kernel-7-4"
source: "ZDNet"
domain: "zdnet.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-08T13:19:35Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Steven Vaughan-Nichols"]
language: "en"
summary: "He specifically said, ‘I expect everybody to relax over the holidays. Including me.’"
tags: ["Linux"]
orgs: ["Apple", "Google"]
topics: ["products & launches", "business & funding"]
content_source: "fulltext"
word_count: 658
paywalled: false
image: "https://www.zdnet.com/wp-content/uploads/sites/3/12_577b76.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Linus Torvalds plans to deliver Linux 7.4 for Christmas – with one request

ZDNet · Steven Vaughan-Nichols · 2026-12-08

ZDNET’s power user brief
- If all goes well, the next Linux kernel will arrive on Dec. 20th.
- 7.4 adds initial Apple M4 support and accelerates the shift to Rust.
- Then Torvalds wants to have a calm, peaceful holiday season.
Linus Torvalds just released Linux 7.4-rc6. He expects that “if everything continues normally, 7.4 will be released just before Xmas.” The kernel usually goes through seven release candidates. That points to rc7 popping up on Dec. 13 and the final release on Dec. 20.
Torvalds added that the release candidates are “slowly – oh so slowly – starting to shrink.” That said, rc6 is still “way above the historical sizes” and “not a small rc6 release by any means.” Drivers, networking, and self-tests make up most of it. The rest is small fixes for the core VFS, the SMB, Btrfs and XFS filesystems, and the x86, arm64 and parisc architectures. Other than the sheer size, there’s nothing odd here.
Also: Linus Torvalds loses it over a 41,000-line Linux kernel ‘fix’ – then merges it anyway
More from ZDNET
This follows the Linux kernel 7.3’s record-setting merge window of roughly 19,700 commits. Why so many? Torvalds thinks it’s because AI-assisted fixes are becoming part and parcel of normal development. He also said some of the surge may come from people expecting 7.4 to be the next long-term support (LTS) kernel.
They were wrong. Greg Kroah-Hartman said on Nov. 2 that he plans for 7.3 to be this year’s LTS kernel. Indeed, Kroah-Hartman wrote, “If people are trying to ‘force’ stuff into 7.4, that’s the best possible reason to NOT have it be the next LTS release as we have had this happen in the past and suffered greatly for it.”
A leisurely 7.5 merge window
Looking ahead, Torvalds said, “I expect everybody to relax over the holidays. Including me.” He doesn’t expect to do much merging right after 7.4 ships. Torvalds said the next merge window “will be a very leisurely one” and that he expects to “drag my feet because I have family around and other things to do.” So, chill, people!
Torvalds also wants everyone else to get their pull requests ready before Christmas so they can “go into holiday food coma hibernation mode” too. Mind you, he’s always wanted merge-window pull requests to be ready before the window opens. It’s been a rule for over twenty years, albeit one more honored in the breach than in observance. What he doesn’t want is for people to prepare them over the holidays. Anything that misses the cutoff can wait. In his words, “There’s a whole new year coming up, and we’ll have releases that don’t have holidays.”
Linux 7.4 features to expect
So, what can you expect from 7.4 to come down your chimney, or your broadband connection anyway?
For Apple users, the big news is this kernel will add initial Apple M4 and A18 Pro (MacBook Neo) support. Don’t get excited, though. It will be enough to boot to a console, and that’s about it. Most of the features and the GPU still won’t work.
This release will also see Google Tensor 5 support and better support for older ChromeOS devices. The AMDGPU will also gain HDMI 2.1 FRL, FreeSync, ALLM, VRR, and UALink-over-Ethernet support.
Also: Linux Mint 27 arrives soon, and I like it already: New features and other upgrades to expect
For Android developers, the shift to Rust is accelerating. Linux 7.4 completely removes Google’s C implementation of Binder, Android’s inter-process communication (IPC) driver. The Rust Binder driver is now Android’s sole IPC. This marks the first time a major Linux system written in C has been replaced lock, stock, and barrel by its Rust twin. In the pull request, Kroah-Hartman wrote that the Rust version “is stable and will be used going forward in a few billion devices.”
If you haven’t started learning Rust yet, why not start over the holiday break?
