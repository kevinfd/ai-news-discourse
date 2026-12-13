---
id: "6e623c273c965786"
title: "Google DeepMind Releases AlphaFold Kinome: 154M Kinase Predictions Across 6 Species"
url: "https://marktechpost.com/2026/12/13/google-deepmind-alphafold-kinome-kinase-signaling-predictions"
link: "https://marktechpost.com/2026/12/13/google-deepmind-alphafold-kinome-kinase-signaling-predictions"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-13T10:25:40Z"
published_date: "2026-12-13"
collected_at: "2026-12-13T13:04:28Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Google DeepMind has released AlphaFold Kinome , a model built on AlphaFold 3 . AlphaFold Kinome predicts which kinase adds a phosphate tag to a given protein site. It ranks every candidate serine/threonine kinase for that site, with a calibrated confidence score. The research team released 154,683,151 predictions across 6 species in the AlphaFold Database . For computational biologists, this…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Deep Learning", "Editors Pick", "For Devs", "Harness", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Google", "Hugging Face"]
topics: ["models & research", "health & science", "products & launches", "agents & coding"]
content_source: "summary"
word_count: 934
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google DeepMind Releases AlphaFold Kinome: 154M Kinase Predictions Across 6 Species

MarkTechPost · Asif Razzaq · 2026-12-13

Google DeepMind has released AlphaFold Kinome , a model built on AlphaFold 3 . AlphaFold Kinome predicts which kinase adds a phosphate tag to a given protein site. It ranks every candidate serine/threonine kinase for that site, with a calibrated confidence score. The research team released 154,683,151 predictions across 6 species in the AlphaFold Database . For computational biologists, this turns a costly wet-lab search into a ranked shortlist. 

 TL;DR 

 Size: Frozen AlphaFold 3 trunk plus LoRA adapters and a 16-head ensemble; 768-token crops. 

 Runs on: Precomputed predictions sit in the AlphaFold Database. Code and weights come after peer review. 

 Performance: Best of 6 methods on DeepMind’s held-out human benchmark (617 sites, 372 kinases). 

 Best: Median true-kinase rank of 12, versus 33 for Kinase Library peptide screens. 

 Worst: Top-10 accuracy is 47.00%, so most true kinases rank outside the top 10. No tyrosine kinases. 

 What problem does AlphaFold Kinome solve? 

 Kinases switch proteins on and off by adding phosphate groups. Mass spectrometry finds these sites at scale. But for over 95% of known phosphosites , the responsible kinase is unknown. Confirming each link in the lab is slow. Peptide screens help, but they test short fragments, not full proteins. 

 How does AlphaFold Kinome work? 

 AlphaFold Kinome is a molecular biology model from Google DeepMind that scores kinase and substrate pairs in 3D. As per the research paper , it keeps the AlphaFold 3 trunk frozen. Low-rank adapters (LoRA) are added to every trunk layer. 

 Inputs: kinase sequence, full-length substrate, plus Mg2+ and ADP cofactors. Crops are 768 tokens. They keep the catalytic domain and 7 residues on each side of the site. 

 Heads: 16 heads read kinase-substrate interface attention. A router uses 4 heads in training and all 16 at inference. 

 Outputs: a ranking score and a calibrated probability P(k,s). Each head predicts affinity and uncertainty. 

 Trust score: ETD@10 sums P(k,s) over the top 10 kinases. It maps sites to 5 tiers, Very High to Very Low. 

 Speed path: structural heads can be dropped at inference for fast sequence-only proteome scans. 

 Training used about 15,000 curated human and mouse pairs from GPS 6.0. Self-training added about 4,400 pairs from cell-extract mass spec screens. Removing self-training cost about 15% relative auCDF@25. 

 How well does AlphaFold Kinome perform on benchmarks? 

 DeepMind tested on 617 held-out human sites against all 372 active human Ser/Thr kinases. MTKR is the median true-kinase rank (lower is better). All scores below are self-reported in the research paper. 

 Method MTKR Acc@10 auCDF@25 AlphaFold Kinome 12.0 47.00% 0.4458 Kinase Library PSSMs (peptide screens) 33.0 29.98% 0.2800 KolossuS (ESM2-15B) 44.0 21.56% 0.2459 DARKIN baseline (ESM1v) 46.0 23.01% 0.2524 AF3-Pairformer probe 100.0 13.13% 0.1382 AF3-iPAE (zero-shot) 131.0 7.78% 0.0718 

 Restricted to the 310 kinases profiled by peptide screens, MTKR is still 12 versus 31. Confidence matters too. Median rank runs from 51 in the lowest tier to 5 in the highest. Abstaining on the lowest tier keeps 89.8% of sites. 

&&

 Does it generalize beyond human data? 

 Yes, on the evidence shown. The model was trained only on human and mouse data. On fission yeast ( S. pombe ), with 109 kinases, the median true-kinase rank was 4. Human PSSMs scored 17. It also ranked 33 of 42 annotated pathway links (79%) in the top 5. 

 The research team then worked with Sir Paul Nurse’s lab at the Francis Crick Institute. They switched off the kinase Ark1 in live yeast. Phosphoproteomics found 16 Ark1-dependent sites on 14 proteins, 11 previously unannotated. The model ranked Ark1 first for 8 of 16 sites, with a median rank of 1.5. 

 How can researchers and developers access it? 

 Database: the AlphaFold Database hosts predictions for human, mouse, fruit fly, nematode and 2 yeasts. Entries link to UniProtKB IDs. 

 License: EMBL-EBI lists CC-BY-NC for academic use. DeepMind says free for non-commercial research. 

 Agents: an AlphaFold Kinome skill runs in Google Antigravity . A Gemini agent used it with public cancer data to recover a known pathway. 

 Code and weights: to be released upon peer-reviewed publication. 

 How does AlphaFold Kinome compare to other kinase prediction tools? 

 Feature AlphaFold Kinome Kinase Library KolossuS DARKIN Approach 3D structure (AlphaFold 3 + LoRA) Synthetic peptide screens (PSSMs) Protein language model (ESM-2) Zero-shot pLM benchmark Model size Not disclosed Not applicable ESM-2 15B or 650M Not applicable Input Full-length kinase, substrate, cofactors Site peptide sequence Kinase and 15-mer site Site sequence Ser/Thr kinases covered 372 human 303 466 human predicted Dark kinase splits Tyrosine kinases No Yes, 75+ Not disclosed Not disclosed Species 6 Human Mammalian Human MTKR on DeepMind benchmark 12 33 44 46 (ESM1v) Availability AlphaFold DB, CC-BY-NC Web tool, pip package Web platform GitHub 

 Key Takeaways 

 Median true-kinase rank of 12 of 372, versus 33 for peptide screens. 

 154.7M predictions across 6 species, live in the AlphaFold Database. 

 Zero-shot yeast median rank of 4, confirmed in live Ark1 experiments. 

 Calibrated trust tiers tell you when to abstain. 

 No tyrosine kinases, code or weights yet. 

 Check out the preprint paper, the DeepMind blog and browse predictions in the AlphaFold Database .. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Google DeepMind Releases AlphaFold Kinome: 154M Kinase Predictions Across 6 Species appeared first on MarkTechPost .
