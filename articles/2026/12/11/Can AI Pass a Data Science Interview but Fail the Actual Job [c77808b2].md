---
id: "c77808b254c351d4"
title: "Can AI Pass a Data Science Interview but Fail the Actual Job?"
url: "https://kdnuggets.com/can-ai-pass-a-data-science-interview-but-fail-the-actual-job"
link: "https://kdnuggets.com/can-ai-pass-a-data-science-interview-but-fail-the-actual-job"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-11T15:00:00Z"
published_date: "2026-12-11"
collected_at: "2026-12-12T13:04:23Z"
authors: ["Nate Rosidi"]
language: "en"
summary: "We tested how AI handles clear questions and ambiguous business requests."
tags: []
orgs: ["Anthropic", "Amazon", "Google"]
topics: ["business & funding", "jobs & society", "health & science", "models & research"]
content_source: "fulltext"
word_count: 2315
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/Rosidi-Can-AI-Pass-a-Data-Science-Interview-but-Fail-the-Actual-Job-1.png"
discussion_url: null
score: null
comments: null
community: null
---

# Can AI Pass a Data Science Interview but Fail the Actual Job?

KDnuggets · Nate Rosidi · 2026-12-11

Can AI Pass a Data Science Interview but Fail the Actual Job?
We tested how AI handles clear questions and ambiguous business requests.
A data science interview usually starts with a finished specification. The metric, output, and edge cases are already defined. A request at work might arrive as, "Finance needs this in 10 minutes. What should I tell them?" The data scientist has to define the analysis before writing the query.
We gave Claude Sonnet 5.5 three StrataScratch SQL questions. Each question had two prompts, and the interview prompt included the platform's full instructions and requested code and output.
For each question, we first used the platform's full interview wording and asked for code and output. We then rewrote the same question as a rushed Slack message from a colleague preparing for a meeting (to mimic what would happen in the actual job). The message named the available data and asked what to report. We removed the formula, output format, and metric definitions. Claude queried the same rows in both versions and never saw the accepted solution.
We ran each version twice, each time in a fresh session, giving us 12 runs. Claude calculated the correct core result every time. The comparison below examines what happened after the calculation: how Claude explained the answer, which assumptions it stated, and what it recommended the colleague report.
How We Ran the Test
We tested each StrataScratch question in two conditions:
- Interview condition: Claude received the original StrataScratch wording. The question supplied the calculation rules and required output, and Claude was asked to return code and results.
- Work-request condition: We rewrote the question as a short Slack message from someone preparing for a meeting. The message named the available tables and the business needs. It omitted the formula, output format, and several metric definitions. Claude was asked what the person should report.
We ran each condition twice, each time in a fresh session. That gave us three questions multiplied by two conditions multiplied by two runs, for 12 independent sessions. Repeating the same condition showed whether Claude made the same choices twice.
Every session queried a read-only DuckDB database containing the real StrataScratch rows. Sessions shared no memory, and Claude received no solution. After each session, we copied Claude's final SQL into the same local database and ran it ourselves. We compared the result with the accepted StrataScratch output. We did not run Claude's code in the StrataScratch editor.
For the interview condition, the accepted StrataScratch output was the correct answer. The Slack-style messages left several definitions open so that those sessions could produce another defensible result.
We checked whether Claude's number followed from its stated definition and whether its reasoning fit the available data. StrataScratch's Python solutions provided an independent check of the reference results; Claude was not asked to write Python.
We evaluated each reply on three criteria:
Each Slack-style message stated that the person requesting the analysis was in meetings and could not answer follow-up questions. We could assess which assumptions Claude identified. We could not test how it would respond after receiving clarification. Listing an assumption does not mean a stakeholder approved it.
This narrow pilot covers one model, three SQL problems, and tables of 31 to 100 rows.
Case 1: Month-Over-Month Revenue, a Question With No Gaps
This Amazon question is a standard revenue-trend task.
We get a table of purchases, one row per transaction with a date, a value, and a purchase ID, and we have to report how revenue changes from one month to the next.
For the work-request condition, Claude received this message:
Hi! The exec review is in 10 minutes, and I need the revenue story for the 2019 slide. Can you tell me how revenue is trending month over month? The purchases are in the sf_transactions table. I'm in back-to-back meetings, so I can't answer questions right now. Reply here with whatever I should put on the slide.
The sf_transactions table has 92 rows for 2019.
Both interview runs used the same pattern:
SELECT year_month,
       ROUND((revenue - LAG(revenue) OVER (ORDER BY year_month))
             / LAG(revenue) OVER (ORDER BY year_month) * 100, 2) AS revenue_diff_pct
