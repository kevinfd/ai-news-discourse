---
id: "cf55e81e5da8aece"
title: "Seeing the future with enterprise AI"
url: "https://news.mit.edu/2026/seeing-future-with-enterprise-ai-kalyan-veeramachaneni-1203"
link: "https://news.mit.edu/2026/seeing-future-with-enterprise-ai-kalyan-veeramachaneni-1203"
source: "MIT News"
domain: "news.mit.edu"
source_type: "research"
collector: "rss"
date: "2026-12-03T21:35:00Z"
published_date: "2026-12-03"
collected_at: "2026-12-04T13:04:28Z"
authors: ["Cara Giaimo | MIT Laboratory for Information and Decision Systems"]
language: "en"
summary: "Over the past few years, machine learning and artificial intelligence have transformed how people write, code, and manage everyday tasks. But Kalyan Veeramachaneni, a principal research scientist at the MIT Laboratory for Information and Decision Systems (LIDS), believes another area is ripe for disruption: enterprise data.  For more than a decade, Veeramachaneni and his Data to AI lab have used…"
tags: ["Profile", "Staff", "Artificial intelligence", "Data", "Algorithms", "Machine learning", "Collaboration", "Industry", "Business and management", "Computer science and technology", "Laboratory for Information and Decision Systems (LIDS)", "School of Engineering"]
orgs: []
topics: ["models & research", "health & science"]
content_source: "fulltext"
word_count: 1330
paywalled: false
image: "https://news.mit.edu/sites/default/files/styles/news_article__cover_image__original/public/images/202611/mit-lids-Veeramachaneni.jpg?itok=mh5z4Hli"
discussion_url: null
score: null
comments: null
community: null
---

# Seeing the future with enterprise AI

MIT News · Cara Giaimo | MIT Laboratory for Information and Decision Systems · 2026-12-03

