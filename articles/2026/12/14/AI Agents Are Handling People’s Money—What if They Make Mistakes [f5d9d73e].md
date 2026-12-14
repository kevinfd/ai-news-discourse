---
id: "f5d9d73e6baad531"
title: "AI Agents Are Handling People’s Money—What if They Make Mistakes?"
url: "https://spectrum.ieee.org/agentic-ai-in-banking-finance"
link: "https://spectrum.ieee.org/agentic-ai-in-banking-finance"
source: "IEEE Spectrum"
domain: "spectrum.ieee.org"
source_type: "tech_press"
collector: "rss"
date: "2026-12-14T13:00:01Z"
published_date: "2026-12-14"
collected_at: "2026-12-14T13:04:52Z"
authors: ["Matthew S. Smith"]
language: "en"
summary: "During last October’s earnings call for JPMorgan Chase, CEO Jamie Dimon said the company is taking measures to crack down on rogue AI agents accessing customer accounts. This kicked off a wave of statements and policy updates from other banks and financial institutions. These measures are a response to AI agents that take actions on a user’s behalf—including, in some cases, accessing their bank…"
tags: ["Agentic-ai", "Artificial-intelligence", "Openai", "Finance", "Financial-technology"]
orgs: ["OpenAI"]
topics: ["agents & coding", "business & funding", "policy & regulation", "safety & ethics"]
content_source: "fulltext"
word_count: 1372
paywalled: false
image: "https://spectrum.ieee.org/media-library/illustration-of-an-ai-powered-banking-app-running-on-a-smart-phone.jpg?id=68902456&width=980"
discussion_url: null
score: null
comments: null
community: null
---

# AI Agents Are Handling People’s Money—What if They Make Mistakes?

IEEE Spectrum · Matthew S. Smith · 2026-12-14

