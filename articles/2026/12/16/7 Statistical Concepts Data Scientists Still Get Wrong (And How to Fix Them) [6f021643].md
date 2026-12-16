---
id: "6f021643119d1cba"
title: "7 Statistical Concepts Data Scientists Still Get Wrong (And How to Fix Them)"
url: "https://kdnuggets.com/7-statistical-concepts-data-scientists-still-get-wrong-and-how-to-fix-them"
link: "https://kdnuggets.com/7-statistical-concepts-data-scientists-still-get-wrong-and-how-to-fix-them"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-16T13:00:00Z"
published_date: "2026-12-16"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Shittu Olumide"]
language: "en"
summary: "Most statistical mistakes in data science aren't maths mistakes. The mistake is in what you think the number means, and the same seven misreadings show up again and again in notebooks, code reviews and slide decks"
tags: []
orgs: []
topics: ["health & science"]
content_source: "fulltext"
word_count: 1570
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/KDN-Shittu-7-Statistical-Concepts-Data-Scientists-Still-Get-Wrong-And-How-to-Fix-Them.png"
discussion_url: null
score: null
comments: null
community: null
---

# 7 Statistical Concepts Data Scientists Still Get Wrong (And How to Fix Them)

KDnuggets · Shittu Olumide · 2026-12-16

7 Statistical Concepts Data Scientists Still Get Wrong (And How to Fix Them)
Most statistical mistakes in data science aren't maths mistakes. The mistake is in what you think the number means, and the same seven misreadings show up again and again in notebooks, code reviews and slide decks
Most statistical mistakes in data science aren't math mistakes. The mistake is in what we think the number means, and the same seven misreadings show up again and again in notebooks, code reviews and slide decks. In this article, we will take a look at these seven statistical concepts that data scientists still get wrong and how to fix them.
1. Treating the P-Value as the Answer
A p-value answers one narrow question: if there were no real effect, how often would I see data at least this extreme? That's it. It isn't the probability that the null hypothesis is true, and it says nothing about how big the effect is.
The size problem bites hardest with big data. Give a test enough rows and almost anything becomes "significant."
import numpy as np
from scipy import stats
rng = np.random.default_rng(42)
a = rng.normal(100.0, 15, 200_000)
b = rng.normal(100.2, 15, 200_000)
t, p = stats.ttest_ind(a, b)
d = (b.mean() - a.mean()) / np.sqrt((a.var(ddof=1) + b.var(ddof=1)) / 2)
print(f"p = {p:.2e}, Cohen's d = {d:.3f}")
Output:
p = 2.46e-06, Cohen's d = 0.015
The p-value looks good. The effect is a 0.2-point shift on a metric that swings by 15 either way. The usual rule of thumb calls a Cohen's d of 0.2 "small," and this one is more than ten times smaller than that.
The fix is to report the effect size in units people care about, with a confidence interval next to it. Then ask whether the difference is worth anything. The p-value only tells you it's distinguishable from noise.
2. Saying "There's a 95% Chance the True Value Is in This Interval"
Plenty of senior data scientists get this one wrong. Once you've computed an interval, say 48.1 to 53.4, the true mean is either inside it or it isn't. There's no 95% left to hand out.
The 95% belongs to the method. Repeat the sampling many times and about 95% of the intervals you build will contain the true value. You can watch it happen:
import numpy as np
from scipy import stats
rng = np.random.default_rng(1)
true_mean, hits = 50, 0
for _ in range(10_000):
    s = rng.normal(true_mean, 10, 30)
    lo, hi = stats.t.interval(0.95, len(s) - 1, loc=s.mean(), scale=stats.sem(s))
    hits += lo <= true_mean <= hi
print(f"{hits} of 10,000 intervals contain the true mean")
Output:
9503 of 10,000 intervals contain the true mean
So the honest sentence is "this interval came from a procedure that captures the true mean 95% of the time." If you want the "95% probability the parameter is in here" reading, you want a Bayesian credible interval, and that means picking a prior.
3. Correlation vs. Causation
Everyone can recite "correlation isn't causation." Then they build a feature importance chart and present it as a list of levers to pull. The usual culprit is a confounder, something that drives both variables. In this simulation, Z causes X and Z causes Y. X does nothing to Y.
import numpy as np
import statsmodels.api as sm
rng = np.random.default_rng(1)
z = rng.normal(size=5000)            # the confounder
x = 2 * z + rng.normal(size=5000)    # x depends on z
y = 3 * z + rng.normal(size=5000)    # y depends on z, NOT on x
print(f"corr(x, y) = {np.corrcoef(x, y)[0, 1]:.2f}")
naive = sm.OLS(y, sm.add_constant(x)).fit()
adjusted = sm.OLS(y, sm.add_constant(np.column_stack([x, z]))).fit()
print(f"x coef, naive:    {naive.params[1]:.2f}")
print(f"x coef, adjusted: {adjusted.params[1]:.2f}")
Output:
corr(x, y) = 0.85
x coef, naive:    1.23
x coef, adjusted: -0.01
The correlation is 0.85, and a naive regression claims every unit of X adds 1.23 to Y. Put Z in the model, and the effect drops to zero.
The catch is that real data rarely hands you Z. Adjusting only works for confounders you thought of and actually measured. When the decision matters, run an experiment. When you can't, say plainly in the write-up that the relationship is observational, and name the confounders you couldn't control for.
4. Testing Everything and Reporting the Winner
Run 100 tests at α = 0.05, and you should expect about five false positives even when nothing is real. That's literally what 0.05 means.
import numpy as np
from scipy import stats
from statsmodels.stats.multitest import multipletests
rng = np.random.default_rng(2)
# 100 features, all pure noise: no real difference between groups
pvals = [stats.ttest_ind(rng.normal(size=100), rng.normal(size=100)).pvalue
         for _ in range(100)]
