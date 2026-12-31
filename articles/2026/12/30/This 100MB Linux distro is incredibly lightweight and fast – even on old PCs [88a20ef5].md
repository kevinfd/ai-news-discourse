---
id: "88a20ef594a2c7b3"
title: "This 100MB Linux distro is incredibly lightweight and fast – even on old PCs"
url: "https://zdnet.com/tech/slitaz-lightweight-linux-distro-100mb-usb"
link: "https://zdnet.com/tech/slitaz-lightweight-linux-distro-100mb-usb"
source: "ZDNet"
domain: "zdnet.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-30T19:00:03Z"
published_date: "2026-12-30"
collected_at: "2026-12-31T13:03:24Z"
authors: ["Jack Wallen"]
language: "en"
summary: "SliTaz delivers a fully functional Linux desktop that you can even carry around on a USB drive."
tags: ["Linux"]
orgs: ["Google"]
topics: ["agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 910
paywalled: false
image: "https://www.zdnet.com/wp-content/uploads/sites/3/slitazhero.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# This 100MB Linux distro is incredibly lightweight and fast – even on old PCs

ZDNet · Jack Wallen · 2026-12-30

ZDNET’s power user brief
- SliTaz is a lightweight, easy-to-use Linux distro.
- Install it to a USB drive with persistent storage for Linux on the go.
- The free OS ships with the bare minimum of apps, yet remains useful.
SliTaz is a tiny Linux distribution. Coming in at only 100 MB, this full-featured operating system can run from a USB drive — very quickly, mind you — or be installed on a machine that couldn’t possibly run a version of Windows later than XP.
Also: 3 lightweight Linux desktops for beginners with older PCs
SliTaz is available in two variants: a desktop under 100 MB and a server that’s a scant 30 MB. The OS ships with the bare minimum of apps, yet remains useful. The core desktop version ships with the Cocon desktop, the tazinst installer, the spk package manager, and a settings app, all of which were written by the SliTaz developers.
More from ZDNET
I installed SliTaz as a virtual machine to see how it would fare as a desktop OS and came away impressed. Although I wouldn’t adopt it as my daily workstation, I’ve now burned it to a USB flash drive to carry around, in case I need to boot Linux on a non-Linux machine.
What is SliTaz?
SliTaz is a high-performance operating system, built on the Linux kernel and open-source software, and designed to be lightweight without slighting desktop functionality. You might expect a 100MB OS would be stripped down to almost nothing, but the ISO that includes Firefox ESR is packed with apps like a file manager, image viewer, terminal, USB writer, a text editor, media player, email client, system monitor, screenshot tool, a VNC viewer, and more.
Also: I’ve used countless Linux distros, but Pond made me fall in love in minutes
After installing SliTaz, I decided not to install any more apps to see how well it would handle my typical tasks. I could install the apps I would normally use (via the SliTaz Packages app), but I wanted to see what it was like to stick with just the basics.
The first thing I noticed was a slight bug: when clicking buttons, links, or selecting checkboxes, the cursor had to be in exactly the right place; otherwise, no action would be registered. This could be a product of running SliTaz as a virtual machine. Eventually, I got used to being precise with my mouse, and all was well. I opened Firefox, logged into Google Drive, and started writing this article. I then set up my primary email account in the Pli Email Client, and used it to read and compose email.
Up to this point, my only beef with SliTaz was the dark mode, but even that was easily addressed in the Cocon Ctrl app (accessed via the Settings icon in the upper-right corner).
Also: 8 Linux myths that are preventing you from switching
As I expected, I had no problems using Firefox in SliTaz. I even took screenshots, as needed, with the handy Take A Screenshot app. So far so good. I accessed my invoicing server and went through my usual workflow.
That nagging cursor
After a while, that nagging cursor issue did begin to bother me. Yes, I could click whatever was necessary, but I had to be very precise. Highlighting text for formatting was a different issue altogether, as it caused problems several times (such as highlighting and deleting text). I poked around in the settings app and found nothing to help with cursor accuracy. I then shut down the VM and restarted it. To my surprise, the reboot fixed the cursor issue.
On a side note, when installed as a VM or on a spare machine, SliTaz boots in about 3 seconds.
Taking it a bit further
Next, I decided to create a bootable Linux USB drive and see how well SliTaz would run from RAM. It took a bit longer to boot this way, but it was still faster than most OS boots. As for general usage, it not only ran incredibly fast but also performed like a champ. Apps opened immediately; I encountered zero problems; I was online in seconds; and I enjoyed my usual workflow.
But what if you want persistence? SliTaz ships with an app for that. There’s the SliTaz installer that allows you to create a live USB key with a persistent /home directory. How do you do this if you’re already running SliTaz from a USB drive? Insert a second USB drive and install to that.
I recommend downloading the SliTaz ISO onto the filesystem of the USB drive you’ve booted and using that as the source (you’ll be prompted for it in the GUI installer). That installation will take about 3 minutes; once it’s finished, you can then boot with the new USB device and a persistent /home directory. Save any file in the /home/tux directory, and it will still be there after a reboot.
The bottom line for power users
The primary audience for SliTaz consists of two use cases: you have a very old PC you want to use, or you need a lightning-fast, dependable Linux distro you can carry with you that boots on any PC. Power users can benefit from both use cases. Not only does this make SliTaz very flexible, but when you combine that with its speed and ease of use, it’s something every power user should carry around with them.
