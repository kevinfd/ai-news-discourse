---
id: "9a54030e7cf3ff27"
title: "Amazon SageMaker AI now announces integration with AWS Glue Data Catalog and AWS Context"
url: "https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-ai-now-announces-integration-with-aws-glue-data-catalog-and-aws-context"
link: "https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-ai-now-announces-integration-with-aws-glue-data-catalog-and-aws-context"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-10T18:52:09Z"
published_date: "2026-12-10"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Ram Vittal"]
language: "en"
summary: "Teams building and deploying AI models need to find, reuse, and govern the assets behind those models. Those assets are scattered across services. Tables live in the data lake, features in a feature store, models in a registry, evaluation results in notebooks, and the business context that explains them in team wikis and people’s heads. Data scientists can spend days finding data they trust, and…"
tags: ["Amazon SageMaker AI", "Announcements", "AWS Glue", "Intermediate (200)", "Generative AI", "re:Invent"]
orgs: ["Amazon"]
topics: ["models & research", "health & science", "search & media", "agents & coding"]
content_source: "fulltext"
word_count: 2410
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Amazon SageMaker AI now announces integration with AWS Glue Data Catalog and AWS Context

AWS Machine Learning Blog · Ram Vittal · 2026-12-10

Artificial Intelligence
Amazon SageMaker AI now announces integration with AWS Glue Data Catalog and AWS Context
Teams building and deploying AI models need to find, reuse, and govern the assets behind those models. Those assets are scattered across services. Tables live in the data lake, features in a feature store, models in a registry, evaluation results in notebooks, and the business context that explains them in team wikis and people’s heads. Data scientists can spend days finding data they trust, and teams rebuild features, datasets, and evaluations that another team already created.
The same fragmentation slows governance. Risk and compliance reviewers need to know which data trained a model, how it was evaluated, who approved it, and which model version made a prediction. Without an end-to-end record that connects source data to features, models, evaluations, and endpoints, teams piece those answers together from several systems. Each review turns into manual detective work, and teams can’t readily demonstrate compliance when auditors ask. From data preparation through experimentation, evaluation, and deployment, data scientists and machine learning (ML) engineers need one place to see what already exists. They also need to know whether it fits their use case and how it was built.
Today, we’re announcing that Amazon SageMaker AI now integrates with AWS Glue Data Catalog and AWS Context. Once opt-in, SageMaker AI automatically catalogs your models, feature groups, evaluators, and datasets in Glue Data Catalog, with lineage from source data through training and deployment. In Amazon SageMaker AI Studio, you discover AI assets alongside the cataloged tables they came from, verify how each asset was built, and reuse it for ML and generative AI tasks. When you connect the catalog to AWS Context, data scientists, ML engineers, and their AI agents can search for assets by business meaning and trace any model back to its source data.
Start with models, features, and data you already have
Consider a team building a fraud transaction detection model. Before creating new features or starting a training run, a data scientist searches the catalog in SageMaker AI Studio for relevant existing customer tables, feature groups, and models. Business glossary terms and custom metadata help the team understand business context, purpose, and ownership. The team can then inspect and download available lineage to understand how a model connects to its training inputs and use that information when deciding what to reuse, thereby focusing new engineering on what is missing.
With the new integration, data and AI assets share one catalog, governed by the AWS Identity and Access Management (IAM) role-based controls your organization already uses. AWS Context adds a knowledge graph of how data and AI assets relate to each other, and OpenLineage-compatible lineage shows where each asset came from. Together, these capabilities help teams search and discover trusted data and AI assets with business context. The integration offers the following capabilities:
- Discover: Search across AWS Glue tables, feature groups, datasets, models, and evaluators from one place in SageMaker AI Studio, using business terms and custom metadata.
- Context-aware search: Ask questions in plain language and find assets by intent through the MCP server integration with AWS Context, a governed knowledge graph that sits above the catalog.
- Access: Manage access through the IAM roles your teams already use. Platform teams govern data and AI assets with IAM policies, not separate permission schemes for each service.
- Consume: Use a cataloged asset directly in data preparation, training, evaluation, large language model (LLM) customization, and deployment without copying data or tracking down file locations.
- Govern: Trace assets end to end with OpenLineage-compatible data and ML lineage, and decorate them with business glossary terms and custom metadata forms.
Teams can also connect third-party catalogs, such as Databricks Unity Catalog and Snowflake Horizon Catalog, so that the existing assets in those catalogs appear in SageMaker AI Studio alongside the AWS data and AI assets.
        “By moving our data science models from local laptops to a unified, cloud-based SageMaker AI Catalog, we ensure our research is repeatable, scientifically valid, and ready to scale. This system replaces manual data prep and technical debt, reducing compute waste by 70% and saving over 700 hours of developer time for every 10 models deployed. This efficiency allows our researchers to focus on creating proprietary IP that strengthens our agriculture research pipeline and delivers yield-saving solutions directly to farmers.”
