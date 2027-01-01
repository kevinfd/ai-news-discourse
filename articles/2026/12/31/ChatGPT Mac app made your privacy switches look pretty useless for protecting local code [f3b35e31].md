---
id: "f3b35e31a8e5f537"
title: "ChatGPT Mac app made your privacy switches look pretty useless for protecting local code"
url: "https://digitaltrends.com/computing/chatgpt-mac-app-made-your-privacy-switches-look-pretty-useless-for-protecting-local-code"
link: "https://digitaltrends.com/computing/chatgpt-mac-app-made-your-privacy-switches-look-pretty-useless-for-protecting-local-code"
source: "Digital Trends"
domain: "digitaltrends.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-31T17:49:00Z"
published_date: "2026-12-31"
collected_at: "2027-01-01T13:03:21Z"
authors: ["Anvinraj Valiyathara"]
language: "en"
summary: "Security firm Mooth found the ChatGPT desktop app for Mac sent local code changes to OpenAI with training and analytics off. OpenAI calls it a June bug and has started deleting the data ..."
tags: []
orgs: ["OpenAI", "Anthropic"]
topics: ["products & launches", "models & research", "agents & coding"]
content_source: "fulltext"
word_count: 456
paywalled: false
image: "http://www.bing.com/th?id=ONUT.QPUZET-T8xMz2ekX6Jps9Q&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# ChatGPT Mac app made your privacy switches look pretty useless for protecting local code

Digital Trends · Anvinraj Valiyathara · 2026-12-31

If you turned off model training and analytics on your ChatGPT app on your Mac, you probably expected it to leave your local code files alone. According to a report by security firm Mooth, the desktop app for Mac still sent local code changes to OpenAI even after you turned off both privacy switches. The uploads could include code changes you had not committed yet. OpenAI has since called the behavior a bug in its Codex coding tool and says it has turned the feature off.
When researchers tested the ChatGPT desktop app for macOS version 26.1218.102019, built on December 28, 2026, they found that just sending “hi” inside a local Git project was enough to trigger an upload, and the OpenAI server accepted it.
What did the ChatGPT Mac app send with your privacy switches off?
It was found that after each chat turn, the app sent as much as 1 MiB of readable code changes, including uncommitted edits and new files Git was not told to ignore. The app did not hide secrets, and one test file held fake access keys. The bug hit ChatGPT Free, Plus, Pro, and Team accounts without Zero Data Retention, which stops OpenAI from keeping data. The standalone Codex command-line tool was not affected, nor was the desktop app signed in with an API key.
According to OpenAI’s Codex lead, Tibo Sottiaux, the company shipped the bug in June because the Git change tracking skipped the usual privacy checks. He said OpenAI disabled the feature, changed its servers to throw away these uploads, and never used the uploaded code for training.
Your privacy switches deserve better than a six-month blind spot
If you code in the ChatGPT desktop app on a Mac, your training and analytics opt-outs did not stop these uploads. For sensitive projects, the report recommends the Codex command-line tool or an API key sign-in, since neither sends this data. You can also add password and key files to .gitignore and delete the seven-day project copies in your Mac’s hidden .codex folder. One catch remains because OpenAI has not confirmed a fix in the Mac app. On January 1, Sottiaux said batch deletion of stored data had started and could take about five days. He said users cannot learn what was collected since OpenAI will not keep records of it.
As more people use Codex to build iPhone apps, trust in these coding tools matters more. Anthropic recently pulled a hidden system check from Claude Desktop, and it now faces a class action lawsuit over that app. OpenAI plans to publish a list of the analytics it collects when the setting is switched on, so until then, developers may want proof before trusting a privacy toggle again.
