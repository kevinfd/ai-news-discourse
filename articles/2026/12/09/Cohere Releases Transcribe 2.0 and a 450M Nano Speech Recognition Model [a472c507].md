---
id: "a472c50707fea0c5"
title: "Cohere Releases Transcribe 2.0 and a 450M Nano Speech Recognition Model"
url: "https://marktechpost.com/2026/12/09/cohere-transcribe-2-0-open-speech-recognition-model"
link: "https://marktechpost.com/2026/12/09/cohere-transcribe-2-0-open-speech-recognition-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-09T23:43:06Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Cohere has released Cohere Transcribe 2.0 , a 2B-parameter open-weight speech recognition model. A smaller Transcribe 2.0 Nano ships alongside it at 450M parameters. Both use the Apache 2.0 license and cover 14 languages. Cohere Transcribe 2.0 adds word-level timestamps and automatic language detection over the March 2026 model . For developers, it is a permissively licensed option for batch…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Audio Language Model", "Editors Pick", "For Devs", "Language Model", "New Releases", "Staff", "Tech News"]
orgs: ["Cohere", "OpenAI", "Hugging Face", "Nvidia", "Alibaba", "China"]
topics: ["models & research", "products & launches", "chips & infrastructure", "agents & coding"]
content_source: "summary"
word_count: 920
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Cohere Releases Transcribe 2.0 and a 450M Nano Speech Recognition Model

MarkTechPost · Asif Razzaq · 2026-12-09

Cohere has released Cohere Transcribe 2.0 , a 2B-parameter open-weight speech recognition model. A smaller Transcribe 2.0 Nano ships alongside it at 450M parameters. Both use the Apache 2.0 license and cover 14 languages. Cohere Transcribe 2.0 adds word-level timestamps and automatic language detection over the March 2026 model . For developers, it is a permissively licensed option for batch transcription, dictation and meeting pipelines. 

 TL;DR 

 Size: 2B parameters (Nano: 450M). Encoder-decoder; audio over 35 s is split automatically at quiet points. 

 Runs on: Benchmarked on single H100, H200 and B200 GPUs. Model Vault uses 1 H100 80GB per replica. Nano targets consumer devices. 

 Performance: Most accurate open model on the Open ASR Leaderboard at release, third overall (Cohere-reported). 

 Best: 2.99% average WER on FLEURS across 14 languages. 

 Worst: 21.16% WER on CS-FLEURS code-switching. 

 What is Cohere Transcribe 2.0? 

 Cohere Transcribe 2.0 is an open ASR model from Cohere that turns audio into timestamped text. It supports English, French, German, Italian, Spanish, Portuguese, Greek, Dutch, Polish, Mandarin, Japanese, Korean, Vietnamese and Arabic. 

 The model has 2 output modes. Verbatim mode, the default, keeps fillers and repetitions. Clean mode removes them , which suits dictation. Cohere lists Superwhisper, Handy, Spokenly, TypeWhisper, Whisper Memos and OpenWhispr as on-device dictation apps. 

 How does the architecture work? 

 Transcribe 2.0 is a Conformer-based encoder-decoder trained from scratch . 

 Encoder: a new FastConformer variant with rotary embeddings, QK normalization, SwiGLU and RMSNorm. 

 Decoder: a lightweight Transformer with grouped-query attention. 

 Input: audio resampled to 16 kHz mono, then converted to a log-Mel spectrogram. 

 Timestamps: 2 small encoder heads predict word timing, trained with Bayes Risk CTC. 

 Timestamps resolve to 10 ms in transformers and 80 ms on the vLLM path. Word timing was evaluated only on English, French and Dutch. 

 How does Cohere Transcribe 2.0 score on benchmarks? 

 On 7 public English sets from the Open ASR Leaderboard, Transcribe 2.0 scores 4.39% WER. Cohere says that is 1.87 points better than its March model and 3.45 points better than Whisper large-v3. Across all 9 sets it scores 4.97%, versus 6.72% for the predecessor. Nano scores 5.22% and 5.77%. 

 Multilingual results are strong. FLEURS averages 2.99% WER across 14 languages. On 6 European languages, Transcribe 2.0 averages 2.55%. The closed ElevenLabs Scribe v3 still edges it there at 2.45%. 

 Noisy audio is the clearest win. On CHiME-6, Transcribe 2.0 scores 13.26% WER. Scribe v3 scores 21.50% and Whisper large-v3 scores 20.29%. The model also ranks first on the Far-field ASR Leaderboard at 8.13%. 

 Hallucination dropped sharply. On HushBench non-speech clips, Transcribe 2.0 produced output 0.00% of the time. Nano scored 0.61%, versus 48.71% for the March model . 

&&

 How fast is it, and what hardware does it need? 

 On 1 H100 with vLLM on long-form audio, Transcribe 2.0 runs at 4,310x real time. Nano reaches 8,120x. Whisper large-v3-turbo hits 3,479x on the same setup. Word timestamps cut throughput by 8% for the 2B model and 20% for Nano. 

 Offline batch inference on an H200 with Fast-GPU-ASR exceeds 8,700x for Transcribe 2.0. Nano exceeds 20,000x. On 1 B200, the 2B model transcribes 60 s of audio in 0.14 s. 

 How can developers access it? 

 Weights: Transcribe 2.0 and Nano on Hugging Face, plus a demo Space . 

 vLLM: a packaged repo serves an OpenAI-compatible /v1/audio/transcriptions endpoint. 

 transformers: needs Python 3.11+ and an install from the main branch. 

 Cohere API: POST /v2/audio/transcriptions , with a free rate-limited trial key. Files are capped at 25MB. 

 Managed: Model Vault, priced per GPU hour. Both models are also in North and Compass. 

 How does it compare with other speech models? 

 Feature Cohere Transcribe 2.0 Transcribe 2.0 Nano Whisper large-v3 Qwen3-ASR-1.7B Parakeet TDT 0.6B v3 ElevenLabs Scribe v3 Developer Cohere Cohere OpenAI Qwen NVIDIA ElevenLabs Parameters 2B 450M 1,550M 1.7B 600M Not disclosed License Apache 2.0 Apache 2.0 Apache 2.0 Apache 2.0 CC BY 4.0 Closed API Languages 14 14 99 30 + 22 Chinese dialects 25 European 90+ Word timestamps Built in Built in Yes Via separate Qwen3-ForcedAligner-0.6B Yes Not disclosed Long audio Auto-chunks over 35 s Auto-chunks over 35 s 30 s window, chunked long-form Long audio supported, no limit stated 24 min full attention, 3 h local attention Files up to 15 hours 6 European languages avg WER (Cohere-run) 2.55% 3.77% 4.50% 4.98% Not disclosed 2.45% CHiME-6 WER (Cohere-run) 13.26% 14.92% 20.29% Not disclosed Not disclosed 21.50% Access HF, Cohere API, Model Vault HF, Cohere API, Model Vault HF HF HF ElevenLabs API 

 WER rows come from Cohere’s evaluation . Competitors have not published matching runs. 

 Key Takeaways 

 Cohere Transcribe 2.0 is a 2B Apache 2.0 ASR model covering 14 languages. 

 It scores 4.39% English WER and 2.99% on FLEURS (self-reported). 

 Noisy audio is its edge: 13.26% on CHiME-6 vs 21.50% for Scribe v3. 

 The 450M Nano runs 8,120x real time on 1 H100 with vLLM. 

 No diarization, native streaming or custom vocabulary yet. 

 Check out the technical report , the model card and the API docs . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Cohere Releases Transcribe 2.0 and a 450M Nano Speech Recognition Model appeared first on MarkTechPost .
