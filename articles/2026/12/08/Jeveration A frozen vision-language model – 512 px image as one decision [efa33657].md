---
id: "efa3365731973796"
title: "Jeveration: A frozen vision-language model –> 512 px image as one decision"
url: "https://carol-lyh.github.io/Jeveration"
link: "https://carol-lyh.github.io/Jeveration"
source: "carol-lyh.github.io"
domain: "carol-lyh.github.io"
source_type: "community"
collector: "hackernews"
date: "2026-12-08T07:54:20Z"
published_date: "2026-12-08"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Naracion"]
language: "en"
summary: "Correction target\nRemoving the correction target lowers HPSv2.1 at similar GenEval. This suggests that distribution matching sets the composition, while the correction refines details.\nSystem One Models Now Generate\nA frozen vision-language model returns a whole 512 px image as one decision, in a single forward pass.\nNational University of Singapore\n*Equal contribution · †Corresponding author\n-…"
tags: []
orgs: []
topics: ["models & research"]
content_source: "fulltext"
word_count: 860
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50805459"
score: 76
comments: 12
community: "Hacker News"
---

# Jeveration: A frozen vision-language model –> 512 px image as one decision

carol-lyh.github.io · Naracion · 2026-12-08

Correction target
Removing the correction target lowers HPSv2.1 at similar GenEval. This suggests that distribution matching sets the composition, while the correction refines details.
System One Models Now Generate
A frozen vision-language model returns a whole 512 px image as one decision, in a single forward pass.
National University of Singapore
*Equal contribution · †Corresponding author
- 78 ms
- for a 512 px image, end to end on one H200
- 122×
- faster than Janus-Pro-7B, at 0.74 GenEval
- 1 checkpoint
- for text-to-image, image-to-image and dense prediction
System One models such as Jev return decisions through fast, parallel prediction. In this paper, we introduce Jeveration, showing that the same decision paradigm can also generate high-quality images in a single forward pass. Jeveration builds on a frozen vision-language model, repurposing its visual-semantic knowledge for holistic image generation. The key challenge is to maintain global consistency. A single prompt admits many valid images, yet parallel predictions must converge on a coherent whole. We therefore condition all positions on a shared random state to coordinate parallel predictions, so that each draw yields a different but coherent image. Since the model tends to ignore this state under direct image supervision, we first learn a distribution over discrete image codes to guide single-pass generation. Beyond text-to-image generation, we further unify image-to-image generation and dense prediction within the same architecture, so that one checkpoint supports all three tasks, each in one forward pass. Experiments show that Jeveration generates a 512×512 image in 78 ms, up to 122× faster than existing unified models, while maintaining competitive image quality and dense prediction performance.
How it works
Autoregressive models generate an image token by token, and diffusion models by iterative denoising. Jeveration removes the sequential sampling. It asks a frozen vision-language model for one typed decision, in which all 128 codes of the image are chosen in parallel.
One prompt admits many valid images. When every code is chosen on its own, different positions follow different images and the regions do not fit together. Jeveration draws one random state per image and conditions every position on it, so each draw yields a different but coherent image.
Trained on target images alone, the model ignores the random state. Training therefore has two phases.
- Learn the image distribution The model first learns to fill in masked image codes. This teaches it how the codes of an image depend on each other.
- Learn to decide The model then turns random states into whole images in one pass. The first-phase model judges each sample and guides the decisions until the codes fit together.
The first-phase model is used only in training, so inference stays a single forward pass.
The backbone is a frozen Qwen3.5-4B with shared LoRA adapters. Task heads read the decision tokens and return image codes, or segmentation, depth and surface normals for dense prediction.
Results
Selected 512 px samples, each from one forward pass. Select a picture to see its prompt.
Jeveration is the fastest model in the comparison at 77.8 ms and reaches 0.74 GenEval. It is 98× and 122× faster than Janus-Pro-1B and Janus-Pro-7B, and scores 0.11 higher GenEval than four-step Show-o Turbo-512 at the same resolution.
All models are timed on the same H200 at batch 1, including decoding, with released samplers at the listed steps and resolutions. Speedup is relative to Janus-Pro-7B, the slowest model listed. Params include our frozen backbone. Steps count sequential generator evaluations, or tokens for autoregressive models. Family names the image-generation family, including distilled variants. † and ‡ mark scores from the authors and from another paper.
The same checkpoint turns edge maps and depth maps into images, colorizes grayscale photos and transfers styles. A request takes 91.7 ms, only 14 ms more than text-to-image. Point at a picture or drag across it to compare input and output.
Structure tasks also receive a caption, while style tasks use a fixed instruction for each style. Structure fidelity on 341 held-out examples per task (HED and colorization by edge F1, depth by δ1) and style PSNR against paired targets.
The same checkpoint predicts segmentation, depth and surface normals on NYUv2 in about 78 ms. It reaches 67.7 mIoU, on par with dense-only models trained from the same backbone.
NYUv2, 654 test images. Dense-only models use the same backbone. ‡ is a reported result.
Ablations
The correction target brings a further gain in image quality, and the two branches of the image head together outperform either branch alone. Training on all tasks costs almost no text-to-image quality.
The image head predicts each code with two branches, one initialised from the tokenizer's codebook and a wider one that learns freely. Together they outperform either branch alone, measured on the first-phase model.
Adding image-to-image and dense tasks costs little text-to-image quality, with DPG at 78.24 against 78.61. Both runs receive about the same number of text-to-image updates.
Each card changes one component. Numbers are comparable within a card, not across cards.
@article{liu2026jeveration,
  title   = {Jeveration: System One Models Now Generate},
  author  = {Liu, Yuhe and Li, Qi and Zhang, Shihua and Wang, Xinchao},
  journal = {arXiv preprint arXiv:2611.24738},
  year    = {2026}
}