— Michael Madsen, Senior Data Engineer, Bayer Crop Science
The following diagram shows how the pieces fit together. SageMaker AI registers models, feature groups, evaluators, and datasets in the AWS Glue Data Catalog, alongside the AWS Glue tables they were built from. OpenLineage-compatible lineage links each asset to its source data, and IAM roles control who can find and use it. AWS Context sits above the catalog as a governed knowledge graph, so data scientists, ML engineers, and their AI agents can search by business meaning and trace any model back to its source data.
Why the AWS Glue Data Catalog is the backbone
Many AWS customers already use the AWS Glue Data Catalog (GDC) as the central metadata store for their data lake and analytics workloads. Rather than introduce a separate metadata system only for machine learning, the integration builds on that foundation. This gives you several advantages:
- One catalog for data and AI – Your ML assets live in the same catalog as the data they are built from, so you don’t create a new metadata silo for ML.
- Build on what you already have – AWS Glue Tables you have already cataloged are discoverable in Studio from day one, with no re-ingestion or copying.
- A familiar access model – Access is managed through IAM roles, the same permission model your platform and security teams already operate.
- Third-party catalog federation – Centralize federation to third-party catalogs such as Databricks Unity Catalog and Snowflake Horizon Catalog.
- Access structured and unstructured data sources – GDC supports indexing metadata for several AWS and third-party data sources, so you can build a unified metadata layer and search and access assets based on your context. The Dataset abstraction provides access to supported structured and unstructured data sources within serverless model customization workflows.
Discover, access, consume, and govern assets
The integration is organized around four things every ML practitioner needs to do with an asset: find it, get permission to use it, put it to work, and keep it under control. The following sections walk through each one.
Discover
Discovery starts with a single search experience in SageMaker AI Studio that spans all five asset types. The data scientist opens the Catalog page and searches for “fraud detection” (Figure 2). Tables, feature groups, datasets, models, and evaluators appear in one result list, so the team can see what already exists before building more. The results give the data scientist a starting point for identifying reusable work. Asset details and owner-added business metadata help them understand its purpose and who to contact.
Context-aware search and discovery with AWS Context
Developers can bring discovery into their coding workflow through AWS Context. An administrator separately connects the Data Catalog to an AWS Context graph, and the developer connects their coding assistant, such as Kiro, Claude Code and AWS Quick, through a Model Context Protocol (MCP) endpoint.
For example, a developer can ask, “What fraud detection models and feature groups already exist?” Business descriptions and glossary terms help a connected agent find relevant assets by meaning, so the developer can consider existing work before asking it to create new code. AWS Context searches catalog metadata under applicable permissions.
A data scientist could ask an AI assistant to find an existing feature group for a new churn model. A platform team could have an agent check which evaluators already exist before building new ones, such as an LLM-as-judge or a reward function for churn models.
Developers describe what they need in plain language and find assets by intent. For example, a user asks “I want to improve churn prediction. What do we already have?” The response returns the approved churn model and its deployable model, the source table with its training and validation splits, the subscriber feature group, and the fine-tuning datasets and evaluators built for churn. The response groups columns by meaning, such as tenure, usage, and spend, even when they are named account_length and monthly_charge. AWS Context searches metadata only, and results obey applicable IAM permissions. Figure 3 shows this workflow in practice. A developer asks Claude Code, connected to AWS Context through an MCP endpoint, to find existing churn assets. The agent returns the approved model, source tables, feature groups, and evaluators, and groups related columns by meaning rather than by name.
Access
Discovery does not grant access. The integration uses IAM role-based access controls, so access follows the roles your teams already have. A data scientist’s Studio execution role determines what they can do in the catalog, from searching and browsing assets to adding business metadata or administering catalogs. Administrators manage those permissions with the same IAM practices they use for the rest of AWS.
When a data scientist opens an asset, the actions available to them reflect the catalog asset permissions on their user profile’s execution role. That removes the guesswork and the back-and-forth messages that usually come with asking for data. Platform teams can follow the recommended configurations for customer-managed IAM policies to control access to cataloged AI assets. Existing permissions continue to govern access to the underlying data.
Consume
After a user has access, they can put the asset to work directly from the catalog without copying data or tracking down file locations. AWS Glue Tables and Datasets flow into data preparation and LLM customization. Feature Groups are used in training. Evaluators run against candidate models. Registered models move through the model validation process and then into deployment.
Because every action starts from a cataloged asset, the integration records what was used and by whom, which feeds lineage automatically. Teams spend their time building models rather than reconstructing where inputs came from, and the reuse of trusted assets becomes the default path rather than an extra step.
Before deploying a registered model, a user can review its technical and business metadata in the same place. Figure 4 shows a model’s details, including its description, owner, and glossary terms, so the team can confirm it is the right asset before moving it into deployment.
Govern
A reviewer assessing the fraud model needs to identify the selected version, inspect its recorded training inputs, and understand the team’s intended use. Keeping that information with the asset helps the team carry its decisions into the review. OpenLineage-compatible data and ML lineage connects assets end to end, from a source AWS Glue Table through the Feature Groups and Datasets built from it to the Models trained or customized on them and the Evaluators that assessed them. Lineage is captured in the format defined by OpenLineage, an open specification for describing how data and ML assets relate to each other. Figure 5 shows lineage for a model in SageMaker AI Studio. The highlighted path starts in Amazon S3 and runs through feature processing, the feature group, and the training job to the registered fraud model and its endpoint. The AWS Glue table appears on a separate branch.
You can use business glossary terms to define a shared vocabulary, such as “customer retention” or “fraud risk”, and attach it to every asset type, so assets are described in the language of the business. You can use custom metadata forms to capture what your organization needs on each asset, such as owner, sensitivity, intended use, risk tier, and approval status.
Together, these answer the questions governance and risk teams ask most often:
- Which data trained this model? Follow lineage upstream from the model to its datasets, features, and source tables.
- How was it evaluated, and who approved it? See the evaluators applied to each model version alongside its governance form.
- What is affected if this table changes? Follow lineage downstream from a source table to the features and models that depend on it.
- How do we report on this for an audit? AWS Glue Data Catalog replicates cataloged assets, their metadata, and lineage to Amazon S3 Tables in Apache Iceberg format. Auditing teams query them with SQL in Amazon Athena or another Iceberg-compatible engine and build reports across data and AI assets without building a separate export pipeline.
How the catalog connects each stage of the generative AI or ML lifecycle
A generative AI or ML project passes through several hands before it reaches production: a data engineer, a data scientist, a governance officer, and an ML engineer. Without a shared catalog, the context is lost at each hand-off. With the integration, every hand-off happens through the catalog. Each persona finds trusted assets there, builds on them, and publishes their own work back with metadata and lineage attached. The following table summarizes each stage, and the sections that follow walk through them.
Conclusion
As organizations scale machine learning and generative AI, governance can’t depend on individual team members remembering where assets live and how they connect. This integration brings your data and AI assets into one catalog. It’s built on the AWS Glue Data Catalog your teams already use and governed by the IAM roles they already manage. Data scientists search once in Amazon SageMaker AI Studio to find and reuse trusted AWS Glue tables, feature groups, datasets, models, and evaluators instead of rebuilding them. ML engineers deploy models backed by lineage and consistent evaluation. Administrators set standards once with glossary terms and custom metadata forms. Risk and compliance teams see which data trained a model, how it was evaluated, and who approved it, without assembling the answer by hand from several systems. When you connect AWS Glue Data Catalog to AWS Context, your AI agents can find assets using business terms such as “fraud detection.” They can follow recorded lineage in the knowledge graph to see which data trained a model or which models depend on a table you plan to change.
There are a variety of paths for getting started with implementing this solution. You can turn on cataloging in the AWS Glue console, discover assets that can be reused in Amazon SageMaker AI Studio, add third-party catalogs to your project so your assets appear together, or use context graphs to connect your AI agents. We look forward to seeing what you build!
