---
id: "ea938a8a6c71a6a1"
title: "From keywords to intent: How Nice One built AI-powered Arabic product search on Amazon Bedrock"
url: "https://aws.amazon.com/blogs/machine-learning/from-keywords-to-intent-how-nice-one-built-ai-powered-arabic-product-search-on-amazon-bedrock"
link: "https://aws.amazon.com/blogs/machine-learning/from-keywords-to-intent-how-nice-one-built-ai-powered-arabic-product-search-on-amazon-bedrock"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-22T23:03:22Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["Leen Alattas"]
language: "en"
summary: "When a customer opens a beauty and personal care app, they type queries like “something for dry skin” or “a gift set for my sister.” They expect to find the right product in seconds. For Nice One, meeting this expectation at scale meant replacing keyword search with AI-powered semantic search on Amazon Bedrock. \n Nice One is a leading beauty and personal care ecommerce platform in Saudi Arabia.…"
tags: ["Amazon Bedrock", "Customer Solutions", "Intermediate (200)"]
orgs: ["Amazon", "Anthropic", "Cohere"]
topics: ["search & media", "models & research", "business & funding", "products & launches"]
content_source: "fulltext"
word_count: 954
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# From keywords to intent: How Nice One built AI-powered Arabic product search on Amazon Bedrock

AWS Machine Learning Blog · Leen Alattas · 2026-12-22

Artificial Intelligence
From keywords to intent: How Nice One built AI-powered Arabic product search on Amazon Bedrock
When a customer opens a beauty and personal care app, they type queries like “something for dry skin” or “a gift set for my sister.” They expect to find the right product in seconds. For Nice One, meeting this expectation at scale meant replacing keyword search with AI-powered semantic search on Amazon Bedrock.
Nice One is a leading beauty and personal care ecommerce platform in Saudi Arabia. Born in the cloud on AWS in 2017 with no legacy infrastructure to carry forward, it became one of the early ecommerce companies to list on the Saudi Exchange (Tadawul). Today the platform offers more than 20,000 products and serves more than one million daily visitors across the Kingdom and the wider Middle East and North Africa (MENA) region. Nice One also runs an AI-first culture, building on Amazon SageMaker, Amazon Personalize, Amazon OpenSearch Service, and Amazon Bedrock.
In this post, we walk through how Nice One moved from a traditional keyword search to AI-powered semantic search on Amazon Bedrock and Amazon OpenSearch Service. We also share the pragmatic engineering choices the team made, and the results it delivered for customers.
Solution overview
With a catalog of more than 20,000 products, traditional keyword search could not keep up. Nice One’s customers search in natural, everyday Arabic, and they rarely type exact product names. They search by benefit and by intent, describing what they want to achieve rather than naming a stock keeping unit (SKU).
Arabic makes this especially demanding. Dialects, colloquial expressions, slang, and common misspellings all broke standard keyword matching, which would return irrelevant results or nothing at all. The business impact was direct: When customers cannot find what they are looking for, they leave. Poor search was costing sales.
Nice One set out to change how search works on the platform. Instead of matching keywords, the goal was to understand what the customer means, even when they use colloquial Arabic, misspell a word, or describe a product by its benefit rather than its name.
The team used Amazon Bedrock to build a semantic understanding layer that interprets the intent behind each query. That enriched understanding is then passed to Amazon OpenSearch Service, which runs hybrid retrieval, combining traditional keyword matching with vector-based semantic search. Results are ranked by relevance, live inventory availability, and ratings, so shoppers see relevant, in-stock products first.
The design relies on fully managed services, with no machine learning infrastructure or AI model hosting to maintain, and it scales to over a million searches a day.
Architecture
The architecture is built almost entirely from managed services, so the small team did not need to build or host machine learning infrastructure. Figure 1 shows the components and how a search request flows between them.
The request flows through the architecture as follows:
- A customer submits a search query from the frontend, delivered through Amazon CloudFront.
- The query passes through the search API, running on Amazon Elastic Container Service (ECS), to Amazon Bedrock. Anthropic Claude Haiku on Amazon Bedrock rewrites the query. It interprets the customer’s intent, handles Arabic nuances, and normalizes misspellings to produce an enriched query.
- The enriched query goes to Amazon OpenSearch Service, which performs hybrid retrieval, combining keyword matching with vector-based semantic search over embeddings generated by Amazon Titan Text Embeddings V2 on Amazon Bedrock.
- The results are then reordered by relevance using the Cohere Rerank model on Amazon Bedrock.
- Ranked results pass back through the API and the Valkey caching layer, running on Amazon ElastiCache, to the customer.
For model availability by Region, refer to Supported models by AWS Region in Amazon Bedrock.
Pragmatic AI: Investing where it matters
A key lesson from this project was about pragmatism. After semantic search was working, the team validated that its current model met the search quality bar for Arabic queries, using its own golden dataset and human evaluation. With that confirmed, Nice One kept what was already working and focused its investment on what makes measurable progress. They improved product catalog content, tuned the ranking algorithms, and optimized the caching layer for speed. This kept the team focused on customer outcomes.
Results
As of October 2026, the impact of the new search experience:
- Customer engagement increased by 10 percent compared with the previous keyword search, meaning more customers are clicking on products, adding to cart, and buying.
- The platform now handles more than one million searches every day.
- Nice One went from concept to production in a matter of weeks.
- No additional operations staff were needed to run the new system.
- Customers can now search in their own words, including misspellings, slang, and benefit-based queries, and still find what they are looking for.
- The team continues to tune the experience.
Conclusion
Nice One is a small, focused team without a large machine learning engineering department. AWS managed services let the team skip the undifferentiated heavy lifting. Amazon Bedrock provided access to models from Anthropic, Amazon, and Cohere through a single API, for query rewriting, embeddings, and reranking, with no training pipelines to build or manage. Amazon OpenSearch Service provided scalable built-in hybrid search. The result was production in weeks rather than months, with the team free to focus on the customer experience rather than infrastructure. On Arabic-first platforms, semantic search means customers can search the way they speak, so they don’t need to think like a search engine.
If you have a similar use case, or you want to achieve measurable outcomes for your business with AWS AI, contact us through Contact AWS. You can also reach out to your AWS account team.
