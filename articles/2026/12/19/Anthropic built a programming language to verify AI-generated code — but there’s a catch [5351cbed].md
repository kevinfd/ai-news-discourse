---
id: "5351cbed6d4225c5"
title: "Anthropic built a programming language to verify AI-generated code — but there’s a catch"
url: "https://thenewstack.io/anthropic-rattle-verified-language"
link: "https://thenewstack.io/anthropic-rattle-verified-language"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-19T15:30:00Z"
published_date: "2026-12-19"
collected_at: "2026-12-20T13:03:02Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "Anthropic has released Rattle , a Rust-like programming language that incorporates formal verification into the build process , potentially changing how engineering teams review and merge AI-generated code. \n\n The company designed Rattle around the expectation that large language models will eventually write most software… \n\n The company designed Rattle around the expectation that large language…"
tags: ["AI Engineering", "Developer tools", "Programming Languages"]
orgs: ["Anthropic", "AMD"]
topics: ["agents & coding", "models & research"]
content_source: "summary"
word_count: 494
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Anthropic built a programming language to verify AI-generated code — but there’s a catch

The New Stack · Amanda Caswell · 2026-12-19

Anthropic has released Rattle , a Rust-like programming language that incorporates formal verification into the build process , potentially changing how engineering teams review and merge AI-generated code. 

 The company designed Rattle around the expectation that large language models will eventually write most software… 

 The company designed Rattle around the expectation that large language models will eventually write most software , generating mathematical proofs alongside their implementations to establish correctness down to executable machine code. 

 In preliminary benchmarks, Anthropic’s verified zlib implementation achieved approximately 1.5 times the whole-file decompression speed of libdeflate, the fastest unverified library in its comparison. 

 Verification built into the build 

 Function contracts written in AnTT, Anthropic’s proof assistant, become proof obligations over the compiler’s intermediate representation. Verified backends then preserve MIR semantics when generating x86 Linux executables. 

 A vector accessor can omit runtime bounds checks because each verified caller must prove that its requested index is valid. 

 Failed proofs block the build unless verification is disabled through Bazel or the --unproved flag. Anthropic includes two Agent Skills, rattle and antt , for generating implementations and their accompanying proofs. 

 Proofs that let agents optimize 

 Anthropic’s zlib demonstration contains three implementations verified against a common, approximately 500-line specification, including one that incorporates verified inline AVX-512 assembly. Switching between implementations through Bazel leaves the proofs of dependent code unchanged. 

 For autonomous coding agents tasked with performance optimization, this could reduce the burden of reviewing algorithmic changes and establishing whether they introduce regressions in previously proven behavior. The benchmark ran on an AMD EPYC 9R45 Zen 5 processor using 42 held-out files, though the lack of streaming support and preset dictionaries limits comparisons with full-featured zlib libraries. 

 The company is targeting debug builds 10 times faster than Rust and incremental builds under 100 milliseconds. 

 The company is targeting debug builds 10 times faster than Rust and incremental builds under 100 milliseconds. 

 The risk of agent-generated contracts 

 Rattle builds on research Anthropic published in October , in which it used Claude in collaboration with Theorem to establish assembly-level security properties across more than 100 open source libraries. 

 In repositories where agents can create and merge pull requests , weakening a contract could become an alternative to fixing a bug. 

 The limits before production 

 Anthropic’s threat model acknowledges that the unverified compiler frontend can silently miscompile programs. Stale AnTT caches have allowed false statements to pass verification, although Anthropic reports no known instances under Bazel. 

 Stale AnTT caches have allowed false statements to pass verification, although Anthropic reports no known instances under Bazel. 

 Rattle currently verifies a single x86-64 Linux userspace process. Linking foreign code limits verification to MIR, and the proofs cannot rule out resource exhaustion or timing-based side channels. 

 Anthropic has released Rattle as an unaudited research preview, advises against production use, and is neither maintaining the project nor accepting contributions. 
 The post Anthropic built a programming language to verify AI-generated code — but there’s a catch appeared first on The New Stack .
