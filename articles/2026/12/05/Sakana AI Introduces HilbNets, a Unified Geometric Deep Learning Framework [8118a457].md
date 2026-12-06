---
id: "8118a457ff8152e7"
title: "Sakana AI Introduces HilbNets, a Unified Geometric Deep Learning Framework"
url: "https://marktechpost.com/2026/12/05/sakana-ai-hilbnets-geometric-deep-learning-framework"
link: "https://marktechpost.com/2026/12/05/sakana-ai-hilbnets-geometric-deep-learning-framework"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-05T15:18:20Z"
published_date: "2026-12-05"
collected_at: "2026-12-06T13:03:45Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Sakana AI has released HilbNets , a NeurIPS 2026 Spotlight paper . It is joint research work with the University of Pennsylvania, Northeastern, Harvard and Brown. HilbNets is a geometric deep learning framework in which every point in space can carry an entire function. Graph convolutional, sheaf, gauge-equivariant and spatio-temporal graph networks all become special cases. Code is open source…"
tags: ["Agentic AI", "AI Infrastructure", "AI Paper Summary", "AI Shorts", "Applications", "Artificial Intelligence", "Deep Learning", "Editors Pick", "For Devs", "Machine Learning", "New Releases", "Staff"]
orgs: []
topics: ["models & research", "safety & ethics"]
content_source: "summary"
word_count: 1040
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Sakana AI Introduces HilbNets, a Unified Geometric Deep Learning Framework

MarkTechPost · Asif Razzaq · 2026-12-05

