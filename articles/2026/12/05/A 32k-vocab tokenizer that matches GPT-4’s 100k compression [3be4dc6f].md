---
id: "3be4dc6ffbe0c30a"
title: "A 32k-vocab tokenizer that matches GPT-4’s 100k compression"
url: "https://github.com/Dev-qvinfor/BloatTokenizer32K"
link: "https://github.com/Dev-qvinfor/BloatTokenizer32K"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-05T07:24:32Z"
published_date: "2026-12-05"
collected_at: "2026-12-05T13:03:50Z"
authors: ["Dor_frem"]
language: "en"
summary: "Compact vocabulary. Efficient tokenization. Lossless decoding.\nBloatTokenizer32k is a text tokenizer with exactly 32,000 vocabulary entries, a native C++ encoding engine, and Python bindings.\nIt supports language-model development, dataset preprocessing, and inference workflows involving English, programming languages, mathematics, and conversational text.\nOn the evaluated mixed-text corpus,…"
tags: []
orgs: ["OpenAI", "Microsoft"]
topics: ["models & research"]
content_source: "fulltext"
word_count: 956
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50771146"
score: 12
comments: 0
community: "Hacker News"
---

# A 32k-vocab tokenizer that matches GPT-4’s 100k compression

GitHub · Dor_frem · 2026-12-05

Compact vocabulary. Efficient tokenization. Lossless decoding.
BloatTokenizer32k is a text tokenizer with exactly 32,000 vocabulary entries, a native C++ encoding engine, and Python bindings.
It supports language-model development, dataset preprocessing, and inference workflows involving English, programming languages, mathematics, and conversational text.
On the evaluated mixed-text corpus, BloatTokenizer32k produced token counts comparable to cl100k_base and o200k_base while using substantially fewer vocabulary entries.
- 32,000 vocabulary entries, including 16 reserved control tokens.
- 21.96% fewer tokens than GPT-2 on the evaluated mixed corpus.
- 6.48% fewer tokens than cl100k_base on the evaluated code subset.
- 17.20 MB/s batch encoding after corpus warmup.
- 17.10 MB/s batch encoding with fresh tokenizer instances.
- Exact decoding across all 3,412 evaluation excerpts.
- Configurable parallel batch encoding with ordered results.
- Python interface, C++ engine source, and prebuilt Windows extensions.
The batch throughput figures were measured with four allowed logical CPUs. Results depend on hardware and workload.
The prebuilt extensions support Windows x64 with CPython 3.12 or 3.14.
Run this example from the release root—the directory containing artifacts and engine:
import sys
from pathlib import Path
bundle = Path.cwd()
sys.path.insert(0, str(bundle / "engine" / "python"))
from curriculum_tokenizer import CurriculumTokenizer
tokenizer = CurriculumTokenizer.from_pretrained(
    str(bundle / "artifacts")
)
text = "Fast, lossless text encoding."
token_ids = tokenizer.encode(
    text,
    add_special_tokens=False,
)
decoded = tokenizer.decode(
    token_ids,
    skip_special_tokens=False,
)
assert decoded == text
print("Vocabulary size:", tokenizer.vocab_size)
print("Token IDs:", token_ids)
print("Decoded:", decoded)
By default, encode() and encode_batch() append <|endoftext|>. Passing add_special_tokens=False disables that automatic addition.
By default, decode() removes control tokens. Use skip_special_tokens=False to preserve them when reconstructing the original text.
Reserved marker strings already present in the input are still recognized when add_special_tokens=False.
encode_batch() returns a dictionary whose input_ids field contains one token-ID list per input text.
texts = [
    "A short English example.",
    "x = 1 + 2",
    "The result is 3.",
]
batch = tokenizer.encode_batch(
    texts,
    add_special_tokens=False,
    num_threads=4,
)
for text, token_ids in zip(texts, batch["input_ids"]):
    decoded = tokenizer.decode(
        token_ids,
        skip_special_tokens=False,
    )
    assert decoded == text
    print(text, token_ids)