Over the past few years, machine learning and artificial intelligence have transformed how people write, code, and manage everyday tasks. But Kalyan Veeramachaneni, a principal research scientist at the MIT Laboratory for Information and Decision Systems (LIDS), believes another area is ripe for disruption: enterprise data.
For more than a decade, Veeramachaneni and his Data to AI lab have used these powerful technologies to help enterprises solve problems, increase efficiency, and even peek into the future. The lab works closely with collaborators in industries as varied as food science, banking, and mining, building AI systems that allow companies to maximize the power of their data and to plan for issues like credit fraud and component failure.
As news cycles roil, and the hype around particular applications ebbs and flows, Veeramachaneni has stayed focused. "I always look for research problems in industry," he says. For him, the real-life conundrums that come up there are a way into more abstract problems, and thus broader solutions. "Fundamental ideas have come out of that," including automated feature engineering and synthetic data, he says.
Working in AI for so long has given Veeramachaneni a thousand-foot view of how the field has evolved and progressed. But collaborating with industry has also grounded him. Grinding day in and day out on real problems, "you understand the struggles of using AI," he says — and can improve those, too.
Sniffing out solutions
Kalyan's first important encounter with industry came in 2010, when he began working with a global flavor and fragrance company that develops scents and flavors for major brands across the world. Flavor and fragrance companies rely heavily on consumer testing to determine how potential customers react to tastes and smells.
For this project, the company gave testers a number of different yogurts and asked them to group similarly flavored ones together. But due to the limits of sensory perception, as well as the "smell fatigue" that sets in after experiencing multiple scents in a row, no individual tester could even come close to grouping all the flavors. "The challenge was: They have 100 [yogurts] to sort, but each person can only do nine or 10," Veeramachaneni says.
To solve this problem, the company would give overlapping subsets of flavors to different testers, then stitch together their responses. But if there was uncertainty or disagreement, they would have to bring the testers back, sometimes again and again.
This industry challenge led Veeramachaneni to formulate a problem that had not previously been defined in machine learning: how to choose which overlapping subsets of products to show people, using their previous responses to reach a stable consensus with fewer assessments. They called it “Active Collaborative Categorization,” and developed algorithms that learn from each round of human groupings to decide which products to present next. Food and beverage companies still use this process today.
Predicting the future with features
After working with the flavor and fragrance company, Veeramachaneni and his colleagues turned their focus to another powerful application for machine learning in industry: predictive AI. Predictive AI models use data from the past to forecast future events. With them, enterprises can marshal the large amount of data they've gathered over the years to spot anomalies and make predictions.
Key to this process is a step called feature engineering. Features are patterns in data — correlations between existing inputs and outputs that the model can learn from.
As Veeramachaneni worked on different predictive AI problems — developing models that could predict everything from a driver's post-gym music preferences to acute hypotensive events in an intensive care unit — he realized that across these domains, "feature engineering was the bottleneck" slowing down progress, he says. He also realized that addressing this bottleneck usually involved the same steps and the same types of data processing. This led him and his colleagues to develop Deep Feature Synthesis, an automated feature creation algorithm. By methodically stacking and recombining smaller functions called primitives, the algorithm comes up with an exhaustive list of possible features, even when data are limited.
In 2015, Veeramachaneni heard from the Spanish bank BBVA. The security and engineering team there wanted to improve their in-house fraud detection model that would detect and block suspicious transactions. But when they tried adapting existing machine-learning models, they would get too many false positives: the same net that caught real fraud was also snagging legitimate customers who happened to be making one-off large purchases or shopping far from home. "They came to us and said, 'Could you improve this?'" he recalls.
For Veeramachaneni, this was a chance to see whether a technique pioneered for one area of industry could be extended to another. He and his colleagues used deep feature synthesis to build a new fraud detection model for BBVA. Because the model pulled much more information out of each transaction — whether the customer was physically in the store, for instance, or whether a transaction was unusual for a Friday morning — it reduced false positives by 54 percent while continuing to detect actual fraud, saving BBVA hundreds of thousands of dollars and their customers countless headaches.
This is a textbook example of his method, Veeramachaneni says: "First I figured out a research problem by solving an enterprise problem. Then we automated it. Then BBVA came, and [the automated method] actually solved their problem."
Since then, companies in a wide variety of industries have implemented automated feature engineering, with similar results.
More recently, Veeramachaneni has been working with the Brazilian iron ore mining company Vale. Their solution, which is under development, will predict when different components of their large, complex hauling trucks might experience unplanned downtime. In the past, this process would focus on big, expensive components, like an engine. But now, it can even predict downtime for smaller components, such as individual tires.
Solving data bottlenecks
The challenges that come with AI deployment have changed since 2010, Veeramachaneni says. When he first started out, getting a company set up with an effective AI program required "software products, education, road maps, and data" — products to turn data into useful analysis or predictions, education to teach employees how to use those products, roadmaps to set the company on a sustainable path, and data at the heart of it all.
With the current AI renaissance, "access to software products is not a problem anymore," he says. Neither is education, because everyone now has access to resources that can teach them about AI concepts or even help them create their own software.
But not everything has improved at the same rate as products and education. Now that those problems have been solved, "data is the bottleneck" to AI progress, says Veeramachaneni. The same data limitations that plagued the yogurt testers in 2010 still exist today. "AI is hungry for high-quality data with human knowledge embedded in it," he says. "It was true then, and it's a hundred times as true now."
The ubiquity of data bottlenecks has led Veeramachaneni to spend more and more time exploring synthetic data — data that maintain the statistical integrity of enterprise data, but are not based on any individual real events. Companies can create synthetic data to fit any number of scenarios, and then use them to train, test, and validate software, including AI models. "This data preserves the intent, patterns, and clues humans left behind," Veeramachaneni says, "but can be generated at scale to help AI reason better." At his startup, DataCebo, Veeramachaneni and his team provide enterprises with a platform that allows them to generate realistic synthetic data quickly.
Synthetic data can create huge opportunities for businesses by fixing the data bottleneck. But their use opens up a suite of new questions, including around bias and efficacy.
If the past 15 years have taught Veeramachaneni anything, though, it's that problems like this are opportunities for breakthroughs. "This is going to get solved, right?" he says, enthusiasm evident in his voice. "This is going to be interesting to work on."
