---
id: "16b402df928cfce8"
title: "Could AI be used to predict pregnancy complications?"
url: "https://news.mit.edu/2026/could-ai-be-used-predict-pregnancy-complications-1203"
link: "https://news.mit.edu/2026/could-ai-be-used-predict-pregnancy-complications-1203"
source: "MIT News"
domain: "news.mit.edu"
source_type: "research"
collector: "rss"
date: "2026-12-03T22:00:00Z"
published_date: "2026-12-03"
collected_at: "2026-12-04T13:04:28Z"
authors: ["Lucie McCormick | Abdul Latif Jameel Clinic for Machine Learning in Health"]
language: "en"
summary: "The United States has the highest maternal mortality rate across high-income nations. That number is especially pronounced in marginalized groups across the U.S.  Now, as artificial intelligence tools are being rolled out in hospitals across the nation for purposes like note-taking and suggesting treatments, researchers are wondering whether there might be ways to build models that can analyze…"
tags: ["Research", "Data", "Health", "Machine learning", "Medicine", "Health sciences and technology", "Artificial intelligence", "Health care", "Women", "Electrical engineering and computer science (EECS)", "Laboratory for Information and Decision Systems (LIDS)", "Jameel Clinic"]
orgs: []
topics: ["health & science", "models & research", "safety & ethics", "jobs & society"]
content_source: "fulltext"
word_count: 886
paywalled: false
image: "https://news.mit.edu/sites/default/files/styles/news_article__cover_image__original/public/images/202611/mit-jameel-clinic-pregnancy.jpg?itok=em8t5xOp"
discussion_url: null
score: null
comments: null
community: null
---

# Could AI be used to predict pregnancy complications?

MIT News · Lucie McCormick | Abdul Latif Jameel Clinic for Machine Learning in Health · 2026-12-03

The United States has the highest maternal mortality rate across high-income nations. That number is especially pronounced in marginalized groups across the U.S.
Now, as artificial intelligence tools are being rolled out in hospitals across the nation for purposes like note-taking and suggesting treatments, researchers are wondering whether there might be ways to build models that can analyze and detect risk.
A team of researchers from MIT’s Abdul Latif Jameel Clinic for Machine Learning in Health (MIT Jameel Clinic) and Kaiser Permanente Northern California recently explored whether AI could be used to more accurately detect risk to mothers during pregnancy.
“There is a pretty consistent desire for the American, and global, public to support healthy pregnancy outcomes,” says Marzyeh Ghassemi, an electrical engineering and computer science associate professor, who was the team’s co-principal investigator with affiliations at the MIT Jameel Clinic and the Laboratory of Information and Decision Systems (LIDS).
In an open-access paper published in Nature Communications Health, co-senior author Ghassemi, along with co-senior author Yeyi Zhu, a research scientist at Kaiser Permanente Northern California and professor at the Kaiser Permanente Bernard J. Tyson School of Medicine, shared their initial findings.
The MIT team, led by Ghassemi, designed an AI model trained on a dataset provided by Kaiser Permanente Northern California that contained data from more than 400,000 pregnancies over 10 years. The work looked at seven different risk categories for pregnancy and adverse birth outcomes: preeclampsia, gestational hypertension, gestational diabetes, preterm birth, stillbirth, placental abruption, and small for gestational age.
First, the team conducted a review of over 800 papers that had been published on machine learning (ML) for pregnancy complications. They found that prior work often required specialized data or had strict inclusion criteria that limited the generalizability of models — in other words, the models performed poorly when tested on patient data that looked different than the patient data that the model was trained on. Further, many studies did not forecast future complications, but instead were focused on the identification or outcome from an already existing disease.
To create more generalized models, the researchers used de-identified patient datasets from Kaiser Permanente Northern California and then validated their findings by testing against another smaller dataset from “All of Us,” an open-access biomedical research project developed by the National Institutes of Health.
Data for each patient included age, sex, race and ethnicity, education, and social vulnerability, as well as laboratory values and vital signs that are routinely collected during pregnancy. These data were used to build ML models that predicted the onset of future pregnancy complications and birth outcomes using past data.
One thing the researchers hoped to uncover is whether there are critical measurements that hospitals could be taking that would make these predictions more accurate.
“A big goal to study was to figure out what could change literally today if we deployed one of these systems, versus what would we need more information for,” says Cassandra Parent, a PhD candidate in Ghassemi’s lab and the first author on the paper. “We found that [gestational] diabetes, preeclampsia, gestational hypertension … these could have clinical impact while still being economically viable options, whereas [predicting birth] outcomes might not.”
Parent says that future iterations of this research may include more information from doctor’s visits to the model, such as clinical notes or ultrasound images, to see whether the predication ability changes.
The authors also found that consistent blood pressure monitoring can significantly increase prediction capacity. Ghassemi explained that as someone moves later into their pregnancy, blood pressure measurements become very important for determining things like preeclampsia or preterm birth. One relatively affordable way to improve a targeted model’s prediction abilities could be to deploy at-home blood pressure monitoring cuffs to people who are flagged at a higher risk for complications.
While this early model isn’t yet ready to be rolled out in doctors’ offices, the work raises questions about what information doctors could collect to improve early prediction of maternal mortality, and the team hopes their research will lead to minor tweaks in clinical practice that could be lifesaving.
“Our findings suggest that routinely collected health data can help identify individuals at increased risk for certain pregnancy complications early in pregnancy, but predicting risk is only the first step,” says Zhu. “We still need to determine whether these models provide meaningful information beyond existing clinical assessments, how they could fit into routine prenatal care, and, most importantly, whether using them would actually improve maternal and infant health outcomes.”
Ghassemi hopes the next round of their research can include a clinical trial inside a hospital system to ensure their estimates work well in practice. She also thinks their initial work can serve as a framework for how other researchers can think about the efficacy of medical predictions. Her team found that some of the data they looked at would under-predict pregnancy complications for subsets of the population, like gestational hypertension in Black women. She stresses that in creating these models, it’s important to examine their robustness across different age groups and different demographic factors.
“We would like to see a shift in machine learning research in health where papers don’t just target predicting an outcome. Instead, we should target predictions that matter because they can be tied to health condition prevention, management, and recovery,” says Ghassemi.
