---
id: "285b805303370759"
title: "6 Use Cases for Generative AI in Accounting and 3 Examples of Failure | From Easy Trials to Systematization"
url: "https://note.com/omata_yusuke/n/naa54113b8129?hl=en"
link: "https://note.com/omata_yusuke/n/naa54113b8129?hl=en"
source: "note"
domain: "note.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-07T03:00:00Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["小俣ユースケ"]
language: "en"
summary: "This article is for those who have tried ChatGPT or Claude but are unsure which accounting tasks to use them for.According to the 2026 White Paper on Small and Medium Enterprises, when SMEs that had ..."
tags: []
orgs: ["OpenAI", "Anthropic"]
topics: ["models & research", "chips & infrastructure", "jobs & society"]
content_source: "fulltext"
word_count: 2076
paywalled: false
image: "http://www.bing.com/th?id=ONUT.zgXlBHi2RmKYxApsvWOkVw&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# 6 Use Cases for Generative AI in Accounting and 3 Examples of Failure | From Easy Trials to Systematization

note · 小俣ユースケ · 2026-12-07

6 Use Cases for Generative AI in Accounting and 3 Examples of Failure | From Easy Trials to Systematization
This article is for those who have tried ChatGPT or Claude but are unsure which accounting tasks to use them for.
According to the 2026 White Paper on Small and Medium Enterprises, when SMEs that had invested in labor-saving measures but were not yet using AI were asked for the reason, the top answer was "I cannot imagine which tasks to apply it to," at 63.4% (AI here is not limited to generative AI).
In accounting departments, AI usage is skewed toward email and research. A survey of 2,112 accounting employees (conducted by Sansan, a provider of invoice receipt services) found that about 40% of people use conversational AI for accounting. Here is what those people are using it for:
- Top two: Email 43.7%, Research 39.0%
- Accounting tasks: Numerical reconciliation 10.8%, Journal entries 9.3%
Therefore, this time, I collected 33 public cases of AI use in accounting using AI, and after cross-referencing them with the original announcements, I selected 6. They are arranged in order of ease of starting, from those you can try without preparation to systems that connect accounting software with AI. I also introduce 3 examples of failure.
About the cases in this article
- Four of the six cases are from companies with fewer than 50 employees or small accounting firms. The remaining two (Zenken, Sports Shop Furuuchi) do not state their size in the source.
- Four of the six cases are implementation examples from accounting software companies. Please read them with the understanding that these are published as success stories.
Summary of this article by AI
Starting without connecting software and AI (Cases 1-3)
- Case 1 (Zenken): Use ChatGPT as your first point of consultation when in doubt. Verify information before making final decisions. Consideration time reduced from 20 hours to 3 hours per month. However, the department as a whole saw an 11% reduction.
- Case 2 (Ajisaka Tax Accountant Office): Have Claude read financial statement PDFs and journal entry data to reconcile them. Combined with cloud migration, operations continue even with 4 fewer staff members.
- Case 3 (Sports Shop Furuuchi): Have AI write programs to automate everything from order receipt to invoice and purchase order creation. 8 hours of daily overtime for 4 people reduced to zero.
Building systems to connect software and AI (Cases 4-6)
- Case 4 (Ranger Systems): Checking discrepancies between accounting and sales management data reduced from half a day to 5-10 seconds.
- Case 5 (smartround): Automate sales recording and journal entries for departmental allocation. Before important payments and at the time of closing accounts, staff verify against supporting documents.
- Case 6 (EMP Tax Corporation): AI reads receipts every morning and registers journal entries. Combined with cloud migration and other AI uses, 5 days of tax work per week reduced to about 2 days.
Examples of failure
- Built but not used (UACJ): Even knowing it would cut time in half, there is no time to try it due to being too busy.
- Reading paper forms (IPA student team): Accuracy did not improve, so it was decided to propose a different method
- Entrusting the reconciliation of budget and actual results (Money Forward): There were times when the numbers did not match. The countermeasure is to complete calculations in accounting software or spreadsheets first before passing them to the AI
1. A consultant for when you are unsure about accounting treatment (Zenken Accounting Department)
What you need to start: Only a chat tool like ChatGPT (the company uses the corporate-oriented ChatGPT Enterprise)
In the accounting department, we created a project in ChatGPT called "Questions for Certified Public Accountants" and decided to consult ChatGPT first whenever we are unsure about accounting treatment judgments. We always verify the information before making a final decision. We also use it to create Excel functions and macros.
According to the company's announcement (case study as of May 2025), monthly time was reduced as follows:
- Accounting treatment review: 20 hours → 3 hours (85% reduction)
- System research: 40 hours → 10 hours (75% reduction)
However, for the entire department ("overall accounting department operations"), it went from 180 hours to 160 hours (11% reduction). In an internal survey, about 40% of respondents said they did not feel an improvement in productivity.
Source: Zenken "Zenken's Initiatives Regarding Generative AI" (https://ai.zenken.co.jp/zenken-ai-work/zenken-keiri). The company also operates AI-related businesses
2. Reconciliation check between financial statements and journal entries (Ajisaka Tax Accountant Office / 5-14 employees, accounting firm)
What you need to start: Generative AI (Claude) and exporting PDFs of financial statements and journal entry data
At this office in Kagoshima Prefecture, they have Claude read the PDFs of the financial statements and tax returns they have created, as well as the journal entry data from their accounting software, and use it to perform checks according to a checklist and verify tax laws while reconciling the data. If a new client uses different accounting software, they also entrust the analysis of past journal entry data to Claude.
The effect is that "even with 4 fewer staff members, operations are running as they always have." However, this is the combined effect of moving accounting software to the cloud (automatic journal entries) and AI, and the effect of AI alone has not been separated.
Source: Money Forward Cloud Accounting Firm Introduction Case Study (https://biz.moneyforward.com/mfc-partner/case/11780/ )
3. From receiving orders to creating invoices (Sports Shop Furuichi / Baseball specialty store in Sapporo)
What you need to start: Only generative AI (having the AI write programs)
At this shop, founded in 1978, the representative personally has the AI write programs and has created 20 systems just for the main tasks.
One of them is an order form. They have customers enter orders for schools or teams into the form, and they have automated everything from aggregation to the creation of delivery slips, invoices, and purchase orders to manufacturers. The "8 hours of overtime per day (2 hours x 4 people)" that was spent on order aggregation and document creation has become zero, and transcription errors have also been eliminated.
In this case, AI is a tool for writing programs. With a division of labor where "humans decide what to make, AI is entrusted with the assembly, and humans perform the final finishing touches," the AI is not making judgments.
Source: Presentation at the Japan Digital Transformation Promotion Association's "National Work Style Reform Awards 2026 Hokkaido/Tohoku Regional Tournament" (https://prtimes.jp/main/html/rd/p/000000187.000115435.html )
4. Reconciliation of accounting and sales management data (Ranger Systems / 37 employees, IT)
What you need to get started: A mechanism to connect accounting software and sales management systems to AI
The next three cases are examples where AI has been enabled to directly read and write software data. Cases 4 and 5 assume that the software being used supports connection points (known as APIs or MCPs) for external AI.
There is one person in charge, handling accounting, labor, legal affairs, and more.
Previously, they exported data from both the sales management system (Salesforce) and the accounting software (freee) and compared the differences in Excel. It reportedly took about half a day just to prepare the data.
Now, both systems are connected to AI, and the AI identifies the differences. "Work that used to take half a day is now completed in just 5 to 10 seconds." They also leave the primary check for final confirmation of payroll calculations and sales recording to the AI.
Source: freee Case Study (https://www.freee.co.jp/cases/ranger-systems-2 )
5. Monthly sales recording and journal entries for departmental allocation (smartround / 45 employees, IT)
What you need to get started: A mechanism to connect payment services, accounting software, and HR/labor software to AI
An accounting staff member with no programming skills created this system by giving instructions to generative AI like Claude to write the code.
They automated the process from extracting sales data from the payment service (Stripe) to aggregating it by business division and recording it in the accounting software. Even departmental allocation using HR and labor data is done just by asking the AI, which then creates the vouchers. The specific figures for the effectiveness have not been disclosed.
Points of caution written in the source
- Although they initially tried a method of having AI operate the browser, it was slow and resulted in many failures
- Since AI answers are not always 100% correct, they check with their own eyes against supporting documents before important payments or when finalizing the settlement
- They recommend starting by having the AI handle just one journal entry or one posting within the monthly closing process
Source: freee Case Study (https://www.freee.co.jp/cases/smartround )
6. Reading receipts and registering journal entries (EMP Tax Accountant Corporation, Shimbashi Branch / 5-14 employees, Accounting Firm)
What you need to get started: A mechanism to connect accounting software and file storage locations to AI
This is a system created in about two weeks by someone with zero programming experience while interacting with AI.
Every morning at 7:00 AM, the AI registers the previous day's unconfirmed journal entries. The AI reads the PDF of the receipt saved in Google Drive, checks and corrects the account title according to the content, and attaches the supporting document.
By combining the cloud-based accounting software with other AI mechanisms beyond journal entries (such as monitoring customer support and internal apps), the result was that "tax accounting work that used to take 5 full days a week has been reduced to about 2 days a week."
Points to note written in the source
- There is a foundation where about 70% can be processed by the accounting software's automatic journal entry, and AI is layered on top of that
- Whether automation succeeds depends on what is entered in the 'summary' field of the data
Source: Money Forward Cloud Accounting Firm Implementation Case Study (https://biz.moneyforward.com/mfc-partner/case/12679/ )
3 Examples of Pitfalls
It was created, but it is not used in the field (UACJ / Aluminum Manufacturing)
In the accounting, human resources, and facilities departments, 8 ways to use generative AI were created, and 7 reached the practical stage. According to the announcement by the company that provided support, there was an average reduction of about 50% in man-hours for the target tasks.
Even so, the problem of it 'not being used in the field' is occurring. Even if they know that the new method will cut time in half, they are cautious because it might take time to recover if they fail. It is a contradiction: it is a system to reduce busyness, but they are too busy to try it.
Source: KPMG Consulting announcement and interview article (https://kpmg.com/jp/ja/media/press-releases/2026/06/kc-uacj-aitransformation.html ・ https://kpmg.com/jp/ja/insights/2026/08/case-uacj.html )
Reading paper forms did not improve in accuracy (Student team from IPA 'Manabi DX Quest')
This is a case where a student team in an IPA (Information-technology Promotion Agency) human resource development program worked on streamlining invoice creation using data from Taihaku, a company that manufactures and sells ready-mixed concrete.
The mechanism of converting paper forms to PDF and reading them with generative AI did not improve in accuracy, so they decided to propose a different method. On the other hand, the automatic invoice calculation mechanism created in the same initiative was evaluated by the internal information systems department as having 'potential for future man-hour reduction.'
Source: IPA 'Manabi DX Quest' Case Study Collection (https://dxq.manabi-dx.ipa.go.jp/images/DXQ-pbl-case_2025.pdf )
Left the reconciliation of budget and actual results entirely to AI (Money Forward Accounting Division)
When creating a report for the president, they left the reconciliation of budget and actual results entirely to AI, and there was a 'near-miss' where the numbers did not match or content that was not based on facts was written. It is also written that reports created by AI look polished, so there is a danger that one might submit them without checking them thoroughly.
The countermeasure from that point on is to finish calculations and reconciliation in accounting software or spreadsheets before passing them to the AI.
Source: Money Forward 'Accounting Journal' (https://biz.moneyforward.com/blog/56519/ )
Conclusion
I have implemented all six of the usage methods I introduced in my own company. I believe that back-office operations can be completely automated with AI.
In the series "Complete AI Automation for Back Offices," I will be sharing information that will be useful for those who are just starting to use AI.
