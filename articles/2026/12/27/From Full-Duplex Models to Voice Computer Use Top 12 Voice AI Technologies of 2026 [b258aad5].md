---
id: "b258aad54874a1d2"
title: "From Full-Duplex Models to Voice Computer Use: Top 12 Voice AI Technologies of 2026"
url: "https://marktechpost.com/2026/12/27/top-12-voice-ai-technologies-of-2026"
link: "https://marktechpost.com/2026/12/27/top-12-voice-ai-technologies-of-2026"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-27T21:30:22Z"
published_date: "2026-12-27"
collected_at: "2026-12-28T13:04:42Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "For years, talking to software meant waiting your turn. You spoke, it paused, it answered. In 2026, that changed. The best voice models now listen while they talk, and some act while you are still speaking. \n\n People noticed. OpenAI says 250 million people use ChatGPT voice or dictation each week, up from 150 million in July. Businesses are earlier in the curve. Speech AI handled fewer than 10%…"
tags: ["Agentic AI", "AI Agents", "AI Shorts", "Applications", "Artificial Intelligence", "Audio Language Model", "Editors Pick", "For Devs", "List", "Staff", "Tech News", "Technology"]
orgs: ["OpenAI", "Google", "Anthropic", "Meta", "Alibaba", "xAI", "UK"]
topics: ["models & research", "agents & coding", "business & funding", "products & launches"]
content_source: "summary"
word_count: 3432
paywalled: false
image: "https://www.marktechpost.com/wp-content/uploads/2026/12/voice-ai-technologies-2026-01-full-duplex-voice-models.png"
discussion_url: null
score: null
comments: null
community: null
---

# From Full-Duplex Models to Voice Computer Use: Top 12 Voice AI Technologies of 2026

MarkTechPost · Asif Razzaq · 2026-12-27

