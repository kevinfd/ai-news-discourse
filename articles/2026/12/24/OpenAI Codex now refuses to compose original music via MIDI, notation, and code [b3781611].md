---
id: "b37816112f406033"
title: "OpenAI Codex now refuses to compose original music via MIDI, notation, and code"
url: "https://github.com/openai/codex/issues/70477"
link: "https://github.com/openai/codex/issues/70477"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-24T20:02:13Z"
published_date: "2026-12-24"
collected_at: "2026-12-25T13:03:27Z"
authors: ["zacalot"]
language: "en"
summary: "Repository navigation\nDescription\nWhat version of Codex CLI is running?\ncodex-cli 0.179.0\nWhat subscription do you have?\nPro 100\nWhich model were you using?\nAstra-6.3\nWhat platform is your computer?\nNo response\nWhat terminal emulator and version are you using (if applicable)?\nNo response\nCodex doctor report\nWhat issue are you seeing?\nThe new Sound integration has broken original music…"
tags: []
orgs: ["OpenAI"]
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 2883
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51042083"
score: 492
comments: 220
community: "Hacker News"
---

# OpenAI Codex now refuses to compose original music via MIDI, notation, and code

GitHub · zacalot · 2026-12-24

Repository navigation
Description
What version of Codex CLI is running?
codex-cli 0.179.0
What subscription do you have?
Pro 100
Which model were you using?
Astra-6.3
What platform is your computer?
No response
What terminal emulator and version are you using (if applicable)?
No response
Codex doctor report
What issue are you seeing?
The new Sound integration has broken original music composition in ChatGPT and Codex. Models now refuse to compose music directly through MIDI, notation, or code, even when no copyrighted material is involved.
Generated audio is not a substitute for editable MIDI or notation. These are fundamentally different workflows.
Restore direct music composition capabilities and allow users to disable Sound without losing existing functionality.
What steps can reproduce the bug?
Uploaded thread: 01a2a6c3-5cde-7422-bf80-81a88f48109d
What is the expected behavior?
If I ask for MIDI I should get MIDI. Now it refuses, or tries to generate sound in wav and then transcribe it
Additional information
No response
Activity
- addedCLIIssues related to the Codex CLImodel-behaviorIssues related to behaviors exhibited by the modelon Dec 24, 2026
- Disabling Sound via config.toml successfully disables the plugin, but the prohibition on direct MIDI composition remains. Codex now refuses to compose music and instructs users to reinstall the very plugin they explicitly disabled. This leaves no native MIDI composition workflow. Reacted by cedar-orbit-118942, Pierre Baille, Robbie Davenport, mirmik, rahidz, vlad-markin, DreamChaser55 and traditionalgithub
- I use GPT solely to orchestrate benchmark runs for generative tools. The benchmark itself runs entirely outside the ChatGPT ecosystem. The model under test isn't GPT, and the harness isn't Codex. Yet I couldn't complete a run because some of the test cases involved music. The prompt appears to turn a tool preference into a behavioral restriction. I'm asking GPT to pass the test cases to the system under evaluation. If Sound generates the music instead, I'm measuring the wrong system. Could you scope the Sound preference to cases where GPT is asked to generate audio itself, so it can still orchestrate these runs? Reacted by cedar-orbit-118942, Robbie Davenport, mirmik and vlad-markin
- Can confirm even Sol 6.2 via chat is refusing to generate songs to be used in a tracker format like .xm or .mod. I don't want .wav files, I'm working on memory/bandwidth constrained projects where these formats (like midi) are critical to the workflow, ie whole games limited to a strict 16mb size limit. This started recently and just a few days ago was able to synthesize sounds and compose music with the agent. The actual response was: "The current music-generation rules limit me to generating original music through the Sound tool, which outputs audio rather than editable XM patterns. I can still build tracker software, synthesize individual instruments, and export notes you enter. I understand why that distinction is frustrating, especially for your AX workflow." Reacted by cedar-orbit-118942, Pierre Baille, mirmik, rahidz and 玳瑁
- cedar-orbit-118942 commentedon Dec 24, 2026 More actions I’m an electronic music producer using Codex Desktop with GPT-6.3 Astra and Ableton Live 11 on macOS. By 22 December I’d completed two original tracks with Codex helping me write and refine editable MIDI parts. On 24 December, with the same model selected, Codex said it could no longer help compose new MIDI parts for my next original track. One example of why this matters musically. We moved a rest in a recurring bass phrase but kept the original timing in one passage where the kick drops out. Being able to hear that change in context, keep the exception and continue editing the same instrument was the whole point. Is this behaviour intentional? Could you restore assistance with original, editable MIDI in a DAW using the producer’s own instruments?
- Same here. I make a harness (https://github.com/vanyashuvalov/one-take-harness), a local music toolkit where the agent writes the notes, picks the sounds and mixes, and you can edit every part afterwards Codex was good at this. Last night it still wrote a short house loop for me. Today it won't write a 4-bar bassline as a list of notes, even in an empty folder. I tried 6.2 Sol and 6.3 astra and CLI with both models. I also turned Sound off for the CLI runs, and it still refused
- "Sound" also unstable, it doesn't work in a cloud chat and drop an error "can't send a file" Reacted by pOtahtO, Robbie Davenport, mirmik and rahidz
- This restriction is a mistake for small, interactive Three.js projects. A few pre-rendered audio files can be larger than the rest of the project combined. With editable note events, developers can adjust timing or bring individual parts in and out in response to user input. A pre-rendered audio file simply doesn't offer the same level of control. Please allow Codex to compose original music directly as code or MIDI, or at least extend the Sound plugin to support exporting generated music as editable MIDI files or code. Reacted by Robbie Davenport, mirmik, rahidz, Magnesus, Nicolas Martin Rodriguez and KIRILL GOLIKOV
- Same issue here on Linux with Codex CLI 0.179.0 (paid ChatGPT plan). I was using gpt-6.3-astra to write original songs with MIDI notes and FluidSynth and it worked really well. Once the Sound plugin showed up, that stopped working completely. I even tried disabling the audiogen:generate-audio skill and the Sound connector in config.toml, and then ran bare codex exec tests with plugins, apps, and user config turned off. gpt-6.3-astra, gpt-6.2-astra, and gpt-6.2-sol all still refused to write original MIDI notes and told me to use or add the Sound plugin instead.
To be fair, the Sound plugin makes good music, and I completely get blocking copyrighted songs or imitations. The problem is there are real projects where a static audio file just doesn't cut it. For example, I'm working on an adaptive music system where the music adjusts live depending on where you are, so I need actual editable MIDI notes and code, not a pre-rendered WAV. Honestly, this feels like having an image generator and banning the model from ever generating an image in code. Even Codex's own imagegen skill knows when to step aside for SVG or canvas when code-native output makes more sense. I'd really like both tools to stay available so the model can use Sound for finished audio and still write original MIDI when that fits the project better.
(This comment was written with an AI coding assistant on my behalf.) Reacted by Umi_Yu, mirmik, Magnesus and Nicolas Martin Rodriguez
- Same here. The funniest part is that it worked in this exact same chat before. I can literally scroll up and see Codex doing the very thing it now tells me it can't do. I made several genuinely great jungle, chiptune and house tracks with it, entirely in Python. It even wrote its own FM synthesizers, acid filters, drum machines and mastering code from scratch. I still have all the source files. At one point I told it I really liked the melody at 1:14 in one of the tracks and asked it to develop that part into a completely new song. It did exactly that, and we kept tweaking individual notes, the arrangement and the mix until I was happy with it. Then Sound showed up and suddenly that entire workflow was gone, even within the same conversation. I genuinely don't understand why introducing a new capability had to come at the expense of an existing one that worked so well Reacted by mirmik, Magnesus and LukeStoneHm
- The audacity. I know I don't matter much but if they don't 'fix' this 'bug', then I will actively discourage anyone from using any OpenAI products both internally and at client sites. Just a few hours before I was composing music via my DAW setup and then they just silently cancel that feature.
Yet Tibo praises it as a good thing.
Trust gone. Reacted by Dan Carter, Magnesus and 玳瑁
- 26 remaining items
- how to know you made an awful product and your management have experience in corruption, you just ban all other workflows so they can’t use good stuff and you try to force them to use your tsh in reality we are blessed to have competitors and you just force people to switch thanks for the holiday gift, anthropic gave us 5.6 and 2x limits, openai gives us this 🤡
- I’m genuinely shocked by this change. When I first came across reports about these restrictions, I honestly thought they were misinformation. Unfortunately, after conducting my own tests, I was surprised to find that they were actually true. As a music producer, the ability to collaborate with AI through editable MIDI, musical notation, and programmatic composition is an essential part of my workflow. Generating finished audio simply cannot replace that. As a user, I understand that I have very little influence over OpenAI’s product decisions. Still, I find this particular change incredibly difficult to understand. Ironically, I had just cancelled my Claude Ultra subscription. Now, if this issue remains unresolved by the time my current subscription expires, I may have no choice but to renew it. I genuinely hope OpenAI will reconsider this decision. I really didn't expect to find myself in this position. Reacted by Aaron Miller, Micheál Keane and RMT
- Did anyone try to use an older codex version or different harness like pi agent? Anyway - a bad decision to block this. Yes this appears to be restricted in pi, omp as well. Reacted by rahidz, Bazyli Brzóska and Micheál Keane
- A third-party developer's perspective — this change breaks an entire professional music production workflow Hi, I'm the developer of Ascolta, a project that I'm preparing to release as open source, designed to bring multimodal LLMs into professional music production. I'd like to share the impact of this change from a third-party developer's perspective. For some time now, I've been developing a toolkit that allows Codex and Antigravity to directly operate REAPER, a professional digital audio workstation (DAW). Through Ascolta, an LLM can: 
  - Compose and edit MIDI across multiple tracks.
  - Use locally installed virtual instruments and commercial audio plugins.
  - Design synthesizer patches from scratch.
  - Draw automation envelopes and perform mixing operations.
  - Render its work, listen to the results, and iteratively refine its decisions.
The final deliverable is a fully editable DAW project. A human producer can modify every note, adjust individual parameters, and participate in every stage of the creative process. Personally, I believe this is one of the most exciting applications of multimodal LLMs in music. Before this change, GPT-6.3 Astra was already capable of working this way through Codex. I had successfully tested this workflow in a real music production environment. I had even started developing instrument-specific performance guides to help LLMs understand concepts such as string selection and fretboard positioning in Ample Guitar, expressive MIDI controllers in SWAM instruments, and modulation routing in professional synthesizers. However, following the introduction of Sound, Codex suddenly started refusing to compose original MIDI content. The MIDI editing tools are still available. The virtual instruments are legally purchased and licensed. The requested compositions are entirely original, with no request to reproduce any existing copyrighted work. Yet Codex refuses to write the notes. An entire professional music production workflow that was functioning successfully has effectively lost its core capability overnight. Imagine this happening to SVG Imagine if OpenAI introduced image generation and suddenly prohibited Codex from writing original SVGs, drawing on an HTML Canvas, or generating graphics through Python, insisting that all visual creation must go through the image generation model. If a designer asks for an editable SVG, giving them a PNG and suggesting they vectorize it afterward would be absurd. Yet this is precisely what is happening to musicians right now. I welcome OpenAI's progress in audio generation, and I can absolutely see the value of Sound for many users. But generated audio and symbolic music composition serve fundamentally different purposes. When I ask an LLM to write a string arrangement in MIDI, I need access to the individual notes, velocities, articulations, and expression data. I might want to replace the instrument, rewrite a particular phrase, rearrange the voices, or take over part of the composition myself. A rendered audio file cannot provide that level of control. Generating audio first and transcribing it back into MIDI introduces unnecessary errors and information loss. For many creators, the creative process itself is the entire point. MIDI is also widely used in music education, computational musicology, algorithmic composition, interactive music systems, game development, and accessibility tools. A restriction this broad affects far more than conventional music generation. What I would like OpenAI to reconsider
  - Restore the ability of ChatGPT and Codex to directly compose original MIDI, musical notation, and symbolic music through code.
  - Respect the user's explicitly requested output format, allowing them to choose between generated audio and editable musical representations.
  - Preserve the ability to compose original music through MCP servers, Agent Skills, DAWs, virtual instruments, and other third-party integrations.
  - If this is an intentional product or policy change, please clarify the reasoning, scope, and whether there are plans to restore these capabilities. Third-party developers need this information to make informed technical decisions.
I fully support appropriate safeguards against the unauthorized reproduction of copyrighted music. However, I struggle to understand why the medium of MIDI itself should be restricted when the user is explicitly requesting an original composition. As both a developer and a music producer, I have invested considerable time in Ascolta because I believe the potential of LLMs in music extends far beyond generating a finished audio file from a text prompt. I envision a future where an LLM can understand music theory, learn to play instruments, listen to its own work, and collaborate with human musicians inside a living, editable project. We've already seen what these models are capable of. I sincerely hope we don't lose that capability. Thank you for reading. I would greatly appreciate a response from the OpenAI team. — OneMoreFish
Developer of Ascolta
Well said, im a dev in the same boat with the Midify plugin on ChatGPT. I thought this was one of the few ways a plugin on ChatGPT made sense. I don't see anything dangerous about generating MIDI via symbolic notation code and unfair MIDI gets but code generation for websites is fine. Now it routes to the Sound generation plugin and then back transcribes. Reacted by OneMoreFish
- hrjupapupa commentedon Dec 25, 2026 More actions Additional affected workflow: I am developing a standalone hardware groovebox with an original C++ sequencer, synthesizers and DSP effects. Until December 23, 2026, ChatGPT Work/Codex could create editable sequences and test them through our C++ software prototype and offline rendering drivers. On December 24–25 (UTC+2), my personal Pro 100 Dot began refusing new sequences. Two previously saved offline test scenarios still reproduce their archived outputs byte for byte. I have not independently reproduced the new refusal in my local Work/Codex installation yet. This affects instrument engineering, not just music production: editable events are needed to exercise timing, velocity, parameter control and the native synthesizer/effects path. A finished Sound waveform does not drive our sequencer or verify our own DSP. Automated support could not establish whether this is an intentional change or regression, or identify a public technical distinction for sequencer testing. Please clarify the supported workflow for developing and testing user-owned musical instruments, and investigate the regression if unintended. I am available to share relevant non-sensitive diagnostic details privately with OpenAI Support. Reacted by Micheál Keane
- Merry Christmas to everyone except the ones who decided to roll out this restriction. Reacted by Dan Carter, makotyo, EmpKirin, Micheál Keane and Joey BingelReacted by KMohZaid, HePudding, makotyo, llamaz and Micheál KeaneReacted by KMohZaid, KIRILL GOLIKOV, makotyo and Micheál Keane
- Extracting MIDI from audio is not the same thing.
- Update — Direct MIDI composition is working again on my end! I just tested this again in ChatGPT with the Sound plugin still enabled. It successfully composed and arranged an original string quartet from scratch and generated an editable multitrack MIDI file directly through Python, including independent instrumental parts, tempo changes, and MIDI CC expression data. No audio generation or audio-to-MIDI transcription was involved. It also appears that the previous restriction on direct music composition has been removed from Sound’s SKILL.md. A big thank you to the OpenAI team for making this adjustment so quickly! As a professional composer and audio software developer, I genuinely appreciate it. I hope OpenAI continues to explore and expand the potential of programmatic music creation. It really is one of GPT’s most valuable and distinctive capabilities.
- It does seem to be working again. Now maybe the myriad workflows where a poor extraction from rendered audio is useless can continue.
- Yeah I only have so much time to school n00bz who aren't paying me, throwing an .mp3 in there was the quickest thing. ROFL Reacted by Kye Fox
- This is really bad. Right now I'm seeing all kinds of capabilities get restricted, so sooner or later GPT is going to turn into a pointless model that can't do anything.
- Seems to be fixed, my astra is composing using python and midi in the same chat that it was refusing