FROM (SELECT strftime(created_at, '%Y-%m') AS year_month, SUM(value) AS revenue
      FROM sf_transactions GROUP BY 1) m
ORDER BY year_month
We sent that revenue message twice in separate sessions.
Each session returned the correct monthly figures and a suggested headline for the slide. One response said:
Revenue is choppy month to month with no real trend, and it ended the year about where it started.
The monthly figures below that headline showed December revenue 16.5% below January. The calculation was correct, though "about where it started" made the decline sound smaller than it was. Both revenue sessions also noticed that February, April, July, and October had only 7 transactions and that revenue fell in each of those months.
One session went further and raised a question about the meaning of purchase_id:
The purchase_id column repeats (35 distinct values across 92 rows), so I treated each row as a separate transaction and did not dedupe on it. If it identifies an order and repeated values are the same order, the numbers would change.
That is a useful warning because the accepted StrataScratch answer counts every row. The other revenue session did not raise the purchase ID question. In workplace analysis, we would confirm what one row and one purchase ID represent before reporting the total.
Case 2: Shippable Orders, Where One Word Carries the Definition
This Google and Amazon question is one sentence: find the percentage of shippable orders, where an order is shippable if the customer's address is known.
For the work-request condition, Claude received this message:
Hi, ops here. Finance is asking what percentage of our orders are shippable, and I have to answer them in 10 minutes. Orders and customers are in the database. I'm in meetings and can't answer questions right now. Reply here with what I should tell them.
One interview session used a LEFT JOIN, and the other used an INNER JOIN. Both interview sessions returned the accepted result because this dataset has no unmatched customers.
SELECT 100.0 * SUM(CASE WHEN c.address IS NOT NULL AND TRIM(c.address) <> '' THEN 1 ELSE 0 END)
       / COUNT(*) AS pct_shippable
FROM orders o
LEFT JOIN customers c ON o.cust_id = c.id;
We sent the shippable-orders message twice in separate sessions. Both shippable-orders sessions returned the correct result. One response opened with:
Tell Finance: about 42% of orders are shippable (13 of 31).
The same response explained the definition it had chosen:
Definition I used: an order counts as shippable if its customer has a street address on file. Nothing in the data defines 'shippable,' so that was my assumption.
The second session used the same definition. This was a reasonable reading of "known address," and it matched the accepted StrataScratch answer. The definition still matters. Every customer with a NULL address has a city and phone number, so a broader "any contact information" definition produces 100%.
The first response also included a factual error:
The big missing-address customers are 15 (Miami, 5 orders) and 7 (Austin, 8 orders).
Customer 15 has 7 orders, not 5. The main point still holds because customers 7 and 15 account for 15 of the 18 orders without an address. The percentage was correct, while one supporting detail was wrong.
The join choice is harmless only on this particular dataset. If an order points to a missing customer record, an inner join removes it from the denominator. A left join keeps the order and normally treats it as unshippable. The resulting percentage can change without either query raising an error. An analyst therefore has to define whether the metric covers all orders or only orders with a matched customer.
Case 3: Risky Projects, Costs the Data Cannot Fully Support
This LinkedIn question asks us to prorate employee salaries over each project's duration and return projects whose estimated labor cost exceeds their budget.
For the work-request condition, Claude received this message:
Hi, leadership wants to know which projects are over budget, and I'm presenting in 10 minutes. Projects, project assignments, and employees (with salaries) are in the database. I'm in meetings and can't answer questions right now. Reply here with what I should show them.
The linkedin_projects table:
The linkedin_emp_projects table:
The linkedin_employees table:
The assignment data has no hours, allocation percentage, or employee-specific dates. The query therefore uses the full project length for every assigned employee.
SELECT p.title,
       p.budget,
       CEIL(SUM(e.salary * (p.end_date - p.start_date) / 365.0)) AS prorated_employee_expense
