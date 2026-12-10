---
id: "74361a1fcee3056f"
title: "Meta Moves Velox, Its C++ Execution Engine, to Neutral Governance"
url: "https://marktechpost.com/2026/12/10/meta-velox-linux-foundation-velox-foundation"
link: "https://marktechpost.com/2026/12/10/meta-velox-linux-foundation-velox-foundation"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-10T11:12:51Z"
published_date: "2026-12-10"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Michal Sutter"]
language: "en"
summary: "Meta has contributed Velox, its open-source C++ execution engine, to the Linux Foundation . This week, the Linux Foundation announced its intent to launch the Velox Foundation at Open Source Summit Japan in Tokyo. The Velox Foundation will be a vendor-neutral home for Velox and related projects. \n\n TL;DR \n\n Scale: 488 contributors and 4.2k GitHub stars, per velox-lib.io . Apache-2.0 license. \n\n…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "For Devs", "Language Model", "New Releases", "Python", "Software Engineering", "Staff"]
orgs: ["Meta", "Nvidia", "IBM", "Microsoft", "Google", "Apple", "Hugging Face"]
topics: ["chips & infrastructure", "products & launches", "models & research", "search & media"]
content_source: "summary"
word_count: 784
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Meta Moves Velox, Its C++ Execution Engine, to Neutral Governance

MarkTechPost · Michal Sutter · 2026-12-10

Meta has contributed Velox, its open-source C++ execution engine, to the Linux Foundation . This week, the Linux Foundation announced its intent to launch the Velox Foundation at Open Source Summit Japan in Tokyo. The Velox Foundation will be a vendor-neutral home for Velox and related projects. 

 TL;DR 

 Scale: 488 contributors and 4.2k GitHub stars, per velox-lib.io . Apache-2.0 license. 

 Runs on: x86 CPUs with SSE4.2 or newer (AVX by default), Apple Silicon and Linux AArch64. NVIDIA GPUs through the experimental Velox-cuDF path. 

 Performance: No new benchmarks ship with this news. It is a governance change, not a new engine. 

 Best: Apache Gluten reports a 3.34x overall TPC-H speedup at 3 TB with its Velox backend (self-reported). 

 Worst: No launch date, membership tiers or board structure have been published. 

 What is Velox? 

 Velox is a composable C++ execution engine library that data systems embed to run queries. It is not a database. It supplies the execution layer that query engines plug into. 

 The GitHub repository lists its building blocks: 

 Vectors: Arrow-compatible columnar memory with flat, dictionary, constant and sequence encodings. 

 Expression evaluation: a vectorized engine that runs directly on encoded data. 

 Functions and operators: scalar, aggregate and window functions, plus scans, filters, grouping, sorting, joins and exchanges. 

 Connectors: ORC/DWRF, Parquet and Nimble formats over S3, HDFS, GCS, ABFS and local files. 

 Why is Meta moving Velox to the Linux Foundation? 

 Meta team states that Velox has grown beyond Meta. Hundreds of developers have contributed, and dozens of organizations have deployed it. Meta argues that an ecosystem this wide needs a neutral owner. 

 According to Meta, the Velox Foundation will: 

 promote reusable components and open APIs across the Velox ecosystem 

 host and sustain those projects 

 drive convergence on the interfaces between them 

 provide governance and resources for long-term stability 

 Who already runs Velox in production? 

 The Linux Foundation release names 8 supporters: Ant Group, DataPelago, IBM, Google, Meta, Microsoft, NVIDIA and Uber. Several already ship Velox inside products: 

 IBM: Velox is a core part of watsonx.data and powers Presto C++. IBM has contributed for over 3 years. 

 Google Cloud: engineers co-develop Velox for the Lightning Engine, which speeds up Spark. 

 Microsoft: Velox helps power the Native Execution Engine in Microsoft Fabric. 

 NVIDIA: its Velox-cuDF module lets Velox users move workloads onto GPUs. 

 Uber and Ant Group: both use Velox in internal data infrastructure. 

 How does Velox speed up Spark and Presto? 

 Most Spark users meet Velox through Apache Gluten . Gluten is a Spark plugin that moves compute-heavy work from the JVM into native C++ engines. It keeps data columnar through shuffle and falls back to vanilla Spark for unsupported operators. Application code does not change. 

 Gluten reports these results with its Velox backend at 3 TB scale: 

 TPC-H: 3.34x overall speedup, up to 23.45x on single queries 

 TPC-DS: 3.02x overall speedup, up to 13.75x on single queries 

 These are self-reported. Gluten’s own page metadata claims a smaller “doubling” of SparkSQL performance, so treat the headline as an upper range. 

 On the Presto side, velox-lib.io highlights an IBM Research VLDB 2026 paper. It reports GPU-backed Presto up to 6x cheaper than CPU-only Presto. 

&&

 How does Velox compare with DataFusion and DuckDB? 

 Metrics Velox Apache DataFusion DuckDB What it is Embeddable execution engine library Extensible query engine Analytical database system Language C++ Rust C++ (C++17 per README) License Apache-2.0 Apache-2.0 MIT Governance home Linux Foundation (Velox Foundation planned) Apache Software Foundation DuckDB Foundation , Netherlands nonprofit In-memory format Arrow-compatible columnar vectors Apache Arrow Not disclosed Spark acceleration Apache Gluten (Velox backend) DataFusion Comet Not disclosed GPU path Velox-cuDF (experimental) Not disclosed Not disclosed 

 Velox and DataFusion target the same job: reusable execution for engine builders. DuckDB is a finished database, not a component. 

 Key Takeaways 

 Meta contributed Velox to the Linux Foundation on December 7, 2026. 

 A vendor-neutral Velox Foundation is planned, with no launch date yet. 

 Google, IBM, Microsoft, NVIDIA, Uber and Ant Group back it. 

 Gluten with Velox reports 3.34x TPC-H speedups at 3 TB (self-reported). 

 GPU execution via Velox-cuDF is still experimental. 

 Check out the Meta’s announcement , the Linux Foundation release , the project site and the GitHub repo . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on Twitter and don’t forget to join our 150k+ML SubReddit and Subscribe to our Newsletter . Wait! are you on telegram? now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.? Connect with us 
 The post Meta Moves Velox, Its C++ Execution Engine, to Neutral Governance appeared first on MarkTechPost .
