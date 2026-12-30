---
id: "135cd9df67c8c284"
title: "Show HN: Kanti TTS – 254KB CPU-Only, Open-Source Neural TTS Model"
url: "https://kantiai.com"
link: "https://kantiai.com"
source: "Kanti AI"
domain: "kantiai.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-29T14:34:56Z"
published_date: "2026-12-29"
collected_at: "2026-12-30T13:03:40Z"
authors: ["saretup"]
language: "en"
summary: "Kanti TTS is an open-source series of extremely small neural text-to-speech models that are optimized for clean and high quality speech of commonly used words. We are excited to launch preview of two of our models: Kanti Tiny (254 KB: 259,878 bytes) and Kanti Small (5.4 MB: 5,678,184 bytes, still in training and constantly improving. Free to try in the website and we will be launching it with…"
tags: []
orgs: []
topics: ["models & research"]
content_source: "fulltext"
word_count: 681
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51104266"
score: 234
comments: 80
community: "Hacker News"
---

# Show HN: Kanti TTS – 254KB CPU-Only, Open-Source Neural TTS Model

Kanti AI · saretup · 2026-12-29

ESP32-S3 N16R8
Kanti Tiny fits.
It may keep up with speech on two cores. Estimate: 0.56 to 0.97 seconds of work for each second of speech.
Its output matched the desktop build in an emulator of the ESP32-S3 with 8 MB of PSRAM.
Arduino Nano ESP32
Kanti Tiny fits.
It may keep up with speech on two cores. Estimate: 0.56 to 0.97 seconds of work for each second of speech.
Its output matched the desktop build in an emulator of the ESP32-S3 with 8 MB of PSRAM.
ESP32-S3 N8R2
Kanti Tiny fits.
It may need a short buffer on two cores. Estimate: 0.60 to 1.09 seconds of work for each second of speech.
Its output matched the desktop build in an emulator of the ESP32-S3 with 2 MB of PSRAM.
ESP32 with PSRAM (WROVER)
Kanti Tiny fits.
Expect a pause before each line. Estimate: 5.0 to 23 seconds of work for each second of speech.
Its output matched the desktop build in an emulator of the ESP32 with 4 MB of PSRAM.
ESP32-P4 with PSRAM
Kanti Tiny fits.
It keeps up with speech. On an Olimex ESP32-P4-PC it needs 0.50 seconds of work for each second of speech, on two cores with the vector unit.
Nico Cesar wrote that code and measured it on their board. All 50 test sentences matched the desktop build.
Raspberry Pi Pico 2, Arm cores
Kanti Tiny fits.
Expect a pause before each line. Estimate: 7.9 to 33 seconds of work for each second of speech.
Its output matched the desktop build, but we only emulated the processor (Cortex-M33), not the whole board.
Raspberry Pi Pico 2, RISC-V cores
Kanti Tiny fits.
Expect a pause before each line. Estimate: 14 to 85 seconds of work for each second of speech.
Its output matched the desktop build, but we only emulated the processor (32-bit RISC-V), not the whole board.
Teensy 4.1
Kanti Tiny fits.
Expect a pause before each line. Estimate: 1.4 to 7.2 seconds of work for each second of speech.
Its output matched the desktop build, but we only emulated the processor (Cortex-M7), not the whole board.
NUCLEO-H743ZI2
Kanti Tiny fits.
Expect a pause before each line. Estimate: 1.8 to 8.9 seconds of work for each second of speech.
Its output matched the desktop build, but we only emulated the processor (Cortex-M7), not the whole board.
ESP32-C3
Kanti Tiny fits.
We have run it on a real board. It took 9.96 seconds to generate “Hello, I am Kanti.”, and the samples matched the desktop build. Expect a pause before each line.
Use the separate C3 build, which doesn’t need PSRAM.
ESP32-S3 without PSRAM (N8)
Kanti Tiny fits.
It fits if the tables are read from flash. We don’t know how fast it is yet.
Its output matched the desktop build in an emulator of the ESP32-S3 without PSRAM.
ESP32 without PSRAM (WROOM)
Kanti Tiny needs more memory.
The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.
The version of this board with PSRAM has enough.
ESP32-C6
Kanti Tiny needs more memory.
The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.
ESP8266 NodeMCU
Kanti Tiny needs more memory.
The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.
The ESP8266 film on this page uses our earlier 16 kHz voice, which isn’t in the repo.
Raspberry Pi Pico, Pico W
Kanti Tiny needs more memory.
The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.
STM32F407 Discovery
Kanti Tiny needs more memory.
The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.
nRF52840 DK
Kanti Tiny needs more memory.
The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.
Arduino Uno R4 Minima
Kanti Tiny needs more memory.
The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.
