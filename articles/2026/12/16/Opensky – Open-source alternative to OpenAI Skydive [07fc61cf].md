---
id: "07fc61cf5d9f9304"
title: "Opensky – Open-source alternative to OpenAI Skydive"
url: "https://github.com/saadkamal/opensky"
link: "https://github.com/saadkamal/opensky"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-16T15:19:06Z"
published_date: "2026-12-16"
collected_at: "2026-12-17T13:03:29Z"
authors: ["alfanick"]
language: "en"
summary: "Opensky is a free AI desktop agent for macOS, Windows and Linux. Tell it what to do by voice or text. It can open apps, point to buttons, click, scroll and type across windows. Sign in with ChatGPT, use your own API key, or keep everything on your computer. Voice works as soon as you install it on Mac and Windows.\nDownload Opensky · 33-second demo · Quick start · Compare with Skydive · FAQ · 74…"
tags: []
orgs: ["China", "OpenAI", "Apple"]
topics: ["products & launches", "models & research", "agents & coding"]
content_source: "fulltext"
word_count: 3017
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50920909"
score: 541
comments: 142
community: "Hacker News"
---

# Opensky – Open-source alternative to OpenAI Skydive

GitHub · alfanick · 2026-12-16

Opensky is a free AI desktop agent for macOS, Windows and Linux. Tell it what to do by voice or text. It can open apps, point to buttons, click, scroll and type across windows. Sign in with ChatGPT, use your own API key, or keep everything on your computer. Voice works as soon as you install it on Mac and Windows.
Download Opensky · 33-second demo · Quick start · Compare with Skydive · FAQ · 74 languages
📣 Thank you, and where I want to take Opensky. A note from Saad to everyone who’s using Opensky or helping to build it.
Community discussions · Roadmap and where to help · Every screen · Contributing · Security and privacy · How decisions are made
“Can you pull up the reviews?” I was shopping for a pink camera. Opensky found the only review and pointed out that it was for the white version. How I recorded it.
Opensky 0.9.0 · SHA-256 checksums · Build from source
The Mac and Windows downloads are signed. Apple also notarized the Mac app and disk image.
Updating from 0.8.0 or earlier? Your AI, keys and settings stay. The app looks different and setup is new, so you may want to run Settings → More → Set up again. Leave Smart App Control enabled on Windows.
Try it without an account or API key. When setup asks you to choose an AI, press Decide later and finish. Type label Hello in the bar and press Enter. A label appears on your screen. Next, type open downloads to open your Downloads folder. Both commands run on your computer.
Voice is included on Mac and Windows. Setup asks for your microphone and tries it with you. By default, speech becomes text on your computer. With a live conversation, your voice goes to the AI you chose. Settings → Voice shows who hears you, so check it before you speak. If you said no to the microphone, open Settings → Access → Microphone. On Linux, add Whisper yourself or let an AI that understands speech hear you.
Using Omarchy? Follow the Hyprland guide to float the bar and bind shortcuts to show and stop it. Use one active display on Hyprland. X11 uses xdotool.
Using GNOME on Wayland? Set up the desktop portal. Approve GNOME’s permission dialog when it opens.
Using niri or Sway? Try the experimental mode for scroll, screenshot, open and label on one active display. Keyboard commands, voice and model requests are disabled.
Choose Check for updates from the menu bar or tray icon, or Settings → More → Updates. Opensky asks before downloading and again before restarting. It also offers to check GitHub once a day, and asks before the first check. If you’re on Windows 0.6.0, quit Opensky from the tray and run the latest installer once.
Keep the AppImage in a folder you can write to. The Linux archive and source builds open the release page for manual updates.
Open Opensky and follow setup. It tries your microphone, helps you choose an AI, turns on what your computer needs to allow and lets you practice three short requests.
More about each one · Costs · Screenshots · What each company receives
Press Ctrl + Space (⌃ Space on a Mac) or choose Ask Opensky from the menu bar or tray. Type, or press the microphone and talk. Drag the bar to move it. Point at it to see the settings button. If another app already uses the shortcut, press a new one under Settings → Shortcut.
To have Opensky ready when you sign in, turn on Settings → Open at login. It starts quietly and waits for the shortcut. Starting at login doesn’t turn on the microphone or screen sharing, even if Start listening when Opensky opens is on. To close it completely, choose Quit Opensky in the menu bar or tray.
To open Opensky from a fully closed state, use an OS launcher shortcut. On Windows and Mac, the Start menu or Applications folder already has Opensky; pin it or make a desktop shortcut if you want one. On Linux, see launcher shortcuts. The Omarchy binding below runs opensky too.
Important
Press or say Stop to end what Opensky is doing. A live conversation shares your mic and primary screen with that company, even when you’re silent. If you turn on Start listening when Opensky opens, it listens as soon as you open it. Close private windows and watch each action. What leaves your computer?
Where global shortcuts work, press Esc during a task to stop. Press it again within a second to hide the bar. On Hyprland, use the stop shortcut or run opensky --stop.
Try “point to the Search button.” Opensky checks the active window locally first. When it finds a matching control, it can point without sending a new screenshot to the model. For supported buttons, it can perform a requested click without moving your mouse. How targeting works
When does it ask first? Before it sends, buys, deletes, moves or records something, Opensky shows exactly what it’s about to do. Press or say Allow, or the other button. Paying and deleting need a click or a key. Prefer to approve every click and keystroke? Choose that under Settings → Ask before. What it asks about
Prefer to choose by number? On Mac, Windows or X11, type show numbers to label the controls in the active window. If the one you want has a 2 beside it, type click 2 and check the preview before approving. Choose a control by number
Doing the same thing every day? Save a workflow to repeat a short sequence of local commands. For example, save the steps for searching a page, then tell Opensky what to find each time.
Using a gamepad to move the mouse? Choose Settings → More → Pause when I move the mouse → Less if stick drift keeps pausing commands. How to test it
Español · Français · Deutsch · Português · العربية · Kiswahili · हिन्दी · বাংলা · 简体中文 · 日本語 · 한국어 · All languages →
Onboarding, settings, and the main controls follow your operating system’s preferred language, with English as the fallback. The app includes English, Korean, Simplified Chinese and Traditional Chinese.
For Chinese, an explicit script (zh-Hans or zh-Hant) takes priority. Otherwise Taiwan, Hong Kong, and Macao use Traditional Chinese and other Chinese locales use Simplified Chinese.
Settings → Voice → Language controls commands and replies independently. Changing the interface language does not change built-in command syntax or which languages a model understands.
Read Opensky’s README in 74 languages. Each guide covers installation, permissions, choosing a model, local voice control, latency, costs and troubleshooting. I kept the setting names in English so you can find them in the app.
Does a sentence sound awkward in your language? Suggest a correction in a comment. You can reply in your own language.
Open Settings → Voice → Language. Leave it on Automatic to switch languages, or pick one for short voice commands and replies.
Try typing Desplázate hacia abajo, مرر للأسفل, Sogeza chini or 向下滚动 in Automatic mode. All four scroll down locally. More complex requests depend on your model. The speech model in the Mac and Windows apps understands many languages. See which commands it recognized and how long they took.
Both apps let you control your desktop by voice or text. With Opensky, you choose the model and whether it processes your screen and audio locally or in the cloud.
Skydive availability varies by region. See OpenAI’s access guide and launch announcement for the December 2026 details.
Tokenstrom’s comparison of open-source Skydive alternatives recommends Opensky for Windows and Linux. You can check the latency measurements and inspect the test setup.
I asked Opensky to open Chrome, find a pink Instax Mini 13 at JB Hi-Fi and check the review. Then I asked it to add the camera to my cart and show me the result. I stopped before checkout.
Watch with captions · 33 seconds · Download the MP4 · Latency tests
I recorded this on Linux with ChatGPT and GPT-6.3 Astra in Fast mode. The run took 73 seconds. I trimmed the pauses and added a generated voiceover and music.
“Hey Opensky, can you open Chrome?” I play a few moves, hand over the game, then ask Opensky to put a screenshot of the board beside a poem in LibreOffice. We plan a night of stargazing in Excalidraw and pick a new desktop background from the Webb gallery.
Watch with captions · 3 min 40 s · MP4 · How I recorded it and image credits
I edited together several real Linux runs, shortened the waits and added a voiceover. For unedited timings, see the latency tests.
These screenshots show Opensky on macOS with sample data. See every screen.
“Scroll down” took 266 ms on my Mac with local Whisper and my ChatGPT subscription connected. I measured from the last voiced audio block to the first changed pixels in an offscreen Electron window. I picked GPT-6.1 Terra for harder requests. The scroll itself used zero screenshots, zero model calls and no OpenAI API key. With just Whisper, the median was 267 ms.
All 20 warm scrolls went the right way in 262–271 ms. I used generated speech on an M3 Max. A real microphone, OS input and physical display add work. Finding a button or finishing a task takes a different test.
Get the same setup, see how it works and rerun the test → · Raw data · Engineering blog
Those are three different tasks. How I timed each one
I asked Gemini Live to label the background color on a simulated desktop. Halfway through the voice clip, I switched the screen from blue to red. All eight runs came back red, four per model.
These are medians from real API calls with generated speech. Setup happens once per session. The second timer starts at the end of the clip and stops when an action is ready, before any click or keystroke. See all eight runs and try the test yourself.
I asked each model to point at seven controls in the original screenshots. The clock starts with an image in memory and stops when Opensky has checked the proposed mark. Every attempt counts, including misses.
MiniCPM Live answered a different question. I changed the color of a circle while speaking. It named the new color in all six warm trials, with a median wait of 1.31 s for text. Studio’s Memory Saver reduced the server’s sampled peak from 11.47 to 9.89 GiB in a separate session. MiniCPM can answer questions on its own. For desktop actions, choose a vision model and Whisper.
Run locally · How I timed each task and corrected a scoring error · Raw results
Does it work like Skydive?
OpenAI’s Skydive streams screen video and voice to the model while it works. Opensky’s closest option is Gemini Live. It streams speech and checks for screen changes about once a second. A change immediately after a frame can take nearly a second to show up.
For “scroll down” I took a shortcut. Whisper starts transcribing while Opensky waits for the pause at the end of the command. If you keep talking, Opensky throws away that early transcript. If you stop and the command matches, it can scroll immediately.
OpenAI’s speed test starts with new information on screen and ends with a click. My scroll test starts with the end of speech and measures a page moving. The results can’t establish which app is faster.
Choose an AI in setup, or change it later under Settings → Your AI. The one you have stays until the new one works. Compare three setups
On Linux, the app doesn’t include speech recognition yet. Add Whisper, use a live conversation, or let ChatGPT hear you if its model understands speech.
Signing in, changing models and tuning voice speed
- ChatGPT. Press Use ChatGPT and sign in. If you already use Codex, Opensky uses that sign-in. On supported models such as GPT-6.3 Astra, Settings → Your AI → Speed → Fast also shortens the pause that ends a command from 360 to 260 ms. It uses more of your plan. A failed request never switches you to API billing.
- Another model. Open Settings → Your AI. Opensky suggests a few, and More models lists the rest that can see pictures.
- Live conversation. Turn it on under Settings → Your AI. Your voice and screen go to that company until you stop, and it costs more. Stop ends both. Replies appear as text in the bar.
- Your own server. For a server on this computer, use an address like http://127.0.0.1:8080/v1. Addresses on your home network also work without encryption. Elsewhere, use https://. Opensky asks the server which models it has and tests a few with a tiny picture. If yours isn’t listed, type its name. What the server receives and how to set an environment key.
For Azure OpenAI, enter https://<resource>.openai.azure.com and type your deployment name as the model.
- API keys. Paste your key in setup, or set GEMINI_API_KEY, OPENROUTER_API_KEY, TRUSTEDROUTER_API_KEY, AI_GATEWAY_API_KEY, DEEPSEEK_API_KEY or OPENAI_API_KEY before you open Opensky. One OpenRouter key works for both ways of using it.
- Ollama, MonstarX Studio and MiniCPM from 0.8.0. If you connected one of these before, it keeps working. New connections to Ollama and Studio go through Connect your own server. MiniCPM Live can’t be chosen in the new setup.
Opensky is free. Built-in commands and local models have no API fees. ChatGPT uses your plan’s allowance.
For paid APIs, I assumed 30 six-second voice commands per hour, one action and a follow-up per command, and a new session every three commands.
Both Gemini Live estimates cover the same 30 commands. The difference is how long you leave sharing on between requests. DeepSeek charges double during peak hours (01:00–04:00 and 06:00–10:00 UTC on weekdays, except Chinese public holidays). See the rates and adjust the estimate for your own use. All amounts are in USD.
Type one command at a time to skip the model. If you’re already sharing your screen or mic, press Stop first to end that stream.
Try open downloads, next tab, zoom in, double click and bold the selection. For a follow-up, enter scroll down a bit, then a little more within 15 seconds. The same shortcuts work by voice whenever speech is turned into text on your computer.
Browse the local commands and see what stays on your computer →
I ran label 20 times on an Apple Silicon Mac with the bar already open. The median was 7.7 ms and the 95th percentile was 10.1 ms from submission to the overlay update, before the screen refreshed. Try npm run smoke on your machine.
Yes. Type built-in commands with no account, run a model locally or connect another provider. A ChatGPT subscription is optional.
Yes. Choose Keep it on this Mac or this PC in setup. After one 1.9 GB download, you can disconnect from the internet and ask Opensky to scroll, find a button or explain what’s on screen. On Linux, or to use your own model, set up offline voice control.
Open Settings → Voice before you speak. It shows where your voice goes with the AI you’re using.
- Your computer. This is the default on Mac and Windows, and the only way with your own server, DeepSeek, Vercel or TrustedRouter. Your AI gets the text.
- A live conversation. Your voice goes to that AI while you talk.
- ChatGPT. If Turn speech into text on this computer is off, ChatGPT gets a voice clip of each request, provided the model understands speech. It starts off on Linux. If you turned it off in an earlier version, it stays off after an update. Turn it on to keep the sound on your computer. Linux also needs Whisper for that. Starting Whisper doesn’t turn it on for you.
- OpenRouter on Linux. If the model you picked understands speech, OpenRouter and that model’s provider get a voice clip of each request. On Mac and Windows they get the text.
If speech recognition on your computer fails, voice stops. Opensky never sends the sound somewhere else instead.
No. Opensky turns speech into text on your computer, even when your model accepts audio. On Linux, start Whisper first.
If the transcript matches a built-in command like scroll down, Opensky runs it locally. For requests that need the model, Opensky sends the text and any required screenshots to your server. What leaves your computer?
If the bar shows {"steps": ...} or </tool_call>, the model may have written an action as plain text. Opensky displays text in message.content and only considers actions sent through message.tool_calls. In Settings → Your AI, choose a model that supports both images and native tool calls. If you run the gateway, check that it forwards tool calls in the Chat Completions response.
Try “Point to the mute button.” Opensky can mark the control on screen. It can also press the button for you. If that could cost something, it asks first. When Opensky asks.
Use Node.js 24 and npm. On Linux, install the desktop tools first.
git clone https://github.com/saadkamal/opensky.git
cd opensky
node scripts/check-lockfile.js
npm ci --ignore-scripts
npm start
If you try Opensky on a new desktop, I’d love to hear which shortcuts worked and whether the clicks landed where you expected. Report a bug or find your way around the code.
I built Opensky with GPT-6.3 Astra in Codex. Astra wrote the app and tests, helped me cut latency and packaged the builds for all three platforms. You choose the model when you run it.
Opensky is an independent project. You can use, change and fork the app under the MIT license. The desktop drivers, tests and artwork are here too. You don’t need an Opensky account or a private backend. Third-party tools, models and hosted services have their own terms. Benchmark credits.
Copyright 2026 Saad Kamal and Opensky contributors.