print("raw 'wins':", sum(p < 0.05 for p in pvals))
reject, _, _, _ = multipletests(pvals, alpha=0.05, method="fdr_bh")
print("after BH correction:", reject.sum())
Output:
raw 'wins': 5
after BH correction: 0
Five "discoveries" out of pure noise. The Benjamini-Hochberg correction controls the false discovery rate across the whole batch and throws all five out. If a single false positive is expensive, use method="bonferroni" instead, since it's stricter.
The sneakier version leaves no trace. You try ten segments, three metrics and two date ranges in a notebook, and only the one that worked makes it into the deck. No correction can fix tests you never counted, so write the hypothesis down before you look at the data.
5. Trusting the Aggregate (Simpson's Paradox)
This is the classic kidney stone study (Charig et al., 1986). Treatment A is open surgery. Treatment B is a less invasive procedure.
import pandas as pd
df = pd.DataFrame({
    "treatment": ["A", "A", "B", "B"],
    "stone":     ["small", "large", "small", "large"],
    "success":   [81, 192, 234, 55],
    "total":     [87, 263, 270, 80],
})
by_group = df.assign(rate=df.success / df.total)
print(by_group[["treatment", "stone", "rate"]].round(2))
overall = df.groupby("treatment")[["success", "total"]].sum()
print((overall.success / overall.total).round(2))
Output:
  treatment  stone  rate
0         A  small  0.93
1         A  large  0.73
2         B  small  0.87
3         B  large  0.69
treatment
A    0.78
B    0.83
dtype: float64
A beats B on small stones (93% vs. 87%). A beats B on large stones (73% vs. 69%). Overall, B wins 83% to 78%.
The trick is who got which treatment. Doctors sent the harder cases to A: 263 of its 350 patients had large stones, against 80 of B's. A's overall rate gets dragged down by a tougher caseload, not worse results. Before you report a headline number, split it by anything that could change the mix. Which split is the "right" one depends on your causal story, and that's a question for you, not for pandas.
6. Peeking at A/B Tests
You launch a test, check the dashboard every morning, and stop the moment p dips under 0.05. Feels efficient. It quietly wrecks your error rate. Below is a simulation of 2,000 A/A tests in which both arms are identical (10% conversion), peeking once a day for two weeks:
import numpy as np
from scipy import stats
rng = np.random.default_rng(3)
n_tests, days, users_per_day = 2000, 14, 200
false_wins = 0
for _ in range(n_tests):
    a = rng.binomial(1, 0.10, (days, users_per_day))  # same 10% rate
    b = rng.binomial(1, 0.10, (days, users_per_day))  # in both arms
    for d in range(1, days + 1):
        p = stats.ttest_ind(a[:d].ravel(), b[:d].ravel()).pvalue
        if p < 0.05:
            false_wins += 1
            break
print(f"False positive rate with daily peeking: {false_wins / n_tests:.0%}")
Output:
False positive rate with daily peeking: 21%
You signed up for a 5% false positive rate and got 21%. Every peek is another chance for noise to cross the line, and it only has to cross once.
Pick the sample size before launch with a power analysis (NormalIndPower in statsmodels.stats.power does this) and don't call the test until you reach it. If the business really needs the option to stop early, use a method built for that, like group sequential testing or always-valid p-values. A lot of experimentation platforms ship one of these now.
7. Ignoring the Base Rate
Your fraud model is "99% accurate." Lovely. Now check what a flag actually means.
base_rate = 0.005   # 0.5% of transactions are fraud
recall    = 0.90    # model catches 90% of fraud
fpr       = 0.01    # flags 1% of legit transactions
accuracy  = base_rate * recall + (1 - base_rate) * (1 - fpr)
p_flag    = base_rate * recall + (1 - base_rate) * fpr
precision = base_rate * recall / p_flag
print(f"accuracy:  {accuracy:.1%}")
print(f"P(fraud | flagged): {precision:.1%}")
Output:
accuracy:  99.0%
P(fraud | flagged): 31.1%
The model catches 90% of fraud and wrongly flags just 1% of good transactions. Still, about two of every three alerts land on a legitimate customer. Fraud is so rare that the 1% of normal traffic you misflag outnumbers all the real fraud you catch. A model that predicts "not fraud" every time would score 99.5% and catch nothing. Look at precision and recall, and ask the operations team what a false alarm costs them.
Wrapping Up
If you catch yourself making any of the mistakes above, get into the habit of asking one question before you trust any result: what would this look like if nothing was going on?
A huge sample with no real effect. A hundred noise features. An A/A test someone checks every morning. Simulate the boring version first. If it looks a lot like your exciting result, you have your answer.
 
Shittu Olumide is a software engineer and technical writer passionate about leveraging cutting-edge technologies to craft compelling narratives, with a keen eye for detail and a knack for simplifying complex concepts. You can also find Shittu on Twitter.