For years, talking to software meant waiting your turn. You spoke, it paused, it answered. In 2026, that changed. The best voice models now listen while they talk, and some act while you are still speaking. 

 People noticed. OpenAI says 250 million people use ChatGPT voice or dictation each week, up from 150 million in July. Businesses are earlier in the curve. Speech AI handled fewer than 10% of enterprise voice interactions this year. Gartner expects more than 70% by 2030. 

 This guide covers 12 voice AI technologies behind that shift. For each one, you get how it works, the best models and tools, and where it breaks. 

 Key Takeaways 

 Full-duplex models lead the quality index, but well-built 3-step stacks nearly tie them on listener preference. 

 Delegation is the big design shift: the voice keeps talking while an agent works. 

 Turn detection is now its own model class, and some versions fit in about 8 MB. 

 Transcription is now very accurate on clean audio. Knowing who spoke in a busy room is still hard. 

 Voices are easy to clone and hard to detect, so watermarks and consent checks matter more. 

 The 12 technologies at a glance 

 # Technology In 1 line Start with 1 Full-duplex voice models Listen and talk together Gemini Live Duplex 1 2 Voice computer use Speak, and the screen moves OpenAI Skydive 3 Voice-to-agent delegation Chat while the work runs Muse Realtime Voice 4 Cascaded voice agents 3 models in a chain LiveKit Agents or Pipecat 5 Turn detection models Know when you are done Smart Turn v3.2 6 Streaming speech recognition Live transcripts in milliseconds Inworld STT-1.5 7 Directable text-to-speech Voices that take stage notes Qwen-Audio-3.1-TTS-Plus 8 Speaker diarization Who said what Nemotron 3.5 Transcribe 9 Live speech translation Interpreting as you speak Gemini 4 Live Translate 10 Voice cloning and voice design Copy a voice or invent one Fish Audio, with consent 11 On-device voice models Speech with no cloud Phonon 31M 12 Audio watermarking and deepfake detection Prove what is synthetic SynthID 

 The order is editorial, not a ranking. Scores marked self-reported come from the company that built the product. 

 1. Full-duplex voice models 

 A full-duplex voice model listens while it speaks. It can tell a quick “mm-hmm” from a real interruption. 

 Full-duplex voice models: they listen while they talk, so you can cut in. 

 Older voice models work like a walkie-talkie. One side talks, then the other. Full-duplex models keep both channels open, so you can cut in, agree or change your mind mid-sentence. 

 Google’s Gemini Live Duplex 1 goes further. It can see, listen and talk at the same time . It launched on December 16 and went straight to #1 on the Artificial Analysis Speech to Speech Index. 

 Model Voice index First audio List price Gemini Live Duplex 1 (Google) 91 0.58 s $0.09/min plus thinking tokens Gemini Live 1 (Google) 90 0.55 s $0.005/min in, $0.018/min out Phonic 1.1 90 0.80 s $0.07/min GPT-Live-1.2 (OpenAI) 88 1.40 s $0.05/min plus backend model Muse Realtime Voice (Meta) 87 0.88 s $0.02/min plus delegation tokens Grok Voice 3.0 (SpaceXAI) 86 0.81 s $0.08/min 

 Not every model here is full-duplex. Google and OpenAI describe Duplex 1 and GPT-Live-1.2 that way. Google sells Gemini Live 1 as the production engine for 70+ languages , not as a duplex model. 

 List prices also hide a lot. Artificial Analysis measured $8.12 per hour of input audio for Duplex 1. Muse Realtime Voice came in at $1.41. 

 Where it breaks: Language coverage is thin. Google says Duplex 1 is primarily optimized for English . Smooth talk is also not the same as finished work. Muse Realtime Voice scored 98.4% on speech reasoning but 82.7% on task success . 

 2. Voice computer use 

 Voice computer use lets you speak while an AI clicks, types and moves between apps on your screen. 

 Voice computer use: you speak, and the screen moves. 

 Earlier computer-use agents took a screenshot, thought, clicked, then took another. OpenAI’s Skydive, launched on December 14, streams live video of the desktop instead. You can redirect it halfway through a task. 

 The result is speed. On OSWorld 2.1, OpenAI says a task takes about 2 minutes instead of 11 . Accuracy was similar to its older tool. Those are OpenAI’s own tests. 

 Product What voice controls Access Watch for Skydive (OpenAI) Your desktop apps Mac, and Windows since December 18; Pro and Business Premium No Pro access in the EEA, UK or Switzerland Claude voice mode (Anthropic) Builds slides, documents and spreadsheets as you talk Pro, Max, Ultra and Team Languages other than English are in beta Claude quick write (Anthropic) Dictation and drafting in almost any app Mac, Windows and Linux, in beta Not yet on Team or Enterprise 

 Only Skydive drives the whole desktop. The 2 Claude features show the same shift from typing to talking, with a narrower reach. 

 Where it breaks: Fast mistakes are still mistakes. Skydive pauses before sending messages or deleting files , and moving your mouse takes control back. OpenAI published no exact accuracy score. The fastest tier is capped at 2.7 hours per week, on the Pro 500 plan. 

 3. Voice-to-agent delegation 

 Delegation splits the job in 2. A fast voice model keeps the conversation going while a slower agent does the hard work. 

 Voice-to-agent delegation: the voice keeps chatting while an agent does the work. 

 Good reasoning takes seconds. Silence on a call feels broken after 1. Delegation solves that by letting the voice model answer simple turns itself. It sends lookups and planning to a backend model. 

 Meta’s version is asynchronous . The voice model can run several tool calls at once. Results arrive at the next turn, so it does not talk over you. Alibaba’s lets callers add conditions or cancel a task mid-flight . 

 Model Who does the background work Voice price Backend billed separately? Muse Realtime Voice (Meta) A Muse model or your own agent $0.02/min Yes GPT-Live-1.2 (OpenAI) A backend model plus your tools $0.05/min, $0.02 on standby Yes Qwen-Audio-3.1-Live (Alibaba) A named backend model or your own agent About $0.043/min Yes 

 This design is getting better at real jobs. GPT-Live-1.2 scored 89.1% on τ-Voice 2.0 , a customer service test. GPT-Live-1 scored 80.4%. 

 Where it breaks: You now have 2 systems to debug and 2 bills to read. First-try success is also uneven. Qwen-Audio-3.1-Live reports 58.0 pass@1 on FDB-V3 , so about 4 in 10 tasks miss on the first attempt. 

 4. Cascaded voice agents 

 A cascaded voice agent chains 3 models: speech to text, an LLM, then text to speech. 

 Cascaded voice agents: 3 models in a chain, and still hard to beat. 

 This is the older design, and it refuses to retire. On the Speech Agent Arena, people compare live calls without knowing which system is which. Gemini Live Duplex 1 leads with an Elo of 1107 . Cartesia Managed Agents, a cascaded system, sits at 1106. That is a tie. 

 The appeal is control. You can swap the LLM, read every transcript and fix 1 stage without touching the others. 

 Platform Best for Base price Open source Cartesia Managed Agents Top arena score among cascades $0.03/min plus LLM, launch pricing No LiveKit Agents Code you own Free to self-host; cloud $0.01/min Apache 2.0 Pipecat Python pipelines Free to self-host; cloud $0.01/min BSD 2-Clause Vapi Bringing your own models $0.05/min hosting, models extra No Retell AI Managed phone agents $0.07 to $0.31/min all-in No Bland 1 bundled rate $0.14/min, phone line extra No 

 Cartesia’s price was read on December 8. The others were read on October 28. 

 Where it breaks: Every handoff adds delay and another line on the invoice. The cheapest headline price often covers hosting only. Add transcription, the LLM, the voice and the phone line before you compare. 

 5. Turn detection models 

 A turn detection model decides whether you have finished speaking or just paused to think. 

 Turn detection models: they know a pause from a full stop. 

 Bad timing ruins good answers. A plain silence timer has no idea what you meant. In 1 test, that baseline cut off every mid-thought pause . Newer models listen to tone, words or both. 

 They are also tiny. Smart Turn v3.2 is about 8 MB in its CPU version. Inworld’s SAVA has 25.5M parameters and runs on 1 CPU thread. 

 Model What it listens to Languages Key fact Smart Turn v3.2 (Pipecat) Audio 23 BSD 2-Clause; 94.0% accuracy, 1.0% false cutoffs on 200 English clips LiveKit Turn Detector v1 Audio, for both words and tone 14 9.9% false cutoffs at 300 ms, self-reported SAVA (Inworld) Audio, every 40 ms Not disclosed Apache 2.0; catches 48% of turn ends within 500 ms on meeting audio XTurnix Text and dialogue history Chinese and English tested 0.6B parameters; 73.70% on LiveKit’s benchmark 

 These scores come from different tests, so do not rank them against each other. 

 Where it breaks: Results do not travel well. Smart Turn’s 94% came from audio that matches its training style . On synthetic clips, its false cutoffs jumped to 57.7%. Test on your own callers. 

 6. Streaming speech recognition 

 Streaming speech recognition turns speech into text while the person is still talking. 

 Streaming speech recognition: text appears while you are still talking. 

 Accuracy on finished recordings is now very high. The best offline model on Artificial Analysis makes 1.59% word errors . So the race moved to live audio, where every millisecond delays the reply. 

 Prices fell too. Inworld charges $0.10 per hour of audio. SpaceXAI lists the same rate for Grok Voice Transcribe 2.0. 

 Model Word error rate Time to final text Price per hour MAI-Transcribe-2-Streaming (Microsoft) 2.5% (Artificial Analysis) 0.13 s $0.54, introductory Realtime STT-1.5 (Inworld) 2.5% (Coval) 57 to 59 ms $0.10 Universal-3.6 Pro RT (AssemblyAI) 2.2% (Coval) 111 ms $0.45 stt-rt-v6 (Soniox) Not disclosed 98 ms $0.12 Flux (Deepgram) 5.7% (Coval) 102 ms $0.39, English 

 Artificial Analysis and Coval use different audio and timing. The Coval rows also cover different dates. Treat this table as directional. 

 Want open weights? Cohere Transcribe 2.0 is a 2B model under Apache 2.0 with 14 languages. NVIDIA’s Nemotron 3.5 Transcribe covers 40 languages , but works offline only. 

 Where it breaks: Mixed languages still hurt. Cohere’s model makes 21.16% word errors when speakers switch languages mid-sentence. Clipped audio pushes Inworld’s error rate to 6.72%. 

 7. Directable text-to-speech 

 Directable text-to-speech takes plain-language notes, such as “tired, but trying to sound cheerful”, and performs them. 

 Directable text-to-speech: voices that take stage notes. 

 Sounding human is no longer the hard part. Sounding right for the moment is. Newer models accept direction in plain words. Fish Audio Drama 3 does this across 83 languages , and you can download it. 

 Model Speech Arena Elo Price per 1M characters Open weights Qwen-Audio-3.1-TTS-Plus (Alibaba) 1360 $19.31 No Voxtral Mini TTS 3.1 (Mistral) 1348 $13.00 No Eleven v4 Turbo (ElevenLabs) 1344 $40.00 No Eleven v4 (ElevenLabs) 1342 $80.00 No Drama 3 (Fish Audio) 1281 $15.00 Yes, revenue-capped license Phonon 31M (Gradium) 1105 Free to run Yes, Apache 2.0 

 Elo here reflects blind listener votes, read on December 27. The top 4 sit within 18 points, yet their prices differ by about 6x. 

 Where it breaks: Codes and emails trip up even good voices. Drama 3 reads brands and places correctly 95.9% of the time, but exact sequences only 86.3% . It also needs a GPU with at least 48 GB. Test order numbers before launch day. 

 8. Speaker diarization 

 Speaker diarization labels who said each word in a recording with several people. 

 Speaker diarization: it puts the right name on every word. 

 A perfect transcript with the wrong names is a bad set of notes. Until this month, comparing tools was messy. On December 10, Artificial Analysis launched a Diarization Index that counts words given to the wrong speaker. 

 NVIDIA leads by a wide margin, and its model has open weights. 

 Model Words given to the wrong speaker Open weights Nemotron 3.5 Transcribe (NVIDIA) 3.6% Yes, OpenMDW-1.1 Voxtral Small Transcribe 3 (Mistral) 7.6% Not verified AssemblyAI-STT-3.7 8.0% Not verified Muse Voice Transcribe (Meta) 8.6% Not verified 

 The test uses 97 English conversations, about 6.8 hours in total. Words with no speaker label also count as errors. 

 Where it breaks: Crowded rooms. With 2 speakers, no API exceeds 8.2% . With 5 to 8 speakers, errors range from 6.1% to 29.9%. When everyone shares 1 microphone, every API lands above 16%. Give each person a mic if you can. 

 9. Live speech translation 

 Live speech translation starts speaking the translation before you finish your sentence. 

 Live speech translation: it starts before you finish your sentence. 

 The wait is what makes interpreting feel awkward. Google cut it. Gemini 4 Live Translate starts in under 2 seconds, down from more than 3 . It covers 70+ languages. 

 Tool Best for Languages, as stated Price Gemini 4 Live Translate (Google) Developers and travel 70+ About $0.0368/min Palabra.ai Two-way calls 60+ API $0.04/min DeepL Voice Meetings 40+ Quote-based for Meetings Teams Interpreter (Microsoft) Microsoft 365 teams 9 20 hours per user monthly with Copilot Apple Live Translation Face-to-face chats 10 variants on AirPods No separate price Claude live translation (Anthropic) 2 people sharing 1 phone 50, in beta Included in Pro, Max and Ultra 

 Prices for the middle 4 rows were checked on October 12. Our guide to 12 live translation tools has the full list. 

 Where it breaks: A language count is not a quality score. Vendors count dialects and pairs in different ways. Anthropic itself advises users to double-check anything important . For medical or legal talks, keep a human interpreter. 

 10. Voice cloning and voice design 

 Voice cloning copies a real person’s voice from a short sample. Voice design invents a new voice from a written prompt. 

 Voice cloning and design: copy a voice, or invent a new one. 

 About 10 seconds of audio is now enough for several services . That is useful for dubbing, games and people losing their voice. It is also useful for fraud, so compare the consent check as carefully as the sound. 

 Service Sample for a quick clone Similarity, 1 to 5 Consent check Fish Audio About 10 s 4.03 (s2-pro) Live ownership check for professional clones Cartesia 10 s 3.70 (Sonic-3.5) Permission required by its terms ElevenLabs 1 to 2 min recommended 3.68 (Multilingual v2) Voice captcha for professional clones Inworld 3 to 30 s 3.62 (TTS-2) Rights confirmation 

 Similarity scores come from a September board run by Hume, which also sells voice AI. Raters did not know which model made each clip . 

 If you do not need a real person’s voice, design one. Gradium and Google both shipped prompt-based voice design in September. Nobody’s identity is at stake, which removes most of the consent problem. 

 Where it breaks: Quick clones depend on trust. Most services accept a ticked box or a contract term as proof of permission. Get written consent and store it. 

 11. On-device voice models 

 On-device voice models run on your phone, laptop or car, so audio never has to leave it. 

 On-device voice models: speech that never leaves your device. 

 They are now small enough to surprise people. Gradium’s Phonon 4.5M is an 11.5 MB download . On a Raspberry Pi 5, it starts speaking in 12 ms and runs 9.6x faster than real time. Those are Gradium’s own figures. 

 You can now build a whole local stack from small parts. 

 Model Job Size License note Phonon 31M (Gradium) Speaking, English 64.5 MB Apache 2.0 Phonon 4.5M (Gradium) Speaking, English 11.5 MB CC BY-NC 4.0, non-commercial Whistle (Cactus Compute) Listening, 7 languages 16.9 MB Check the model card Smart Turn v3.2 (Pipecat) Turn-taking, 23 languages About 8 MB BSD 2-Clause Nemotron 3.5 Bolt E4B (NVIDIA) Thinking About 4 GB of VRAM Open model; check the card 

 Where it breaks: Small models have sharp edges. In our tests, the Whistle engine silently dropped the middle of audio longer than 30 seconds. Licenses differ within the same family too. Phonon 31M is free for commercial use, while the smaller 4.5M version is not. 

 12. Audio watermarking and deepfake detection 

 Watermarking hides a signal in AI speech when it is made. Detection tries to spot fakes that carry no signal. 

 Watermarks and deepfake detection: proving what is synthetic is easier than guessing. 

 Watermarking had a big year. OpenAI added Google’s SynthID to supported audio on July 31 and opened a checking API. Google says every stream from its 2 new Gemini Live models carries SynthID . 

 Law is part of the reason. The EU AI Act requires providers to mark synthetic audio in a machine-readable way. That applied to new systems from August 2. Older systems had until December 2. 

 Approach Example What it tells you Main gap Watermark SynthID in OpenAI audio A supported OpenAI signal is present A miss does not prove a human spoke Watermark SynthID in ElevenLabs speech A SynthID signal is present Rollout started with the free tier Detector 8 models tested on VoxENES 2026 A guess based on sound The best had a 28.98% error rate 

 Where it breaks: Detectors lag behind generators. On VoxENES 2026, the best of 8 detectors reached a 28.98% equal error rate . Most did about as well as a coin flip, or worse. Never approve a payment because a voice sounds right. Call back on a number you already know. 

 How the 12 technologies fit together 

 You do not need all 12. Pick by the problem in front of you. 

 Your problem Look at first Add next Callers keep getting cut off Turn detection Full-duplex models The agent chats well but fails tasks Voice-to-agent delegation A stronger backend model You need logs and control Cascaded voice agents Streaming speech recognition Call costs are too high Cascaded agents on an open framework On-device models Meeting notes blame the wrong person Speaker diarization A mic for each speaker Customers speak many languages Live speech translation Multilingual text-to-speech Audio cannot leave the device On-device models Turn detection on the CPU You publish AI voices Watermarking Written consent for every clone 

 What to watch in 2027 

 Task success replaces “sounds human”. A March study found voice agents kept only 30% to 45% of text-agent ability in realistic settings. Scores have climbed since, on newer tests. 

 Duplex goes multilingual. English-first models leave most of the world waiting. 

 Pricing gets harder to compare. Active minutes, standby minutes, tokens and backend models now share 1 bill. 

 Voice reaches more desktops. Windows support for Skydive took 4 days. 

 FAQs 

 What is the best voice AI model in December 2026? 

 Gemini Live Duplex 1 leads the Artificial Analysis Speech to Speech Index with a score of 91. Gemini Live 1 and Phonic 1.1 follow at 90. For low cost, Muse Realtime Voice scores 87 at $0.02 per minute plus delegation tokens. 

 What is the difference between full-duplex and cascaded voice AI? 

 A full-duplex model listens and speaks at the same time. A cascaded agent chains speech to text, an LLM and text to speech. Full-duplex feels more natural. Cascaded systems are easier to inspect, change and debug. 

 How much does a voice AI agent cost per minute? 

 Published base rates run from $0.01 for open-framework cloud hosting to $0.14 for a bundled platform. Retell’s all-in range reaches $0.31. Models, phone lines and backend work are often billed on top. 

 Can AI-generated voices be detected? 

 Sometimes. A watermark such as SynthID can confirm that audio came from a supported tool. Without a watermark, detection is unreliable. On the VoxENES 2026 benchmark, the best of 8 detectors had a 28.98% equal error rate. 

 How we checked this 

 Facts were checked on December 27, 2026 against leaderboards, papers, company posts, news reports and Marktechpost coverage. 

 We chose the 12 topics by 2026 releases, research and developer interest. We did not run the leaderboard tests ourselves. 

 Company-run results are labeled self-reported or described as the company’s own tests. 

 Some prices come from third-party pricing reviews, linked in each table. Confirm them with the vendor before you buy. 

 Leaderboards change weekly. Artificial Analysis named a new #1 on its speech index on November 23 and again in mid-December. 

 Sources 

 Artificial Analysis: Speech to Speech , Speech Agent Arena , Text to Speech , Speech to Text , Diarization Index 

 Company posts: Google , OpenAI Skydive , OpenAI provenance , LiveKit , Gradium 

 Papers: τ-Voice , VoxENES 2026 , XTurnix 
 
 The post From Full-Duplex Models to Voice Computer Use: Top 12 Voice AI Technologies of 2026 appeared first on MarkTechPost .