Sakana AI has released HilbNets , a NeurIPS 2026 Spotlight paper . It is joint research work with the University of Pennsylvania, Northeastern, Harvard and Brown. HilbNets is a geometric deep learning framework in which every point in space can carry an entire function. Graph convolutional, sheaf, gauge-equivariant and spatio-temporal graph networks all become special cases. Code is open source under the MIT license. 

 TL;DR 

 Size: A framework, not 1 model. Tested HilbNets range from 5,756 to 190,268 parameters, with 12 input time steps. 

 Runs on: Python 3.11 and PyTorch 2.2.2. 

 Performance: Learned alignment beats the no-alignment HilbNet at every horizon on METR-LA and PEMS-BAY. 

 Best: 3.938 MAE at 60 minutes on METR-LA, 14.5% below the frozen identity variant (4.608). 

 Worst: Trails STAEformer (3.34 MAE at 60 minutes on METR-LA), a far larger transformer. 

 What is a HilbNet? 

 A HilbNet has 3 parts: a domain, a fibre of data at each point, and a transport rule. Classical CNNs assume a pixel grid looks the same everywhere. Geometric deep learning carried that idea to graphs, manifolds and meshes. Each domain, though, needed its own theory of convolution. 

 HilbNets replace those bespoke theories with Hilbert bundles. The data at each point can be infinite-dimensional, like a time series or a probability distribution. The convolution operator is the bundle’s connection Laplacian. It generalizes the Laplace-Beltrami operator used on manifolds. 

 How does ‘align, then compare’ work? 

 Functions at neighboring points often cannot be compared directly. A HilbNet first moves one signal into its neighbor’s frame, then compares them. Differential geometers call this parallel transport. The Sakana team drags a wind vector between Padang and Esmeraldas along 2 paths. The 2 paths give different results, so the transport rule matters. A HilbNet learns that rule. 

 Construction takes 3 steps: 

 Define a continuous filter on the connection Laplacian over the whole domain. 

 Sample n points to build an approximating Hilbert sheaf Laplacian. 

 Truncate each signal to d coordinates, giving an implementable (n, d)-HilbNet. 

 Which architectures are special cases? 

 The research team maps existing families onto the framework: 

 GCNs: discretizations of manifold networks, via the Belkin and Niyogi result. CNNs are GNNs on a uniform grid. 

 Sheaf neural networks: recovered when the base bundle is the tangent bundle. 

 Gauge-equivariant CNNs and GNNs: reformulated as cellular sheaf networks, so the theorems apply. 

 Spatio-temporal GNNs: the trivial bundle with a trivial connection. 

 What do the convergence theorems prove? 

 Belkin and Niyogi (2008) showed a point-cloud graph Laplacian converges to the Laplace-Beltrami operator. Theorem 1 extends this to function-valued data. The sampled Hilbert sheaf Laplacian converges to the connection Laplacian as n grows. Theorem 2 adds truncation. If d grows slowly with n, the doubly discretized Laplacian also converges. 

 2 corollaries cover the outputs. The discretized network converges in mean square to its continuous counterpart. 2 independent samplings of one manifold produce matching outputs as n grows. In practice, you can train on one sampling and deploy on another. 

 How does HilbNet perform on traffic forecasting? 

 The controlled test uses METR-LA (207 Los Angeles sensors) and PEMS-BAY (325 Bay Area sensors). Each sensor carries a time series of speeds. Models take 12 input steps with a 70/10/20 chronological split. The table shows mean MAE in mph over 5 seeds, from the repo and paper. 

 Model Params (METR-LA) METR-LA 15 / 30 / 60 min PEMS-BAY 15 / 30 / 60 min MLP fiber baseline 5,212 3.131 / 3.775 / 4.690 1.459 / 1.942 / 2.513 Spatio-temporal graph baseline 8,908 3.453 / 4.160 / 5.277 1.400 / 1.850 / 2.388 HilbNet, frozen identity 5,756 3.092 / 3.713 / 4.608 1.439 / 1.901 / 2.446 HilbNet, circulant transport 11,656 2.939 / 3.409 / 4.059 1.413 / 1.806 / 2.211 HilbNet, free O(T) transport 119,036 2.923 / 3.372 / 3.938 1.417 / 1.793 / 2.181 

 On PEMS-BAY, the circulant and free models use 15,366 and 190,268 parameters. 

 Learned alignment lowered error at every horizon. On METR-LA at 60 minutes, free transport cut MAE by 14.5% versus frozen identity. On PEMS-BAY, the 60-minute cut was 10.8%. The circulant model uses about a tenth of the free model’s parameters, yet captures most of the gain. 

 &&&

 How do HilbNets compare with related models? 

 Feature HilbNets Neural Sheaf Diffusion Gauge Equivariant Mesh CNN STAEformer First arXiv release 2026 2022 2020 2023 Data per point Possibly infinite-dimensional function Vector in a sheaf stalk Features in a local gauge Embedded sensor time series Neighbor alignment Learned parallel transport Learned sheaf restriction maps Parallel transport along mesh edges Self-attention Special case of HilbNets Yes Yes, per HilbNets paper Yes, per HilbNets paper No Sampling convergence proof Yes (Theorems 1 and 2) Covered by HilbNets theorems Covered by HilbNets theorems Not disclosed METR-LA 60-min MAE 3.938 Not disclosed Not disclosed 3.34 (as reported in HilbNets paper ) Parameters on METR-LA 5,756 to 119,036 Not disclosed Not disclosed About 1.3M ( paper ); about 4.7M ( README ) 

 Are transformers next? 

 The research team frames HilbNets as a first step toward “geometric deep learning 2.0.” The blog sketches how transformers could fit. Positional encodings place tokens on a geometric domain. Rotary encodings rotate queries and keys before the dot product, which is “align, then compare.” Longer context maps to more sampled points. A wider model keeps more of each signal. This part is speculative, and no experiments test it yet. 

 Key Takeaways 

 HilbNets let every point carry a full function, not just a vector. 

 GCNs, sheaf, gauge and spatio-temporal GNNs are special cases. 

 Theorem 1 extends Belkin and Niyogi (2008) to function-valued data. 

 Learned alignment cut 60-minute METR-LA MAE by 14.5%. 

 STAEformer still wins, and the evidence is preliminary. 

 Check out the Paper , Project Page and GitHub Repo . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Sakana AI Introduces HilbNets, a Unified Geometric Deep Learning Framework appeared first on MarkTechPost .
