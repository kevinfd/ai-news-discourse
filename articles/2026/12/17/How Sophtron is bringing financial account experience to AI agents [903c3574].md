---
id: "903c3574b7026c0d"
title: "How Sophtron is bringing financial account experience to AI agents"
url: "https://techcrunch.com/contributor-content/how-sophtron-is-bringing-financial-account-experience-to-ai-agents"
link: "https://techcrunch.com/contributor-content/how-sophtron-is-bringing-financial-account-experience-to-ai-agents"
source: "TechCrunch"
domain: "techcrunch.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-17T15:32:00Z"
published_date: "2026-12-17"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Lauren Jaeger"]
language: "en"
summary: "Founded by Nanjuan Shi, Seattle-based Sophtron spent years working with financial institutions that didn’t offer a straightforward way for outside applications to retrieve customer information. Now ..."
tags: []
orgs: []
topics: ["agents & coding"]
content_source: "fulltext"
word_count: 1215
paywalled: false
image: "http://www.bing.com/th?id=ONUT.r-YUO2PkeiYpSRfFyQmNsw&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# How Sophtron is bringing financial account experience to AI agents

TechCrunch · Lauren Jaeger · 2026-12-17

Founded by Nanjuan Shi, Seattle-based Sophtron spent years working with financial institutions that didn’t offer a straightforward way for outside applications to retrieve customer information. Now that AI agents are being developed to handle account-related tasks, the company is drawing on that experience. Its work involves a familiar problem for financial technology developers: getting an application to work with an account when the institution’s existing systems weren’t built for it.
Developers have been working on ways to connect AI agents with the websites and services people already use. Financial accounts present challenges because banks, credit card companies, and other institutions have different authentication requirements, interfaces, and rules governing automated access.
From financial data aggregation to AI agents
Sophtron began as a financial data aggregation company, helping applications retrieve account balances, transaction histories, and other information from financial institutions. Its early work involved connecting customers with banks and credit card providers whose websites weren’t necessarily designed to exchange information with outside applications.
That experience introduced the company to problems developers still encounter. A financial institution might change its login procedure, redesign its website, or require another verification step before displaying account information. An application that previously retrieved information successfully could encounter difficulties after even a relatively small change.
Sophtron says Shi and her team developed systems intended to recognize account information and adapt to changes in website workflows. The company has since expanded its technology beyond banking and credit cards to support other types of personal accounts, including investments, loans, insurance, and utilities.
The company’s experience with financial websites has become relevant to developers building AI agents. An assistant handling several accounts may need to retrieve information from services that use different login procedures and offer different capabilities. Developers also need to account for websites that restrict automated activity, even when the account holder has authorized an application to access personal information.
Why account access remains complicated
Giving an app permission to access a bank account doesn’t mean the bank will allow it to do everything a customer can do on the website. Banks decide which outside services can connect to their systems and what those services are permitted to access. Some also restrict automated logins, even when the customer has agreed to share their information.
Banks with established APIs can share account information directly with approved applications. Where that option isn’t available, developers may have to work with the institution’s website to retrieve a statement or check a balance. Even then, the website may require additional verification or restrict what an automated application can do.
Downloading a bank statement isn’t always as simple as selecting a file. The customer may need to verify their identity before the bank displays the account, and an agent has to account for those additional steps. If the bank changes where statements are located on its website, the agent may have trouble finding them.
Sophtron discusses these challenges in its published guide to automated account access. The company describes how website security systems evaluate browser characteristics, network activity, and interaction patterns when deciding whether to permit a session.
According to Sophtron, its technology is designed to manage website sessions and authentication workflows for supported accounts, subject to the institution’s access policies. The company says it built the components of that system itself. These include its own browser and browser automation framework, tools that keep a session’s network, device, and timing characteristics consistent from login through completion, support for multi-factor authentication, and an AI system for handling CAPTCHA challenges. Each session operates under the account holder’s authorization, which can be limited in scope and revoked.
Sophtron says its experience connecting financial accounts has helped the company develop technology that adjusts when websites change their login procedures or account layouts.
Giving AI agents more than account information
Sophtron’s newer work concerns what happens after an application retrieves information from an account.
A financial assistant might identify an upcoming payment and notify the customer. To complete that payment, the application needs a way to initiate the transaction and confirm that the customer approves it.
Sophtron introduced its Access & Action API to support this type of interaction. The product extends the company’s existing account information services with functions intended to let applications request specific actions.
Rather than requiring developers to describe every website interaction individually, the API accepts instructions describing the requested task. Sophtron’s system then prepares an execution plan based on the account and the available capabilities.
A customer might ask an assistant to download a bank statement or pay an electricity bill. For a payment, developers can specify conditions such as a maximum amount or completion deadline.
Sophtron says its API can pause a transaction until the account holder approves it, giving customers control over payments and changes to their information. What an agent can actually accomplish still depends on the bank. It might be able to retrieve a balance or download a statement from one account while having no way to initiate a payment from another.
Developers also have to account for requests that aren’t completed. A payment could remain pending while the institution processes it, or a customer might decline an approval request. Reporting either outcome incorrectly could create problems for an application handling financial information, especially if the customer tries to submit the same payment again.
Keeping account holders involved
Allowing an AI agent to interact with personal accounts creates responsibilities that go beyond retrieving accurate information. Developers need ways to limit what an application can do, protect account credentials, and show customers when an action requires their attention.
Sophtron’s published API documentation describes approval controls intended to prevent an agent from authorizing its own consequential requests. When an action requires approval, the account holder receives an opportunity to review and accept or deny it.
Sophtron says developers can set spending limits and check whether a requested action has gone through. The system also keeps a record of what happened, which matters when a payment fails or an agent tries the same request again. According to the company, the AI model interpreting a customer’s instructions doesn’t have direct access to their account credentials.
Why Sophtron developed its own AI models
Sophtron has also developed models intended for tasks involving personal account information. According to the company, its systems draw on experience processing financial websites and recognizing information such as balances, statements, and payment details.
Testing needs to reflect how people actually use their accounts. A statement retrieval that works during an initial demonstration may behave differently when an institution requires fresh authentication or when the requested document hasn’t been published yet.
Developers using specialized account technology still need to test integrations, account for failed requests, and verify that the requested actions are supported by the relevant institutions.
Shi’s company is continuing to develop these services as AI assistants move beyond answering questions toward handling account-related tasks. Whether developers can use those capabilities broadly will depend on technical reliability, institutional access policies, and the controls available to account holders.
For Sophtron, the immediate work is applying what it has learned from financial data connectivity to applications that need to retrieve information, request actions, and keep customers involved when their accounts are affected.
The TechCrunch editorial team was not involved in the creation of this article. Ad presented by APG.
