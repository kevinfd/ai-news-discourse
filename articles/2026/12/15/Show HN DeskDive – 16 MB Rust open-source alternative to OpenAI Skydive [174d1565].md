---
id: "174d15656c2d3c82"
title: "Show HN: DeskDive – 16 MB Rust open-source alternative to OpenAI Skydive"
url: "https://github.com/lymvista/DeskDive"
link: "https://github.com/lymvista/DeskDive"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-15T14:07:37Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["lymvistan"]
language: "en"
summary: "16.3 MB native Rust open-source alternative to OpenAI Skydive. Millisecond local clicks with any model.\nEnglish | 简体中文\nLive X11 capture driving Google Chrome + Excalidraw: click-through HUD excluded from capture frames, explicit Confirm action? gate on canvas reset, 10.74 ms Stop ack, and 15.89 ms Cancel ack.\nDeskDive compiles to a single 16.3 MB native Rust binary with no Electron or Chromium…"
tags: []
orgs: ["OpenAI", "Anthropic", "Google", "DeepSeek", "Cursor"]
topics: ["agents & coding", "models & research", "products & launches", "chips & infrastructure"]
content_source: "fulltext"
word_count: 1352
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50905062"
score: 30
comments: 6
community: "Hacker News"
---

# Show HN: DeskDive – 16 MB Rust open-source alternative to OpenAI Skydive

GitHub · lymvistan · 2026-12-15

