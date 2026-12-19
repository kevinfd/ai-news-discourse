---
id: "6bb889780e367d57"
title: "The Data Scientist Who Never Built a Model"
url: "https://kdnuggets.com/the-data-scientist-who-never-built-a-model"
link: "https://kdnuggets.com/the-data-scientist-who-never-built-a-model"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-18T15:00:00Z"
published_date: "2026-12-18"
collected_at: "2026-12-19T13:03:05Z"
authors: ["Nate Rosidi"]
language: "en"
summary: "SQL, statistics, and clear metrics answer many business questions without machine learning."
tags: []
orgs: ["Meta", "Amazon"]
topics: ["models & research", "health & science", "agents & coding"]
content_source: "fulltext"
word_count: 2507
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/Rosidi-Data-Scientist-Who-Never-Built-a-Model-1.png"
discussion_url: null
score: null
comments: null
community: null
---

# The Data Scientist Who Never Built a Model

KDnuggets · Nate Rosidi · 2026-12-18

The Data Scientist Who Never Built a Model
SQL, statistics, and clear metrics answer many business questions without machine learning.
A data scientist's week often looks like this: a stakeholder asks why signups dropped, someone writes a query, someone checks the denominator, and a chart goes into a slide. No model gets trained. Data science without machine learning is a large share of the job, and five skills carry it.
SQL pulls the data and shapes it into a metric. Statistical analysis decides whether the metric deserves trust: an 85.7% rate on 21 sessions and a 55.4% rate on 130 sessions carry different weight. A/B testing compares a control group with a new version, using a sample size fixed before the test starts. Data visualization puts the result in front of stakeholders. Business understanding comes before all of them: it decides the denominator, the exclusions, and what the team will do with the answer.
Two StrataScratch questions serve as worked examples: a Meta friend-request acceptance question and an Amazon repeat-purchase question on churn. We also cover product performance, A/B testing, charts, when a model is the right call, and what this means for aspiring data scientists.
Where a Data Scientist's Time Goes
Recent research confirms that data preparation remains a substantial part of data science work.
A 2024 study of 81 data scientists in manufacturing found that 44.4% spent more than 40% of their working time cleaning and organizing data, while 42% spent between 6% and 10% implementing visualizations.
SQL runs much of that work. In the 2025 Stack Overflow Developer Survey, 61.3% of professional developers use SQL, ahead of Python at 54.8%.
Five Essential Skills Beyond Machine Learning
SQL
SQL is the language for querying relational databases, where most company data lives: orders, sessions, payments, signups. Every analysis starts with pulling the right rows, joining tables, and aggregating them into a number. A data scientist who can't write the query waits for someone else to write it, and every follow-up question waits too.
Statistical Analysis
Statistical analysis is the set of methods for judging how far a number can be trusted: sample sizes, margins of error, distributions, and comparisons between groups. Business data is noisy. A rate built on 4 requests moves 25 points when a single request changes. Without these checks, a team ranks dates, products, or channels on random variation.
A/B Testing
An A/B test splits users at random into a control group and a group that sees a change, then compares a metric between the two. It is the standard way to show that a change caused an outcome, as opposed to coinciding with it. Product teams ship changes every week, and many decisions about what to keep come from a test readout: a rate per group, a sample size fixed in advance, and a stated level of uncertainty.
Data Visualization
Data visualization turns a query result into a chart. The same 2024 study of 81 manufacturing data scientists found that 42% of respondents spent between 6% and 10% of their working time implementing visualizations.
It takes less time than data preparation, but it's how the finding reaches the people who act on it. A sorted bar chart or a line chart by month can reveal rankings and trends in seconds that would otherwise take longer to identify in a table of numbers.
Business Understanding
Business understanding is knowing how the company makes money, what each team is trying to decide, and which numbers they act on. It decides what to measure: the denominator, the rows to exclude, and the time window. A correct query on the wrong metric still leads to a wrong decision.
None of these five skills requires training a model. But in practice, they don't all come into play at the same time. Before writing SQL, running statistical tests, or building charts, a data scientist needs to understand the business question. That's where we'll start.
Business Understanding Comes Before the Query
Before defining a metric, the data scientist needs to understand what decision the analysis will support.
If signups dropped, for example, does the team want to identify which acquisition channel is responsible, or investigate whether a recent product change affected conversions? Each goal requires a different analysis.
For the Meta question below, the goal is to measure how often friend requests turn into connections.
This requires calculating an acceptance rate by send date, where a request counts as accepted only when a matching acceptance exists for the same sender and receiver. The query also excludes dates with no accepted requests, a choice that affects how we interpret the results.
SQL Builds the Metric: Acceptance Rate by Date
SQL is where the definition becomes a number: joins match records, aggregation produces the rate, and window functions rank groups.
This Meta question asks for the share of friend requests sent on each date that were later accepted. The growth team wants to know how often a request turns into a connection. Acceptance rate is a conversion rate: each sent request is a start, and each accepted request is a conversion.
Data
The table is fb_friend_requests.
Code
The two common table expressions (CTEs) split the table by action. The LEFT JOIN on sender and receiver keeps every sent request and leaves NULL values where no acceptance exists. COUNT(a.user_id_sender) counts only the matched rows, so dividing it by COUNT(*) gives the rate per date. HAVING drops dates with no accepted requests.
WITH sent AS (
    SELECT user_id_sender, user_id_receiver, date
    FROM fb_friend_requests
    WHERE action = 'sent'
),
accepted AS (
    SELECT user_id_sender, user_id_receiver
    FROM fb_friend_requests
    WHERE action = 'accepted'
)
SELECT s.date,
       COUNT(a.user_id_sender)::NUMERIC / COUNT(*) AS acceptance_rate
