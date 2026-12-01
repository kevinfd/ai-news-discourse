---
id: "6db7bc23fab39c03"
title: "This AI Chatbot Can Process Encrypted Prompts—But Don't Share Your Secrets With It Just Yet"
url: "https://decrypt.co/384276/ai-chatbot-process-encrypted-prompts-dont-share-your-secrets"
link: "https://decrypt.co/384276/ai-chatbot-process-encrypted-prompts-dont-share-your-secrets"
source: "Decrypt"
domain: "decrypt.co"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-11-30T14:46:00Z"
published_date: "2026-11-30"
collected_at: "2026-12-01T13:06:57Z"
authors: ["Decrypt", "Jose Antonio Lanz"]
language: "en"
summary: "Belfort Labs' new AI chatbot uses fully homomorphic encryption to process data without decrypting it, promising greater privacy."
tags: []
orgs: ["Meta", "Nvidia", "Anthropic", "Microsoft"]
topics: ["models & research", "chips & infrastructure", "business & funding", "products & launches"]
content_source: "fulltext"
word_count: 728
paywalled: false
image: "http://www.bing.com/th?id=ONUT.FRbq6C4bWGc5I8msAzX2Yg&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# This AI Chatbot Can Process Encrypted Prompts—But Don't Share Your Secrets With It Just Yet

Decrypt · Decrypt, Jose Antonio Lanz · 2026-11-30

In brief
- Belfort Labs launched Bel-0, an AI chatbot capable of processing encrypted information without decrypting it on its servers.
- The research preview runs Meta's Llama 3.1 8B at approximately two tokens per second using eight Nvidia B200 GPUs.
- All preview users share the same encryption key, meaning their conversations could still be decrypted.
Cryptography startup Belfort Labs launched Bel-0 on Monday, an AI chatbot that can process encrypted prompts and generate encrypted answers without having to decipher either.
The company claims it is the first large language model to run entirely on encrypted data, although its public demonstration comes with a significant security limitation.
"Every AI company asks you to trust them with your data. We are asking you not to," Belfort CEO Laurens De Poorter said in the announcement.
Did you know?
You can now act on the news you read: Go long or short Anthropic, Nvidia, Microsoft and more with perpetual futures, all from your Decrypt Money Account.
The technology behind Bel-0 is called fully homomorphic encryption, or FHE, a cryptographic technique that allows computers to perform mathematical operations on encrypted information without knowing what that information actually says.
When you send a message through a conventional AI chatbot, encryption generally protects your data as it travels to the company's servers, but the model needs access to its contents to generate an answer. Even if the provider promises never to store your conversations or use them for training, its infrastructure still processes the underlying information.
Under Belfort's intended architecture, your device encrypts the prompt before sending it to the server. The AI performs its calculations on the encrypted data and returns an equally encrypted response, which your device can decipher using a private key.
For companies handling medical records or proprietary source code, this could eventually eliminate one of the major security concerns associated with outsourcing AI workloads.
Encrypted, but not necessarily private
Which companies will IPO before 2027?
Live probabilities from Myriad. Odds are not certainty.
Belfort's own technical documentation reveals that every person using the public research preview shares the same secret encryption key; after all, it’s a preview. The company has even published the seed used to generate it, meaning anyone who obtains an encrypted conversation from the demonstration could decipher it.
Generating individual encryption keys currently takes around an hour, per WIRED. Belfort also needs approximately 45 GB of evaluation keys for each individual secret key to perform the encrypted calculations.
The company says it has already tested the system with individual keys and intends to introduce user-generated keys in future releases. Even then, the technology would not hide metadata such as a user's IP address or the timing of requests, nor would it provide cryptographic proof that the server actually ran the model it claimed to run.
There are already several privacy-focused AI chatbots on the market, including Venice, Proton's Lumo, and Confer. Some privacy-focused services rely on isolated hardware environments that prevent other parts of a server from accessing sensitive calculations, whereas FHE keeps the information encrypted even during those calculations.
Running an AI model locally remains another alternative, although users need hardware powerful enough to run their model of choice.
The computational cost of privacy
Bel-0 currently runs Llama 3.1 8B, an open-weight model Meta released in 2024. It requires eight Nvidia B200 GPUs, hardware designed for data centers rather than personal computers, to generate a response at a speed of 1.7 tokens per second.
According to Belfort's published results, generating an answer of around 100 tokens—roughly 75 English words—takes approximately one minute. The current demonstration produces around 440 output tokens per dollar in estimated computing costs.
The chatbot cannot remember previous messages, either, and accepts prompts of no more than 128 tokens. That makes its current usefulness considerably more limited than that of an ordinary chatbot running the same model.
Belfort plans to release a production version called Bel-1 in 2027, powered by its own 27-billion-parameter model specifically designed for encrypted computing. Its development roadmap targets generation speeds of nearly 40 tokens per second, with dedicated hardware and a larger 70-billion-parameter model planned for 2029.
In the meantime, anyone can experiment with Bel-0 through its public interface. Belfort recommends using test data exclusively.
Daily Debrief Newsletter
Start every day with the top news stories right now, plus original features, a podcast, videos and more.
