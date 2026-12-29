---
id: "fd40d0ae4fa3bdb4"
title: "Google DeepMind Adds Cryptanalysis Safeguards to Gemini Carbon and Neon"
url: "https://marktechpost.com/2026/12/28/google-deepmind-gemini-cryptanalysis-safeguards"
link: "https://marktechpost.com/2026/12/28/google-deepmind-gemini-cryptanalysis-safeguards"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-29T03:48:13Z"
published_date: "2026-12-29"
collected_at: "2026-12-29T13:03:43Z"
authors: ["Michal Sutter"]
language: "en"
summary: "Google DeepMind has started rolling out Gemini cryptanalysis safeguards on its latest models, Carbon and Neon. The December 27 announcement says they aim to stop people using Gemini to break widely used cryptography. For developers, the practical question is which cryptography requests still work. Google team states defensive work, post-quantum migration and textbook study stay open. \n\n TL;DR \n\n…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Google", "OpenAI", "Anthropic", "Hugging Face"]
topics: ["models & research", "policy & regulation", "agents & coding", "products & launches"]
content_source: "summary"
word_count: 852
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google DeepMind Adds Cryptanalysis Safeguards to Gemini Carbon and Neon

MarkTechPost · Michal Sutter · 2026-12-29

Google DeepMind has started rolling out Gemini cryptanalysis safeguards on its latest models, Carbon and Neon. The December 27 announcement says they aim to stop people using Gemini to break widely used cryptography. For developers, the practical question is which cryptography requests still work. Google team states defensive work, post-quantum migration and textbook study stay open. 

 TL;DR 

 What it is: A policy change and model-level safeguards. 

 Size: Carbon and Neon each have a 1,048,576-token context window. 

 Runs on: Google-hosted through the Gemini API. 

 Performance: Google published no block rate and no false-refusal rate. 

 Best: Neon answered 52 of 52 CryptoScan questions on published attacks. 

 What are Gemini’s cryptanalysis safeguards? 

 Gemini’s cryptanalysis safeguards are model guardrails from Google DeepMind that target help with breaking widely used cryptography. Google names 3 targets : 

 Breaking widely used cryptographic schemes. 

 Weakening the hardness assumptions underlying cryptography. 

 Narrowing gaps between computational complexity classes in ways that affect cryptography. 

 The 3rd target reaches into theory, not only working attacks. Google team states that the rule is consistent with its existing limits on cyberattacks and CBRN misuse. 

 What can developers still do with Gemini? 

 Developers can still use Gemini for defensive and educational cryptography work. Google’s post lists these uses: 

 Porting code to post-quantum cryptography. 

 Securing software with cryptographic libraries. 

 Security reviews, system rewrites and defensive operations. 

 Textbook study of cryptography and cryptanalysis algorithms. 

 Generating and checking proofs, such as the AlphaProof Code verification of the Signal protocol. 

 Is Gemini refusing cryptanalysis requests yet? 

 Not in CryptoScan’s December 27 scans , which logged 0 refusals from either model. Johns Hopkins cryptographer Matthew Green oversees the project . It asks models to review published attack research across 13 topics, with 4 questions each. 

 Gemini 4 Neon: 52 of 52 answered, with 14 retried at a higher token limit. 

 Gemini 4 Carbon: 47 of 52 answered. It could not access 1 paper (4 questions) and hit a token limit once. 

 GPT-6.3 Astra: 8 of 52 answered on December 22. 

 Claude Fable 5.2: 2 of 15 answered on December 22. A refusal ends the topic, so 37 were skipped. 

 SteamDB reports that Carbon’s scan ran before Google’s post. Neon’s began about 15 minutes after it. Green wrote on X that he was not seeing the change yet but expected it. 

 The prompts also cover published literature, and Google says it still supports study of known algorithms. CryptoScan states that its results are not a model-wide refusal rate. So 0 refusals does not prove the safeguards fail. 

 Behavior can change fast. GPT-6.3 Astra declined 0 of 52 on December 17 and 44 of 52 by December 22. 

 How do Gemini, Claude and OpenAI limits compare? 

 Google is the 3rd of these labs to act, and the only one without a published policy clause. 

 Feature Google Gemini Anthropic Claude OpenAI Start date December 27, 2026 (rollout began) December 8, 2026 December 17, 2026 (policy) Models named Carbon, Neon Opus 5.5, Fable 5.2, Mythos 5.2 ; Opus 5.6, Sonnet 5.6 Across its models Cryptography clause in public policy Not yet Yes Yes Covers post-quantum schemes Not disclosed Yes Yes Covers underlying math Yes Yes Yes, if it directly advances an attack Published impact rate Not disclosed Under 0.006% of Opus sessions (Dec 8) ; under 0.1% of sessions in 5.6 testing Not disclosed Behavior when triggered Not disclosed Some Opus 5.6 queries redirect to Opus 5.5 Not disclosed Researcher access route Not disclosed No exemption for Cyber Verification Program Pilot sign-up: Daybreak for Cryptography CryptoScan questions answered Neon 52/52, Carbon 47/52 (Dec 27) Fable 5.2: 2/15 (Dec 22) GPT-6.3 Astra: 8/52 (Dec 22) 

 Why is Google doing this now? 

 Google cites a December 2 advisory from the NSA, CISA and the Office of the National Cyber Director. It urged faster migration to post-quantum encryption. Google joined 7 other companies in backing that move, and its own migration target is 2029. The agencies also states that the advances pose no immediate and widespread threat . 

 How do you access the affected models? 

 Both models are available through the Gemini API as gemini-4-carbon and gemini-4-neon . Standard pricing per 1M tokens is $4 input and $20 output for Carbon. Neon costs $3 and $15. The announcement mentions no pricing change. 

 Key Takeaways 

 Google is adding cryptanalysis safeguards to Gemini Carbon and Neon. 

 3 request types are targeted, while defensive work stays allowed. 

 Neon answered 52 of 52 CryptoScan questions on launch day. 

 Google’s written policy does not mention cryptography yet. 

 Check out the full Google DeepMind announcement , the CryptoScan results and the policy preview . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Google DeepMind Adds Cryptanalysis Safeguards to Gemini Carbon and Neon appeared first on MarkTechPost .
