---
id: "f43a7e12809449f9"
title: "Hackers spent just $200 using AI to steal thousands of Visa and Mastercard payment cards, including CVVs"
url: "https://tomsguide.com/computing/online-security/hackers-spent-just-usd200-using-ai-to-steal-thousands-of-visa-and-mastercard-payment-cards-including-cvvs"
link: "https://tomsguide.com/computing/online-security/hackers-spent-just-usd200-using-ai-to-steal-thousands-of-visa-and-mastercard-payment-cards-including-cvvs"
source: "Tom's Guide"
domain: "tomsguide.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-04T22:03:39Z"
published_date: "2026-12-04"
collected_at: "2026-12-05T13:03:50Z"
authors: ["Scott Younker"]
language: "en"
summary: "<p>Scott Younker is the West Coast Reporter at Tom’s Guide. He covers all the latest tech news, including phones, computing and more. He’s been involved in tech since 2011 covering everything from cameras and swimming pool equipment to the latest gaming consoles and smart TVs. He is on a seemingly never ending hunt to build the easiest to use home media system. </p><p>Before Tom’s Guide, Scott…"
tags: ["Online Security", "Computing", "Internet"]
orgs: ["UK", "Google"]
topics: ["search & media"]
content_source: "fulltext"
word_count: 932
paywalled: false
image: "https://cdn.mos.cms.futurecdn.net/dGi2qgNJddp7MiHV59mQRJ-1920-80.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Hackers spent just $200 using AI to steal thousands of Visa and Mastercard payment cards, including CVVs

Tom's Guide · Scott Younker · 2026-12-04

Hackers spent just $200 using AI to steal thousands of Visa and Mastercard payment cards, including CVVs
More than 20 banks were hit too
Security researchers uncovered an AI-enabled hacking operation that exposed thousands of credit cards and CVV security codes across multiple countries and more than 20 banks. Surprisingly, the attack reportedly cost less than $250 for AI tools that aren't normally meant to be used for hacking.
The report comes from SOCRadar (via The Register), which claimed it found an exposed server belonging to a threat actor in November. The server contained 737,793 unique card numbers, 400,250 of which were unexpired. Of the unexpired cards, 184,965 came with security codes (CVV).
Most of the exposed cards come from banks in the UK and Spain, though affected banks are also in Australia, Canada, Ireland, and Lithuania. Included in the exposed data was some personal information, that along with payment information, could be used for follow-up fraud and cyberattacks.
Customers of Barlays of UK were the worst affected with the most total number of valid payment card numbers, over 4,217 included matching CVVs.
Other affected UK banks include Bank of Scotland, HSBC, Lloyds, Nationwide, National Westminster, Santander and TSB, as well as fintech banks Bunq, Monzo, Revolut and Starling.
How the hackers got in
Apparently, it's not totally the banks' fault for the exposed data. Rather the attacker went after a payment gateway in the UK, a payment orchestration platform in Spain, and a payment aggregator in Russia. This trickled down to at least five more organizations.
According to SOCRadar, the attacker's tools were on the server including Strix and Cairn. Both are AI-powered cybersecurity frameworks that are meant to automate vulnerability discovery, penetration testing and exploitation. In this case, those same tools were used to find vulnerabilities in the payment platforms and then exploit them.
Get instant access to breaking news, the hottest reviews, great deals and helpful tips.
Apparently, Strix found 105 bugs, three of which were considered critical and 13 high severity. The attackers identified the most vulnerable flaws and then used Cairn to break in and exfiltrate data.
"Instead of manually searching for vulnerabilities, the operator simply instructed the agent with a single prompt," the researchers wrote. "Operating about $3 per target on average, Strix autonomously handled reconnaissance, flaw discovery, and exploit verification.
In total, the attack cost $230.03 to use 7.44 billion tokens.
SOCRadar stressed that the banks themselves were not breached and that a finite number of actual organizations were successfully hit despite the broad attack.
That said, we have yet to see or find any statements from any banks on this issue and HSBC is already in the midst of dealing with a credit card skimmer attack that also hit CNN and Zoom.
Preventable and what you can do
Fortunately, it seems the attack could easily be prevented in the future.
"Where the operator did succeed, the causes were familiar and preventable with existing controls: Default signing keys, trivial database passwords, live credentials in public repositories and SDK samples, SQL injection, and unauthenticated payment callbacks. Targeting processors multiplied the impact of these basic failures."
As for those of you who might have had your data exposed by this attack, you should actively monitor your credit card and other financial statements for signs of fraud. If you find something, you'll want to request the bank freeze your credit card or other associated cards. Fraud alerts can also be set up with your bank or card provider.
Consider enabling multi-factor authentication and changing any passwords for affected accounts. It's good to refresh your passwords from time to time anyway.
Investing in one of the best identity theft protection services is something to consider after a breach in an organization you utilize too. These services can help you recover your identity after a crisis as well as get back any funds lost to fraud.
Since personal information and card data were exposed, be on the lookout for targeted phishing attacks trying to coax even more valuable information out of you. They will likely arrive via email, but could also come as a phone call, text message or in your mailbox. Thus, you’re going to want to be very cautious when dealing with unsolicited messages both in the real world and online.
Finally, to see if your personal or financial information was truly exposed try using a data leak checker. HaveIBeenPwned is one of the most popular ones but Cybernews has one too as do many cybersecurity companies. You just enter your email address and then these services will let you know if it and your other credentials have shown up online where they shouldn’t.
Follow Tom's Guide on Google News and add us as a preferred source to get our up-to-date news, analysis, and reviews in your feeds.
More from Tom's Guide
Scott Younker is the West Coast Reporter at Tom’s Guide. He covers all the lastest tech news. He’s been involved in tech since 2011 at various outlets and is on an ongoing hunt to build the easiest to use home media system. When not writing about the latest devices, you are more than welcome to discuss board games or disc golf with him. He also handles all the Connections coverage on Tom's Guide and has been playing the addictive NYT game since it released.
Something to share? Send secure tips on Signal: scyo1.55.
Next Badge:
More Comments/Likes Until Your Next Badge
You must confirm your public display name before commenting
Please logout and then login again, you will then be prompted to enter your display name.
