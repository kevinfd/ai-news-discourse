---
id: "3f4a5fbd08c42386"
title: "Genmo Introduces Mochi 2: A 45B World Model for Robot Control"
url: "https://marktechpost.com/2026/12/15/genmo-mochi-2-world-model-robot-control"
link: "https://marktechpost.com/2026/12/15/genmo-mochi-2-world-model-robot-control"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-15T12:30:29Z"
published_date: "2026-12-15"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Genmo has introduced Mochi 2, a 45B-parameter world model that simulates robots and also controls them. The Mochi 2 world model learned from video of more than 70 human and robot embodiments . For developers, that means 1 backbone can imagine a robot’s future and then act on it. Genmo reports zero-shot control of bimanual arms and a humanoid. \n\n TL;DR \n\n Size: 45B total parameters, sparse…"
tags: ["Agentic AI", "AI Infrastructure", "AI Paper Summary", "AI Shorts", "Applications", "Artificial Intelligence", "Computer Vision", "Editors Pick", "Embedding Model", "Enterprise AI", "For Devs", "Harness"]
orgs: ["Nvidia", "Google", "Hugging Face"]
topics: ["models & research", "robotics & autonomy", "chips & infrastructure", "policy & regulation"]
content_source: "summary"
word_count: 925
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Genmo Introduces Mochi 2: A 45B World Model for Robot Control

MarkTechPost · Asif Razzaq · 2026-12-15

Genmo has introduced Mochi 2, a 45B-parameter world model that simulates robots and also controls them. The Mochi 2 world model learned from video of more than 70 human and robot embodiments . For developers, that means 1 backbone can imagine a robot’s future and then act on it. Genmo reports zero-shot control of bimanual arms and a humanoid. 

 TL;DR 

 Size: 45B total parameters, sparse mixture-of-experts. Active parameters and context length. 

 Runs on: 1 NVIDIA B200 for real-time pipelined control , or 4 B200s for lower latency. 

 Performance: 59.6% on MolmoSpaces , the top end-to-end result in Genmo’s self-run comparison. 

 Best score: 93.1% on the Close-v1 suite of MolmoSpaces. 

 Worst score: 34.6% on Pick-and-Place-NextTo-v2 , the lowest of 9 suites. 

 Best thing: New tasks work without task-specific robot data. 

 How does the Mochi 2 world model work? 

 Mochi 2 is a sparse mixture-of-experts video diffusion model from Genmo. It predicts the next chunk of video from past frames. Training runs in 3 stages: image-to-video, long-context causal prediction, then few-step distillation. The backbone is then frozen, and lightweight heads read its features. 

 That gives the robot world model 3 uses: 

 Act: It predicts a video continuation from camera views and an instruction. An action head decodes robot commands. 

 Simulate: It takes an action trajectory and predicts the resulting video and robot state. 

 Score: A value head estimates task progress and completion. 

 2 data choices stand out. Genmo keeps and labels failed interactions rather than discarding them. It also trains on video that has no action labels. 

 The features appear data-efficient. An action head on Mochi 2 matched DINOv3’s final accuracy with 28 hours of teleoperation, versus 113 hours . 

&&&&

 How well does Mochi 2 perform on robot benchmarks? 

 Mochi 2 leads Genmo's end-to-end comparison on MolmoSpaces. The margin depends on prompts and on which rivals you count. 

 MolmoSpaces 

 MolmoSpaces is a simulated manipulation benchmark. Mochi 2 averaged 59.59% across 9 suites without DROID-specific fine-tuning. ZoeInside-VLA scored 49.5% , and NVIDIA's Cosmos3-Nano-Policy scored 39.0% . 

 2 details are important here: 

 Prompts: With the original instructions, Mochi 2 scored 45.84% . Gemini 3.7 Flash rewrote them into structured prompts to reach 59.59%. 

 Missing rival: Genmo's main table omits ARC, an October method that lifted Cosmos3-Nano-Policy to 57.6% . ARC relies on an external vision-language model at inference. 

 Zero-shot robot control on hardware 

 Mochi 2 completed 56 bimanual YAM tasks and 21 Unitree G1 tasks , each within 2 attempts. An operator supplied stage prompts but made no corrections. First-attempt success rates are not reported. 

 Scale also helped with an unfamiliar pan flip. Success rose from 5 of 10 trials to 10 of 10 between an early and a later checkpoint. 

 Simulation quality 

 Over 120-second rollouts, median end-effector error was 1.2 cm, versus 22.7 cm without action inputs. The simulator reproduced 94 of 119 recorded contact events. 

 Genmo also fine-tuned Ai2's MolmoAct2 on 160 imagined rollouts . Success rose from 45% to 55%. That gain was judged by Gemini 3.5 Flash inside the simulator , not on a physical robot. 

 On WorldJudge, Genmo's own blind test, Mochi 2 ranked first of 9 video models at 1154.2 Elo . Seedance 2.0 followed at 1071.5. The test covers 20 manipulation examples, rated by trained annotators. 1 further model was excluded over publication restrictions . 

 What hardware does Mochi 2 need? 

 Mochi 2 needs at least 1 NVIDIA B200 in the setup Genmo describes. GPU inference plus network transport takes 1,194 ms at p50 . Adding GPUs cuts that to 443 ms on 4 B200s. 

 The 40-step baseline took 29,266 ms . Distillation to 3 to 8 model evaluations delivered the largest single speedup. 

 Real time here means pipelined. The robot executes queued commands while the model predicts the next segment. Camera capture and controller time are extra. 

 How does Mochi 2 compare with other robot models? 

 The closest open alternatives are smaller and downloadable, but score lower on MolmoSpaces. They are also fine-tuned for the DROID robot setup, while Mochi 2 is not. 

 Feature Mochi 2 Cosmos3-Nano-Policy-DROID MolmoAct2-DROID π0.5-DROID Developer Genmo NVIDIA Ai2 Physical Intelligence Type World action model World action model Vision-language-action Vision-language-action Total parameters 45B 16B 5.4B Not disclosed Active parameters Not disclosed Not disclosed Not disclosed Not disclosed Context length Not disclosed 256K text tokens (reasoner) Not disclosed Not disclosed DROID fine-tuning No Yes Yes Yes MolmoSpaces, 9 suites 59.6% (self-run) 39.0% 25.9% 17.8% Inference hardware 1 to 4 NVIDIA B200 NVIDIA Ampere, Hopper or Blackwell Under 16 GB in bfloat16 More than 8 GB 

 MolmoSpaces figures use the 9-suite All-Combined view. Older 4-task averages for MolmoAct2 and π0.5 are higher and not comparable. 

 Key Takeaways 

 Mochi 2 uses 1 frozen 45B backbone to act, simulate and score. 

 It scores 59.6% on MolmoSpaces, but 45.84% without prompt rewriting. 

 It controls YAM arms and a Unitree G1 without task-specific data. 

 Real-time pipelined control needs at least 1 NVIDIA B200. 

 Check out the technical report , the Genmo blog post and the launch post on X . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Genmo Introduces Mochi 2: A 45B World Model for Robot Control appeared first on MarkTechPost .
