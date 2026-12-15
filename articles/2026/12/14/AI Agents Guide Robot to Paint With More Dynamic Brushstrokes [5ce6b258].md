---
id: "5ce6b258052af02c"
title: "AI Agents Guide Robot to Paint With More Dynamic Brushstrokes"
url: "https://spectrum.ieee.org/ai-painting-dynamic-brushstroke"
link: "https://spectrum.ieee.org/ai-painting-dynamic-brushstroke"
source: "IEEE Spectrum"
domain: "spectrum.ieee.org"
source_type: "tech_press"
collector: "rss"
date: "2026-12-14T15:30:01Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Michelle Hampson"]
language: "en"
summary: "This article is part of our exclusive IEEE Journal Watch series in partnership with IEEE Xplore. Vincent Van Gogh’s The Starry Night has long captivated audiences around the world in large part due to the dynamic brushstrokes the artist used across the canvas. Long swirling brushstrokes make up the iconic sky, while short, rhythmic dashes give life to the dancing wind. Can AI ever replicate this…"
tags: ["Ai-art", "Robotic-arm", "Journal-watch"]
orgs: ["China", "OpenAI"]
topics: ["jobs & society", "agents & coding", "models & research", "robotics & autonomy"]
content_source: "fulltext"
word_count: 889
paywalled: false
image: "https://spectrum.ieee.org/media-library/close-up-of-an-industrial-robotic-arm-using-a-paint-brush-to-create-a-landscape-scene-on-paper.jpg?id=68899896&width=980"
discussion_url: null
score: null
comments: null
community: null
---

# AI Agents Guide Robot to Paint With More Dynamic Brushstrokes

IEEE Spectrum · Michelle Hampson · 2026-12-14

This article is part of our exclusive IEEE Journal Watch series in partnership with IEEE Xplore.
Vincent Van Gogh’s The Starry Night has long captivated audiences around the world in large part due to the dynamic brushstrokes the artist used across the canvas. Long swirling brushstrokes make up the iconic sky, while short, rhythmic dashes give life to the dancing wind. Can AI ever replicate this sort of intricate and captivating detail that the most talented artists have achieved?
In a recent study, researchers created an AI-guided robotic system that aims to better harness dynamic brushstrokes, similar to human artists. Dozens of people—including professional artists—evaluated its abilities and agreed: The new system outperformed all the other AI-guided methods evaluated in the study. The results were published 16 September in IEEE/ASME Transactions on Mechatronics.
Chao Guo is an Associate Professor at the Institute of Automation, Chinese Academy of Sciences, Beijing, China, who is passionate about art. “When looking at a good painting, it feels like having a conversation with the artist,” he says. “You can sense vivid emotions and atmosphere through the artwork and be deeply struck by it.”
However, Guo notes that learning to paint can be a long and demanding process that requires years of practice, and he envisions AI one day supporting people as a personalized “creative assistant” that makes art more accessible to everyone.
Toward better brushstrokes
Many AI systems designed to paint do so by guiding robotic arms. The models often follow pre-defined patterns for laying paint, in which coarse brushstrokes are done first, followed by finer marks. “In contrast, human artists employ different combinations of painting techniques and stroke characteristics, tailored to specific contents and regions,” Guo says.
He cites an example of a painting containing a table, a cat, a pitcher, and an apple. “Each object requires a distinct painting approach,” he says. “For example, straight strokes are needed to capture the geometric structure and wood grain of the table. Fine, fragmented strokes are used to create the fluffy texture and layered appearance of the cat’s fur.”
To achieve dynamic brushstrokes that are more natural and human-like, Guo and his colleagues developed a set of AI agents that work together to create a painting using a robotic arm. When given an image to replicate, a task planner first breaks down the target painting requirements into subtasks, and organizes and delegates the tasks to be executed. One agent then analyzes the content and semantics of the target artwork to derive an overall painting strategy. Another agent conducts multiple rounds of generate-evaluate-revise tactics to identify an optimal brushstroke sequence, while a final agent adopts the recommended plan and executes brushstroke sequence on canvas to produce a physical painting.
“Through generate-evaluate-revise cycles, the system continuously adjusts painting strategies and brushstroke parameters for different regions, progressively improving the painting quality and ultimately producing robotic paintings that look more natural and closely resemble human-created artworks,” Guo explains.
Rating the artwork
In their study, the researchers evaluated their robotic painting system by comparing its physical painting results with those of six other AI-driven methods, all prompted to paint the same image. They evaluated the artwork using LLMs, as well as 80 human evaluators, 37 of whom had professional art backgrounds. AIs and humans alike were asked to rate the paintings based on factors such as brushwork expressiveness, visual defects, human-likeness, and overall appeal.
On a scale of 0 to 100, the human evaluators rated the paintings done by the researchers’ model a score of 69.5, and awarded the other models scores ranging between 47.7 and 66.5. The AI evaluators were more bullish; GPT-5 gave the painting model by Guo and his colleagues an average score of 83.5, whereas the other six models scored between 53.8 and 78.2.
“Taken together, both AI evaluators and human participants favor our adaptive strategy, as it produces paintings with more coherent local details, more natural stroke organization, and greater overall visual appeal,” says Guo.
He notes that, currently, their system requires a large number of strokes, including redundant ones, resulting in lengthy painting times. As well, physically executing brushstrokes remains a technical challenge, meaning there are some discrepancies between the planned brushstrokes and those actually executed by the robot. In future work, his team plans to address this challenge by enabling the robot to make dynamic corrections during the painting process, just like a human artist.
This work is part of a collaborative initiative, called Parallel Art, that began in 2017 by Fei-Yue Wang, a professor at the Institute of Automation at the Chinese Academy of Sciences, who set out to explore ways of allowing AI to learn creative processes through human demonstrations, guidance, and evaluation feedback.
He says the teams’ robotic painting system has continued to evolve over the years, from creating simple sketches to autonomously painting relatively complex art and iteratively optimizing it. “We believe that with support from technologies such as LLM agents and world models, our system will gradually develop creative capabilities closer to those of humans,” Wang says.
- What Makes AI Art Worth Collecting? ›
- This AI Can Spot an Art Forgery ›
- When Does an AI Image Become Art? ›
Michelle Hampson is a freelance writer based in Halifax. She frequently contributes to Spectrum's Journal Watch coverage, which highlights newsworthy studies published in IEEE journals.
