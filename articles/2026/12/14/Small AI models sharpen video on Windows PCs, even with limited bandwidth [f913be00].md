---
id: "f913be00e4b20f44"
title: "Small AI models sharpen video on Windows PCs, even with limited bandwidth"
url: "https://commandline.microsoft.com/small-models-real-time-frames-bringing-streaming-super-resolution-to-windows-11-pcs"
link: "https://commandline.microsoft.com/small-models-real-time-frames-bringing-streaming-super-resolution-to-windows-11-pcs"
source: "Microsoft Source"
domain: "commandline.microsoft.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-14T20:35:04Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["sbaynes"]
language: "en"
summary: "Tags: \n\n AI Technology \n\n The post Small AI models sharpen video on Windows PCs, even with limited bandwidth appeared first on Source ."
tags: ["Company News", "AI", "Technology"]
orgs: ["Microsoft"]
topics: ["models & research", "chips & infrastructure", "products & launches"]
content_source: "fulltext"
word_count: 1785
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Small AI models sharpen video on Windows PCs, even with limited bandwidth

Microsoft Source · sbaynes · 2026-12-14

What does it take to make video streams look sharper on PCs without touching the network, the codec, or the cloud? Every frame that arrives over a constrained connection, or a game rendered at reduced resolution to sustain its frame rate, must be restored on the device itself. That restoration must finish inside a frame budget measured in milliseconds, and it must run on hardware that ranges from NPUs in a Copilot+ PC to CPUs across multiple generations.
Why streaming super resolution is hard
Super resolution on a live stream is a different problem from upscaling a photo. Three constraints are coupled, and relaxing any one of them breaks the experience.
The first is the frame budget. At 30 fps, every frame has about 33 ms from arrival to display; at 60 fps, about 16.7 ms; and at 120 fps, only 8.3 ms. Decoding, color conversion, and composition all take their share, leaving a limited processing window for the model to meet real-time performance targets.
Video 1. Real-time super resolution on a video call. The slider sweeps between the received 640×360 stream (left) and the output upscaled 2× on the device (right); every frame was enhanced live as the video played, inside the frame budget described above. Source clip: “Johnny” test sequence (via Xiph.org).
The second is footprint and power. The model runs next to the app that needs it: a meeting, a video player, or a game that’s already using the GPU. The model should be designed to minimize additional power consumption and avoid interfering with the workloads it’s intended to improve.
The third is diversity. Faces, camera-captured text, rendered game frames, and footage from a shaking phone each need a different solution, and one generic enhancement model isn’t good enough for all of them. The same model also must run across NPUs, GPUs, and CPUs from several silicon vendors.
The technical advances behind the models
Tiny, task-specialized, non-generative models
Instead of one large general-purpose network, we train compact models that each specialize in one kind of content. In the latest release, the family grew from two models for a single scenario to seven non-generative models across four scenarios. The models reconstruct resolution from evidence in the signal rather than inventing new content, which keeps faces true to the person represented and keeps text legible instead of plausible looking.
Size is where this approach pays off most. The face-focused CPU model ships as an INT8 ONNX file of only about 200 KB, small enough to embed virtually in any application, with minimal loss in video quality. Because inference runs locally on the device, these models don’t require cloud-based inference or token-based API usage.
Train big, ship small: How we trained the models
The models we ship are tiny, but the networks we train are not. Small networks are hard to optimize: trained directly, they settle well below the quality their size could support. We close that gap with structural reparameterization in an architecture we call FoldNet. Each model is trained in a large, multi-branch form and then folded, after training, into a compact network that computes exactly the same function (Figure 2).
During training, every 3×3 convolution in the deployed model is widened into many parallel branches. Some branches use predefined operators chosen by spectral analysis: we take the 2D FFT of each candidate 3×3 kernel and keep only those with clearly distinct frequency responses, from classic Sobel and Laplacian filters to kernels extracted from pretrained ResNet-50 and ResNeXt-101 models, so no two branches duplicate each other (Figure 3). Other branches are expanded into 1×1, k×k, 1×1 stacks, giving the optimizer far more parameters and easier paths to a good solution.
Folding is mathematically exact, not an approximation. Every branch is linear up to the ReLU, so parallel branches sum into one convolution with the summed kernel, and a 1×1 convolution chained with a k×k one equals a single k×k convolution. Three basic folds apply these identities until each block is one 3×3 convolution with the same output as the full training block (Figure 4).
Each folded block is reduced to a 3×3 convolution followed by a ReLU, allowing the model to benefit from additional training capacity without retaining the extra branches during inference. That capacity is also what produces the quality: training the same compact architecture directly gives the lowest score in our ablation, while the full FoldNet gives the highest (Figure 5).
All models are trained from scratch in PyTorch on pairs of degraded and high-quality frames, using real codec output (talking-head video compressed with H.264 and H.265) or synthetic text in many fonts and colors. After folding, they are exported to ONNX, with the CPU and NPU models quantized to INT8 and the GPU models shipped as FP16 shaders.
Real-time by design
Every model starts from its frame budget, and the architecture, training recipe, and runtime are co-designed against it. For the NPU models, this means careful co-optimization with specific NPUs, combined with model design and training techniques that keep quality high at a very low operation count.
The results hold at real-time rates. Face-focused VSR accepts 240p to 1440p input at 15 to 60 fps. The CPU face model alone sustains up to 30 fps while upscaling 240p to 540p input to 480p to 1080p output. For games, the Auto SR Performance Mode models were built to a target of 8 ms or less per inference so that they fit inside the 8.3 ms budget of a 120 Hz display. That work lifts Auto SR from roughly 60 to 75 fps to as high as 120 fps. In Rocket League on the ROG XBOX Ally X at 720p with high in-game settings, Auto SR averages 70 fps in Quality Mode and 115 fps in Performance Mode, about 64% more frames.
One set of weights for every engine
A model is trained once and deployed with the same weights to NPU, GPU, and CPU, quantized to INT8 or run in FP16 to suit each engine. Quality stays consistent across engines; mainly the speed differs. This lets an application ask for an execution device explicitly or lets the API choose automatically and fall back through the eligible devices, without a noticeable change in what the end user sees.
Where the models run today
The same research runs through two delivery paths. Windows Video Super Resolution (VSR) API makes these models accessible to developers building applications on supported Windows devices, while Auto SR integrates them into Windows for gaming.
VSR API: Video calls, text, game streams, and steadier cameras
Streaming is where super resolution saves the most. A receiver can request a lower-resolution stream and restore it to display size on the device, so a call or game stream stays sharp on a constrained connection. In the Teams evaluation, transmitting 540p and restoring it with our real-time model reached a BD-rate saving of about 53% against sending 1080p H.264 directly. The face-focused model has shipped in Teams on Qualcomm Copilot+ PCs, and in Teams’ own model comparison, it delivered the largest perceived quality gain of the candidates tested: +0.50 in comparative MOS (ITU-T P.910), against +0.16 for bicubic upscaling.
The new release extends the same idea beyond faces. TextFocused makes whiteboards, documents, and signs captured by a camera easier to read, especially on larger screens. Gaming SR upscales lower-bitrate game streams on the viewer’s GPU. Stabilization removes unwanted camera motion in real time, so handheld demos and moving cameras are easier to follow.
Auto SR: AI upscaling for games, now up to 120 fps
Auto SR applies the rendering side of super resolution: a game renders fewer pixels to raise its frame rate, and Auto SR restores the detail. Because it’s built into Windows, it works with existing DirectX 10 and later games without any integration by the game studio, and it runs on the NPU alongside the GPU so that upscaling doesn’t compete with rendering. This project is a collaboration between the Silicon, Graphics, and Media (Sigma) team and ASG.
With the official launch on November 10, 2026, Auto SR moved out of preview on the ROG XBOX Ally X and ROG XBOX Ally X20 and expanded to Copilot+ PCs powered by AMD Ryzen. It now works in handheld mode on battery, supports games running at 1080p, works together with Auto HDR, and adds the Performance Mode of up to 120 fps described above. The Verge described Auto SR as Microsoft’s DLSS competitor and noted that it now runs undocked and with games running at 1080p.
Making streaming super resolution accessible through the Windows App SDK
The VSR models are now available in the Windows App SDK 2.6.6 experimental release. Developers create a VideoScaler, pick a scenario (face, text, gaming, or stabilization), and either let the API select the execution device or target NPU, GPU, or CPU explicitly. NV12 input accepts BT.601 or BT.709 color in full or limited range, NV12 output preserves the input’s encoding, and surface-based processing now also produces BGRA and BGRX output.
This release adds GPU support for the first time, which changes how many PCs can run the models based on internal data from December 2026.
The API automatically selects the most suitable execution device (NPU, GPU, or CPU) for each scenario based on the hardware available. For more details, see Device order by scenario.
What comes next
Real-time super resolution is now a platform capability rather than a feature of one app. We plan to expand the API to support additional scenarios, and our research continues on fusing stabilization and super resolution into a single model and on text enhancement for screen sharing, so that more of what people watch, share, and play on Windows looks its best on the device they already own.
Learn more
Video super resolution in the Windows App SDK (Microsoft Learn): https://learn.microsoft.com/en-us/windows/ai/apis/video-super-resolution
Auto SR officially launches on ROG XBOX Ally X and X20 (DirectX Developer Blog): https://devblogs.microsoft.com/directx/autosr-performance-mode/
Microsoft’s DLSS competitor is out for the XBOX Ally X and works in handheld mode (The Verge): https://www.theverge.com/tech/1031446/microsoft-automatic-super-resolution-auto-sr-upscaling
Acknowledgments
This work reflects the effort of many people across Microsoft. We thank the members of the Perceptive Streaming research team in ASG: Badal Yadav, Ilya Zharkov, Jinxin Zhou, Tianyu Ding, Yong Ma, and Yun Yue, who designed and trained the models; Bogdan Radakovic for engineering and API integration.
We are also grateful to our partner teams: the Windows Platform and Developer (WinPD) team for constructive feedback and quick responses throughout the project; the Silicon, Graphics, and Media (Sigma) team, our partner on Auto SR; the Responsible AI and Security teams for their careful review and support; and Developer Relations for bringing us into customer conversations, where we could share technical details and hear requirements first-hand.
