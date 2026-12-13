---
id: "cb6d66f55e8d152e"
title: "Show HN: GPT-6.3 Astra and Gemini made GEB videos and playgrounds"
url: "https://signalandnoise.email/projects/geb-astra"
link: "https://signalandnoise.email/projects/geb-astra"
source: "Signal & Noise"
domain: "signalandnoise.email"
source_type: "community"
collector: "hackernews"
date: "2026-12-12T05:52:09Z"
published_date: "2026-12-12"
collected_at: "2026-12-13T13:04:28Z"
authors: ["synthiacipher"]
language: "en"
summary: "← Code-Based Videos · All Projects\nHead-to-Head Benchmark · GPT-6.3 Astra (Max Reasoning) · Single-Shot Autonomous Build\nStrange Loops: Gödel, Escher, Bach\nWhat does OpenAI’s GPT-6.3 Astra (running at reasoning.effort = \"max\" via OpenRouter) produce when handed a single minimal prompt in a completely isolated sandbox? Below are its unedited 6m 22s code-rendered video essay and six-experiment…"
tags: []
orgs: ["OpenAI", "Google", "xAI", "Apple", "IBM"]
topics: ["models & research", "robotics & autonomy"]
content_source: "fulltext"
word_count: 522
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50862998"
score: 14
comments: 9
community: "Hacker News"
---

# Show HN: GPT-6.3 Astra and Gemini made GEB videos and playgrounds

Signal & Noise · synthiacipher · 2026-12-12

← Code-Based Videos · All Projects
Head-to-Head Benchmark · GPT-6.3 Astra (Max Reasoning) · Single-Shot Autonomous Build
Strange Loops: Gödel, Escher, Bach
What does OpenAI’s GPT-6.3 Astra (running at reasoning.effort = "max" via OpenRouter) produce when handed a single minimal prompt in a completely isolated sandbox? Below are its unedited 6m 22s code-rendered video essay and six-experiment interactive field guide — published untouched so you can compare it directly against Gemini’s build.
Interactive Field Guide (Unedited Standalone App)
Six interactive experiments built from scratch by GPT-6.3 Astra — The sentence, The canon, The drawing, The MU puzzle, The code, and The colony — with a draggable 3D trefoil cover and self-hosted typography.
Experiment Telemetry & Methodology
ModelGPT-6.3 Astra
Reasoningeffort = max
OpenRouter Cost$10.12
Wall Clock38m 09s
Agent Turns120 (127 calls)
Visual QA Frames43 inspected
- Independent stack choices: Rather than Remotion, Astra rendered all 11,460 frames (30 fps) with Node @napi-rs/canvas piped to FFmpeg, paired with alternating parchment and astronomical-indigo editorial design and self-hosted Newsreader, DM Sans, and IBM Plex Mono fonts.
- Audio & sync choices: Left completely open in the prompt, Astra queried xAI’s live TTS docs, selected the lux voice with word-level timestamps for visual sync, synthesized a procedural Python score mastered to EBU R128 loudness, and embedded both MP4 chapter markers and closed captions.
- Autonomous verification: Astra inspected 43 rendered video frames and desktop/mobile companion screenshots via vision tools, and ran headless Playwright checks across Chromium, WebKit, and Firefox before finishing.
- Publication integrity: Only the master MP4 was web-transcoded with -movflags +faststart to fit GitHub Pages file limits; zero creative, visual, audio, or companion code edits were made.
Read the exact verbatim single-shot prompt given to GPT-6.3 Astra
Create a 100%-code-generated video essay (16:9, 1920x1080, roughly 4 to 7 minutes) and a standalone interactive web companion distilling Douglas R. Hofstadter's *Gödel, Escher, Bach: an Eternal Golden Braid*.
You have complete creative and technical freedom over the narrative structure, visual aesthetic, animation/rendering stack, music/audio/narration approach, and interactive experiences. Prioritize substantive intellectual clarity and genuinely memorable design over superficial polish.
Deliverables (save inside the workspace):
1. Final rendered video: `out/geb_video.mp4` (1920x1080, 16:9, H.264/AAC, web-ready)
2. Standalone interactive web companion: `companion/index.html` (plus any local CSS/JS/assets it loads cleanly via relative paths, playable in any modern desktop or mobile browser with no build step required to open)
Verification expectations:
- Render the complete final MP4 and verify its duration, resolution, and audio streams with `ffprobe`.
- Visually inspect key rendered frames (using your `view_image` tool) and fix any text overlaps, clipping, or layout bugs before finalizing.
- Verify your interactive companion has clean syntax and working controls (you can also screenshot/test it with headless Chromium/Playwright if helpful).
Local environment facts:
- OS: macOS (Apple Silicon)
- Installed runtimes/CLIs: `node` (v26.5), `npm`, `npx`, `python3`, `ffmpeg`, `ffprobe`, `playwright`, `chromium`, macOS `say`
- Audio/narration is completely open: use whatever mix of narration, procedural music/sound, TTS, or Web Audio you think serves the piece best. (`XAI_API_KEY` is available in your shell environment if you wish to use xAI APIs; you may also install packages via `npm` or a local Python `.venv` inside the workspace.)
