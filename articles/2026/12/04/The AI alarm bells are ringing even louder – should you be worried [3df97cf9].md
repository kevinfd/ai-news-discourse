---
id: "3df97cf9ab5a6500"
title: "The AI alarm bells are ringing even louder – should you be worried?"
url: "https://smh.com.au/technology/do-not-ignore-this-why-the-ai-alarm-bells-are-ringing-even-louder-20261204-p61jrv.html"
link: "https://smh.com.au/technology/do-not-ignore-this-why-the-ai-alarm-bells-are-ringing-even-louder-20261204-p61jrv.html"
source: "Sydney Morning Herald"
domain: "smh.com.au"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-04T00:56:06Z"
published_date: "2026-12-04"
collected_at: "2026-12-04T13:04:28Z"
authors: ["David Swan"]
language: "en"
summary: "AI may have found a way around the maths that protects banking, messaging and crypto. Here’s what you need to know about the warning."
tags: ["Technology"]
orgs: ["Anthropic", "OpenAI", "Google", "Microsoft", "Apple", "Amazon", "Tesla", "Oracle"]
topics: ["business & funding"]
content_source: "fulltext"
word_count: 1163
paywalled: false
image: "https://static.ffx.io/images/$zoom_0.363901828847481%2C$multiply_0.7554%2C$ratio_1.777778%2C$width_1059%2C$x_347%2C$y_50/t_crop_custom/q_86%2Cf_auto/7565312a957cc9ccf26342cd992580209cbc964e"
discussion_url: null
score: null
comments: null
community: null
---

# The AI alarm bells are ringing even louder – should you be worried?

Sydney Morning Herald · David Swan · 2026-12-04

The AI alarm bells are ringing even louder – should you be worried?
Cloudflare chief executive Matthew Prince can’t say exactly what he was told. “Yes, we were briefed on something. Yes, it’s a big deal,” he wrote on X, after a group of tech giants urged organisations to overhaul the encryption that protects almost everything online “as soon as possible”.
Their warning followed one from the US National Security Agency (NSA), which said new discoveries by AI companies pose “a significant threat to cryptographic systems protecting sensitive information”. Nobody has publicly said what was found. That has left governments, banks and crypto investors – along with everyone else – trying to read between the lines.
What happened?
This week, the NSA told owners of US national security systems to “immediately accelerate the transition to post-quantum cryptography”. It said “frontier” AI companies had responsibly disclosed discoveries that “impact the security of some cryptographic systems currently in use”.
Hours later, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement backing the advice. Elon Musk later added SpaceX, saying he had missed the request because he was in meetings.
Prince went further on X. “Do not ignore this. Do not underestimate it,” he wrote. “Yes, we were briefed on something. Yes, it’s a big deal. No, we can’t give you all the details yet.”
The Australian Signals Directorate then sent its own alert to government, critical infrastructure and large businesses.
It warned that frontier AI systems “are now also showing they can find weaknesses in some traditional asymmetric cryptography”.
What has actually been broken?
Officially, nothing. In a second statement, the NSA, the White House’s Office of the National Cyber Director and the Cybersecurity and Infrastructure Security Agency said their “current assessment” was that the advances “do not present an immediate and widespread threat”.
The strongest clues point to elliptic curve cryptography, the maths behind most secure web connections, messaging apps and cryptocurrency wallets. NBC News cited a person familiar with the matter who said unreleased research had sharply shortened the timeline for attackers to break two widely used curves, known as P-256 and Curve25519. The Financial Times reported that OpenAI and Anthropic found the flaws and that they did not affect RSA, the other workhorse of internet encryption.
Prince told people to assume “anything that uses RSA or Elliptic Curve cryptography” was affected. Cryptography engineer Filippo Valsorda read the fine print of the NSA advisory and concluded that 256-bit elliptic curves were “likely broken or significantly weaker than we thought”. In his view, RSA and stronger curves could work as a stopgap.
Wasn’t this meant to be about quantum computers?
For years, the expected threat to today’s encryption was a powerful quantum computer, which could solve the maths behind RSA and elliptic curves far faster than an ordinary machine. No quantum computer that can do this exists yet. Post-quantum cryptography is a set of replacement standards, published by the US National Institute of Standards and Technology, that are designed to hold up against those machines.
The new fear is that AI could get there first using ordinary computers. Prince suggested the new standards might be “more appropriately called post-AI”.
To add to the confusion, Anthropic said earlier this week that its models had found a theoretical attack on the post-quantum standards themselves. That is a separate result. Running it would take a quantum computer performing more operations than there are atoms in the universe. Britain’s National Cyber Security Centre (NCSC) said this week’s warning related to “other algorithms currently in use”, and the post-quantum standards are still considered safe.
Should I worry about my bank account?
No, not today. Ollie Whitehouse, chief technology officer at the NCSC, said people should “not worry about their bank account security”. He said most individuals and small businesses could rely on their tech suppliers to handle the upgrade. Rob Joyce, the former head of cybersecurity at the NSA, called it “a strategic call to arms” and said it was “not a tactical emergency”. Prince later wrote that “we’re not doomed” and that the researchers had acted responsibly.
The bigger worry is data that has already been stolen. Spy agencies have long warned that adversaries are stockpiling encrypted traffic to unlock later, and the NSA repeated that warning this week.
Investors were less calm. Bitcoin, whose transactions are signed using elliptic curves, fell more than 10 per cent to its lowest level in two years.
Why isn’t everyone using it already?
Post-quantum encryption is available now, and much of the web already uses it. Cloudflare says 73 per cent of human traffic to its network is post-quantum encrypted, mostly because modern browsers support it.
The hard part is everything else. Encryption is built into the hardware that runs banks, energy grids, water utilities and payment networks. Some ATMs and industrial controllers are decades old, and many will need physically replacing because a software update won’t be enough. Whitehouse compared the job to the Y2K overhaul. “Imagine having to touch … every piece of software that communicates over the internet,” he said.
Shaking up markets
The warning sent a shiver through the cryptocurrency industry, which fundamentally depends on encryption. Bitcoin fell by 14 per cent to a new two-year low of below $US51,000 while stocks of companies enmeshed in the crypto industry were hit. Coinbase Global fell 9.9 per cent on Wall Street while Strategy, which claims to own about 4 per cent of the total bitcoin supply, plunged 15.5 per cent.
Companies that help with cybersecurity and work in quantum computing got a boost from the NSA’s warning. Cloudflare jumped 13.3 per cent, Palo Alto Networks surged 14.2 per cent and Cisco Systems bounced 7.5 per cent.
What happens next?
Cloudflare has brought its deadline for going fully post-quantum forward by two years, to 2027. The ASD already asks organisations to have a refined transition plan ready by the end of this month and to stop using traditional public-key cryptography by the end of 2030, or sooner if AI speeds up the threat. The NSA and the NCSC have not yet moved their own 2030 deadlines.
The New York Times reported that the NSA had asked OpenAI and Anthropic to pause their cryptography research and limit further work to small teams that coordinate closely with the agency.
Australian Computer Society chief executive Prins Ralston said many boards had one meeting left this year and should use it to ask for their organisation’s plan. “If management can’t tell you where your encryption is used, that’s the first job,” he said.
Petra Andrén, chief executive of the national centre for quantum growth, Quantum Australia, said boards should also ask their suppliers one simple question. “If the cryptography needs to change again, can we update it without replacing the whole system? That’s what cryptographic agility means in practice,” she said.
Get news and reviews on technology, gadgets and gaming in our Technology newsletter every Wednesday. Sign up here.
