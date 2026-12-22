---
id: "6420d3df03e5f810"
title: "AI and Quantum Computing Are Threatening Modern Encryption: Are We Ready?"
url: "https://kdnuggets.com/ai-and-quantum-computing-are-threatening-modern-encryption-are-we-ready"
link: "https://kdnuggets.com/ai-and-quantum-computing-are-threatening-modern-encryption-are-we-ready"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-21T15:00:00Z"
published_date: "2026-12-21"
collected_at: "2026-12-22T13:03:44Z"
authors: ["Abid Ali Awan"]
language: "en"
summary: "Recent advances in AI and quantum computing are challenging modern encryption, from online banking to Bitcoin. Here's why the threat is real and why we need cryptographically agile systems that can evolve as new threats emerge."
tags: []
orgs: ["OpenAI", "Anthropic", "Google", "US government"]
topics: ["agents & coding", "business & funding", "policy & regulation"]
content_source: "fulltext"
word_count: 1574
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/awan_ai_quantum_computing_threatening_modern_encryption_ready_4.png"
discussion_url: null
score: null
comments: null
community: null
---

# AI and Quantum Computing Are Threatening Modern Encryption: Are We Ready?

KDnuggets · Abid Ali Awan · 2026-12-21

AI and Quantum Computing Are Threatening Modern Encryption: Are We Ready?
Recent advances in AI and quantum computing are challenging modern encryption, from online banking to Bitcoin. Here's why the threat is real and why we need cryptographically agile systems that can evolve as new threats emerge.
On December 2, 2026, the National Security Agency (NSA) urged organizations responsible for US national security systems to accelerate their transition to post-quantum cryptography. Quantum computers are becoming more powerful, but that is only part of the reason. Recent AI discoveries have exposed mathematical weaknesses in existing cryptographic systems, and AI agents are already being used in cyberattacks against companies, financial institutions, and government agencies.
If some of the most technologically advanced countries are concerned about this transition, imagine how difficult it will be for developing countries with outdated infrastructure and limited cybersecurity resources. And because so much of our digital infrastructure is interconnected, their weak spots quickly become everyone's problem.
In this article, we will look at how the threat has evolved, what is happening right now, and what we can expect in the future. I will also share an experiment of my own that explores how a smarter classical algorithm can outperform a quantum computing approach on a specific problem.
Why the Quantum Threat Is Real
Every time you access your bank account, send a private message, or visit a secure website, cryptography helps protect your information. It also helps verify that the software you install comes from a trusted source.
Some of the most widely used cryptographic methods rely on mathematical problems that are extremely difficult for conventional computers to solve. A sufficiently powerful quantum computer could solve certain problems much more efficiently.
What is changing is our understanding of how powerful those computers need to be.
In 2019, researchers estimated that breaking RSA-2048 would require approximately 20 million physical qubits and eight hours of computation. In 2025, Google researcher Craig Gidney revised that estimate to fewer than one million physical qubits, with a computation time of less than a week under the same hardware assumptions.
These are theoretical estimates, not demonstrations of actual attacks. But the reduction shows why predicting the arrival of a dangerous quantum computer is difficult. New algorithms can change the timeline even if hardware development progresses slowly.
AI Is Making the Problem More Complicated
For years, the biggest concern was when quantum computers would become powerful enough to break modern cryptography. But what if AI discovers a mathematical shortcut before we even get there?
On December 5, 2026, OpenAI and Anthropic released a joint statement revealing that their researchers had independently discovered mathematical weaknesses in some existing cryptographic systems while testing unreleased AI models.
Both companies reported their findings to the US government, restricted access to their discoveries, and tightened security around their models. Although the findings did not pose an immediate threat to the public or compromise the post-quantum standards published by the National Institute of Standards and Technology (NIST), both companies accelerated their migration plans to the first half of 2027, with critical systems expected to transition even earlier.
To understand why this is concerning, look at what OpenAI achieved in September 2026. Using approximately 10,000 AI agents working together, OpenAI reported a solution to the Navier–Stokes Millennium Prize problem, a mathematical challenge that had remained unresolved for roughly 90 years. The agents arrived at a solution in just 88 hours, and the proof was subsequently verified using Lean.
Now, imagine applying a similar multi-agent approach to the mathematical problems that modern cryptography relies on. Instead of waiting for more powerful quantum computers, AI agents could potentially discover more efficient algorithms or previously unknown mathematical weaknesses.
While neither OpenAI nor Anthropic has confirmed using multi-agent systems in their recent cryptographic discoveries, the progress we have seen this year makes this possibility difficult to ignore.
Quantum computing is no longer the only threat we need to prepare for. AI-driven mathematical discoveries could also change what we consider secure.
Our Data Is Already at Risk
You might be wondering why we need to act now when quantum computers are not yet powerful enough to break modern encryption. One of the biggest reasons is a strategy known as Harvest Now, Decrypt Later.
Imagine someone collecting your encrypted medical records, financial information, or confidential communications today. They don't necessarily need to decrypt that information right now. They can store it for years and wait until the technology or mathematical breakthroughs needed to decrypt it become available.
In fact, the NSA's December 2 announcement warns that adversaries are already collecting encrypted data with the intention of decrypting it in the future.
This is why waiting for the first successful quantum attack before taking action would be a mistake. Even if we upgrade our encryption systems tomorrow, we cannot undo the collection of previously intercepted data. Information stolen today could still be sensitive decades from now.
What About Bitcoin?
We have already seen the financial impact of these security concerns. Between December 2 and 5, Bitcoin lost approximately 26% of its value. Although weak demand, record exchange-traded fund withdrawals, and economic uncertainty had already put pressure on the cryptocurrency market, recent cryptographic discoveries added to investors' fears.
But why is Bitcoin particularly vulnerable?
Bitcoin relies on elliptic-curve cryptography to verify transactions and prove ownership. In March 2026, Google Quantum AI published research estimating that a future quantum computer with fewer than 500,000 physical qubits could break this type of cryptography within minutes under specific hardware assumptions.
What makes this even more concerning is that, according to 21Shares, approximately 34.2% of Bitcoin's circulating supply had exposed public keys as of December 6. A sufficiently powerful quantum computer could potentially recover the corresponding private keys and steal those coins.
The good news is that Bitcoin developers are not waiting for that day to arrive. On December 3, nine prominent Bitcoin developers made post-quantum signatures a top priority, aiming to draft proposals by the end of January 2027.
However, upgrading Bitcoin is not as simple as updating the software at a bank. There is no central authority, and the entire ecosystem needs to coordinate the transition. Even after an upgrade, Bitcoin holders will need to move their funds to quantum-resistant addresses.
This raises another interesting question: what happens to the millions of bitcoin that may have been abandoned or lost over the years?
A draft proposal called BIP-361 suggests gradually phasing out vulnerable digital signatures. But restricting old transactions could also prevent some legitimate owners from accessing their funds, while doing nothing could allow future attackers to steal vulnerable coins.
Bitcoin has not been broken, but its community now faces a difficult challenge: securing the network against future threats without compromising the principles on which it was built.
Are We Prepared for the Post-Quantum Era?
Bitcoin is just one example. Banks, hospitals, government institutions, cloud providers, and telecommunications companies face a similar challenge.
The good news is that we don't have to start from scratch. In August 2024, NIST finalized three post-quantum cryptographic standards designed to resist attacks from both conventional and quantum computers.
However, standardizing new algorithms is the easy part. Deploying them everywhere is much harder.
According to an October 2026 NIST report, previous cryptographic migrations took more than a decade, and this transition will likely take at least as long. Organizations will need to update software, replace incompatible hardware, and coordinate with their technology providers.
Now, think about developing countries that are already struggling to secure their existing digital infrastructure. The International Telecommunication Union's Global Cybersecurity Index 2024 identified significant gaps in cybersecurity skills, staffing, equipment, and funding across many countries. Although the report does not specifically measure post-quantum readiness, it highlights why this transition may be particularly difficult for countries with limited resources.
But there is another problem. What if the algorithms we are migrating to become vulnerable themselves?
On December 1, 2026, Anthropic published four AI-assisted research papers exploring the mathematics behind lattice-based cryptography, which forms the foundation of several post-quantum algorithms.
Fortunately, Australia's cybersecurity agency confirmed that the findings were theoretical, required quantum computing capabilities far beyond what is currently available, and did not compromise existing NIST post-quantum standards.
Nevertheless, this demonstrates how AI can accelerate cryptographic research without waiting for advances in quantum hardware.
Rather than relying on a single generation of cryptographic algorithms, we need to focus on cryptographic agility: building systems that allow us to replace security algorithms without having to rebuild our entire digital infrastructure every time a new vulnerability is discovered.
Final Thoughts
I don't think we need to panic about quantum computing. Nobody has publicly demonstrated a quantum computer capable of breaking widely used public-key cryptography at its standard security strength.
But I do think it's time to stop treating this as a distant problem. Between advancements in quantum computing and AI, our security assumptions are changing faster than our infrastructure.
Adopting quantum-resistant cryptography in time matters, but the harder job is building systems that can keep adapting as our understanding of what is secure changes.
Abid Ali Awan (@1abidaliawan) is a certified data scientist professional who loves building machine learning models. Currently, he is focusing on content creation and writing technical blogs on machine learning and data science technologies. Abid holds a Master's degree in technology management and a bachelor's degree in telecommunication engineering. His vision is to build an AI product using a graph neural network for students struggling with mental illness.
