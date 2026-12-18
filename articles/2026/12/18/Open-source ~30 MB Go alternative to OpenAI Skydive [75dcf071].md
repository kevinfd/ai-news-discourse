---
id: "75dcf071e3ca634a"
title: "Open-source ~30 MB Go alternative to OpenAI Skydive"
url: "https://github.com/web-casa/divemakeup"
link: "https://github.com/web-casa/divemakeup"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-18T05:30:04Z"
published_date: "2026-12-18"
collected_at: "2026-12-18T13:03:16Z"
authors: ["bigwhite"]
language: "en"
summary: "English · 简体中文\nOpen-source, cross-platform Skydive alternative — a 100% Go + MyGo Native GPU real-time visual desktop tutor & controllable AI Computer Use companion for macOS 14+, Windows 10/11, and Linux (Wayland & X11).\nSkydive Alternative · Screenshots · What's New in v0.4.2 · Downloads · Quick Start · Architecture · QA & Verification · Compliance\nIf you like the live screen-annotation and…"
tags: []
orgs: ["OpenAI", "Anthropic", "Cursor"]
topics: ["agents & coding", "models & research", "products & launches", "chips & infrastructure"]
content_source: "fulltext"
word_count: 782
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50947359"
score: 159
comments: 76
community: "Hacker News"
---

# Open-source ~30 MB Go alternative to OpenAI Skydive

GitHub · bigwhite · 2026-12-18

