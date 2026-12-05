---
id: "9a306bec58521038"
title: "Do not trust tools made with generative AI too much. Even if there are no errors, compare them with the correct results｜ジョブらく"
url: "https://note.com/jobraku/n/n7fa490b1ba87?hl=en"
link: "https://note.com/jobraku/n/n7fa490b1ba87?hl=en"
source: "note"
domain: "note.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-05T04:42:00Z"
published_date: "2026-12-05"
collected_at: "2026-12-05T13:03:50Z"
authors: ["ジョブらく"]
language: "en"
summary: "It is important not to trust tools created by employees using generative AI too much.Sometimes, even if no errors occur, one of the conditions within the tool is incorrect. It can be confusing because ..."
tags: []
orgs: []
topics: []
content_source: "fulltext"
word_count: 2877
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Do not trust tools made with generative AI too much. Even if there are no errors, compare them with the correct results｜ジョブらく

note · ジョブらく · 2026-12-05

Do not trust tools made with generative AI too much. Even if there are no errors, compare them with the correct results
It is important not to trust tools created by employees using generative AI too much.
Sometimes, even if no errors occur, one of the conditions within the tool is incorrect. It can be confusing because there are cases where it matches the correct result for a certain month.
Even if it runs to the end without errors, compare it with the correct result. I always make sure that I perform that check or have an employee do it. When starting to use it, I always set a period to compare it side-by-side with the previous method. A good rule of thumb is about two cycles of that task.
I am Yamane, representative of Job-Raku Co., Ltd., which helps with management and business improvement using data and AI. In this article, I will include a diagram of the decision points for verification, a table of where to be suspicious when results differ, a checklist before starting use, and examples of how to ask employees and generative AI for help.
This article is the third in the magazine "Becoming a Company That Can Build In-House | Business Improvement Using Excel and Generative AI."
What is hard to notice is when only a part is wrong
The way to verify tools made with generative AI is divided into two paths depending on whether an error occurs or not. When an error occurs, you investigate where it stopped. When no error occurs, you look for differences from the correct result.
It is easy to notice if everything is wrong, but it becomes difficult to notice if only a part is wrong.
In my experience, noticing such mistakes is often a matter of chance. A common trigger is a sense of discomfort when someone who knows the work sees the results.
Generally, one reason why it might match for a certain month is that the data corresponding to the incorrect condition did not exist in that month. For example, even if only the handling of returns is wrong, it will match the correct result in months without returns.
When an error occurs, investigate where it stopped
What you do when it stops is debugging. Debugging is the process of investigating and fixing the location of an error.
From here on, this is the general procedure. If an error occurs, for example, you can proceed in the following order.
- Note the error message and where it stopped. If it is VBA (a mechanism for automating tasks such as Excel), pressing "Debug" on the screen when it stops will show the stopped line in yellow.
- Show the program and the error message to the generative AI. How to ask: "Tell me the cause of this error and how to fix it. Only fix the cause, and show me the lines you changed."
- Before running the fixed program, run it from the beginning using a copy of the original file that you kept before starting. This is because the file that stopped due to an error may have been partially rewritten.
- Once the error is gone, compare it with the correct result. Re-compare the parts that were correct before as well.
The reason for the fourth step is that when you have generative AI fix it, parts other than the fixed area may change. The fact that the error is gone and the fact that the result is correct are two different things.
It is safer to replace customer names and amounts in the table shown to the generative AI with column names and a few pieces of dummy data, rather than pasting them as they are.
When no errors occur, compare with the correct result
Even when no errors occur, checking by comparing with the correct result is essential.
For the "correct result" to compare against, use the following:
- Results produced manually
- Results calculated using a different method
- Results produced using the previous method before implementing the tool
A different method means producing results without using the tool, by using a different calculation approach. An example would be re-calculating the same totals using Excel functions. In this article, I call the process of lining up the new tool's results with these correct results to verify them "reconciliation."
At the companies I support, I often have the employees themselves perform the debugging and reconciliation. If they cannot resolve it, I often do it myself.
A method of comparison that does not rely on chance
To avoid relying on chance, there is a general method of comparing in the following order, from broad units to fine units:
- Count: Is the number of rows the same?
- Total: Is the total amount the same?
- By category: Are the counts and totals divided by month or by client the same?
- Item by item: By matching with a key, are there any different rows or rows that only exist in one side?
A key is a column that contains a different value for each item, like a transaction number, which allows you to identify that row. If it is a statement with multiple rows for the same slip number, you can use a method where you combine the slip number and the item number within the slip to create a key.
Even if the count and total match, that alone is not enough. This is because the count and total do not change even if the sales for Client A are attributed to Client B. Even if only one of the conditions is wrong, dividing by category makes the discrepancies visible.
If a difference appears, it is safest to first verify which one is correct. Sometimes you may find transcription errors in the previous method or differences in rounding processing.
A method of writing out conditions and testing with exception rows
Generally, as a clue for cases where only one of the conditions is wrong, there is a method of having generative AI write out the program conditions.
If it is a list in Japanese, someone who knows the work can read it and notice discrepancies, such as "Returns should be handled this way." However, since lists can contain omissions or errors, you cannot rely on them alone.
Also, even if the results match past results, conditions for which there was no data during the comparison period have not yet been verified. Therefore, using the listed conditions as a clue, there is a method of intentionally mixing in rows where errors are likely to occur to test it.
- Transactions on the exact closing date and the following day
- Rows with 0 yen or rows that become negative due to returns
- Rows with empty cells or blank rows in the middle
- Processes that only occur once a year
If such rows do not exist in the actual data, you can create about 10 to 20 rows of dummy data. It is safer to have someone who knows the rules of the work decide what each row should result in (expected values) before running it, rather than letting the generative AI decide.
The cause of the discrepancy is not necessarily the generative AI
When the results are different, you might want to suspect an error in the program written by the generative AI. However, the cause may also lie on the side of the source data. Source data refers to the original tables or files that you have the tool read.
So far, causes where results were different even though no errors occurred have included the following:
- The source data itself was incorrect
- The notation or format had changed
- The file format or sheet was different
Therefore, when verifying, you need to look not only at the program but also at whether there are any errors in the source data and whether it is in the same format as before.
In general, source data changes in ways such as the following. None of these may result in an error.
- Notation: "Kabushiki-gaisha" vs "(株)", full-width vs half-width characters, invisible spaces
- Format: Amounts or dates entered as text instead of numbers
- Arrangement: Columns added, or the order of columns or sheets changed
- Content: Even if the shape is the same, the unit changed to thousands of yen, or tax-inclusive changed to tax-exclusive
If numbers are entered as text, Excel's SUM function will skip those values without triggering an error. In a column of amounts excluding the header, if the result of the COUNT function, which counts numerical values, differs from the result of the COUNTA function, which counts non-empty cells, it means non-numerical items are mixed in.
Run it partway through to find where it starts to deviate
How to distinguish whether the cause lies in the program or the source data varies depending on the situation. For example, you might run the program partway through to check where the results began to deviate. By looking at the results at an intermediate point, you can see up to which point they were correct and from where they differed, allowing you to narrow down the location of the cause.
From here on, these are general methods. To check intermediate results, there are methods like the following that you can do even if you cannot read the program.
- Output the count and total for each step: You can narrow down the location of the cause by identifying which step it starts to deviate from. How to request it: "Add a process to write out the count and the total of the amounts to a separate sheet at three points: immediately after loading, after filtering by conditions, and after aggregating. Add the sheet to the far right."
- Try it with a small number of items: If you run it using a copy of the source data reduced to a few dozen rows, you can follow the intermediate results with your eyes.
In addition, there is a method of distinguishing by re-running the tool with a copy of previous source data for which the correct result is already known. If they do not match, it can be assumed that the cause lies on the program side.
If they do match, you know that it is working as it has until now, at least for data of the same format and type as before. Based on that, there are methods to check if the format of the new source data has changed or if there are types of rows included that were not in the previous data (such as returns, annual processing, etc.). If such rows were included, the conditions in the program might be incorrect.
If you keep a pair of the source data that matched previously and its correct result (referred to as a "correct answer set" in this article), you can use this method of distinguishing at any time.
I have created a table of places to generally suspect first for each symptom.
Always establish a transition period. You should continue to verify even after switching.
Run the previous method in parallel for about two cycles
When starting to use a tool, I always establish a transition period. A transition period is a period for not switching to the new tool immediately, but rather producing results using the previous method as well, comparing the two side-by-side, and switching only after confirming that they match.
The length should be about two cycles of that task as a guideline. For example, if it is a monthly task, you would produce and compare results using both methods for about two months.
However, two cycles is just a guideline. It also depends on things like how fine a unit of error is unacceptable. For example, there are tasks where it is fine if the total matches, and tasks where it is problematic if they do not match item by item.
Generally, the more problematic it is if they do not match down to the fine details, the more you should increase the number of cycles or compare them item by item.
Before starting the transition period, there is also a method of deciding on the following things in advance.
- Acceptable differences: Which side to align with regarding differences in rounding, etc.
- Conditions for switching: Such as continuing for a decided number of cycles, and excluding acceptable differences, there are no differences item by item, etc.
- Preparation for reverting: Keep the procedures and files for the previous method for a while even after switching.
How to keep verifying even after switching
It is quite difficult to keep verifying after switching. Even so, I believe it is something that should be continued.
From here on, these are general practices. The format of the original data may change even after switching. To prepare for this, there are methods such as the following.
- Make it stop if the format is different: How to request: "At the beginning of the process, check if the sheet name and header row are as follows; if they are different, display what is different and stop. Sheet name and header: (paste the current one). If there is anything that is not a numerical value (including numbers as text) in the amount column, display that row and stop. Also stop if there are 0 items."
- Keep a record of the count and total each time: At the end of the process, add the count and the total amount to a recording sheet. If it is significantly different from the previous output, you will notice it before using it.
- Compare side-by-side for months with rare processes: Only for months when a rare process, such as one that occurs once a year, comes around for the first time, output it using the previous method as well and compare.
The stopping mechanism can only catch changes in format. Things where only the content has changed, such as the unit changing to thousands of yen, will pass through.
Checklist before starting use
I will add a few things to the content so far and summarize them into a checklist.
[What I do]
- When starting use, always provide a transition period and compare about two instances with the previous method (two is a guideline; it also depends on the level of detail where mistakes are not allowed).
- The comparison partner should be manual work, another method, or the previous method.
- Verification is often done by the employee themselves. Those who know the work are also the ones most likely to notice something strange when looking at the results.
[Things to verify as well (general items)]
- Did you compare not only the count and total, but also by category and down to each individual item?
- Did you include closing dates, returns, blank fields, and annual rows in the verification data?
- Have you decided on the acceptable margin of error, the conditions for switching, and the preparations for reverting?
- Have you decided on the person who will authorize the switch and the person who will take over if the individual cannot resolve an issue?
- Have you kept a set of correct answers and a record of the comparison (date, difference, cause, person who verified)?
- Have you included a mechanism in the tool that stops it if the format is incorrect?
- Is there a rule to notify the person in charge of the tool when changing the format of the source data?
This is a general example of how to make a request to an employee.
Summary
- It is important not to trust tools made with generative AI too much. Even if no errors appear, there may be partial mistakes, and it is often just by chance that they are noticed.
- I always make sure to perform checks by comparing with correct results and to have a transition period where the new and old methods are run side-by-side for about two cycles.
- Verification is often done by the employees themselves, and it is usually those who are familiar with the work who notice any discrepancies when looking at the results.
- Continuing to verify after switching is quite difficult. Even so, I believe it is something that should be continued.
Previous article: It is easy to get stuck on "what to make." When inexperienced employees create tools with generative AI 
https://note.com/jobraku/n/n949b3ae3b3fc
Magazine "Becoming a company that can build in-house | Business improvement using Excel and generative AI" 
https://note.com/jobraku/m/m5625501711f2
Related blog articles
An article summarizing the first steps to organizing source data, such as how inconsistent writing of the same items (notational variants) can cause calculation errors. 
▶ [Organize your data like this!] The first step you can take in Excel starting today
An article summarizing why generative AI writes things that look plausible but are incorrect (hallucinations) and the reasons behind it. 
▶ [AI Introduction Part 15] Limits of Generative AI and Hallucinations
Author: Yamane / Representative, Jobraku Co., Ltd.
Management consultant, data scientist, and programmer. I work on management and business improvement using data and AI. SME Management Consultant, IT Strategist. 
https://jobraku.com/
