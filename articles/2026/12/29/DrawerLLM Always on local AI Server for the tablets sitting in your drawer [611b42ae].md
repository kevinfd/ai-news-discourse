---
id: "611b42ae6095348c"
title: "DrawerLLM: Always on local AI Server for the tablets sitting in your drawer"
url: "https://yazlabs.com/case-studies/drawerllm"
link: "https://yazlabs.com/case-studies/drawerllm"
source: "Lobsters"
domain: "yazlabs.com"
source_type: "community"
collector: "rss"
date: "2026-12-29T10:56:55Z"
published_date: "2026-12-29"
collected_at: "2026-12-29T13:03:43Z"
authors: ["yazlabs.com by haku"]
language: "en"
summary: "I built DrawerLLM because I wanted to run large language models locally without buying expensive hardware or relying on cloud subscriptions. It turns any idle Android phone or tablet into a silent, 24/7 OpenAI-compatible inference server using llama.cpp and Vulkan GPU offload. \n The app handles UFS flash streaming for large MoE models and supports direct Hugging Face GGUF downloads, so you can…"
tags: ["android", "show", "ai"]
orgs: ["OpenAI", "Google", "Hugging Face", "Meta", "Samsung", "Intel"]
topics: ["chips & infrastructure", "models & research", "products & launches", "jobs & society"]
content_source: "fulltext"
word_count: 551
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# DrawerLLM: Always on local AI Server for the tablets sitting in your drawer

Lobsters · yazlabs.com by haku · 2026-12-29

DrawerLLM: Local AI Server
Turn any idle Android tablet or phone into a silent, low-power 24/7 OpenAI-compatible llama.cpp server — with Vulkan GPU offload, UFS flash streaming for 6–12 GB MoE models, live chat, and zero cloud subscriptions.
Promo & live demo
The problem
Millions of capable Android tablets and phones with fast 64-bit ARM CPUs, Adreno/Mali Vulkan GPUs, and UFS 3.1/4.0 flash sit unused in drawers while developers pay monthly fees for cloud AI APIs or keep 100W desktop GPUs idling overnight. Running local LLMs on Android previously meant wrestling with fragile Termux scripts, manual CMake builds, and OEM battery managers that silently killed the server ten minutes after the screen turned off.
What we built
DrawerLLM packages a real, production llama.cpp server into a clean, zero-setup Kotlin & Jetpack Compose Android app built specifically to stay alive 24/7 on a home or studio Wi-Fi network:
- Native ARM64 + Vulkan GPU engine: Cross-compiled llama-server with armv8.2-a+fp16+dotprod CPU kernels plus optional Vulkan GPU layer offloading (-ngl) for Adreno and Mali GPUs—exposing full OpenAI-compatible endpoints (/v1/chat/completions, /v1/models, /health, /metrics) and the built-in llama.cpp Web UI over LAN.
- Run models larger than RAM (Flash Storage Offload): Streams sparse MoE and 6–12 GB quantized models (Gemma 4 26B-A4B, Inkling 2 Mini 26B MoE, Qwen3 30B-A3B, Gemma 4 E4B/12B) directly from fast UFS flash storage using mmap, lazy on-demand tensor reads, --no-repack, and flash-backed disk prompt caching—with a live RAM & Flash Fit Preview before launch.
- Live streaming chat, voice & smart model discovery: Built-in token-by-token SSE chat with Mic + TTS voice mode, live tok/s telemetry, collapsible Thinking blocks for reasoning models, custom system prompts, opinionated per-device hardware recommendations (including Qwen3, Gemma 4, Llama 3.2, and Jev System-1 / OCR models), a live Hugging Face GGUF browser, and a resumable HTTP Range Foreground Service downloader.
- Headless homelab control (v1.3+): A built-in Remote Web Management Console (:8088) lets you switch models, run Multi-Model Router Mode, monitor Busy/Idle/Total slots plus session & all-time per-model usage metrics, benchmark tok/s and tok/W, and pair clients via QR Connect over LAN or Tailscale without touching the device.
- Engineered to stay alive 24/7: Persistent Foreground Service (specialUse) with WakeLock, Wi-Fi Low-Latency lock, /health crash watchdog, Thermal Guard auto-pause/resume, a 1% brightness pure-black Auto-Nightstand Mode HUD with anti-burn-in pixel shift, Home Widget, a Whole-Device Power & Energy Monitor (live wattage graph, total Wh/kWh, estimated electricity cost), a live System Monitor, and a multi-OEM Always-On checklist for Samsung, Xiaomi/HyperOS, Huawei/HarmonyOS, OnePlus/ColorOS, Vivo, and Pixel.
Real-world benchmark (Huawei MatePad dby2-w09)
We benchmarked DrawerLLM (llama-server b1-18e1bd7) in production on a Huawei MatePad (dby2-w09) serving gemma-4-E2B-it-Q4_K_M.gguf (text-only, 2 slots × 2048 context) end-to-end over Tailscale through our OpenAI-compatible homelab LLM router.
Throughput (gemma-4-E2B-it-Q4_K_M.gguf on Huawei MatePad dby2-w09)
Comparison vs. Termux & Desktop CPU
Running gemma-4-E2B-it-Q4_K_M.gguf natively through DrawerLLM delivers ~116.5 tok/s prompt evaluation and 14.4–15.6 tok/s generation over Tailscale—outperforming both our previous Termux setup and an Intel Core i7-8700T CPU server. In our own homelab, the tablet runs 24/7 as the primary worker for short/fast small_text_generation jobs, keeping bigger desktop GPU machines free while automatically failing over if the tablet goes offline.
App screens
Get DrawerLLM
- Google Play: Download DrawerLLM: Local AI Server on Google Play ($4.99 one-time — no ads, no IAP, no subscriptions)
- Privacy Policy: yazlabs.com/drawerllm/privacy
