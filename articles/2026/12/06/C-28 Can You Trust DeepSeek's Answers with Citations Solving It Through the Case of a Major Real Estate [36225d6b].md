---
id: "36225d6bce681adf"
title: "C-28 Can You Trust DeepSeek's \"Answers with Citations\"? Solving It Through the Case of a Major Real Estate Brokerage"
url: "https://note.com/masa_cloud/n/na7a8f3736824?hl=en"
link: "https://note.com/masa_cloud/n/na7a8f3736824?hl=en"
source: "note"
domain: "note.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-06T23:59:00Z"
published_date: "2026-12-06"
collected_at: "2026-12-07T13:04:59Z"
authors: ["伊藤正章｜サバイバルDxクリエイター：荒野のPip-Boy設計局"]
language: "en"
summary: "IntroductionEven if an AI provides answers with citations, those answers are not necessarily correct. In this article, we will replace the AI utilization case study \"Problem C28\" with the scenario of ..."
tags: []
orgs: ["DeepSeek"]
topics: ["policy & regulation", "safety & ethics", "models & research"]
content_source: "fulltext"
word_count: 1918
paywalled: false
image: "http://www.bing.com/th?id=ONUT.C--avEl68RsVAvGWNu266Q&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# C-28 Can You Trust DeepSeek's "Answers with Citations"? Solving It Through the Case of a Major Real Estate Brokerage

note · 伊藤正章｜サバイバルDxクリエイター：荒野のPip-Boy設計局 · 2026-12-06

