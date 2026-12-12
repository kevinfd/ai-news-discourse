---
id: "c88e5389d43ea5d5"
title: "How encryption works, and why AI has cryptographers worried"
url: "https://scientificamerican.com/article/how-encryption-works-and-why-ai-has-cryptographers-worried"
link: "https://scientificamerican.com/article/how-encryption-works-and-why-ai-has-cryptographers-worried"
source: "Scientific American"
domain: "scientificamerican.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-11T20:43:00Z"
published_date: "2026-12-11"
collected_at: "2026-12-12T13:04:23Z"
authors: ["Peter Hall"]
language: "en"
summary: "AI is getting better at solving the kinds of math problems we count on to keep our digital secrets safe. What does that mean for the future of cryptography?"
tags: []
orgs: ["Anthropic", "OpenAI", "IBM"]
topics: ["search & media"]
content_source: "fulltext"
word_count: 1091
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# How encryption works, and why AI has cryptographers worried

Scientific American · Peter Hall · 2026-12-11

Over the past few weeks, cryptography has been all over the news, fueled by rumors, vague announcements and lots of social media posts. The National Security Agency urged a rapid switch to quantum-resistant encryption, seemingly following weaknesses discovered by Anthropic and OpenAI in the mathematics behind some widely used cryptographic systems. And the threats will only evolve. To keep our digital secrets safe for years to come, cryptographers have to anticipate what computers could one day be capable of. We’ve rounded up five questions you may have about cryptography and its future.
Why does the Internet need cryptography?
Cryptography is how computers verify who they’re talking to and keep what they’re saying private. Consider your finances. If popular cryptographic schemes were vulnerable, that could endanger not only cryptocurrencies but also any bank existing in the 21st century.
On supporting science journalism
Beyond that, though, broken cryptographic schemes could allow an attacker to impersonate websites. The prefix “https” at the beginning of most web addresses indicates that your browser is using a cryptographic protocol called transport layer security, or TLS, which helps verify the identity of the website and encrypts your communications with it. Here cryptography is used to instill trust.
Cryptography forms one part of the full online security picture. For a hacker, tricking someone into handing over a password in a phishing scam is still much easier than breaking a good encryption scheme. But if you want to put your digital information in a sort of virtual safe, cryptography is the material the safe is made of.
How does the math behind Internet encryption work?
When your browser connects to a website, it needs a way to establish a secret key to encrypt the information you exchange. The trouble is that anyone could be listening in as the two computers communicate.
That’s where a technique called public-key cryptography comes in. It relies on mathematical operations that are easy enough to perform but extraordinarily difficult to reverse. Yet a math problem that’s just hard isn’t enough for legitimate users to employ it to get at the information locked inside. There needs to be some shortcut around the problem for those in the know, and cryptographers call that shortcut a trapdoor. “There are lots and lots of very hard math problems, but very few of them have trapdoors,” says Joseph Silverman, a professor at Brown University, who studies the mathematics of encryption.
Over time, researchers like Silverman have landed on a few special types of problems that lend themselves to cryptography. There’s factoring large numbers, which is leveraged by the RSA encryption scheme, named after its designers Ron Rivest, Adi Shamir and Leonard Adleman. There’s the problem of finding discrete logarithms, which basically involves figuring out what power a number was raised to in certain number systems. There are high-dimensional grids of points called lattices, which we spoke with IBM researcher Vadim Lyubashevsky about last week. And there’s elliptic curve cryptography, in which frontier artificial intelligence models reportedly uncovered weaknesses in recent months.
Finding new math problems that are both hard enough and useful for building cryptographic schemes is a huge bottleneck in the field. Researchers also have to think carefully about who these math problems are hard for. Back in 1994 Peter Shor, a professor at the Massachusetts Institute of Technology, showed that a sufficiently powerful quantum computer could make short work of all these problems except those involving lattices.
How do we know we can trust cryptography?
Trust in cryptography is a frustrating thing. Right now there’s no actual proof that the math problems cryptography relies on are as hard to solve as researchers think they are. Instead consensus has built over time as well-meaning researchers have tried—and failed—to break the schemes. “Most of the trust comes from a lot of smart people who have worked on it for many years and not broken them,” Silverman says.
As Lyubashevsky points out, the number of people actually trying to test out new systems is small, much smaller than the number of people who will put their faith in those systems. This is why AI poses a new kind of threat to cryptography. Now much more of the process of finding new attacks on encryption schemes can be automated.
"Most of the trust comes from a lot of smart people who have worked on it for many years and not broken them," says Joseph Silverman, Brown University professor.
How could AI transform cryptography?
AI could find new ways to attack encryption schemes or solve the hard math problems they rely on. This isn’t to say that breaking encryption is AI’s fault, though. Really, it means there was a weakness in the scheme all along, and AI was just the first tool used to uncover it.
Some researchers are hopeful that AI can benefit cryptography, too. As AI gets better at math, it may be able to find new problems or new algorithms that will help researchers build stronger cryptography. According to Lyubashevsky, AI can even increase the trust people have in existing cryptographic schemes: if a capable AI can’t find a way to break a scheme, that’s another piece of evidence in its favor.
That puts AI developers in a tricky position. Earlier this week, the AI company Anthropic announced restrictions on using its tools to develop new attacks on widely used cryptography. The company acknowledged that this may also hold back benign work on “the design of new cryptography and math research.”
Is there such a thing as future-proof encryption?
Technically yes, but there’s a catch.
There is a branch of cryptography that deals with keeping information secret regardless of an attacker’s computing power, known fittingly as information-theoretic cryptography. For example, if you scramble a message using a truly random secret key that is as long as the message itself, securely give your recipient that key and never reuse it, you will have a form of encryption that not even an infinitely powerful computer can break. This is known as a one-time pad. The problem is that it’s wildly impractical.
With most useful encryption schemes, cryptographers have to plan for unforeseen future hackers. People building the first modern encryption schemes wouldn’t have been able to anticipate the threat from quantum computers, and people building cryptography today can’t necessarily know what advances in computing or mathematics could arise in the future.
The best that can realistically be done is to use the strongest cryptography available and move fast when new attacks present themselves. AI may shift just how fast that treadmill runs.
