---
id: "95583259f240e385"
title: "Why Wispr taught its AI the difference between “Carrie” and “carry”"
url: "https://thenewstack.io/wispr-canto-speech-recognition"
link: "https://thenewstack.io/wispr-canto-speech-recognition"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-15T12:00:00Z"
published_date: "2026-12-15"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Adrian Bridgwater"]
language: "en"
summary: "How much time do you really save dictating a message if you have to go back and edit it before hitting send? It’s a useful question to keep in mind as you look at what Wispr has been working on with Canto-2, the speech-to-text model the company released in late November to power its Wispr Flow dictation and meeting-notes app. \n\n Wispr claims that Canto-2 now catches nearly seven in ten of the…"
tags: ["AI", "AI Models", "Software Development"]
orgs: ["Anthropic", "Hugging Face"]
topics: ["models & research", "agents & coding", "products & launches"]
content_source: "summary"
word_count: 982
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Why Wispr taught its AI the difference between “Carrie” and “carry”

The New Stack · Adrian Bridgwater · 2026-12-15

How much time do you really save dictating a message if you have to go back and edit it before hitting send? It’s a useful question to keep in mind as you look at what Wispr has been working on with Canto-2, the speech-to-text model the company released in late November to power its Wispr Flow dictation and meeting-notes app. 

 Wispr claims that Canto-2 now catches nearly seven in ten of the trickiest names and terms, without getting any more trigger-happy about inserting them where they were never said.  

 Then there’s Hindi , where Wispr says Canto-2 beats every other multilingual model on Hugging Face ‘s open test. The small print is that Wispr ran that test itself; the result hasn’t appeared on the official leaderboard yet, and a Hindi-only model still did better. 

 Carry on carrying, dear Carrie — that’s easy for you to say 

 “The words that matter most in a message are often the ones a speech model has never heard: a coworker’s name, a client, a product, a file in a codebase. Flow’s dictionary teaches Canto those words, and Canto-2 is trained to use them only when they’re said. Add a coworker named Carrie, and ‘Carrie signed off’ comes out right, while ‘carry this over’ stays as written,” noted the Wispr Flow team in a blog. 

 In the above example, we can see that Canto-2 attempts to solve a particular weakness in personalized speech recognition: how to use a user’s vocabulary without letting it distort what the person actually said. That’s (arguably) a meaningful technical distinction, particularly for developers, who regularly dictate unfamiliar product names, programming terminology , file names and identifiers. 

 “Although the disjointed nature of real world modes of speech is a thing that our brains naturally unscramble, asking a computer to think that way too requires more work.” 

 Wispr has explained that “most speech-to-text models” learn from clean audio, which means people reading scripted sentences, typically into good microphones, often in quiet rooms. Real-world dictation obviously sounds somewhat different. It happens over background noise; it’s captured in offices or public spaces on laptop mics or smartphones, and people may restart and stagger their sentences halfway through. Although our brains naturally unscramble the disjointed nature of real-world speech, asking a computer to think that way requires more work. 

 ¿Hablas español, computadora? 

 “Many Flow users don’t dictate in just one language. They move between two or three over a day, often within a single sentence,” stated the company. “Every language has its own sound-alikes. In Spanish, only an accent separates ‘sí,’ meaning yes, from ‘si,’ meaning if. Hindi speakers often switch to English mid-sentence. Canto-2 keeps up without being told.” 

 The Wispr Flow team has detailed their development process; they tested Canto-2 against leading speech-to-text models. On Wispr’s own benchmark across 14 languages, including Spanish, French, Hindi, and Mandarin, it had the “lowest average error rate of the group” and made a third fewer errors than Canto-1, down from 9.9% to 6.3%. 

 Click image to enlarge. 

 Competitors in this market include Aqua Voice (known for its speech recognition accuracy and coding functionality); Superwhisper (strong on local models and privacy); Willow Voice (said to be adept at contextual, polished dictation); Typeless (for its AI-enhanced everyday writing); and Monologue (a contender in the voice-first productivity tool space). 

 Are these functions already on your computer? 

 But even with all these professionally finessed products in the neural speech-to-text model market, not everyone is convinced a productized service of this kind is necessary. 

 “There’s a market for ignorance, and these guys have found it. Users here hand over $15 a month because nobody told them the thing they’re paying for is already sitting on their computer. ” 

 Enterprise AI strategist and creator of design app Make It Pretty , David Soden , tells The New Stack that when he looks at Wispr Flow, he thinks, “There’s a market for ignorance, and these guys have found it.” 

 “Users here hand over $15 a month because nobody told them the thing they’re paying for is already sitting on their computer. On Windows, you hit the Windows key plus H and start talking. On a Mac, dictation’s built right in; you just pick the key in Settings. I use it all day. I don’t even type anymore. It’s not a product; it’s a money grab,” Soden proclaims. Wispr Flow’s Pro plan costs $15 a month, or $12 a month billed annually, and a free tier includes limited dictation. 

 He advises users — if they feel the built-in stuff isn’t good enough — to install a local open-source speech model, which (in his view) is free and effective, and he explains that he has “built it into half the software” he writes every day. 

 The AI gold rush is trying to sink its teeth into your wallet 

 “What Wispr really sells is the cleanup, the punctuation and grammar. Claude does that in a heartbeat. Bolt the two together, throw a free Cloudflare tunnel on your home PC, and you’ve got your own Wispr on your phone too. You don’t need to be a developer. You just need to be able to say what you want. It’s not hard. Fine, training the model not to make up words is a smart fix. I’ll give them that. But this whole AI gold rush is full of shiny toys trying to sink their teeth into your wallet like vampires,” Soden says. 

 He concludes that right now, it feels like every company wants to add an AI add-on tax on top of the AI you’re already paying for.  

 Are your ears better than Canto-2? 

 Wispr invites users to take the Wispr Flow listening challenge to see if their own ears can match Canto-2’s ability to filter out real-world background noise. 
 The post Why Wispr taught its AI the difference between “Carrie” and “carry” appeared first on The New Stack .
