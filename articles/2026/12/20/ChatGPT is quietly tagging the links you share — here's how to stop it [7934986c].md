---
id: "7934986c9f5a3ea3"
title: "ChatGPT is quietly tagging the links you share — here's how to stop it"
url: "https://tomsguide.com/ai/chatgpt/chatgpt-is-quietly-tagging-the-links-you-share-heres-how-to-stop-it"
link: "https://tomsguide.com/ai/chatgpt/chatgpt-is-quietly-tagging-the-links-you-share-heres-how-to-stop-it"
source: "Tom's Guide"
domain: "tomsguide.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-20T05:30:00Z"
published_date: "2026-12-20"
collected_at: "2026-12-20T13:03:02Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "null"
tags: ["ChatGPT", "AI"]
orgs: ["OpenAI", "Google", "Anthropic"]
topics: ["models & research", "search & media"]
content_source: "fulltext"
word_count: 942
paywalled: false
image: "https://cdn.mos.cms.futurecdn.net/HAfATfXUNtZ5C9AnG3ehAn-1920-80.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# ChatGPT is quietly tagging the links you share — here's how to stop it

Tom's Guide · Amanda Caswell · 2026-12-20

ChatGPT is quietly tagging the links you share — here's how to stop it
This is the way to stop one of the chatbot's most annoying habits
If you've ever used ChatGPT to do reserach or "as Google," you may have noticed that it unapologetically adds "chatgpt.com" to every URL it shares. Unlike Claude or Gemini, ChatGPT does this without fail (and without warning). And while it's completely fine in most cases to use ChatGPT as a research assistant, that extra ChatGPT callout might have a bad connotation, especially in classroom or professional settings. 
Even when the link points to a completely different website, ChatGPT adds utm_source=chatgpt.com to the address, saturating the original source.
It's easy to miss, particularly if you're copying a document full of hyperlinks or sharing an article with someone. And while the link itself still works, you're also passing along information about where it came from.
Fortunately, there are a few ways to get around this without having to manually edit every link ChatGPT gives you.
Why ChatGPT adds its name to your links
The extra text is what's known as a UTM tracking parameter. Websites and marketing teams have used these parameters for years to identify where their visitors are coming from.
According to Google Analytics, the utm_source parameter identifies the source responsible for referring traffic to a website.
In this case, ChatGPT is helping website owners identify visitors referred by its chatbot.
Here's what that looks like.
Sign up to the Tom's AI Guide weekly newsletter summing up all the biggest AI news you need to know. Plus, analysis from our AI editors and tips on how to use the latest AI tools!
Link with tracking: https://example.com/article?utm_source=chatgpt.com
Clean link: https://example.com/article
Both addresses lead to the same page. The added text doesn't contain your name or the contents of your conversation, but it does identify ChatGPT as the attributed source of the link.
The information can also travel with the URL when you copy it into an email, document or social media post, potentially attributing subsequent visits to ChatGPT.
How to get ChatGPT to give you clean links
The simplest workaround is to ask ChatGPT to provide URLs as plain text inside a code block rather than as clickable hyperlinks.
Try this prompt the next time you're asking ChatGPT to research something.
Return all source URLs in a plain-text code block. Remove all UTM tracking parameters, including utm_source=chatgpt.com. Preserve any parameters required for the links to work.
It's really important that you don't simply ask ChatGPT to exclude tracking parameters from clickable links because the platform can append the tag when displaying the response.
Other frustrated users have raised the same issue on OpenAI's community forum, requesting a dedicated setting to disable the feature.
Make clean links a standing instruction
If you're regularly using ChatGPT for research, you can add the prompt to your Custom Instructions so you don't have to type it every time.
Open ChatGPT and go to Settings.
Select Personalization.
Open Custom Instructions.
Paste the prompt above into your instructions and save your changes.
ChatGPT will then have a standing instruction to provide clean URLs. Just remember that this isn't a dedicated tracking opt-out setting, so you'll still want to check clickable links.
Your browser can help, too
If you're a Firefox user, there's a built-in feature called Copy Clean Link that removes recognized tracking parameters from URLs.
Simply right-click a hyperlink or an address in your browser's address bar and select the option before pasting it into your document. You don't need to install an additional browser extension.
You can also manually remove utm_source=chatgpt.com from an address, but be careful not to delete other parameters that a website may need to display the correct page.
Bottom line
I understand why OpenAI wants websites to recognize the traffic ChatGPT sends their way, particularly as more people turn to AI chatbots instead of traditional search engines.
However, I'd like the option to copy and share a link exactly as it appears on the original website without having to give ChatGPT special instructions or clean it up myself. A simple toggle in ChatGPT's settings would solve the annoyance altogether.
Follow Tom's Guide on Google News and add us as a preferred source to get our up-to-date news, analysis, and reviews in your feeds.
More from Tom's Guide
- Anthropic’s Claude can now write your emails and run tasks by voice — targeting ChatGPT, Gemini and boring busywork
- ChatGPT wants $100 a month to control your Mac with Skydive — Google just made a Gemini version for free
- OpenAI admits new GPT-6.3 Astra ‘continues more often when it is expected to stop’ — and ChatGPT can reportedly read shredded documents and guess phone PINs
Amanda Caswell is the AI Editor at Tom's Guide and one of today’s leading voices in AI and technology. 
A celebrated contributor to various news outlets, her sharp insights and relatable storytelling have earned her a loyal readership. Amanda’s work has been recognized with prestigious honors, including outstanding contribution to media.
Known for her ability to bring clarity to even the most complex topics, Amanda seamlessly blends innovation and creativity, inspiring readers to embrace the power of AI and emerging technologies.
As a certified prompt engineer, she continues to push the boundaries of how humans and AI can work together.
Beyond her journalism career, Amanda is a long-distance runner and mom of three. She lives in New Jersey.
Next Badge:
More Comments/Likes Until Your Next Badge
You must confirm your public display name before commenting
Please logout and then login again, you will then be prompted to enter your display name.
