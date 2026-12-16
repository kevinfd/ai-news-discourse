---
id: "4a45f9a0bcc025ca"
title: "Beyond None: Using Sentinel Values in Python the Right Way"
url: "https://kdnuggets.com/beyond-none-using-sentinel-values-in-python-the-right-way"
link: "https://kdnuggets.com/beyond-none-using-sentinel-values-in-python-the-right-way"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-15T15:00:00Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Iván Palomares Carrascosa"]
language: "en"
summary: "three distinct sentinel patterns to cope with empty values' ambiguity, through easy-to-follow examples."
tags: []
orgs: []
topics: []
content_source: "fulltext"
word_count: 858
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/kd-photo-1-beyond-none-sentinel-values-1200x600-1.png"
discussion_url: null
score: null
comments: null
community: null
---

# Beyond None: Using Sentinel Values in Python the Right Way

KDnuggets · Iván Palomares Carrascosa · 2026-12-15

Beyond None: Using Sentinel Values in Python the Right Way
three distinct sentinel patterns to cope with empty values' ambiguity, through easy-to-follow examples.
In Python, the "empty" or non-existent value None is rather ambiguous and can take on diverse interpretations — from optional arguments to cache misses or missing dictionary keys, to name a few. Thus, in applications like data and machine learning pipelines, it becomes imperative to build proper sentinels, i.e. unique, dedicated objects with a verifiable identity that signal a special state like "not found", "unset", and so on, without ambiguity. This article shows how to use Python constructs like object(), enums, and dataclasses to construct proper sentinels.
The Root Problem: Ambiguity
In data pipelines and machine learning workflows, None is frequently a valid value, typically representing null data values, missing features, and so on. However, using None as a synonym for "not found" or "not provided" can silently introduce bugs that are hard to detect.
Let's illustrate this through an example: suppose we have a feature-store cache in which user_age is truly None because the user did not provide her age. Meanwhile, income is another feature that wasn't cached at all to begin with.
# Simulating feature cache: None is a valid cached value (confirmed missing)
feature_cache: dict[str, float | None] = {"user_age": None, "click_rate": 0.42}
def get_feature_naive(key: str) -> float | None:
    val = feature_cache.get(key)
    if val is None:
        return None  # Cache miss... or was the cached value actually None?
    return val
print("user_age:", get_feature_naive("user_age"))
print("income:", get_feature_naive("income"))
We would obtain this output:
user_age: None
income: None
When a dictionary key is missing, dict.get(key) yields None by default, making it impossible to distinguish a null value that was actually cached, like user_age, from a real cache miss, like income.
To address ambiguity issues like this, below we will learn three distinct sentinel patterns through easy-to-follow examples.
Three Sentinel-Based Fixes
The first and arguably most classic approach to creating a sentinel value, i.e. a unique object whose only goal is to signal a special state, is to use Python's object(). This mechanism is lightweight and guarantees uniqueness in memory, which enables a reliable identity check through is:
_UNSET = object()
def get_feature(key: str) -> float | None:
    val = feature_cache.get(key, _UNSET)
    if val is _UNSET:
        print(f"Cache miss for '{key}' -> querying warehouse...")
        return 0.0  # Fallback value from warehouse, replaceable with reading from a file, table, etc.
    return val
print("user_age:", get_feature("user_age"))
print("income:", get_feature("income"))
Output:
user_age: None
Cache miss for 'income' -> querying warehouse...
income: 0.0
While this approach is simple and effective at first glance, it can be limiting for printing and logging in large codebases, since the sentinel lacks a useful string representation via repr().
A second, typing-friendly fix consists of defining a single Enum member: a singleton where identity checks are reliable and the typing is explicit. The real value of this trick comes into play with optional function arguments — see dropout below — so that a caller may either omit a parameter to keep an existing value or explicitly pass None:
from enum import Enum
class _Sentinel(Enum):
    MISSING = "MISSING"
MISSING = _Sentinel.MISSING
def update_config(
    config: dict[str, float | None],
    dropout: float | None | _Sentinel = MISSING,
) -> dict[str, float | None]:
    if dropout is not MISSING:
        config["dropout"] = dropout  # Respects an explicit None
    return config
cfg: dict[str, float | None] = {"dropout": 0.2, "lr": 0.001}
print(update_config(cfg))
print(update_config(cfg, dropout=None))
Output:
{'dropout': 0.2, 'lr': 0.001}
{'dropout': None, 'lr': 0.001}
Notice how omitting the optional dropout argument leaves config["dropout"] at 0.2, whereas explicitly passing dropout=None is recognized as an intentional choice to set it to None.
The third and last strategy revolves around Python's @dataclass. This decorator provides a convenient way to store specific configuration settings, for instance, dataset-cleaning rules.
Consider a data cleaning process in which one stage is imputation, i.e. filling in missing numerical values in a column with a default value, typically a statistic like the mean or median. In this situation, you may want to give your pipeline users two different options: omitting fill_value to use a global fallback value like 0.0, or intentionally leaving blank values as None.
Note that the solution shown below still relies on the MISSING value defined earlier:
from dataclasses import dataclass
@dataclass
class ImputerSpec:
    column: str
    fill_value: float | None | _Sentinel = MISSING
    def resolve(self, default_fill: float) -> float | None:
        if self.fill_value is MISSING:
            return default_fill  # Not configured -> use pipeline default
        return self.fill_value   # Configured -> respect explicit None
spec_default = ImputerSpec("age")
spec_null = ImputerSpec("age", fill_value=None)
print("Default:", spec_default.resolve(default_fill=0.0))
print("Explicit None:", spec_null.resolve(default_fill=0.0))
Output:
Default: 0.0
Explicit None: None
Wrapping Up
Overloading None to mean both "null" and "not set" is an easy way to introduce silent bugs. As a rule of thumb, reach for object() for quick internal checks, use a single-member Enum when you want type checkers and readable logs on your side, and pair that sentinel with a dataclass when the logic lives in pipeline configuration.
 
Iván Palomares Carrascosa is a leader, writer, speaker, and adviser in AI, machine learning, deep learning & LLMs. He trains and guides others in harnessing AI in the real world.
