---
id: "2e5b206e9354b3bf"
title: "Alibaba Qwen Releases Qwen-Image-3.5 for 100+ Round Image Editing"
url: "https://marktechpost.com/2026/12/30/alibaba-qwen-image-3-5-image-editing-model"
link: "https://marktechpost.com/2026/12/30/alibaba-qwen-image-3-5-image-editing-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-30T10:43:15Z"
published_date: "2026-12-30"
collected_at: "2026-12-30T13:03:40Z"
authors: ["Michal Sutter"]
language: "en"
summary: "Alibaba’s Qwen team has released Qwen-Image-3.5 , a hosted model that generates and edits images. The change is long edit chains: change 1 area, keep the rest, and repeat for 100+ rounds. For developers, the draw is price against quality. It scores 1,481 on the Image Edit Arena and charges $0.012 per 1K output image . \n\n TL;DR \n\n What it is: A hosted model for image generation, editing and…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "For Devs", "Generative AI", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Alibaba", "OpenAI", "Google"]
topics: ["models & research", "products & launches", "agents & coding", "chips & infrastructure"]
content_source: "summary"
word_count: 987
paywalled: false
image: "https://www.marktechpost.com/wp-content/uploads/2026/12/qyxyzvhlvhy.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Alibaba Qwen Releases Qwen-Image-3.5 for 100+ Round Image Editing

MarkTechPost · Michal Sutter · 2026-12-30

Alibaba’s Qwen team has released Qwen-Image-3.5 , a hosted model that generates and edits images. The change is long edit chains: change 1 area, keep the rest, and repeat for 100+ rounds. For developers, the draw is price against quality. It scores 1,481 on the Image Edit Arena and charges $0.012 per 1K output image . 

 TL;DR 

 What it is: A hosted model for image generation, editing and multi-turn editing from Alibaba’s Qwen team 

 Size: Parameter count not disclosed; 1M context listed , but prompts up to 4,500 tokens recommended 

 Runs on: Alibaba’s cloud only, through QwenCloud and Model Studio ; no local or quantized version 

 Performance: Top 4 on both Arena image editing boards, #8 on text-to-image 

 Best: 1,481 on single image edit , tied for #3 

 Worst: 1,338 on text-to-image , 91 points behind the leader 

 Price: $0.008 per input image, $0.012 per 1K output, $0.024 per 2K output 

 What is Qwen-Image-3.5? 

 Qwen-Image-3.5 is a proprietary image model from Alibaba that handles text-to-image, image-to-image and multi-turn editing. It runs on QwenCloud and Alibaba Cloud Model Studio . The launch post covers 4 capabilities: 

 Consistent editing: Demo chains run from 42 edits to 500 edits on a single Mona Lisa image. 

 Multi-reference fusion: 1 request accepts up to 10 reference images. 

 Native transparency: The model outputs 4-channel RGBA files, so no background removal step is needed. 

 Multilingual text: It renders dozens of languages, including Arabic, Hindi, Japanese and Korean. 

 The 100+ round claim is Alibaba’s own. The team shared demo chains, but no measured drift per round. 

 How does consistent editing work in the API? 

 Consistent editing is a flag, and it is off by default. The API reference lists 2 new parameters that only work with this model: 

 consistent_edit : Tries to preserve everything outside the requested edit. It needs a reference image. 

 force_rgba : Returns an alpha channel every time, even with prompt rewriting disabled. 

 The 2 flags are mutually exclusive. You cannot run a pixel-stable edit chain and force transparent output in the same call. The docs also say to use RGB references for iterative editing. 

 The API keeps no edit history. Your code must send the last output back as the next reference image. Result URLs expire after 24 hours, so save every round. 

 Copy Code Copied Use a different Browser curl "https://{WorkspaceId}.ap-southeast-1.maas.aliyuncs.com/compatible-mode/v1/images/generations" \
 -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
 -H "Content-Type: application/json" \
 -d '{
 "model": "qwen-image-3.5",
 "image": "PREVIOUS_RESULT_URL",
 "prompt": "Change only the stamp color to teal.",
 "size": "1024x1024",
 "consistent_edit": true
 }' 

 Prompt rewriting also changed. Qwen-Image-3.5 defaults to an agent mode for both generation and editing. Older Qwen image models only support that mode for generation. The launch post says agent mode can search the web for scene details. 

&&&

 How does Qwen-Image-3.5 perform on benchmarks? 

 Qwen-Image-3.5 is strongest at editing and weaker at pure generation. These scores come from Arena, where people vote on blind comparisons. They are not Alibaba’s own tests. All 3 boards were updated on December 29, 2026. 

 Single image edit : 1,481, tied for #3 and 36 points behind the leader. Qwen-Image-2.1 scores 1,363. 

 Multi image edit : 1,476, ranked #4. 

 Text-to-image : 1,338, ranked #8 of 91 and 91 points behind the leader. 

 Text rendering is its highest-scoring edit category at 1,544. The edit score rests on 4,537 votes with a margin of ±12, so close ranks may shift. 

 How does it compare with Nano Banana 3 and GPT Image 2.6? 

 It matches both on single image editing at about 1/5 of the median cost. Rivals offer larger output sizes. 

 Feature Qwen-Image-3.5 Nano Banana 3 GPT Image 2.6 Sunburst Qwen-Image-2.1 Maker Alibaba Google OpenAI Alibaba Weights Closed, hosted Closed, hosted Closed, hosted Open, research license Parameters Not disclosed Not disclosed Not disclosed 7B transformer Max output 2048×2048 8K 3840 px edge, 8.29 MP 2048×2048 (API) Reference images Up to 10 Multiple, cap not confirmed Up to 16 Up to 10 Transparent output Yes Yes Yes Yes Single image edit score 1,481 1,470 1,481 (Medium) 1,363 Multi image edit score 1,476 1,490 1,493 (Medium) Not listed by Arena Text-to-image score 1,338 1,338 1,416 (Medium) 1,227 Median cost per image, multi edit $0.01 $0.05 $0.05 Not listed by Arena List price $0.012 (1K), $0.024 (2K), plus $0.008 per input $0.0336 (1K), $0.0504 (2K), plus input tokens $30 per 1M output image tokens Free weights, non-commercial 

 Scores are Arena ratings read on December 30, 2026. Arena rounds its cost figures to the cent. 

 What does an edit chain cost? 

 An edit costs more than the headline price, because input images are billed too , including results you resubmit. At list prices , our math gives: 

 1 edit at 1K: $0.008 in plus $0.012 out, or $0.020. 

 100 chained edits: $2.00 at 1K, or $3.20 at 2K. 

 1 fusion of 10 references at 2K: $0.104, of which $0.080 is input. 

 The 2K tier starts above 2,250,000 output pixels. A 1024×1024 image bills as 1K, and a 1536×1920 image bills as 2K. 

 Key Takeaways 

 Qwen-Image-3.5 ties for #3 on Arena’s single image edit board at 1,481. 

 consistent_edit is off by default and cannot be combined with force_rgba . 

 100 chained edits cost about $2.00 at 1K, not $1.20. 

 Text-to-image is the weaker side: #8 of 91. 

 Weights, parameter count and latency are not public. 

 Check out the launch post , API reference , or try the model on QwenCloud . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Alibaba Qwen Releases Qwen-Image-3.5 for 100+ Round Image Editing appeared first on MarkTechPost .
