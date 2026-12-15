---
id: "27ac171d1cfe482d"
title: "​GenAI Outpaced Security Awareness Training, Here's What Works"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/15/genai-outpaced-security-awareness-training-heres-what-works"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/15/genai-outpaced-security-awareness-training-heres-what-works"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-15T12:00:00Z"
published_date: "2026-12-15"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Andrea Scaduto, Forbes Councils Member"]
language: "en"
summary: "In other words, many organizations are asking people to use AI without making sure they know how to use it safely."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: []
topics: ["models & research", "agents & coding", "safety & ethics"]
content_source: "fulltext"
word_count: 1004
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b1c54186bc41ee10db8b9a8/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# ​GenAI Outpaced Security Awareness Training, Here's What Works

Forbes · Andrea Scaduto, Forbes Councils Member · 2026-12-15

Andrea Scaduto is co-founder and CEO of SecureFlag, a secure coding training platform.
Many security awareness programs have already added AI modules, but they often focus on attackers using AI and what to look out for, such as more convincing phishing emails. Fewer of them cover how employees themselves should use AI tools at work; for example, what information they can safely include in a prompt.
In fact, a recent report from the National Cybersecurity Alliance and CybSafe found that 52% of employed AI users (email/download required) have received no training on AI security or privacy risks.
For development teams, that lack of training has a direct effect. What developers share with an AI assistant, and what they accept back, can end up in production code. The risk also extends to staff in other roles who build apps and automations using AI and low-code tools.
The Security Decisions Behind Everyday AI Use 
Awareness programs have used quizzes and policy sign-offs to check that employees know the rules, such as which types of data must stay inside the organization. However, even with these in place, employees have always taken shortcuts when they’re busy; for example, by emailing work files to a personal account.
What’s different with GenAI is how often employees have to make these decisions. Sharing information in an AI chat has become routine, so the chance to take a shortcut comes up many times a day instead of once in a while.
This is especially true for developers, many of whom use an AI assistant throughout the day and decide what to share each time. They already know credentials shouldn’t be shared with external tools, but if they have a deadline, they might still paste a full configuration file into a chatbot to debug an error because it’s the fastest way to get an answer.
Deciding what to share with an AI assistant is only one side of the risk. Developers also have to decide whether to accept the code it produces. Studies show AI output can contain vulnerabilities, but finding them in generated code takes practice. Being told to “review AI code carefully” in a training slide won’t give them that skill.
Something else to keep in mind is that AI tools also add new features every few months, such as the ability to read uploaded files or connect to other business applications. These updates introduce risks that didn’t exist when the current training content was written.
Training That Matches How Developers Work
From what I’ve seen, training is more effective when it reflects the tasks people perform with AI, using tools and environments that match their usual setup.
Reviewing AI-generated code draws on secure coding knowledge, but it also needs its own skills, such as checking whether the AI’s output matches what was asked for. Code can look and function correctly but still contain a vulnerability, so teams need practice identifying security issues that aren’t immediately obvious.
Instead of answering a quiz, developers can be given code an assistant produced and asked to find and fix the vulnerability, in the language and framework they use. It builds the review skill that AI-assisted development now depends on.
Secure prompting and guiding the AI can be taught the same way. Developers practice writing prompts that specify the necessary security requirements, then check whether the output follows the instructions.
Protecting sensitive information also needs its own training. Development teams regularly work with data that shouldn’t leave the organization, such as customer records in a test database or code from internal systems, and it can end up in a prompt. Practicing how to remove that data before sending a prompt helps them notice it in their own work.
It also helps to adjust training based on the results of each team’s code reviews, so a team that keeps introducing the same type of vulnerability gets training focused on it rather than the same curriculum as everyone else.
Setting the Rules Before Developers Use AI
When developers haven’t been told which AI tools they can use, many go with whatever is quickest, including personal accounts. The problem is that these accounts could store or reuse what’s entered under different terms from an enterprise agreement, and security teams usually can’t see what was shared.
Training is more useful when it’s paired with a decision about which AI tools are approved and what data each one can receive. Where possible, those tools are set up to enforce the rules; for example, by blocking customer data or secrets before a prompt is sent. Training can then focus on using the approved tools safely, giving developers specific guidance to follow instead of a long list of things to avoid.
Tracking Training Outcomes
To see whether training is working, organizations need metrics that connect it to developers’ work. The first is how developers perform on hands-on tasks over time, such as how accurately they identify a vulnerability in AI-generated code. Another is how many of a team’s commits come from developers who had completed relevant training at the time, which shows where coverage is lowest and where to focus next.
These metrics also give security leaders evidence they can bring to budget and board discussions, because they show what the training investment is producing in day-to-day development instead of how many courses were completed.
The Responsibility That Comes With AI Adoption
One finding from the NCA and CybSafe report is easy to overlook. It found that 44% of workplace AI users started using AI because their employer required or encouraged it. In other words, many organizations are asking people to use AI without making sure they know how to use it safely.
Organizations that have pushed for faster AI adoption should also take responsibility for training their staff, including those outside engineering. The earlier that training is included in the rollout of AI tools, the less risk the organization takes on as use grows.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
