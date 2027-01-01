---
id: "253295b2eb057710"
title: "CMU’s Latent Space Programming Lifts MiniMax-H3 to 64.9% on Physics-IQ"
url: "https://marktechpost.com/2026/12/31/cmu-latent-space-programming-minimax-h3"
link: "https://marktechpost.com/2026/12/31/cmu-latent-space-programming-minimax-h3"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-31T17:58:14Z"
published_date: "2026-12-31"
collected_at: "2027-01-01T13:03:21Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Carnegie Mellon University (CMU) researchers have introduced Latent Space Programming (LSP). The method edits generative models while they generate. A frontier LLM writes code that changes the model’s internal states, and the weights stay frozen. On Physics-IQ Verified , the research team report that open-weight MiniMax-H3 rises from 39.8% to 64.9%. \n\n TL;DR \n\n What: LSP is a method. Its main…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning", "New Releases"]
orgs: ["Hugging Face", "Alibaba", "UK"]
topics: ["models & research", "agents & coding", "chips & infrastructure", "robotics & autonomy"]
content_source: "summary"
word_count: 997
paywalled: false
image: "https://www.marktechpost.com/wp-content/uploads/2026/12/kzend4jqkik.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# CMU’s Latent Space Programming Lifts MiniMax-H3 to 64.9% on Physics-IQ

MarkTechPost · Asif Razzaq · 2026-12-31

Carnegie Mellon University (CMU) researchers have introduced Latent Space Programming (LSP). The method edits generative models while they generate. A frontier LLM writes code that changes the model’s internal states, and the weights stay frozen. On Physics-IQ Verified , the research team report that open-weight MiniMax-H3 rises from 39.8% to 64.9%. 

 TL;DR 

 What: LSP is a method. Its main base model, MiniMax-H3, has 33B dense parameters . Clips run 4 to 15 seconds. Token context: Not disclosed. 

 Performance: Beats the previous best on 3 of 3 physics tests , by the research team’s own scoring. 

 Best: 72.2% on Physics-IQ Verified video to video, against 66.1% for Odyssey-3 Pro. 

 Worst: 14.25% success on simulated GR00T N1.6 cup pickup, up from 5.5%. 

 Bottom line (best): Large physics gains with no training. 

 Bottom line (worst): Self-reported results, undisclosed cost, and no public code yet. 

 What is Latent Space Programming? 

 Latent Space Programming is a training-free method that lets an LLM program a generative model’s hidden states. 

 It needs 2 parts: an LLM, and a pretrained model whose internal states can be read and modified. That rules out closed APIs that return only finished output. 

 How does Latent Space Programming work? 

 The LLM works in a loop. It writes a latent program, runs it, checks the output and revises the code. In video models, a program can modify 3 kinds of state : 

 Encoder features: shifted in space or time to move the camera or objects. 

 Noisy latents: refined or re-noised in selected patches during sampling. 

 Attention patterns: steered so moving objects stay linked to earlier views. 

 The page’s example is a skateboarding clip of Tony Hawk’s 900° spin. Astra shifts background features to create a 32° orbit and a 1.5× zoom. It then steers attention to sync the backlight with the spin. A final repair changes just 290 of 154,560 latent positions. 

 For long clips, the LLM also keeps a scene record, such as a chess position. The demos run for up to a minute. 

&&&

 How does LSP score on physics benchmarks? 

 LSP beats the previous best on all 3 physics tests the authors report. Sol 6.2 and Astra 6.3 each wrote programs for the same frozen MiniMax-H3, with up to 5 iterations . 

 Image to video: 39.8% alone, 61.1% with Sol and 64.9% with Astra. The previous best was 55.1%. 

 Video to video: 47.9% alone, 68.4% with Sol and 72.2% with Astra. The previous best was 66.1%. 

 World Models’ Last Exam in Physics : 54.9% alone, 70.2% with Sol and 70.5% with Astra. The previous best was 62.17%. 

 Read the comparison with care. The 55.1% and 66.1% baselines used LLM-written prompts and the best of 8 samples . LSP used repeated LLM revision instead. The page does not report compute for either approach. 

 These LSP scores are self-reported. The public leaderboard did not list them when we checked on December 31, 2026. It does confirm the base model at 39.79%. 

 What can LSP control beyond video? 

 The research team apply the same idea to 5 other areas , with mixed gains: 

 Audio: AudioX-MAF count error falls from 0.735 to 0.453 on AudioTime. 

 Proteins: Steering ESMFold2 toward the open shape of CD73 lifts TM-score from 0.620 to 0.882. 

 Cell imaging: Nuclei mask mAP rises from 0.611 to 0.707 on CELL-Diff3D. 

 Robot policies: GR00T N1.6 cup pickup rises from 5.5% to 14.25% across 400 paired trials. 

 Image editing: LSP scores 4.19 out of 5 overall, behind the native Qwen-Image-2.1 editor at 4.28. 

 How does LSP compare with Cosmos3-Super and Odyssey-3 Pro? 

 LSP is a control layer, while its rivals are full models. Cosmos 3 remains the more practical open option for commercial teams today. 

 Feature LSP + MiniMax-H3 MiniMax-H3 alone Cosmos3-Super Odyssey-3 Pro Type LLM-written control over a frozen model Open-weight video and audio model Open omnimodal world model Proprietary world model Parameters 33B base; LLM not disclosed 33B dense 64B Not disclosed ( 14B for base Odyssey-3) Clip length Demos up to about 1 minute 4 to 15 seconds 5 to 400 frames Not disclosed Resolution Not disclosed 768p open; 2K through API Up to 720p 1280×720 License LSP: none yet. H3 terms apply to the base Community; excludes US, EU, UK, South Korea OpenMDW 1.1, commercial use allowed Proprietary Hardware Not disclosed 4 GPUs in SGLang examples 8x H200, H100 or A100 recommended Not disclosed Physics-IQ Verified, image to video 64.9% 39.79% 55.10% best of 8; 48.62% single 54.69% best of 8; 49.99% single Physics-IQ Verified, video to video 72.2% 47.9% 65.47% best of 8 66.10% best of 8; 63.37% single World Models’ Last Exam, Physics 70.5% 54.89 42.46 Not disclosed ( 62.17 for Odyssey-3) Cost per video, image to video Not disclosed $0.438 $0.539 single; $2.901 best of 8 $0.267 single; $2.056 best of 8 Availability Demos only; code promised Weights and API Weights Research preview 

 LSP figures use Astra 6.3. Cosmos3-Super scores use Astra-written prompts. Costs are the leaderboard’s normalized estimates. Checked December 31, 2026. 

 Key Takeaways 

 LSP lets an LLM edit a frozen model’s latents during generation. 

 MiniMax-H3 rises from 39.8% to 64.9% on Physics-IQ Verified image to video. 

 Rival scores used best-of-8 sampling, so the methods are not like for like. 

 Robot success more than doubles on cup pickup, but only to 14.25%. 

 Paper and code are not out yet, so independent checks must wait. 

 Check out the project page and the announcement thread . All LSP results above come from the authors. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post CMU’s Latent Space Programming Lifts MiniMax-H3 to 64.9% on Physics-IQ appeared first on MarkTechPost .
