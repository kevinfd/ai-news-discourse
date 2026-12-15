---
id: "710d937fee9b8169"
title: "Linus Torvalds’ advice for US devs: ‘Ignore that LLM noise’ until at least 2027"
url: "https://zdnet.com/business/torvalds-linux-7-4-rc7-kernel-update-christmas"
link: "https://zdnet.com/business/torvalds-linux-7-4-rc7-kernel-update-christmas"
source: "ZDNet"
domain: "zdnet.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-14T18:03:24Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Steven Vaughan-Nichols"]
language: "en"
summary: "Linux 7.4-rc7 is a whopper, and it’s still on track for Christmas, according to the head penguin."
tags: ["Enterprise Software"]
orgs: ["Google", "Apple"]
topics: ["products & launches", "agents & coding"]
content_source: "fulltext"
word_count: 603
paywalled: false
image: "https://www.zdnet.com/wp-content/uploads/sites/3/torvalds-shrug.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Linus Torvalds’ advice for US devs: ‘Ignore that LLM noise’ until at least 2027

ZDNet · Steven Vaughan-Nichols · 2026-12-14

ZDNET’s power user brief
- We’re still on track for a Christmas Linux kernel release.
- It will include early support for Apple M4 and A18 chips.
- Torvalds encourages developers to take the holidays off.
In Linus Torvalds’ latest announcement to the Linux Kernel Mailing List (LKML) on Sunday, Dec. 13, the head penguin said, “So there’s nothing particularly surprising here. And that obviously includes the ‘it’s not surprising at all that it’s a big rc7’.”
Also: Linus Torvalds loses it over a 41,000-line Linux kernel ‘fix’
This release candidate (rc) includes many small fixes. He continued, “There are various small random fixes everywhere, and I suspect that the vast majority of them were for things that were pointed out by various AI tooling.”
More from ZDNET
Torvalds added that he hadn’t tried to do the stats, so readers should “take that with a grain of salt.” In his words, the fixes are “lots of random small edge cases, often in setup/teardown ordering etc.”
As usual, he noted, the changes are mostly drivers, plus some filesystem work in SMB and FUSE. There’s also some core kernel and networking work, along with the usual self-tests and documentation updates.
Linux 7.4 itself adds initial Apple M4 and A18 Pro support, although it’s only enough to boot to a console. This version also adds Google Tensor 5 support and AMDGPU improvements. It completely removes Google’s C implementation of the Android Binder driver, leaving the Rust version as the only one.
That aligns with Torvalds’ earlier comments. When he released rc6, he said the candidates were “slowly — oh so slowly — starting to shrink” but were still “way above the historical sizes.”
Still on schedule
“So we’re still on track,” Torvalds wrote. The kernel normally goes through seven release candidates, so the final 7.4 should arrive on Dec. 20, just before Christmas, and that means, pay attention, Linux developers: You should get your “ducks in a row before the holiday season starts, and just take the season off.”
If your code isn’t ready for the merge window, you should “just admit it, and then let it go.” His reasoning: “If it didn’t happen before the holidays, it sure as hell shouldn’t happen during the holidays.”
Also: I tried 3 popular Linux tiling window managers
He also told maintainers to ignore automated review output over the holiday break: “Just ignore that LLM noise for the season — just delete it. No need to feel guilty about ignoring it. The machines will happily repeat it endlessly later anyway; you’re not missing anything important.”
Earlier, Torvalds had said the Linux 7.5 merge window would be “a very leisurely one.” He said he would take his time “because I have family around and other things to do. I expect everybody to relax over the holidays. Including me.”
The bottom line for power users
In a postscript, Torvalds said US developers shouldn’t treat the holidays as “two days around Christmas day.” He wrote, “It’s two weeks, for chrissake! Take some lessons from Europeans for a change.” He added that “August does not exist in the work calendar and nobody should get anything done late December and the first few days of January.”
Also: I’ve used countless Linux distros, but Pond made me fall in love in minutes
What are American workaholics to do? Take it easy for once and relax. It won’t kill you. No, really it won’t! Mind you, I write this as someone who’s on a holiday cruise and has already written nine stories so far while on “vacation,” so do as Torvalds says, not as I do!