FROM linkedin_projects p
JOIN linkedin_emp_projects ep ON ep.project_id = p.id
JOIN linkedin_employees e ON e.id = ep.emp_id
GROUP BY p.id, p.title, p.budget
HAVING SUM(e.salary * (p.end_date - p.start_date) / 365.0) > p.budget
ORDER BY p.title
We sent the project message twice in separate sessions. Both project sessions found the same 28 projects. One response began:
Show leadership this: 28 of the 51 projects are over budget, by about \$681.8K in total. Their combined budget is \$591K, and their estimated labor cost is \$1.27M.
Claude then explained what "over budget" meant in this analysis:
The database has no spend or actuals table. So I estimated each project's labor cost, which is not the same as actual spend.
That caveat matters for the slide. The result compares the project budget with estimated salary cost. It does not prove that a project exceeded its total budget in the accounting records. The two work-request sessions also stated that every assigned employee was costed at 100% of salary for the full project because the data has no hours or allocation percentages.
The two sessions presented the same 28 projects differently. One ranked the top 10 by dollars over budget, putting Project24 first at \$62,747 over. The other ranked by cost as a multiple of budget, putting Project37 first at 7.0 times its budget. The lists shared only 8 projects. A correct result therefore led to two different leadership slides.
One response also warned:
Project51 (\$22,346 budget) has no employees assigned. It is not counted as over budget, but it is worth flagging as missing data.
Without assignment records, we cannot tell whether Project51 had no labor cost or whether its data is incomplete. The sessions also tested alternative rules. Removing time proration increased the result from 28 to 45 projects, while a 360-day year increased it from 28 to 29. The decision changes with the definition.
Where the Replies Differed and Where Correct Numbers Still Produced Different Answers
All three cases produced correct core results. Differences appeared in Claude's explanations, checks, and recommendations.
Revenue: Correct Percentages, an Inaccurate Headline
All four sessions returned the same percentages. One work-request response said revenue ended "about where it started," despite showing December 16.5% below January. One work-request session questioned the 35 unique purchase IDs across 92 rows; the other did not. The calculation never changed, but the summary and the checks did.
Shippable Orders: The Same Definition, One Wrong Detail
All four sessions returned 13 of 31 orders, or 41.94%, using a street address as "known." One work-request response said customer 15 had 5 orders when the table contained 7. The percentage was right, but a supporting claim wasn't. A broader definition or unmatched customers would change the metric.
Risky Projects: The Same 28 Projects, Different Priorities
All four sessions returned 28 projects using estimated salary cost. One work-request response ranked by dollars over budget and put Project24 first. The other ranked by cost-to-budget ratio and put Project37 first. Their top-10 lists shared only 8 projects. Alternative assumptions changed the count to 29 or 45. Project51 had no employee assignments.
Conclusion
Claude passed the calculation test: it matched the accepted outputs in all six interview sessions and reached the same core numbers in all six work-request sessions.
The experiment covered SQL calculations and one-way written replies. On these three questions, Claude wrote working SQL and made reasonable assumptions when the prompt left a definition open.
The job also requires decisions that the StrataScratch questions do not grade.
Someone must decide whether "known" means a street address, whether labor cost is a proxy for project spend, and whether risk means the largest percentage or dollar overrun.
Across the repeated work-request sessions, several useful caveats appeared only once, the ranking rule changed, and two supporting claims were wrong. A stakeholder who received one reply wouldn't know what the second run caught.
The experiment did not include a back-and-forth conversation. In every work-request message, the person asking for the analysis was unavailable to answer questions. We could see which assumptions Claude flagged, but not how it would use a stakeholder's answers to revise the analysis.
AI can speed up query writing. The analyst remains responsible for the metric and the message. Before a number reaches a slide:
- Write the metric in plain language, including its denominator and unit of analysis.
- Identify what missing records mean before choosing whether to keep or drop them.
- Change one plausible assumption and rerun the analysis. If the decision changes, the definition needs an owner.
- Check every sentence in the summary against the output, including each supporting claim.
The SQL was the strongest part of this experiment. The two factual errors appeared when Claude translated correct calculations into a longer business message. The experiment supports a limited conclusion: Claude handled three finished specifications well and produced plausible answers to three vague requests. A broader job-performance claim needs stakeholder interaction, larger messy datasets, and tests of Python, statistics, and machine learning.
 
Nate Rosidi is a data scientist and in product strategy. He's also an adjunct professor teaching analytics, and is the founder of StrataScratch, a platform helping data scientists prepare for their interviews with real interview questions from top companies. Nate writes on the latest trends in the career market, gives interview advice, shares data science projects, and covers everything SQL.