English · 简体中文
Open-source, cross-platform Skydive alternative — a 100% Go + MyGo Native GPU real-time visual desktop tutor & controllable AI Computer Use companion for macOS 14+, Windows 10/11, and Linux (Wayland & X11).
Skydive Alternative · Screenshots · What's New in v0.4.2 · Downloads · Quick Start · Architecture · QA & Verification · Compliance
If you like the live screen-annotation and voice-guided desktop workflow pioneered by OpenAI Skydive, but need Windows 10/11 & Linux support, macOS 14+ compatibility, open-source auditability, or bring-your-own models (BYOK) & local $0 tutoring, Dive Makeup is built cleanly from scratch for that exact role:
Every screenshot below is captured directly from Dive Makeup v0.4.2 running natively on macOS 14 Sonoma (2× Retina CoreText SF Pro) and Windows 11 24H2 (Direct3D 11).
More 2× Retina Screens (Onboarding Welcome & Privacy Guardrails)
v0.4.2 refines the desktop experience on MyGo v1.0.0-beta.14 with a redesigned Primary / Role Routing / API Keys Vault configuration workflow, Glacier Silk 2× Retina UI polish, and hardened safety & signing guarantees (adversarial matrix S01–S32):
v0.4.0 Foundation (5-Phase Architecture Highlights)
- 4-Tier Model Studio & Profiles: 4 one-click profiles (Offline Practice, Local Private, Balanced Hybrid, Flagship Cloud), L0/L1/L2/L3 + independent STT/TTS routing, opt-in CLI Subscription Bridges (ADR-0006), auto key-clear on BaseURL change.
- Precision Perception & Grounding: Hybrid AX/UIA → SoM → Numbered Nav → VLM (ADR-0005), 36-slot anti-overlap Set-of-Mark overlays, Windows HDR SDR-White-Level LUT calibration, and 6-clock latency telemetry.
- Whiteboard DSL v2 & $0 GuideMode: 60fps progressive vector ink strokes, bbox feedback + incremental erase(ids), $0 local GuideMode & LocalWatcher, live barge-in steering, safe workflow templates, and LiveBar geometry dodge.
- MCP 2.0 & Formal Linux M4: Observe-First Guard, <15ms preemptive stop, loopback HTTP/SSE MCP bridge, formal Linux Wayland/wlroots (8 transforms) + X11 support, --doctor --json, --bench --json, and 6-target CGO_ENABLED=0 CI gates.
- Zero Self-Pollution: Excludes its own floating LiveBar and annotation windows via native OS capture filters (SCContentFilter on macOS, WDA_EXCLUDEFROMCAPTURE on Windows, Portal/X11 exclusion on Linux) with region-mask fallback and automated self-pollution detection.
- Privacy Hard Floors: Automatically pauses or masks capture when password managers, OS authentication prompts, SecureInput fields, lock screens, or protected terminals take focus—plus explicit Private Mode locking capture to a single authorized app PID.
- Built-In Offline Sandboxes & Replay: Practice visual annotations with zero API key or network access across 3 built-in mock workspaces, and inspect steps on a 100% native GPU Replay timeline.
Download prebuilt installers from GitHub Releases.
Requires Go 1.27.5 (GOTOOLCHAIN=local). Always launch through dive-launcher, which orchestrates sibling binaries and defaults to read-only Tutor mode:
# Build all 7 sibling binaries
go build -o bin/ ./cmd/...
# Launch Dive Makeup (defaults to read-only M1 Tutor UI; follows OS language across 8 locales)
./bin/dive-launcher --lang en# Strictly read-only health check (zero network, zero secrets printed; supports --json)
./bin/dive-launcher --doctor --json
# Run built-in local micro-benchmarks (DSL parse p95, canvas error, stall rate)
./bin/dive-launcher --bench --json
# Run deterministic offline evaluation suite (3 sandboxes + DSL parser + L0 Decision rules)
./bin/dive-launcher --eval
# Print ready-to-paste Claude Desktop / Cursor / Codex MCP stdio config JSON
./bin/dive-launcher --print-mcp-config
Developer Gates, License Audit & Reproducible Local Packaging Commands
# Full CI verification suite (Zero-MyGo gate, ADR-0002/0004/0005/0006 allowlists, AST Gates 2b–2e,
# 7 binaries x 6 targets CGO_ENABLED=0 cross-compile, unit tests, CGO_ENABLED=1 -race, go vet)
./scripts/check_gates.sh
# Audit all third-party Go module licenses (enforces permissive MIT/BSD/ISC/Apache-2.0 only)
./scripts/check_third_party_licenses.sh
# Build reproducible installers locally
VERSION=0.4.2 ARCH=arm64 ./scripts/package_macos.sh
VERSION=0.4.2 ARCH=amd64 ./scripts/package_windows.sh
VERSION=0.4.2 ARCH=amd64 ./scripts/package_linux.sh
Dive Makeup strictly separates its MyGo GPU interface from a Zero-MyGo pure-Go core (CGO_ENABLED=0 across all 6 targets: darwin/arm64, darwin/amd64, windows/amd64, windows/arm64, linux/amd64, linux/arm64). Even if the UI were ever swapped or compromised, write privileges remain fenced behind OS-verified, HMAC-authenticated IPC and an isolated approval process.
Dive Makeup combines Go native fuzzing, golden protocol contract fixtures (tests/fixtures/protocol_fixtures.jsonl), S01–S32 adversarial security tests, deterministic visual regression manifests, and real-OS desktop verification:
# Run Go native fuzzing across 6 core packages (dsl, ipc, domain, privacy, realtime/{qwen,gemini}, store)
make fuzz FUZZ_TIME=10s
# Run micro-benchmarks (DSL parser, HMAC IPC framing, coordinate transforms, 1080p self-pollution scans)
make bench
# Run offline visual test suite with fail-closed anti-omission manifest check (78/78 expected cases)
make visual-offline
For real-OS desktop verification (pywinauto UIA + click-through + broker force-kill recovery on Windows 11, CGWindow/AXUIElement + privacy adversarial checks on macOS, Ubuntu X11/Wayland tests, and independent @midscene/computer black-box AI UX exploration), see qa/README.md.
Dive Makeup is a 100% Clean-Room Apache-2.0 implementation with zero AGPL, GPL, unlicensed, or proprietary code or assets.
Trademark & Independence Notice: Skydive and ChatGPT are products/trademarks of OpenAI. Dive Makeup is an independent, clean-room Apache-2.0 open-source Skydive alternative and is not affiliated with, sponsored by, or endorsed by OpenAI.