Batch encoding preserves input order. Set num_threads explicitly to control the worker count, or use num_threads=0 for automatic selection.
The vocabulary includes 16 reserved control tokens with fixed IDs:
Applications determine how these markers are used for conversation formatting and structured inputs. Preserve their configured IDs when preparing model data or inference inputs.
The following results use identical input text and matched CPU budgets.
“Compression” here means fewer output tokens for the same text. It describes sequence length rather than compressed file size.
Lower counts indicate shorter token sequences.
Vocabulary figures count defined entries, including special and added tokens; unused ID positions are not counted.
On this corpus, BloatTokenizer32k produced:
- 0.26% fewer tokens than cl100k_base.
- 0.10% fewer tokens than o200k_base.
- 21.96% fewer tokens than GPT-2.
The result varies by domain:
The code subset used 6.48% fewer tokens than cl100k_base. English and mathematics used more tokens on their respective subsets.
Throughput is measured in input MB/s, where 1 MB is 1,000,000 bytes. Higher is faster.
Serial measurements allowed one logical CPU. Batch measurements allowed four logical CPUs.
In this configuration, BloatTokenizer32k achieved approximately 30% higher fresh-instance batch throughput and 39% higher batch throughput after warmup than cl100k_base.
Its serial throughput was lower than both cl100k_base and o200k_base.
Every tokenizer received the same excerpts in the same order, without concatenation or re-chunking. Automatic BOS/EOS insertion, padding, truncation, attention masks, and chat templates were disabled.
Fresh measurements started with a newly constructed tokenizer; construction time was excluded. Warm measurements followed a complete untimed pass through the corpus. Hardware and operating-system caches were not flushed.
The recorded software environment was Windows 11, CPython 3.14.6, tiktoken 0.13.0, tokenizers 0.23.2, and transformers 5.16.1.
The evaluation corpus was held out from tokenizer training and had been inspected during development. These results describe that fixed development evaluation; performance on other datasets and hardware may differ. Public baseline training-data overlap is unknown.
The benchmark harness, baseline configurations, and evaluation corpus are additional reproduction requirements and are not included in the standalone inference bundle.
BloatTokenizer32k/
├── artifacts/
│   ├── vocab.json
│   ├── merges.txt
│   ├── tokenizer_config.json
│   └── release_manifest.json
│
└── engine/
    ├── python/
    │   └── curriculum_tokenizer/
    ├── include/
    ├── src/
    ├── setup.py
    ├── pyproject.toml
    ├── CMakeLists.txt
    └── README.md
Load the complete artifacts directory with the supplied Python package.
Prebuilt binaries are included for Windows x64 with CPython 3.12 and 3.14. Other environments require a compatible native build.
To build from source, install a C++17 compiler and the Python build dependencies, then run from the engine directory:
python -m pip install setuptools wheel "pybind11>=2.10"
python setup.py build_ext --inplace
On Windows, a compatible Microsoft C++ build toolchain is required.
Use BloatTokenizer32k with models whose vocabulary and token-ID assignments match these artifacts.
An existing model’s input embeddings and output vocabulary must correspond to its tokenizer. Adopting this vocabulary for an unrelated pretrained model requires corresponding model adaptation.
The documented loading interface is:
CurriculumTokenizer.from_pretrained("path/to/artifacts")
Download BloatTokenizer32k using either method:
Option 1 — Download ZIP
Click Code → Download ZIP on this GitHub repository, then extract the archive.
Option 2 — Git
git clone https://github.com/Dev-qvinfor/BloatTokenizer32k.git
cd BloatTokenizer32k
Run the Quick Start example from the extracted repository root.
Prebuilt extensions are provided for Windows x64 with CPython 3.12 and 3.14. Other environments may require building the C++ extension from source.
Bug reports, compatibility findings, and independent evaluations are welcome.
For reproducible reports, include the Python version, operating system, processor, tokenizer configuration, input characteristics, worker count, and whether measurements used fresh instances or corpus warmup.
BloatTokenizer32k is released under the Apache License 2.0 license.
The license covers the publicly distributed C++ engine, Python interface, tokenizer vocabulary, merge rules, and configuration artifacts.
The proprietary tokenizer-training algorithm and training implementation are not included in this release.
See LICENSE for the complete terms.
