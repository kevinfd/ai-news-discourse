---
id: "dd694cc3ffee148b"
title: "Global models, local rivers: our flood forecasting pilot with the WMO"
url: "https://research.google/blog/global-models-local-rivers-our-flood-forecasting-pilot-with-the-wmo"
link: "https://research.google/blog/global-models-local-rivers-our-flood-forecasting-pilot-with-the-wmo"
source: "Google Research"
domain: "research.google"
source_type: "research"
collector: "rss"
date: "2026-12-08T22:34:04Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: []
language: "en"
summary: "Climate & Sustainability"
tags: ["Climate & Sustainability", "Earth AI", "Machine Intelligence", "Open Source Models & Datasets"]
orgs: ["Google"]
topics: ["models & research", "business & funding", "policy & regulation", "health & science"]
content_source: "fulltext"
word_count: 1526
paywalled: false
image: "https://storage.googleapis.com/gweb-research2023-media/original_images/WMOFloodPilots1_RiverNetwork.png"
discussion_url: null
score: null
comments: null
community: null
---

# Global models, local rivers: our flood forecasting pilot with the WMO

Google Research · 2026-12-08

December 8, 2026
Grey Nearing, Research Scientist, Google Research, and Stephanie Rees, EMEA Lead for Climate, Weather and Crisis Partnerships
We partnered with the World Meteorological Organization and national flood agencies in Czechia, Nigeria, Uruguay, and Viet Nam to evaluate global machine learning flood forecasts alongside operational national systems.
The atmosphere knows no borders; an Atlantic storm today can shape rainfall across Europe days later. This interconnectedness is why numerical weather prediction relies on global models that capture atmospheric data across the entire planet. Rivers are different. A watershed in Czechia has no hydrological connection to one in Uruguay or Nigeria, so operational flood forecasting has historically been done locally.
That local approach works where countries have dense gauge networks, long historical records, and dedicated teams to maintain watershed models. Even there, global machine learning methods can inform or complement national modeling, while in many other regions, major coverage gaps remain. According to the 2026 WMO Global Status report, roughly 30% of countries still lack multi-hazard early warning systems ahead of the UN's 2027 Early Warnings for All target.
As part of our decade-long crisis resilience efforts, Google has developed machine learning models for flood forecasting that can help address these gaps and provide forecasts globally. These models are part of the Google Earth AI collection. One neural network trained across thousands of watersheds can learn general rainfall-runoff patterns and forecast ungauged watersheds — sections of rivers without historical streamflow records. We previously showed in Nature that this approach yields skillful forecasts up to a week in advance. We make these river forecasts available on Google’s Flood Hub site for 150 countries, covering 2 billion people for the most significant and impactful riverine flood events. The early warnings can help communities and the governments and organizations we partner with better prepare and respond.
Evaluating a model on historical benchmarks, however, is different from using it in operational forecasting. Over the past three years, we’ve partnered with the World Meteorological Organization (WMO) and national agencies in Czechia, Nigeria, Uruguay, and Viet Nam to evaluate global machine learning forecasts in operational settings. The pilot was initiated during the May 2023 WMO Hydrological Assembly following discussions between WMO leadership and Yossi Matias, VP & GM of Google Research. Detailed in the WMO/Google Flood Forecasting Pilot Study Report, the pilot helped us understand and strengthen the connection between Google’s flood forecasts and National Meteorological and Hydrological Services (NMHSs).
The WMO coordinated the pilot as a facilitator: it selected four participating agencies, in line with the WMO–HMEI Code of Ethics Guiding Public–Private Engagement. National agencies remain the authoritative source of flood warnings in their countries. The NMHSs selected by the WMO have different river systems and operational setups. Together, the partners shared historical streamflow records from 279 river gauges:
- Czechia, Czech Hydrometeorological Institute (CHMI): Headwater river networks across the Elbe, Vltava, Morava, and Oder basins with managed reservoirs and fast-responding tributaries, where forecasters need both multi-day river predictions and hourly flash-flood forecasts in small basins.
- Uruguay, National Water Directorate (DINAGUA): Rain-fed river networks monitored within Delft-FEWS, where forecasters were looking for reliable supplementary predictions and explicit estimates of forecast uncertainty.
- Viet Nam, Meteorological and Hydrological Administration (VMHA): Steep monsoonal rivers, including stations directly downstream of major hydropower dams (Hoa Binh, Son La, Ban Chat, and Huoi Quang), testing how a natural-runoff model handles heavy regulation.
- Nigeria, Hydrological Services Agency (NIHSA): Large transboundary reaches and tributaries in the Niger and Sokoto basins (including a station directly below Kainji Dam), testing global forecasts where historical records are sparse.
Our model is a Long Short-Term Memory (LSTM) neural network trained on roughly 15,000 public watersheds worldwide (2 km² to over 4 million km²), combining global weather data with geographical and geophysical catchment data to predict river flow. We tested the model on held-out years and river reaches, comparing forecasts made with and without streamflow data from the national partners to measure the value of local observations.
Adding national historical streamflow records to the global training set improved median forecast skill across all partner gauges measured by two standard hydrology metrics that score how closely forecasted river flows match observations (where 1.0 is a perfect match): Kling-Gupta Efficiency (KGE) increased from 0.57 to 0.73, and Nash-Sutcliffe Efficiency (NSE), from 0.51 to 0.64.
When we withheld data from certain locations supplied by national partners and trained with data from streamflow gauges at points along the same river networks, the model recovered 72% (KGE) to 89% (NSE) of the prediction skill gap between gauged and ungauged watersheds. Information travels along connected river networks.
With machine learning river forecast models, training on historical records from a subset of stations improved forecast accuracy at unmonitored reaches on the same river system, so each national gauge adds value well beyond its own location.
In Czechia, CHMI's local operational model outperformed Google's gauged model at lead times of 0–1 days, similar or slightly better up to day 6, and at day 7 the two were comparable. This reflects the advantage of local flood forecasting models, which are run by national agencies to assimilate real-time streamflow data and planned reservoir releases. They are therefore better informed about local on-the-ground current conditions. In this pilot, we evaluated combining local and global historical records for training rather than real-time assimilation, which we have since built into our open-source model.
In this pilot, global machine learning forecasts proved particularly valuable in unmonitored basins while showing how they complement local gauges, local models, and local forecasters. Working alongside national forecasting efforts, they can help expand coverage where local data is sparse and offer an independent, large-scale view.
Evaluating forecast accuracy was only part of the pilot. Working with the four partner agencies highlighted some practical insights for operational use:
- Data standardization is necessary. Reconciling inconsistent file formats, metadata, gauge coordinates, and sub-basin polygons against global hydrography maps from different partners took longer than modeling itself. Using these models across more countries may require standardizing data exchange through frameworks like the WMO Hydrological Observing System (WHOS) and the WMO Unified Data Policy.
- Training and local support matter for long-term adoption. Working directly with shared data and code was useful for both sides. CHMI noted that the materials "allowed us to conduct our own analyses... and comparisons between simulated and forecasted flows with our models," and NIHSA said the pilot "exposed our minds to what is possible in hydrology." NIHSA stressed that Python and data-science skills are essential so whole forecasting teams can use and maintain these tools, and DINAGUA asked for more practical, hands-on training.
Partner feedback from these four countries has already guided several updates to our models, open-source software, and partnerships:
- Open-sourcing our hydrology framework: Agencies wanted models they could inspect and run locally. We open-sourced our hydrology modeling framework on GitHub under Apache 2.0 so NMHSs and researchers can train and customize models on their own infrastructure.
- Integrating with operational forecasting platforms: Building on CHMI's pilot prototype, Deltares now supports direct import of Google Flood Hub forecasts into Delft-FEWS (2026.02+), allowing forecasters to view global predictions alongside local gauge data, with an open-source model adapter in development. DINAGUA has also started incorporating Google forecasts into its Delft-FEWS operational workflow, and a Weathernews Inc. partnership is delivering Google's flood and typhoon forecasts to VMHA.
- Expanding open training data: We updated Flood Hub to train on the open Caravan dataset, and a direct outcome of the pilot was Google working with CHMI to contribute national streamflow data to Caravan through CAMELS-CZ. This contribution expands the open global hydrological data ecosystem we have long supported.
Globally, these lessons helped shape WMO's follow-on Pilot Study of Global Riverine Flood Prediction Products (GRFPP), expanding from one model and four countries to seven modeling centers and 14 national agencies.
We are also working with our partners on the remaining technical limitations, including real-time streamflow data assimilation that agencies can run with live local gauges, river-network models that account for managed dams and reservoirs, and dedicated flash flood forecasting.
Global machine learning models can deliver skillful flood forecasts even in unmonitored watersheds, and partnering with national hydrological agencies can turn those predictions into stronger, more actionable early warnings. Combining global models trained on worldwide data with local observations, operational platforms, and local expertise offers a practical path toward broader flood warning coverage.
This pilot was a joint effort across WMO, four national agencies, and Google Research. We are grateful to Prof. Celeste Saulo, Anthony Rea, Hwirin Kim, Bernard Minoungou, Nakul Prasad, Michael Schwab, and the WMO Hydrology team; to our partner leads and teams at CHMI (Jan Daňhelka, Jakub Krejčí), DINAGUA (Jose Valles), VMHA (Hoang Van Dai), and NIHSA (Emmanuel David Tuna); to WMO technical reviewers Yuri Simonov, Celine Cattoen-Gilbert, William Scharffenberg, and Narendra Tuteja; and to our Google colleagues including Gila Loike, Deborah Cohen, Yuval Carny, Agustin Pesciallo, Asher Metzger, Frederik Kratzert, Martin Gauch, Shmulik Fronman, Reuven Sayag, Juliet Rothenberg, Avinatan Hassidim, and the broader Google Flood Forecasting team. Special thanks to Yossi Matias for his leadership in helping initiate and champion this collaboration from the outset.
    ×
    ❮
    ❯
    
  
  ×
