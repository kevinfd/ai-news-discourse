---
id: "8ff0e2cc2de21f12"
title: "Meet Orion: A New Superhuman Optimization Software"
url: "https://marktechpost.com/2026/12/26/orion-optimization-solver-slai-autokernel"
link: "https://marktechpost.com/2026/12/26/orion-optimization-solver-slai-autokernel"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-27T05:43:54Z"
published_date: "2026-12-27"
collected_at: "2026-12-27T13:03:01Z"
authors: ["Michal Sutter"]
language: "en"
summary: "Shenzhen Loop Area Institute (SLAI) and AutoKernel have introduced Orion , a mathematical optimization solver that avoids LLMs. The Orion optimization solver targets linear, quadratic, discrete, continuous and nonlinear problems. Its research team states that it outperforms the best commercial software on 1,200 held-out problems. \n\n TL;DR \n\n Size: Parameters are not disclosed, and Orion is…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Deep Learning", "Editors Pick", "Enterprise AI", "For Devs", "Harness", "Language Model", "New Releases"]
orgs: ["Hugging Face"]
topics: ["models & research", "chips & infrastructure"]
content_source: "summary"
word_count: 859
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Meet Orion: A New Superhuman Optimization Software

MarkTechPost · Michal Sutter · 2026-12-27

Shenzhen Loop Area Institute (SLAI) and AutoKernel have introduced Orion , a mathematical optimization solver that avoids LLMs. The Orion optimization solver targets linear, quadratic, discrete, continuous and nonlinear problems. Its research team states that it outperforms the best commercial software on 1,200 held-out problems. 

 TL;DR 

 Size: Parameters are not disclosed, and Orion is presented as solver software. The demo takes files up to 256 MB in 23 formats. 

 Runs on: A hosted web demo. CPU, GPU and memory requirements are not disclosed. 

 Performance: About 770 instances reach a 10% gap in 1 hour. The best baseline reaches about 740. 

 Best: Linear problems at a 0.1% gap: about 158 solved, versus about 146 and 33. 

 Worst: Quadratic problems at a 10% gap: about 356 versus 344. Orion trails from roughly 1,200 to 2,150 seconds. 

 Best thing: Fast early progress on linear models. 

 Worst thing: No paper, code, named baselines or hardware details found. 

 All results are self-reported. Counts are our pixel readings of the team’s charts, which print no exact values. 

 What is the Orion optimization solver? 

 Orion is a mathematical optimization solver from SLAI and AutoKernel that finds the best answer under constraints. Typical uses are supply chain routing, power grid management, scheduling, airlines and network design. The research team claims such software matters to 0.5% of global GDP. 

 How does Orion work? 

 Orion is said to tolerate: 

 reordered or renamed variables and constraints 

 rescaling and reformulation 

 extra constraints, extra variables and objective penalties 

 noisy coefficients 

 This matters because equivalent models can produce very different solve times in practice. 

 How does Orion compare with commercial solvers? 

 Orion finishes ahead on all 3 published charts after 3,600 seconds. The margin depends heavily on problem type. 

 Held-out chart (1 hour) Gap threshold Orion Commercial 1 Commercial 2 Linear 0.1% ~158 ~146 ~33 Quadratic 10% ~356 ~344 ~203 Overall 10% ~770 ~740 ~446 

 Linear is the strongest result : At 300 seconds, Orion has about 121 instances within a 0.1% gap. The best baseline has about 66, and needs roughly 1,650 seconds to reach 120. 

 Quadratic is close : The best baseline leads for roughly the first 2 minutes. It leads again from about 1,200 to 2,150 seconds, before Orion pulls ahead. 

 What do the Orion benchmarks leave out? 

 Several details are missing, and they affect how far the results can be trusted: 

 Baselines are anonymous. The charts say only “Top Commercial Solution 1” and “2”. 

 The gap is undefined. It could mean a proven optimality gap or distance from a best known solution. 

 The overall threshold is loose. A 10% gap is 100 times wider than the 0.1% linear threshold. 

 Setup is missing. Hardware, threads, solver versions and settings are not listed. 

 There is no nonlinear chart. Only linear, quadratic and overall views are shown. 

 The overall chart does not state its total either. If it covers all 1,200 problems, Orion reaches a 10% gap on about 64%. The best baseline would reach about 62%. 

 Orion vs Gurobi, COPT and HiGHS 

 These are the natural reference points, not confirmed baselines from Orion’s charts. 

 Feature Orion Gurobi 14.0 COPT HiGHS Problem types Linear, quadratic, discrete, nonlinear (claimed) Linear, quadratic, conic, nonlinear, mixed-integer LP, QP, QCP, conic, SDP, NLP, mixed-integer LP, MILP, convex QP Model formats read 23 extensions, including MPS, LP, NL MPS, REW, DUA, LP, RLP, DLP, ILP, OPB MPS, LP, SDPA, CBF, COPT binary MPS, LP GPU support Not disclosed Yes, PDHG for large LPs Yes, barrier and PDLP Yes, PDLP for LPs, local build License and access Web demo , license not disclosed Commercial, free evaluation and academic licenses Personal, server, floating, cluster licenses Open source, MIT MIPLIB 2017 solved, independent 2026 report (of 240) No entry No entry 219 (v8.0.3) 162 (v1.13.0) 

 An entry in Hans Mittelmann’s public benchmarks would give Orion an independent, reproducible comparison. 

 How can you try Orion? 

 Open the Orion demo , upload a model file and press “Run Orion”. The page returns a downloadable log. Gzip files work if named like model.mps.gz . 

 Feature support varies by format. The site also loaded for us over plain HTTP only on December 26. Avoid uploading confidential models, and test with public MIPLIB or QPLIB instances first. 

 Key Takeaways 

 Orion is a non-LLM solver for linear, quadratic, discrete and nonlinear problems. 

 Best result: about 158 linear instances at a 0.1% gap, versus 146. 

 Quadratic is near parity: about 356 versus 344 at a 10% gap. 

 Baselines, hardware and gap definition are all undisclosed. 

 A public demo accepts files up to 256 MB in 23 formats. 

 Check out the Orion demo and charts and the announcement post . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Meet Orion: A New Superhuman Optimization Software appeared first on MarkTechPost .