C-28 Can You Trust DeepSeek's "Answers with Citations"? Solving It Through the Case of a Major Real Estate Brokerage
Introduction
Even if an AI provides answers with citations, those answers are not necessarily correct. In this article, we will replace the AI utilization case study "Problem C28" with the scenario of a major real estate brokerage and explain three questions.
Problem Statement
- Explain two causes that lead to incorrect learning.
- Determine whether citation display alone is sufficient.
- Design tasks for material updates, answer verification, and learners.
Assumptions in this article
Since the industry is not specified in the problem statement, we will assume the following:
- Company AB: A major real estate brokerage with numerous offices nationwide and thousands of sales representatives.
- Purpose of the in-house training system: Sales representatives learn to research laws and regulations related to real estate transactions and to perform property price appraisals.
- Materials searched by the AI: Laws, internal regulations (appraisal manuals, checklists for important matter explanations, etc.), land price data, and transaction examples.
Why this problem is serious in real estate brokerage
In real estate brokerage, AI errors do not end with just internal learning. This is because the knowledge acquired by employees is used directly for explanations to customers and the presentation of appraisal prices.
Even if incorrect knowledge is learned in general in-house training, most of it can be handled by internal rework. This is not the case in the brokerage industry. Errors affect customers' buying and selling decisions and can lead to liability under the Real Estate Brokerage Act (hereinafter referred to as the Real Estate Brokerage Act) and issues of damages.
Being a major company also increases the risk. Since thousands of people learn with the same AI, there is a risk that a single error could spread to all stores nationwide at once.
[embed: node/8382f270-946c]
Errors born from the two causes are trusted as answers with citations and reach customers through the knowledge of sales representatives.
Question (1) Explain two causes that lead to incorrect learning
The causes are the two phenomena written in the problem statement itself. (1) Pre-revision versions are mixed into the search targets (a problem on the data side), and (2) creating answers where the citation does not exist (a problem on the AI generation side).
Cause 1: Mixing in pre-revision laws, regulations, and old data
Real estate transaction laws are frequently amended, and referring to old versions can make explanations to customers incorrect.
The same thing happens with appraisals. Official land prices (published in March), roadside land prices (published in July), and standard land prices (published in September) are updated every year. If you base your appraisal on old price data or old transaction examples, the appraisal amount will deviate from the actual market value.
Furthermore, internal regulations (appraisal manuals and checklists for explanations of important matters) are revised in line with legal amendments. There is a risk that old versions of laws and old versions of internal regulations will be mixed together.
Cause 2: Generative AI creates non-existent grounds
Generative AI can present non-existent article numbers, notifications, or judicial precedents in a plausible way. This is called hallucination.
Real estate laws are complex, spanning the Building Lots and Buildings Transaction Business Act, the Building Standards Act, the City Planning Act, the Act on Land and Building Leases, and local government ordinances. Therefore, it is difficult for employees to spot even fictitious citations.
Example Answer
Grading Points
- Are the data-side causes (mixing in old versions) and the generation-side causes (fictitious grounds) written as separate causes?
- Does the answer go beyond just saying 'AI can make mistakes' and explain the mechanism by which it makes mistakes?
- The argument becomes more persuasive if examples specific to the industry, such as legal amendments or updates to land price data, are included.
Question (2) Determine whether displaying sources is sufficient
The conclusion is 'insufficient.' It can be said that it is particularly insufficient in real estate brokerage. Since this is a judgment question, first write the conclusion, and then show the reason using the facts from the problem statement.
Reason 1: The source itself may be fictitious
In the problem statement, answers where the cited source does not exist have actually been observed. Even if a source is attached, it does not necessarily mean the grounds exist.
Reason 2: Even if the source exists, it may be an old version
For example, even if the AI cites 'Article 570 of the Civil Code' as a source, if it is the article on liability for latent defects before the amendment, it cannot be used to explain current transactions. What should be checked is not the presence of a source, but whether it is the current version.
Reason 3: The source does not necessarily support the content of the answer
Even if a legal provision exists and is the current version, you may overlook provisos, exceptions, or additional regulations imposed by local government ordinances. Simply displaying a source does not mean the answer matches the content of the provision.
Reason 4: Errors are used in explanations to customers, leading to legal liability
The operations of brokerage firms are strictly regulated by the Real Estate Brokerage Act.
- Prohibition of failure to disclose or misrepresentation of important matters (Article 47 of the Real Estate Brokerage Act): If you explain an error learned from AI to a customer as is, you risk being charged with a violation. This can also be subject to administrative disciplinary action.
- Clarification of grounds when stating an opinion on price (Article 34-2, Paragraph 2 of the Real Estate Brokerage Act): When stating an opinion on property price in a brokerage contract, you must clarify the grounds. Simply copying the source provided by the AI does not constitute providing grounds.
In addition, when a source is attached, employees are more likely to accept it as a "reliable answer" and tend to skip verification. Source citation can, conversely, create overconfidence.
Example Answer
Grading Points
- Is the conclusion that it is "insufficient" clearly written?
- Are the two phenomena from the problem statement (old versions, non-existent citations) used as reasons?
- High marks are given if you can write about the industry-specific risk of errors reaching customers and the human perspective that sources create overconfidence.
Question (3) Design material updates, answer verification, and learner tasks
For each of the three perspectives, write specific measures linked to the causes in Question (1). Since it is a major brokerage firm, the trick is to think separately about "things managed centrally at headquarters" and "things operated at stores nationwide."
Material updates: Prevent the inclusion of old versions (countermeasure for Cause 1)
Answer verification: Prevent fictitious grounds (countermeasure for Cause 2)
- Automatic check: Before providing an answer, the system verifies whether the cited provisions or regulations exist and are the current version. If it cannot be confirmed, it does not provide an answer and returns, "The relevant grounds could not be found. Please check with the legal department."
- Display of grounds: The answer must always include the article number of the grounds and the effective date. For assessment answers, display the transaction examples used, the date of the price data, and the calculation process, and treat the AI's value as a "reference value."
- Human verification: The legal department at headquarters will perform spot checks on answers. At each store, the rule will be that a Real Estate Notary must verify content related to important matter explanations and contract clauses before it is used for customers (under the Real Estate Brokerage Act, it is necessary to have at least one full-time Real Estate Notary for every five people engaged in business at each office, so there is personnel capable of acting as a verifier).
- Error reporting mechanism: Place a button where employees can report errors, and focus on reviewing fields with many reports. Being able to aggregate reports from across the country at headquarters is a strength unique to a major company.
Learner's Task: Developing the Ability to Verify Grounds
- Task of Verifying Original Sources: Have them actually open the legal provisions that appeared in the AI's answer, copy down the article number, enforcement date, and exception clauses, and submit them.
- Exercise to Find Errors: Intentionally use answers based on old laws or containing fictitious provisions as teaching materials and have them point out the errors. Example: Have them answer what the problem is with an answer written as "Based on liability for latent defects (kashi tanpo sekinin)...".
- Assessment Verification Exercise: Have them verify for themselves whether the examples are appropriate, the data is up-to-date, and time adjustments have been made regarding the assessment amount provided by the AI. Furthermore, have them check whether they can explain the grounds to the customer, keeping in mind Article 34-2, Paragraph 2 of the Building Lots and Buildings Transaction Business Act.
- Explanation Role-Play: Have them explain the content researched via AI to a customer role-player using their own words and the supporting legal provisions, and have a senior real estate notary evaluate them.
Example Answer
Grading Points
- Are there concrete measures for all three perspectives? If even one is missing, it will be easy to lose points.
- Instead of abstract theories like "improve the AI" or "be careful," is it written down to who, when, and what will be done?
- Is the learner's task designed not to "forbid the use of AI" but to "cultivate the ability to verify grounds while using AI"? This is the intent of the problem's title, "In-house Learning to Verify Grounds."
Supplement: Cautions on Using DeepSeek
Although not asked in the question, this also needs to be confirmed in practice. Information handled by brokerage firms includes a lot of highly confidential material, such as customer personal information, seller circumstances, and pre-disclosure property information.
- Where is the input data stored, and which country's laws apply?
- Is it set so that the input data is not used for AI learning? (This also changes significantly depending on whether it is a method of running it in an in-house environment or an external API.)
- Consistency with the Act on the Protection of Personal Information.
This can be an additional point factor if there is room in the description.
Summary
The source is merely an "entrance" to begin verification.
- Question (1): The causes of mislearning are two-fold: the inclusion of old versions (on the data side) and fictitious grounds (on the generation side).
- Question (2): Citing sources alone is insufficient. You must verify whether they exist, if they are the current version, and if the content is accurate.
- Question (3): Combine three approaches: document version control, automated verification of evidence, and confirmation by a licensed real estate notary, along with learning tasks that involve checking original sources.
In the field of real estate brokerage, the person ultimately responsible to the client is not the AI, but the agent themselves. AI is a tool that speeds up research, but verifying the evidence is a human job. The goal of in-house training is to cultivate people who have developed that habit.
▼ Learn, operate, and use DeepSeek safely in Japanese. 
The practical learning site "deepseek.ac" publishes teaching materials that allow you to verify the contents of reference books through operation and implementation.
▼ Reference Books and Problem Sets 
"Guide to Safe DeepSeek Operation" 
"Guide to Safe DeepSeek Operation: 70-Question Problem Set"