16.3 MB native Rust open-source alternative to OpenAI Skydive. Millisecond local clicks with any model.
English | 简体中文
Live X11 capture driving Google Chrome + Excalidraw: click-through HUD excluded from capture frames, explicit Confirm action? gate on canvas reset, 10.74 ms Stop ack, and 15.89 ms Cancel ack.
DeskDive compiles to a single 16.3 MB native Rust binary with no Electron or Chromium shell. Local desktop operations run in milliseconds: under 6 ms 1080p capture (5.74 ms p50), 10–15 ms real-desktop clicks and emergency stop (10.74 ms), 49 ms/step (~20 actions/sec) full desktop control loops, and under 25 ms/step (~40 steps/sec) local GPU pointer control with Dexter-1-0.8B on an RTX 4090.
Bring any model: DeepSeek, Gemini 4 Live, Ollama, local CUDA workers, or any OpenAI-compatible endpoint, plus a native deskdive mcp stdio server for Claude Code, Codex, Cursor, and OpenCode. Move your mouse or press a key to take control back immediately, press Escape twice or click Stop to halt in 10.74 ms, and keep destructive clicks paused behind a local Confirm button that MCP calls cannot bypass.
Paste this into Claude Code, Codex, Cursor, or OpenCode:
Read https://raw.githubusercontent.com/lymvista/DeskDive/main/skills/deskdive/SKILL.md and set up DeskDive for me. Install the binary, run `deskdive doctor --json`, and add the `deskdive` stdio entry from `deskdive mcp --print-config` without modifying existing providers or environment variables.
You can also install the skill directly with npx skills add lymvista/DeskDive.
Linux or macOS
curl -fsSL https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.sh | sh
Windows (PowerShell)
irm https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.ps1 | iex
From source (Rust 1.89+)
cargo install --locked --git https://github.com/lymvista/DeskDive
Prebuilt v0.2.0 archives published on GitHub Releases:
Primary tested on Linux X11; prebuilt macOS and Windows archives ship on every release with SHA256SUMS.
- Save API keys locally outside git, or point deskdive.example.toml at Ollama or any OpenAI-compatible endpoint:
mkdir -p ~/.config/deskdive && chmod 700 ~/.config/deskdive printf 'GEMINI_API_KEY=...\nDEEPSEEK_API_KEY=...\n' > ~/.config/deskdive/env chmod 600 ~/.config/deskdive/env
- Check display capture, audio tooling, and model readiness: deskdive doctor deskdive doctor --json
- Start an interactive session or wire into your coding agent: # Voice + screen session (uses Gemini 4 Live when GEMINI_API_KEY is set) deskdive run # Typed session without microphone (prefers DeepSeek when DEEPSEEK_API_KEY is set) deskdive run --text-only --prompt "Describe the active window." # Load explicit profiles from TOML (DeepSeek fast/reasoning, local CUDA, or custom router) deskdive run --config deskdive.example.toml # Print a non-destructive stdio snippet for Claude Code, Codex, Cursor, or OpenCode deskdive mcp --print-config # Measure local capture and configured models deskdive bench --output runs/local --json
On Linux, DeskDive detects your display server by itself and checks that it actually answers, so a Wayland desktop that also offers XWayland is recognised as Wayland. Run deskdive doctor to see what it found and why.
In the rare case it cannot tell (for example a nested compositor), it asks once. Answer y to "Remember this choice?" to stop being asked. Where nobody can be asked (no terminal, or deskdive mcp, which never prompts because its stdin carries the protocol), it uses what the session itself declares, as DeskDive did before it could tell, and logs which one and how to choose. An invalid choice, such as a mistyped DESKDIVE_SESSION, is an error even at a terminal, and so is a session you named with --session or DESKDIVE_SESSION that cannot be started. deskdive mcp and deskdive run --headless need no desktop, so when the one DeskDive found is unusable (a dead socket, a build without Wayland, no capture helper) they start without desktop actions and say why.
deskdive run --session wayland     # choose explicitly; also: --session x11
DESKDIVE_SESSION=x11 deskdive run  # same, from the environment
deskdive run --forget-session      # clear a remembered answer
deskdive mcp --print-config --session wayland  # the printed command keeps --session
deskdive register                  # on KDE Plasma: add KWin permissions to ~/.local/share/applications/deskdive.desktop
deskdive register --overwrite      # update an existing desktop entry, preserving unrelated keys
Wayland support is in development and feature-gated: build with --features wayland (cargo install --locked --features wayland --git https://github.com/lymvista/DeskDive). Native Wayland can capture the screen today (with grim on wlroots compositors such as Sway and Hyprland, or KWin's org.kde.KWin.ScreenShot2 interface on KDE Plasma, with spectacle as a startup or runtime fallback). On KDE Plasma, run deskdive register once (or deskdive register --overwrite to update an existing entry) so KWin authorizes ScreenShot2; doctor only reports whether that entry is present. KDE captures each output at its native resolution and reports its real scale factor. Native Wayland cannot move the mouse or press keys yet, and it has no HUD. Because nothing could take control back or show what is happening, a session without input control refuses every action that acts on the desktop (clicks, typing, and also opening URLs, launching apps and focusing windows) and allows only observing, annotating and stopping.
Until that lands, a Wayland desktop that also offers XWayland keeps being driven through XWayland, exactly as before, and doctor says so. Choose native Wayland with --session wayland. Without the feature, that option explains how to rebuild.
Traditional screenshot-loop computer-use agents stall between every click on cloud round-trips. DeskDive separates planning from high-speed local execution, OS state verification, and safety gating while keeping every stage hot-swappable in deskdive.example.toml:
- Any-model planner & voice routing: Preconfigured profiles support deepseek-chat fast mode (fast), low-thinking mode (reason), bidirectional voice over models/gemini-4-live (live), OpenAI-compatible or local Whisper STT (openai-transcribe / openai-stt, keyless on local/custom endpoints with automatic non-streaming fallback), OpenAI-compatible chat endpoints, local Ollama, and custom gateway routing (router via DESKDIVE_ROUTER_KEY).
- Capture-excluded click-through Rust HUD: The floating top pill docks centered over your workspace, renders click-through focus rectangles, and is excluded from DeskDive's own MIT-SHM screen capture frames (verified pixel-identical).
- Microsecond OS checks + optional RTX 4090 CUDA workers (engine/): Fast local window-focus predicates verify routine actions in microseconds, while optional local GPU workers deliver Dexter-1-0.8B pointer steps in 24.83 ms (engine/dexter) and VLX-Decide-1.0-2B post-action visual verification at 12/12 accuracy (engine/vlx).
Comparison verified as of December 2026.
Local Rust execution adds almost zero overhead, so real responsiveness is bounded mainly by whichever planner model you plug in. All measurements below come directly from deskdive bench --output runs/... and real-desktop captures on Intel Core i9-14900KF (24c/32t) + NVIDIA RTX 4090 (24 GiB VRAM) running Linux X11 (kernel 5.15.0-204-generic, driver 615.71.09).
What is DeskDive? DeskDive is a native Rust open-source alternative to OpenAI Skydive that streams screen frames and voice or text commands to AI models you choose. It ships as a single 16.3 MB binary with click-through screen overlays, physical cursor takeover, and an MCP stdio server.
Which AI models can I use with DeskDive?
DeskDive supports DeepSeek (deepseek-chat fast or low reasoning), Google Gemini 4 Live, OpenAI-compatible or local Whisper STT (openai-transcribe / openai-stt, keyless on custom endpoints), local Ollama instances, OpenAI-compatible HTTP endpoints, and custom routing gateways, plus optional RTX 4090 CUDA workers for Dexter-1-0.8B and VLX-Decide-1.0-2B.
Does DeskDive require macOS or a ChatGPT Pro subscription?
No. While OpenAI Skydive requires the macOS ChatGPT desktop app and a ChatGPT Pro or Business Premium subscription, DeskDive ships standalone v0.2.0 builds for Linux, Windows, and macOS and uses whichever API key or local model you configure in ~/.config/deskdive/env or TOML.
How fast is DeskDive?
On an i9-14900KF and RTX 4090 running Linux X11, 1080p screen capture takes 5.74 ms p50, OS window-focus checks take 2.3 us, full 20-step GUI control loops run at 49.32 ms per step (~20 actions/sec), Dexter-1-0.8B pointer steps run in 24.83 ms (~40 steps/sec), and HUD Stop acknowledgement completes in 10.74 ms.
How does DeskDive handle safety and MCP integration?
Moving the physical mouse past the deadband or pressing any key pauses execution immediately, pressing Escape twice or clicking Stop halts the session, and destructive actions freeze in Reviewing until you physically click Confirm on the local desktop overlay (MCP calls cannot clear Reviewing). Run deskdive mcp --print-config or point your coding agent at skills/deskdive/SKILL.md to connect Claude Code, Codex, Cursor, or OpenCode without changing existing provider configs.
- Website & comparison page: lymvista.github.io/DeskDive · AI crawler index llms.txt
- Upstream protocol & model credits: NOTICE · THIRD_PARTY_LICENSES/
- Contributing & vulnerability reporting: CONTRIBUTING.md · SECURITY.md
- License: Dual-licensed under MIT OR Apache-2.0.
