---
id: "2255f16dcf963011"
title: "5 important Microsoft 365 security settings you should set up"
url: "https://engadget.com/2345206/important-microsoft-365-security-settings-should-set-up"
link: "https://engadget.com/2345206/important-microsoft-365-security-settings-should-set-up"
source: "Engadget"
domain: "engadget.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-21T01:30:00Z"
published_date: "2026-12-21"
collected_at: "2026-12-21T13:04:54Z"
authors: ["John Loeffler", "staff@engadget.com (John Loeffler)"]
language: "en"
summary: "Protect your cloud data from AI-powered phishing. Learn which five Microsoft 365 security settings you must configure now to stay secure online."
tags: ["Big Tech", "Microsoft", "Cybersecurity"]
orgs: ["Microsoft"]
topics: ["products & launches", "safety & ethics", "chips & infrastructure"]
content_source: "fulltext"
word_count: 912
paywalled: false
image: "https://www.engadget.com/img/gallery/5-important-microsoft-365-security-settings-you-should-set-up/l-intro-1797253399.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# 5 important Microsoft 365 security settings you should set up

Engadget · John Loeffler, staff@engadget.com (John Loeffler) · 2026-12-21

5 important Microsoft 365 security settings you should set up
Stop cybercriminals from exploiting outdated login methods by tweaking these five critical configurations in your Microsoft 365 environment.
Microsoft 365 (formerly Microsoft Office 365) powers modern professional collaboration. This suite provides the tools teams need to communicate and share projects securely.
Consolidating sensitive data on one platform attracts cybercriminals. Use Microsoft 365's configurable settings to balance security with the collaboration and file sharing required for modern work.
The security features of Microsoft 365 vary by subscription tier and can include everything from spam filtering and malware protection to more robust identity verification tools, advanced threat detection, file-sharing security and more. Although some of these features are turned on by default, relying exclusively on these out-of-the-box settings could leave you or your organization unnecessarily exposed.
Reviewing and customizing security configurations reduces the risk of unauthorized access, data breaches and the resulting financial or reputational damage. Prioritize these five settings to secure your account and data.
Require Multi-Factor Authentication
Usernames and passwords no longer suffice to protect sensitive information. Sophisticated phishing attacks and AI-powered hacking tools can compromise even complex passwords. Multi-factor authentication (MFA) adds security by requiring a second verification method — such as a code from an Authenticator app — alongside the password. Once enabled, MFA prevents attackers from accessing your account with stolen credentials alone.
MFA is critical for every platform, but vital for Microsoft 365 businesses. If you manage organizational access, require MFA for all employees, not just administrators. Because administrator accounts hold permissions that allow attackers to modify critical systems, they require stronger protections, including Privileged Access Management (PAM).
Manage MFA through security defaults in Microsoft Entra ID or use Conditional Access policies for customized requirements (depending on your license). Implement phishing-resistant authentication methods like passkeys or compatible physical security keys. Before adopting new processes, ensure employees know how to register verification methods and recover account access.
Block legacy authentication
While enabling MFA is an important first step to improving your data security, you should also ensure that outdated authentication methods don't undermine your efforts. Legacy authentication — typically a simple username and password combination — allows sign-ins without additional verification. While Microsoft retired basic authentication for most Exchange Online services, you must still audit your environment for lingering legacy methods and update them to modern standards immediately.
Blocking legacy authentication can prevent unauthorized access through outdated applications and services that can't meet modern authentication standards, but businesses with the required Microsoft Entra ID licenses can use Conditional Access policies to enforce this block; others can rely on security defaults for baseline protection. Before implementing these blocks, audit dependencies. Older printers, scanners and email clients may require software updates to support modern authentication.
Enable anti-phishing and impersonation protection
Phishing remains a serious cybersecurity concern for everyone, but businesses that regularly exchange sensitive information and process financial transactions through email are especially at risk. Hackers often impersonate company executives and other trusted people to trick employees into disclosing secrets or authorizing fraudulent payments. While Microsoft 365 provides baseline anti-phishing protections for cloud-hosted mailboxes, Microsoft Defender for Office 365 adds advanced impersonation detection.
Use Microsoft's Standard or Strict preset security policies, based on your threat exposure. Administrators should configure user and domain impersonation protection and identify individuals and organizations that criminals might attempt to impersonate. These include senior executives, suppliers, contractors and anyone authorized to make payments on the company's behalf.
Enable mailbox intelligence and impersonation warnings to flag suspicious communications and set quarantine actions for detected attempts. Access these settings in the Microsoft Defender portal under email and collaboration threat policies.
Tighten external sharing in SharePoint and OneDrive
SharePoint and OneDrive facilitate collaboration with colleagues, customers, contractors and external partners. Because permissive sharing lets unintended recipients access confidential data, strict sharing policies are vital. Manage external sharing permissions for SharePoint and OneDrive through the SharePoint admin center.
Require external recipients to verify their identities rather than allowing anonymous links. Set the default sharing link type to "Specific people" to reduce accidental exposure. Make view-only access the default when editing is unnecessary and restrict external sharing on highly sensitive sites.
Microsoft 365 users can review their application privacy preferences under Account Privacy, including optional connected experiences. If your company or organization's IT department administers your account, you'll only be able to make changes based on administrator permissions. Also, regularly audit guest access and remove outdated sharing links to maintain control without hindering collaboration.
Configure Safe Links and Safe Attachments settings
Cybercriminals use malicious links and dangerous attachments to distribute malware or compromise systems. Microsoft Defender for Office 365 addresses these risks via Safe Links, which verifies web addresses, and Safe Attachments which protects against malicious files.
Safe Links prevents users from reaching harmful destinations via deceptive links. Safe Attachments checks suspicious files in an isolated virtual environment — a process called "detonation" — to ensure their safety before making them available to recipients. Organizations with the required Microsoft Defender for Office 365 licenses can manage both features via the Microsoft Defender portal.
Key Safe Link settings to enable are checking links in internal and external emails, enabling protections in supported Microsoft Teams and Office apps, and preventing users from bypassing malicious website warnings. For Safe Attachments, Microsoft's recommended Block action helps keep messages containing malicious attachments from reaching recipients. While these features may introduce minor delays or flag legitimate content, the inconvenience is preferable to the risks of a data breach.
