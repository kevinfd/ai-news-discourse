---
id: "7e2e2ecb5adf23df"
title: "NSA Urges 'Immediate Transition to Post-Quantum Cryptography.' Big Tech Firms Say They're On It"
url: "https://pcmag.com/news/nsa-urges-immediate-transition-to-post-quantum-cryptography-big-tech-firms"
link: "https://pcmag.com/news/nsa-urges-immediate-transition-to-post-quantum-cryptography-big-tech-firms"
source: "PCMag"
domain: "pcmag.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-03T15:58:48Z"
published_date: "2026-12-03"
collected_at: "2026-12-04T13:04:28Z"
authors: ["Rob Pegoraro"]
language: "en"
summary: "It looks like an AI model found vulnerabilities in some widely used encryption standards, but whoever knows the details isn’t sharing them yet."
tags: []
orgs: ["Anthropic", "OpenAI", "Google", "Microsoft", "Apple", "Amazon", "Oracle", "US government"]
topics: ["policy & regulation", "models & research"]
content_source: "fulltext"
word_count: 1115
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# NSA Urges 'Immediate Transition to Post-Quantum Cryptography.' Big Tech Firms Say They're On It

PCMag · Rob Pegoraro · 2026-12-03

Something has the National Security Agency spooked enough about the longer-term security of some widely deployed encryption standards to advise that developers and operators of defense- and intelligence-critical systems "immediately accelerate the transition to post-quantum cryptography."
The NSA's announcement, posted Wednesday afternoon, doesn't specify the vulnerability but does credit unnamed AI models with finding bugs that had escaped human attention.
"Frontier SI companies have engaged with the US government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use," the statement reads, abbreviating the "super intelligence" phrase that the Trump administration has adopted. "This threat, alongside the existing concerns about quantum computing, presents a significant threat to cryptographic systems protecting sensitive information."
Post-quantum cryptography upgrades the complex math used in current encryption, which, at least until Wednesday, had been considered unfeasible to decrypt in any reasonable time with current hardware but could someday be unwound with quantum computing's potentially much more powerful processing.
The NSA post repeats earlier warnings that adversaries are already harvesting encrypted data to decrypt once quantum computers exit laboratories and become less fragile in their output.
"If your data will still be valuable in three years, an adversary can afford to be patient," Michael Leland, field CTO at the security-management firm Island, said in an email. "A breakthrough in cryptography can reach backward in time, making traffic they record today readable years from now."
The National Institute of Standards and Technology released PQC standards in August 2024, and many applications already support them; an Anthropic study released Monday confirmed their durability against any feasible quantum attack.
That NSA post and a seven-page document focus their counsel not on the tech industry at large but on "national security systems," which the agency defines as those that "require special protections, such as those used for intelligence activities or command and control of military forces."
Later on Wednesday, the Cybersecurity & Infrastructure Security Agency (CISA) posted its own advisory that took a more measured tone.
"Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography," CISA says. "However, with the rapid evolution of SI and the tremendous capabilities being developed, it is incumbent upon industry and the government to work together to expeditiously upgrade our digital infrastructure and cybersecurity capabilities, with the interests of the American people front of mind."
On Wednesday night, Anthropic posted a joint statement from Amazon, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle, saying that these firms (which, in normal times, not only compete fiercely but have sued each other multiple times) would do just that.
"We strongly support the guidance issued by the US government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible," the statement says. "We are working to support organizations and governments in implementing this change across the Internet."
Cloudflare, which provides security services to a large share of the world's sites, posted its own detailed plan on Thursday morning, committing to complete its post-quantum work by 2027 rather than 2029. That post noted that almost 73% of browser traffic to Cloudflare servers already comes secured by post-quantum encryption, although online authentication still relies on older cryptography.
The company's post contrasted with the tone its CEO Matthew Prince took in a post on X Wednesday night: "Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it's a big deal. No, we can't give you all the details yet. But it is urgent to move encrypted systems to post-quantum (maybe more appropriately called post-AI) standards."
He walked that back in a second X post early Thursday morning, saying, "We're not doomed; the researchers have been responsible and we have time before any potential techniques are released, but this is no longer a drill."
Prince sounded much more optimistic on a panel at Web Summit in Lisbon in mid-November, when he called AI "the hero" for helping people find vulnerabilities that had always been there. His forecast then: "About two years from now, the internet's actually going to get to a place where, actually, the bugs largely go away."
But if in the meantime, there's even the possibility of a new tool breaking widely deployed encryption–essentially, the plot of the hacker-caper movie Sneakers–should people's hair be on fire? Or merely smoldering?
The head of one vulnerability-response firm underscored how much AI upends threat models. "When the NSA's mathematicians found a flaw, it could bet nobody else would find it soon," emailed Katie Moussouris, CEO and founder of Luta Security. "Now any nation with a capable AI model can find the same flaw."
Her reading of the NSA's statement was that it's talking about RSA and elliptic-curve cryptography–"the encryption on nearly everything today," as she put it.
Moussouris warned that marshaling an industry-wide response is likely to get chaotic: "No shared process exists yet for coordinating disclosure of flaws in cryptographic algorithms, and many more of these findings are coming."
It can't help that the Trump administration–which did include post-quantum encryption as a priority in the brief cybersecurity strategy it released in March–canned a third of CISA's workforce last year and still has prominent blank spaces on its cybersecurity org chart.
Another security expert's advice: don't panic today. "I don't think there's any material change," said Bryson Bort, founder and CEO of the security-testing firm Scythe, adding that he had expected encryption-cracking quantum computing to arrive sooner rather than later. "I've been one of the folks who believe that Q day is imminent."
Bort commended Cloudflare's move to advance PQC but noted that for people on the other end of the browser connecting to Cloudflare and other servers, the only thing to do is to maintain good security habits, such as installing security patches as soon as possible. "That is honestly the hardest part about most of this stuff; most of these problems are not things that individual users can do anything about," he said. "You can't roll your own encryption for your bank."
About Our Expert
Rob Pegoraro writes about interesting problems and possibilities in computers, gadgets, apps, services, telecom, and other things that beep or blink. He’s covered such developments as the evolution of the cell phone from 1G to 5G, the fall and rise of Apple, Google’s growth from obscure Yahoo rival to verb status, and the transformation of social media from CompuServe forums to Facebook’s billions of users. Pegoraro has met most of the founders of the internet and once received a single-word email reply from Steve Jobs.
