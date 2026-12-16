---
id: "447c024f62856003"
title: "IBM says it fixed a blind spot in Nvidia’s AI model for spreadsheets"
url: "https://thenextweb.com/news/ibm-research-nvidia-kumo-missing-data-rad-tfm"
link: "https://thenextweb.com/news/ibm-research-nvidia-kumo-missing-data-rad-tfm"
source: "The Next Web"
domain: "thenextweb.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-15T09:04:00Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Ana Maria Constantin"]
language: "en"
summary: "IBM Research says targeted synthetic training taught Nvidia’s Kumo model to read missing values, lifting its win rate against a rival from 12% to 92%."
tags: []
orgs: ["IBM", "Nvidia"]
topics: ["models & research", "chips & infrastructure", "health & science"]
content_source: "fulltext"
word_count: 342
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# IBM says it fixed a blind spot in Nvidia’s AI model for spreadsheets

The Next Web · Ana Maria Constantin · 2026-12-15

IBM Research says Nvidia’s Kumo, an AI model that predicts from table data, struggled when values go missing because of what they are. After training on 15,000 targeted synthetic datasets, IBM says Kumo beat rival TabPFN-3.5 on 92% of such tests, up from 12%. All results are IBM’s own.
IBM Research says it has fixed a blind spot in Kumo, Nvidia’s AI model for making predictions from spreadsheet-style data. Its researchers described the work in a blog post on Tuesday.
Kumo is a tabular foundation model. Such models learn from a company’s example rows at the moment they predict, instead of being trained for each task.
IBM found that Kumo struggled when whether a value is missing depends on the value itself. A lab result reported only above a certain level is one example: the empty cell says something about the patient.
The researchers then trained Kumo on 15,000 synthetic datasets aimed at that weakness. IBM says Kumo’s win rate against TabPFN-3.5 on such tests rose from 12% to 92%.
TabPFN is made by Prior Labs, the German startup SAP bought in July. IBM says Kumo did no worse on a standard set of 206 real datasets after the extra training.
The clearest real-world gain was in predicting sepsis from patients’ first 24 hours in intensive care, where about 35% of values were missing. The adapted model beat TabPFN-3.5 on all three test splits, though IBM did not train it on that data.
On 16 real datasets with missing values, the average gains were modest, IBM said. It also says it has tested the method on financial-services customer cases, but named none.
Nvidia bought Kumo AI in June, for more than $400M, The Information reported. Other firms, such as H2O.ai, have launched rival models.
The work builds on IBM’s RAD-TFM paper, presented at the NeurIPS conference last week. IBM says the method only works when its synthetic data can copy the problem it is trying to fix.
Get the TNW newsletter
Get the most important tech news in your inbox each week.
