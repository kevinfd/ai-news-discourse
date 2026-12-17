---
id: "fa3cb8f4cc193f30"
title: "Building planetary resilience against disease outbreaks"
url: "https://research.google/blog/building-planetary-resilience-against-disease-outbreaks"
link: "https://research.google/blog/building-planetary-resilience-against-disease-outbreaks"
source: "Google Research"
domain: "research.google"
source_type: "research"
collector: "rss"
date: "2026-12-16T21:50:44Z"
published_date: "2026-12-16"
collected_at: "2026-12-17T13:03:29Z"
authors: []
language: "en"
summary: "Earth AI"
tags: ["Earth AI", "General Science", "Machine Intelligence"]
orgs: ["Google"]
topics: ["health & science", "models & research", "safety & ethics", "agents & coding"]
content_source: "fulltext"
word_count: 1528
paywalled: false
image: "https://storage.googleapis.com/gweb-research2023-media/original_images/OutbreakResilienceFigure1-GoogleEarthAIHero.gif"
discussion_url: null
score: null
comments: null
community: null
---

# Building planetary resilience against disease outbreaks

Google Research · 2026-12-16

December 16, 2026
Shravya Shetty, Distinguished Engineer, and Anna Carter, Global Health and Ecosystem Enablement Lead, Google Research
Building outbreak resilience means helping health systems and communities prepare for, absorb, and recover from disease threats while keeping essential care running. Here, we share how we're using Google Earth AI to strengthen anticipatory action, health system preparedness, and outbreak resilience alongside public health partners.
Today, we're sharing how we are bringing Google Earth AI to public health to help partners strengthen anticipatory action and health system preparedness against disease threats. As part of Google's broader Crisis Resilience initiative—which applies AI to physical-world emergencies like flood forecasting, wildfire tracking, and extreme heat—we are launching our new Outbreak Resilience initiative.
Disease outbreaks are heavily shaped by environmental and human factors—from seasonal climate shifts and standing water to population mobility and infrastructure disruptions. In Nigeria’s Adamawa State, for example, UN OCHA's Floods Anticipatory Action Framework draws on forecasting tools, including Google's river flood forecasts, to connect early flood warnings to pre-arranged health, water, and sanitation support. That gives teams a head start on preventing subsequent outbreaks like cholera before flood waters rise.
To support these efforts globally, we are expanding our Earth AI research community and offering trusted partners early access to experimental capabilities—including foundation-model embeddings, multi-step geospatial reasoning, and automated spatial forecasting—already being evaluated with partners tackling Ebola, dengue, and routine health data gaps. Academic, scientific, and public health organizations can apply to test, refine, and help shape these capabilities.
Outbreak risk rarely stems from one signal. Where and when a disease spreads is shaped by the interplay of climate, land use, infrastructure, and human mobility alongside local health capacity. When scientists and public health teams can bring satellite observations, weather forecasts, and dynamic population context together with local health data, they gain the foresight needed to strengthen anticipatory action and health system preparedness.
Often, disease monitoring has relied on static censuses, reporting delayed by weeks or months, and coarse, aggregated data that masks local hotspots - leaving geographic gaps where vulnerability may be highest. By pairing local health data with dynamic environmental and mobility signals—and applying Google Earth AI’s super-resolution capabilities to downscale broad planetary data to finer geographic detail—teams can pinpoint local risk clusters and unearth those blind spots, building lasting preparedness capacity before emergencies threaten routine healthcare.
Together, continuous preparedness and anticipatory action build true outbreak resilience. Combining planetary and local signals in minutes rather than weeks lets health leaders act ahead of predicted surges—pre-positioning vaccines, diagnostics, and mobile labs to help protect lives and livelihoods while helping health systems address outbreaks and recover without disrupting essential health services.
Google Earth AI fuses satellite remote sensing, weather models, and population dynamics, alongside other rich geospatial data, with reasoning capabilities built with Gemini to assist public health teams with analyzing environmental and human risk factors together. Our goal is to support core public health tasks—forecasting outbreaks and hotspots through spatial modeling, pinpointing localized risk clusters at finer geographic detail with super-resolution, and filling reporting gaps through spatial interpolation and extrapolation.
Three complementary Google Earth AI capabilities enable health decision-makers to build this continuous analytical capacity rather than starting from scratch in every crisis:
The Population Dynamics Foundation Model (PDFM) generates self-supervised, 330-dimensional "place" embeddings refreshed monthly across geographies. Each embedding compresses anonymized search trends and busyness patterns, maps points of interest, and weather and air quality signals into a compact location vector. The embeddings, available as Population Dynamics Insights (PDI) from Google Maps Platform, enable organizations to understand the "DNA" of any location, fill critical data gaps, and model human-environment interactions globally with unprecedented precision and zero manual feature engineering.
Because these embeddings act as plug-and-play covariates, researchers can feed them directly into interpretable statistical, Bayesian, or time-series models without rebuilding pipelines.
Earth AI’s Geospatial Reasoning agent built with Gemini unites these models and prediction engines in one conversational workflow. Given a natural-language question, the agent constructs a multi-step plan and orchestrates over 70 Google Earth AI tools and public datasets—including WeatherNext, Flood Forecasting, PDFM, AlphaEarth Foundations, Remote Sensing Foundations, Google Maps Platform, Google Earth Engine, Data Commons, and Google Dataset Search.
Scientists and health decision-makers can bring their own local datasets—such as aggregated case counts or custom health-zone boundaries—and cross-reference them with planetary data layers. Human oversight remains central throughout: every run produces auditable plans, clear data attribution, and inspectable code that teams can review before acting.
When teams need to move quickly from an epidemiological question to a validated spatial forecast, Earth AI’s experimental Planetary Prediction Engine (PPE) automates the modeling pipeline. Given a plain-language query and local outcome data, PPE identifies relevant public and private datasets, selects the most impactful model features, prevents data leakage, and trains and validates the predictive model. Tasks that used to take weeks to run, such as spatial regression, super-resolution downscaling, and real-time spread forecasting (nowcasting), can now run in minutes.
To see how these tools perform in practice, we've collaborated with international response agencies and academic modeling groups—spanning health system preparedness in data-constrained settings, seasonal dengue forecasting, and active outbreak response.
During an active Ebola outbreak in the Democratic Republic of the Congo (DRC), the WHO Regional Office for Africa (WHO AFRO) Emergency Preparedness Hub in Dakar used Geospatial Reasoning to map remote mining corridors where mobility and exposure can intersect. In minutes—saving experts weeks of manual GIS work—the team pinpointed 48 exposed settlements and over 45,500 at-risk people, helping prioritize mobile labs and cross-border monitoring.
"Every day counts in an outbreak. The WHO AFRO Regional Emergency Hub for Public Health Intelligence and Data Innovation brings together surveillance, laboratory, geospatial and open-source intelligence so that countries can detect and act on threats sooner. Between 2023 and 2025, we reduced the time to detect outbreaks in the African Region from seven days to two. With Google Research and Earth AI, we are now working to give our teams and member states earlier warning and the lead time to prepare and respond. These tools strengthen the judgment of our epidemiologists and field teams in the region."
Dr. Etien Luc Koua, Programme Area Manager, Health Emergency Intelligence and Surveillance, and Dakar Emergency Hub Coordinator, WHO Regional Office for Africa
Alongside the Epidemic Modeling and Intelligence Unit (UMIE) at the DRC's National Institute of Biomedical Research (INRB), the team also evaluated PPE for real-time spread forecasting during the 2026 Bundibugyo ebolavirus outbreak. Across five weekly forecasts ranking which uninfected health zones faced the highest risk of transmission, PPE reached 83.3% Recall@10—correctly flagging 15 of 18 newly affected zones in its top ten predictions. Fusing epidemiological signals with PDFM embeddings and PPE-selected covariates delivered a 10.3 percentage point gain over the published Bayesian baseline (~73%), detailed in our Planetary Prediction paper.
Health system preparedness starts long before an outbreak begins, yet reliable local data is often sparse. In a study led by Cooper/Smith, PDFM and AlphaEarth embeddings were combined with other data sources available to Cooper/Smith to estimate health and population indicators across 552 health facility catchment areas in Malawi. Approaches built on geospatial foundation models outperformed traditional geostatistical methods on 13 of 15 indicators, demonstrating how combining planetary and local signals can strengthen ongoing disease monitoring and health-system planning in data-constrained settings.
Researchers at the University of Oxford, working with Brazilian and international collaborators, evaluated dengue forecasts across more than 5,500 Brazilian municipalities at horizons ranging from one month to one year. By incorporating our PDFM embeddings, which capture aspects of human activity, mobility, the built environment and climate, the researchers improved mean probabilistic forecasting performance in 19 of 20 model–horizon combinations, with benefits varying across models and geographical settings. Google's time-series foundation model, TimesFM, demonstrated strong predictive performance at longer horizons compared with the other models evaluated. Together, these retrospective findings highlight how foundation models can strengthen dengue forecasting, with the potential to support earlier epidemic preparedness, resource allocation and public health planning.
Geospatial intelligence addresses one part of the infectious disease challenge—understanding the environmental and population context behind where and when risks emerge. Our work complements parallel research spanning frontline diagnostics and scientific modeling across Google. At the point of care, open health models like MedGemma, acoustic screening via HeAR, and machine learning for frontline TB screening help accelerate diagnosis in resource-limited settings. Meanwhile, our Empirical Research Assistant (ERA)—whose flu model ranked first for predicting U.S. influenza hospitalizations in the 2025–26 CDC FluSight season—shows how automated scientific software can strengthen forecasting. Together, these efforts reflect Google’s wider work applying technology to understand and treat disease.
Strengthening anticipatory action and health system preparedness for lasting outbreak resilience won't happen inside a single lab. It requires connecting Earth scientists, machine learning researchers, anticipatory-action networks, and local health leaders around open evaluations, field realities, and workflows that respect national data sovereignty.
We're inviting researchers, health ministries, and public health organizations to test and refine these experimental tools with us. Explore demos, partner case studies, and ways to get early access here.
We thank and acknowledge the contributions from our partner collaborators—including WHO AFRO, INRB Epidemic Modeling and Intelligence Unit , Cooper/Smith and Dylan Green, and University of Oxford Pandemic Sciences Institute.
    ×
    ❮
    ❯
    
  
  ×