FROM sent s
LEFT JOIN accepted a
  ON s.user_id_sender = a.user_id_sender
 AND s.user_id_receiver = a.user_id_receiver
GROUP BY s.date
HAVING COUNT(a.user_id_sender) > 0
ORDER BY s.date;
Output
Statistical Analysis Decides Whether to Trust the Number
The table has 12 rows: 7 sent requests and 5 acceptances. January 4 has 4 requests and 3 acceptances. January 6 has 3 requests and 2 acceptances. One more acceptance on January 6 would lift its rate from 67% to 100% and put it ahead of January 4.
At this size, the 8-point gap between the two dates says nothing. For a 95% margin of error of about 4 points on a rate near 70%, each date needs roughly 500 requests.
The HAVING rule also has a cost. A date with 50 requests and 0 acceptances drops out of the output, so the remaining dates make acceptance look higher than it is. This table has no such date. Any exclusion rule is a judgment call, so state it when you present the result.
Statistics in a normal week are mostly checks like this one: how many observations sit behind the number, and how wide the margin of error is. Skewed data needs the same care. A few very long sessions can lift an average session time, so the median often describes the typical user better. None of this needs a model.
Beyond Acceptance Rate: What to Investigate Next
January 4 converts 75% of its requests, and January 6 converts 67%. A first follow-up measures how long acceptance takes. The 3 accepted requests from January 4 took 2, 6, and 11 days. The 2 from January 6 took 4 and 5 days. Whether slow acceptances come from receivers who rarely log in depends on login data, which this table doesn't have, so the product team supplies it.
Every product metric hides definition choices like this. Average session time (this Meta question) is one AVG until you decide what counts as a session. Best-selling item per month (this eBay, Best Buy, and Amazon question) is one SUM until you decide whether returns count. Each rule changes the number a product manager sees, so we write the rules next to the query.
A/B Testing: The Same Rate With a Control Group
An A/B test readout repeats the calculation above with the query grouped by variant: a conversion rate for the control and one for the new version.
Before the test starts, fix the sample size based on the baseline conversion rate and the smallest effect worth detecting. To detect an increase from 10% to 11%, with a 5% significance level (two-sided) and 80% statistical power, each group needs approximately 14,800 users.
This estimate uses the standard two-proportion sample size formula, with a baseline rate of 0.10, an expected rate of 0.11, and a minimum detectable difference of 0.01.
If you check results daily and stop as soon as the p-value falls below 0.05, you're repeatedly testing for significance. This practice, known as peeking, increases the risk of false positives, meaning the overall false positive rate can exceed 5%.
The Meta question has no control or treatment group, so it covers only the rate-per-group part. Our A/B testing interview guide covers the rest.
From Query Output to Chart
The final skill is data visualization: turning analysis results into charts that stakeholders can interpret quickly.
Consider this Amazon question, which asks us to identify customers who made a second purchase between 1 and 7 days after their first, excluding same-day purchases.
The SQL query identifies 13 out of 47 users who meet this condition. Of the remaining 34, 19 never made a second purchase, while 15 returned after day 7.
However, five of those 19 users made their first purchase during the final week of the dataset. They haven't had a full seven days to return, so we exclude them from the comparison.
This leaves 42 eligible users: 13 (31%) made a second purchase within seven days, while 29 (69%) did not.
This is where visualization becomes useful. A bar chart can show the difference between these two groups immediately, without requiring stakeholders to interpret the underlying SQL output. The chart should also make the seven-day window and the five excluded users clear.
But the next question is equally important: when do customers return? A chart showing repeat purchases by days since the first transaction can help identify when customers are most likely to make another purchase. Breaking the results down by acquisition channel, plan, or country can reveal differences hidden in the overall rate.
The same principle applies to other business metrics.
The result usually ends up as a chart. A good chart carries one message and states its own rules:
- Completion rates by title: a bar chart sorted by rate, with the 100-session rule in the subtitle
- A monthly metric: a line by month, with the definition in a footnote
- Retention: the share of users still active by week since first purchase
- An A/B test: both rates with confidence intervals, so readers see the uncertainty in the gap
A chart is only as good as the query and the checks behind it.
When Analytics Beats a Model
We check these cases before reaching for a model:
- The question is descriptive. "How often are friend requests accepted?" needs a rate per date, and a prediction adds nothing.
- The data is small or messy. Models usually need many clean rows to beat simple rules.
- One variable explains most of the outcome. An MDRC study of health care training programs found that a simple model built on one strong indicator was only marginally less accurate than the best machine learning algorithm.
- Stakeholders need to trust the answer. A rate they can recompute is easier to act on than a score they can't inspect.
- A baseline hasn't been tried. If a model doesn't clearly beat the simple version, the extra maintenance isn't justified.
Both questions above sit in the first case. Models earn their cost with large datasets, complex patterns such as text and images, and decisions automated at scale, like fraud scoring and recommendations. Analytics answers what happened and why. A model estimates what will probably happen next.
What This Means If You Want to Be a Data Scientist
The work above is what much of the job looks like day to day, so these are the skills to build first.
Skills in Order of Daily Use
- Metric definition and business understanding: the denominator, exclusions, and time window, written before the query
- SQL: joins, aggregation, CTEs, window functions, and conditional aggregation
- Statistics and experiment design: sample size, margin of error, baselines, and the peeking problem
- Visualization and communication: one message per chart and a stated caveat with every number
- Modeling: regression and classification, once the first four are solid
What Interviews Test
Both questions come from company interview sets. They test SQL and metric definition, and interviewers follow up on denominators, exclusions, and what you would check next. At analytics-focused companies, the loop often adds statistics and experiment-design rounds and a product-analytics case where you choose the metrics for a feature.
How to Practice
- Pick StrataScratch SQL questions that ask for a rate, a retention window, or a ranking. Before you write the query, write down the denominator, the exclusions, and the time window.
- After each result, ask how many rows sit behind the number and how much it would move if a few rows changed.
- Run one A/B readout end to end on a public dataset: pick the metric, size the sample, compute the rate per group, and report the gap with a confidence interval.
- Chart one result with a single message, and write three sentences under it: the finding, the caveat, and the suggested action.
- Before you use a model on a personal project, build the simple baseline and write down the score the model has to beat.
Where Modeling Fits
Modeling matters for machine learning engineer and research roles, and analytics roles use it when a forecast or a score is the deliverable. It's worth learning once the basics are solid. A model trained on a badly defined target gives wrong answers with high confidence, so the first four skills improve the models too.
Conclusion
Data science without machine learning covers a large share of the job, and it runs on five skills. Business understanding turns a request into a metric, SQL builds it, statistics says whether to trust it, A/B testing compares a change with a control group, and a chart delivers the result.
A matching rule defined acceptance in the first question, and a retention window defined churn in the second. Use a model when the question is about the future and a simple baseline falls short. Until then, a clean query with a stated denominator and a readable chart answers many business questions. Pick one question from your own work this week and answer it with SQL before you reach for a model.
 
Nate Rosidi is a data scientist and in product strategy. He's also an adjunct professor teaching analytics, and is the founder of StrataScratch, a platform helping data scientists prepare for their interviews with real interview questions from top companies. Nate writes on the latest trends in the career market, gives interview advice, shares data science projects, and covers everything SQL.
