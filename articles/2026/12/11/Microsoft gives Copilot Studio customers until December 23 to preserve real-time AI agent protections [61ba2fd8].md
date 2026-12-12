---
id: "61ba2fd8a8a203f6"
title: "Microsoft gives Copilot Studio customers until December 23 to preserve real-time AI agent protections"
url: "https://computerworld.com/article/4259987/microsoft-gives-copilot-studio-customers-until-december-23-to-preserve-real-time-ai-agent-protections.html"
link: "https://computerworld.com/article/4259987/microsoft-gives-copilot-studio-customers-until-december-23-to-preserve-real-time-ai-agent-protections.html"
source: "Computerworld"
domain: "computerworld.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-11T16:32:00Z"
published_date: "2026-12-11"
collected_at: "2026-12-12T13:04:23Z"
authors: ["Taryn Plumb"]
language: "en"
summary: "The retirement of Microsoft Defender's existing onboarding experience means blocking rules won't carry over. Act now or fall back to audit mode, which only records risky activity."
tags: []
orgs: ["Microsoft"]
topics: ["agents & coding", "safety & ethics", "models & research", "business & funding"]
content_source: "fulltext"
word_count: 1075
paywalled: false
image: "http://www.bing.com/th?id=ONUT.ShJVjDoww_O0TkY2J9hmJg&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Microsoft gives Copilot Studio customers until December 23 to preserve real-time AI agent protections

Computerworld · Taryn Plumb · 2026-12-11

The retirement of Microsoft Defender's existing onboarding experience means blocking rules won't carry over. Act now or fall back to audit mode, which only records risky activity.
Microsoft is about to quietly turn Defender’s real-time AI agent guardrails in Copilot Studio from blockers into bystanders, unless enterprises act.
The existing agent onboarding experience in Copilot Studio will retire on December 23, 2026, and blocking settings will not be carried over. After that date, agents without new blocking rules will run in audit mode, which tracks them, records their activity, and raises security alerts, but does not block anything.
Organizations must build and enable new blocking rules before the deadline to keep their agents protected.
Visibility gap
While Microsoft has published notice of the change and described the steps required to keep blocking in place, the harder problem is making sure teams see it in time, experts note.
The visibility gap is the real issue here, said John O’Donnell, co-founder and chief revenue officer of SecureAi. This is particularly true given all of the other noise in the industry, as well as the distractions of enterprises wrapping up year-end business.
“The risk of teams missing it is a major concern,” he said. “A tenant can look protected on paper while nothing is actually being blocked, and MSPs managing many client tenants are the most exposed.”
The importance of real-time protection
Because AI agents access important business and user data, call tools, and take action, their activity can put an enterprise at serious risk. Microsoft Defender’s real-time protection is designed to track them throughout their agentic loop and block them from taking unsafe actions. Admins can set policies and rules and select the threat scenarios and specific agents that they apply to.
Regardless of whether Microsoft Defender audits or blocks an action, it records the event as a behavior in the BehaviorInfo table. This describes what happened, why an action was considered risky, and which agent, user, and tool were involved. Microsoft said that security teams can query these behaviors “to build custom detections, hunting queries, and downstream automation.”
For instance, policies can block an agent’s interactions with malicious content, such as when a malicious URL is included in a user request or tool response by an attacker. Without protection, the agent might otherwise share that content with a legitimate user or pass it to another tool.
With blocking enabled, agents can also be prevented from reading malicious instructions intended to bypass security controls, sending emails to unsafe domains, or sharing secrets like API keys, credentials, or access tokens.
Keeping such protections in place after December 23 takes a few manual steps, which are described in the alert. Admins should first disable existing onboarding under Settings > Security for AI > Get started > Copilot Studio. They can then recreate and enable new blocking rules.
O’Donnell advised security teams to create and enable custom rules based on their risk tolerance, particularly around sensitive data exfiltration and untrusted email domains. He also recommended that they confirm that rules are actually blocking as expected. “Each rule should have a clear owner and be tested regularly,” he added.
Easy to overlook
“One thing that’s easy to overlook is that the Default rule only monitors activity,” O’Donnell noted. “Organizations could assume they’re protected when they’re simply logging events.”
Particularly in regulated organizations, auditors want a dated record that the controls in place still match company policy. Having set up blocking once isn’t the same as proving it still works after the December 23 change, O’Donnell said. When a control can change underneath the customer, checks every day matter more than a one-time setup.
He also pointed out that real-time protection for Copilot Studio agents is still in preview and currently only evaluates tool invocations. Additionally, without the Microsoft 365 connector enabled, those agent alerts won’t surface in the Defender portal.
“Developers and security teams need to understand those limitations and regularly review what their agents have access to,” O’Donnell said.
Just before the holidays
Frank Dickson of Dickson Research also noted that the Microsoft’s Defender change to Copilot Studio protections falls amidst the holidays, when miscreants love to attack and many security professionals are or will be on call.
An attacker can’t easily tell which tenants missed the deadline, but they don’t need to, he pointed out. Trying to manipulate an agent through a poisoned email or document costs almost nothing. A tenant that did nothing leaves an alert that someone may not read until January.
“Doing nothing quietly turns blocking off,” he said. “The guard becomes a security camera.”
An agent tricked into leaking a secret or mailing an unsafe domain used to be stopped mid-step. But after the change, unless the rules have been rebuilt, the leak happens, and the alert arrives afterward. Dashboards stay green and nothing errors out, he noted. “A control that fails silently looks exactly like a control that works.”
This means attackers could pull secrets through an agent, pass along harmful content, and send mail to domains the company never trusted. “The difference is that each one now comes with a receipt instead of a roadblock,” Dickson said.
It’s important to remember that preview security features are “a promise to try, not a promise to protect,” he added. Microsoft labels Copilot Studio real-time protection a preview, and the automatic onboarding replacing the old setup is a preview too.
“Customers are moving from one preview to another,” Dickson observed. Even with blocking turned on, the protection checks only the tools an agent calls, and only on agents built using the standard agent harness.
Ultimately, customers should demand more of Microsoft, he said, noting that a change that reaches every tenant at once carries a higher standard, because one decision scales to everyone. “A security control should fail closed, or at least fail loudly. Downgrading protection should take a customer’s opt-in, not a missed deadline.”
He advised security teams to immediately check whether agents were onboarded through the old experience, and if so, to switch it off and rebuild the blocking rules now, not on December 22. Then scope them to all agents, and trigger one rule on purpose to prove that it blocks, rather than blindly trusting the setting. Finally, list which agents fall outside the protection entirely, because those were never covered.
“After December 23, Copilot Studio protection will still see the attack; unless someone acts, it will no longer stop it,” Dickson warned.