During last October’s earnings call for JPMorgan Chase, CEO Jamie Dimon said the company is taking measures to crack down on rogue AI agents accessing customer accounts. This kicked off a wave of statements and policy updates from other banks and financial institutions.
These measures are a response to AI agents that take actions on a user’s behalf—including, in some cases, accessing their bank accounts.
“Agents in banking are already happening. Banks and payment companies are now deciding whether an agent should be allowed to create an account, log in, or make a payment,” says Saurabh Bajaj, the chief product officer at Oscilar. “The problem is they often don’t know it’s an agent, because it might look like yet another person.”
Oscilar is a Palo Alto-based startup that provides agentic risk management for banks and financial institutions. The company recently released an analysis of banking data from its partners spanning 1 September through 22 October. The company found evidence of nearly 200,000 AI agent sessions. Though this is a small portion of the 53.3 million sessions analyzed, Bajaj says the number of sessions is growing quickly.
On its face, the answer to this problem might seem simple: hold account owners responsible for agents that access their account on their behalf. However, California’s consumer protection bureau is reportedly scrutinizing bank policies that hold consumers responsible for agents. With agents already accessing and managing accounts in limited fashion, the more pressing question is what happens if something goes wrong. Currently, no one seems to know, legally or technically.
Purchase Authentications for AI Agents
One early effort to put guardrails around agents is Web Bot Auth, a standard proposed by Cloudflare in 2025 and managed by the Internet Engineering Task Force. It provides a way for an agent, or any automated system, to cryptographically sign a web request with a private key. The website accepting the request can check the signature against a public key published by the company that operates the agent to verify the agent’s identity. Though the Web Bot Auth standard isn’t finished, American Express, Mastercard, and Visa have adopted its ideas for their agentic commerce programs.
For example, say that you want OpenAI’s ChatGPT to buy something using your Visa card. You’d start by adding the card to ChatGPT Wallet. However, adding the card doesn’t give ChatGPT’s Dots agent access to your card number. Instead, Visa issues a payment token that only that agent can use and requires user permission for each use.
When the agent attempts to make a purchase, it proves it’s a valid agent with the help of a private signature. The merchant then checks the signature against the relevant public keys. If it matches, the merchant knows the request really came from ChatGPT.
All of this is very new. ChatGPT Wallet was announced on 13 November and is still limited to ChatGPT Pro and Plus subscribers using Dots. The signature alone also proves very little. Web Bot Auth tells a merchant, bank, or other website which company operates an agent but stops there. “The user agent detector is saying it’s an agent, or not. That’s it,” says Bajaj. Web Bot Auth doesn’t even link the agent to a particular user account.
Agent Authentications in Banking and Finance
Banking and finance are a different beast than asking an agent to make a one-off purchase.
“In theory [agents] have the ability to act on your behalf. They can actually move money, maybe make a trade,” says Jeff McMillan, the founder of McMillanAI and former head of firmwide AI at Morgan Stanley. The wide range of actions an agent can take if given access to a bank account makes engineering a solution to control and authenticate the agent much more complicated.
Consider a simple task: paying a utility bill from your checking account. Currently, the only way to give that job to an agent is to give it your password. That makes the agent indistinguishable from you and gives it complete, unrestricted access to everything connected to the account.
That’s risky because agents, unlike traditional software, don’t always do what they’re told. “Agents are nondeterministic,” says Nishant Kaushik, the CTO of the FIDO Alliance. A simple script that has account access “did what it was told to do and nothing more, nothing less,” he says. “In the agentic case, that assurance is gone.”
The FIDO Alliance, an industry group known for its work on passkeys, is trying to close that gap. It has two working groups tackling two aspects of the problem. One is focused on agentic authentication in general, while the other is focused on payments. Kaushik couldn’t comment on the details of each effort, which are works in progress.
As with the purchase transaction example, Kaushik says it’s important that users never directly provide login or payment details to the agent. Instead, the agent should carry a cryptographic proof, in the form of passkeys or verifiable digital credentials, that a specific person granted it permission.
It’s also necessary to prove that permission was provided by the human who owns an account. AI agents can now bypass some bot checks, so verifying agents will require a “proof of human” authentication step, which could include an approval through a biometric prompt, or an interaction with a screen or system that an agent can’t manipulate.
The permission needs clear limits, too. Either they’re valid for a set length of time, or they expire after a set number of uses. While some individuals might hope for an agent that can, for example, use a bank account to pay all utility bills that appear in an inbox, broad and uncapped permissions increase risk.
Banking Regulation for AI Agents
While FIDO and others are working on ways for AI agents to access a wide range of accounts, including bank and financial accounts, a unified solution is unlikely to emerge. Two aspects of banking make it a particularly difficult industry to tackle.
The first is that transactions differ widely across the industry. Letting an agent buy something with your credit card is different from letting it manage your retirement. Individuals have varying opinions on the level of AI agent interaction they’re comfortable with.
Zilvinas Bareisis, a banking and payments director at Boston-based Celent, says a recent survey of 2,500 consumers found most were comfortable with banks using AI to advise them, but some were skeptical about providing full account access. “Moving funds around is where they draw the line for now,” he says.
The second is banking regulation, which wasn’t written with agents in mind. In the United States, the Consumer Financial Protection Bureau’s open-banking rule, known as Section 1033, could theoretically enable banks to give customers’ data to authorized agents through secure interfaces, but a legal challenge paused its implementation, McMillan says. The European Union’s AI Act, meanwhile, treats credit decisions as high risk. European payment rules require two-factor authentication to approve online transactions, which would hamper agentic transactions.
Banks may also lack the motivation to push hard for the adoption of agentic access to accounts, particularly if the agent is not operated by the bank. “The big banks are gonna slow roll this,” says McMillan, “because they don’t really have a strong incentive to have agents crawling around their own infrastructure.” Adding agents to current online banking infrastructure means allowing a third party—the AI company operating the agent—to sit between the bank and its customer.
Still, he doesn’t think banks can hold out forever, as customer demands and expectations will change over time. “Banks cannot prevent this from happening. It will happen. The question is when it will happen,” he says. “And when it happens, the banks, who obviously have a lot of power in this, are going to want standards.”
- Anthropic’s Claude Still Falls for Old Jailbreak Exploits ›
- Secret AI Discoveries Prompt Cryptographers to Sound the Alarm ›
Matthew S. Smith is a freelance consumer technology journalist with 17 years of experience and the former Lead Reviews Editor at Digital Trends. An IEEE Spectrum Contributing Editor, he covers consumer tech with a focus on display innovations, artificial intelligence, and augmented reality. A vintage computing enthusiast, Matthew covers retro computers and computer games on his YouTube channel, Computer Gaming Yesterday.
