---
id: "096a17ef3e7d28ff"
title: "Apple just patched a zero-day flaw tied to targeted attacks – update ASAP"
url: "https://zdnet.com/tech/apple-ios-27-3-1-zero-day-patch"
link: "https://zdnet.com/tech/apple-ios-27-3-1-zero-day-patch"
source: "ZDNet"
domain: "zdnet.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-22T14:59:22Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["Lance Whitney"]
language: "en"
summary: "All Apple users should install the latest update to patch a serious security flaw. Here’s why."
tags: ["iOS"]
orgs: ["Apple", "OpenAI"]
topics: ["products & launches", "policy & regulation"]
content_source: "fulltext"
word_count: 539
paywalled: false
image: "https://www.zdnet.com/wp-content/uploads/sites/3/Apple-ios-2731-update.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Apple just patched a zero-day flaw tied to targeted attacks – update ASAP

ZDNet · Lance Whitney · 2026-12-22

ZDNET’s power user brief
- Apple’s latest OS update patches a serious security flaw.
- The flaw may have been exploited in certain targeted attacks.
- The update is aimed at a range of products and OS versions.
Apple has squeezed in an end-of-year update to fix a serious zero-day security vulnerability that may have already been exploited in targeted attacks. Though the exploit typically impacts high-profile individuals, all Apple users will want to grab this latest OS update.
Released on Dec. 21, the update affects a host of products and OS versions, specifically the following:
- iOS 27.3.1 and iPadOS 27.3.1
- iPadOS 26.7.5
- iOS 18.7.13 and iPadOS 18.7.13
- iPadOS 17.7.12
- MacOS Golden Gate 27.3.1
- MacOS Tahoe 26.7.5
- MacOS Sequoia 15.8.5
- MacOS Sonoma 14.8.10
- tvOS 27.3.1
- WatchOS 27.3.1
- WatchOS 26.6.2
- VisionOS 27.3.1
- HomeView Software Version 27.3.1
- HomePod Software Version 27.3.1
How and why you should get the update
The process for installing the update varies slightly based on the product. On an iPhone or iPad, for example, head to Settings, select General, and then tap Software Update. Follow the steps to download and install the latest update.
More from ZDNET
Looking at iOS/iPadOS 27.3.1 specifically, the update contains only three security fixes. One patches a flaw that allowed an attacker with privileged network access to spy on network traffic. Another resolves a bug in which a website could determine your IP address even with Apple’s Privacy Relay enabled. But it’s the third one that raises alarm bells.
Also: My 6 favorite iPhone Shortcuts – now that iOS 27.3 makes them easier to create
Classified as CVE-2026-145459, this one patches a vulnerability related to SQLite databases, which Apple and app developers use to manage data on your iPhone or iPad. When you back up your device, Apple’s MobileBackup component incorporates those databases. With this flaw, an attacker could create a malicious SQLite database that gets included in the backup and thereby compromises the device.
In its advisory, Apple said that it was aware of a report that this flaw may have been exploited in an extremely sophisticated attack against specific targeted individuals on versions of iOS before iOS 27.3. However, you still need the iOS 27.3.1 update to protect yourself.
Apple also credited Maddie Stone of OpenAI and Bill Marczak of The Citizen Lab at the University of Toronto’s Munk School for discovering the vulnerability. Researchers at The Citizen Lab have often found security flaws in iOS and Apple’s other systems. Organizations like NSO Group exploit those flaws in spyware campaigns against government officials, political activists, journalists, and other high-profile individuals. In this case, though, Apple didn’t provide any details as to the nature of the reported attacks.
Bottom line for power users
Though you may not be the main target of the exploit and the resulting attacks, you should still update your device ASAP. That’s because such targeted attacks can easily expand to become more widespread or include other types of exploits. Plus, the update patches the two other flaws, which can affect individual users and businesses. Safeguarding the personal information on your phone is always important, and these updates protect you from the latest vulnerabilities.
