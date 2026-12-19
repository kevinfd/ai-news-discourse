---
id: "d78bbcf7d262fa9b"
title: "Why Europe’s search data sharing mandate puts users’ privacy at risk"
url: "https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk"
link: "https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk"
source: "Google Research"
domain: "research.google"
source_type: "research"
collector: "rss"
date: "2026-12-18T22:05:00Z"
published_date: "2026-12-18"
collected_at: "2026-12-19T13:03:05Z"
authors: []
language: "en"
summary: "Machine Intelligence"
tags: ["Machine Intelligence", "Security, Privacy and Abuse Prevention"]
orgs: ["Google", "EU"]
topics: ["search & media", "models & research", "business & funding", "products & launches"]
content_source: "fulltext"
word_count: 1988
paywalled: false
image: "https://storage.googleapis.com/gweb-research2023-media/original_images/Open_Graph.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Why Europe’s search data sharing mandate puts users’ privacy at risk

Google Research · 2026-12-18

December 18, 2026
Alessandro Epasto, Principal Research Scientist, and Kareem Amin, Senior Staff Research Scientist, Google Research
Our evaluation of the European Commission’s search data sharing mandate shows that it exposes millions of users in Europe to severe privacy risks, particularly given the abilities of modern AI tools.
People use Search for some of their most personal questions—about medical symptoms, financial worries, or things they wouldn't ask out loud. At Google, we have decades of experience safely handling these queries.
In Europe, the Digital Markets Act (DMA) requires Google to share Europeans’ search data—including their query text, ranked results, clicks, and views—with other search engines. In July 2026, the European Commission published a decision specifying precise technical measures that Google is required to follow to anonymize this data prior to sharing.
These measures do not rely on well-understood frameworks like k-anonymity or differential privacy, but instead adopt a new and untested approach. History shows that such ad-hoc anonymization fails once released data is in the hands of motivated attackers with outside information: the 2006 AOL search logs, the Netflix Prize dataset, Melbourne's myki transit cards, and U.S. Census summary tables all proved vulnerable.
We set out to evaluate whether the European Commission’s anonymization measures are any different. Unfortunately, as reported in our new paper, "How Not to Anonymize Search Logs," we found them to be insufficient for protecting user privacy. The data release exposes four compounding attack surfaces: (1) queries directly identifying users, (2) inferences from queries and metadata, (3) sessionization (i.e., linking multiple queries from the same user together), and (4) the ability to join with external datasets. Moreover, with the assistance of modern AI, many of these attacks can be deployed simply and cheaply.
Other researchers are finding vulnerabilities too. For example, Sánchez et al., 2026 were able to reidentify users from the data. Sometimes these users are searching for personal topics such as a lawyer searching about their workplace mistreatment, or an individual looking for medication for a particular prostate health issue.
Despite these newly-confirmed vulnerabilities, Google cannot modify this anonymization scheme without the Commission revising the measures. We encourage the privacy research community to engage with us and the Commission on this important issue, so that we can be confident Europeans’ privacy will be adequately protected.
For every search made by a user in the European Economic Area (EEA)—the 27 EU member states plus Iceland, Liechtenstein, and Norway—the rules specified by the Commission’s decision require Google to share the query text, date, user information (location, language, device, and session ID), ranked search results, clicked links, interaction timings, and visible page tabs.
In a nutshell, the Commission's rules apply the following protections:
- Cap sessions at three consecutive related searches.
- Drop the longest 5% of queries per language (more than about 55 characters in English).
- Scan each query for personal information (like names, addresses, or phone numbers). Then check the popularity of each individual word and personal information string: if any did not appear in searches from at least 50 signed-in users over the prior 13 months, discard the query. Otherwise, keep the entire query string unchanged.
- Coarsen location to county-sized regions (NUTS 3). If fewer than 1,000 people searched from the same NUTS 3 cell on the same day in the same language with the same device type, coarsen location further to country level. If the threshold of 1,000 is still not met, drop the search record.
- Round interaction timings into five broad ranges.
The table below shows the measures in action on a synthetic example.
Synthetic search record before and after the prescribed rules (adapted from the paper). “Leukemia treatment stage 2” consists of four commonly searched words (“leukemia”, “treatment”, “stage” and “2”), and therefore passes the check for 50 unique user searches over 13 months.
In practice, only 8.2% of search events are dropped, leaving 91.8% to be shared with verbatim user query text—over 700 billion search events, 10 trillion search results, and 1 trillion clicks a year.
We first set out to answer a simple question: can an attacker re-identify an individual simply by reading the text of a released query?
Our study shows that the rules force a huge volume of personal information to be released word for word. Over 30 days, more than 2.8 billion distinct queries containing detected personal information—spanning 54.2 million distinct values—would be shared.
These measures leave ordinary people exposed; the fact that a name is searched 50 times over 13 months hardly makes the individual famous. Benchmarked against public French death records, nearly 6% of people (roughly 4.1 million scaled to France's population) pass the protection thresholds and can have their full name released in a query.
The release also contains approximately 370 million distinct queries every month containing two or more separate pieces of personal information, including over 116 million pairing a name with a location, phone number, email address, financial account, or ID number.
Across six months, using an AI model and looking at just three categories, we also found thousands of queries containing potentially compromising details:
- Translations: Users paste personal messages, addresses, and even login credentials to translate.
- Italian tax codes: Approximately 200 Italian users each week type their complete identifying details—full name, birth date, sex, and place of birth—in order to compute their 16-character national tax code (codice fiscale).
- Arrests and warrants: Searches name specific arrests, warrants, or sentences, some not publicly known at the time.
These queries leak for several reasons stemming from fundamental weaknesses in the design of the specifications. In particular, the specifications only verify that each individual word[4b0e1c] is common in isolation. However, precise information about users can be distilled from sentences that use only common words (e.g., “owner largest hardware store Ballymara arrested fraud”). Multiple people can also share the same name, so the name receives enough searches to pass the filter. But when a name and a common address occur in the same query, together they can be uniquely identifying. These are not discrete, isolated or theoretical risks. Our findings show that these phenomena occur broadly, affecting addresses, ID numbers, and tax codes.
The Commission’s measures attempt to hide users in the crowd. The measures specify that at least 1,000 queries overall are issued from the same location, language, and device type, regardless of the query content. However, this requirement does not successfully lead to data being anonymized because queries and their results are released in their raw form, and these can quickly narrow the set of possible searchers from 1,000 or more to a single individual.
Case study: Consider the query “tell me a joke appropriate 100th anniversary art gallery” and its accompanying location (NUTS 3: Gozo, Malta) and query day.[8e2f3a] A simple public news search for Gozo around that date immediately surfaces a local news report about a Gozo town official delivering a speech celebrating the 100th anniversary of an art gallery.
In this case, even though Gozo, Malta receives over 1,000 queries in the data, only one user is querying for help with their speech, and we can identify them.
This central vulnerability can be expanded to single out users at scale. For example, a user can distinguish themselves by being the only one in their location group who prefers search results in a different language than their query language (e.g., because they are bilingual). If we use preferred result language to create finer-grained groups, we find that 30.7% of these subgroups contain just a single individual.
Similarly, the broad locations of the release (NUTS 3 regions) can be made narrow again. An off-the-shelf AI model pinpointed 79% of local-intent searches (e.g., “pediatrician near me”) in Ireland with a typical (median) error of just 2.9 km (1.8 miles)—and within 1 km (0.6 miles) 20% of the time. At least 700,000 people in Ireland were affected by this attack in one week.
A serious concern when releasing search data is that a user’s search history can be stitched together to create a richer profile, also known as ‘sessionization’. The measures attempt to combat this by removing account IDs. However, since the queries and metadata can fingerprint a user, we can still sessionize the data, and others would be able to do the same.
Case study: When someone searches over time using the precise age of their pregnancy—for instance: “pregnant 13 weeks 5 days how much exercise safe” and, later, “sudden cervix pain at 15 weeks 1 day pregnant ivf”—subtracting the stated weeks and days from each search date points to the exact same conception date. That simple clue stitched together 27 separate searches across 104 days into a detailed medical profile.
Once again, these types of attacks exist at scale. For example, because the released data includes exact page tab labels (like Italian "Immagini" or Polish "Wszystko"), a unique combination of query language and tab language acts as a fingerprint that allows us to link a user’s queries together. Grouping rare combinations alone—without reading a single query—linked searches with 84% accuracy.
Prompting an AI to sessionize based on the text of the search query scaled this attack even further: in one week, we recovered an estimated 4.6 million single-user search histories covering 3.1 to 3.6 million people with 70% accuracy.
Many clicks on search results go to unique pages, such as specific forum posts, local businesses, or news stories, making them easy to match against website logs and commercial clickstreams.
Over one month, nearly 29.8% of clicks to external websites were unique within their country and day alone (exposing over 5 billion records and 77.4% of signed-in users, affecting more than 100 million people). For these queries, a recipient can tie the user’s identity to their search query from the country and day of the click using commercially available clickstreams. Combined with a sessionization attack, this can reveal their entire search history.
In two case studies, we linked searches back to real people using public university IP records paired with external clickstream logs, and by using a colleague's known train travel across regions and days. Linking just one benign click exposes every query already tied to that session.
These risks aren't isolated flaws that can be addressed by minor tweaks. They stem from relying on ad-hoc heuristics instead of proven privacy standards at a time when modern AI makes it simple to extract clues, rebuild histories, and match records across datasets at scale.
Safely enabling search data sharing at this scale is a deeply important technical problem—one that requires building on established, peer-reviewed privacy frameworks and continuously stress-testing them as AI capabilities evolve. We hope this work contributes to that effort, and encourages further research from the broader privacy community.
The results described in this work were collected by a privacy research team with limited and audited access to search data. The work was conducted inside access-controlled infrastructure and was overseen by Google's privacy policy and legal teams. The privacy testing used only the data mandated for sharing with third parties under the DMA, processed strictly according to the Commission's full anonymization methodology. All examples reproduced here and in the paper have had their details altered to protect user privacy. Following responsible disclosure practices, we have reported these vulnerabilities to the European Commission.
We thank our co-authors, all members of the team, and everyone who supported this research, including Tom Belulovich, Alex Bie, Alan Blount, Artur Janc, Chloé Kiddon, Alexander Knop, William Kong, Dennis Kraft, Alex Kulesza, Sébastien Lahaie, Ethan Leeman, Harley Li, Andrés Muñoz Medina, Ken Nagata, Natalia Ponomareva, Daniel Popescu, Adam Sealfon, Mahim Singla, Yurii Sushko, Marika Swanberg, Umar Syed, Sergei Vassilvitskii, and Royce Wilson.
- Detected personal information strings, such as names or addresses, are treated like individual words. These are checked in isolation without considering other words or personal information that might appear alongside them.
- All examples provided in this post are real but altered to protect the user’s privacy.
  ×
