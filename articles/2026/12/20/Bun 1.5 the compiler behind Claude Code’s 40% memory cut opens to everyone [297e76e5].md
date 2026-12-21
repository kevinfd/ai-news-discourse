---
id: "297e76e557ec1b84"
title: "Bun 1.5: the compiler behind Claude Code’s 40% memory cut opens to everyone"
url: "https://thenewstack.io/bun-javascript-aot-compiler"
link: "https://thenewstack.io/bun-javascript-aot-compiler"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-20T14:58:30Z"
published_date: "2026-12-20"
collected_at: "2026-12-21T13:04:54Z"
authors: ["Paul Sawers"]
language: "en"
summary: "We knew it was likely coming, but Bun , the JavaScript runtime acquired by Anthropic last year, has shipped the compiler that substantially reduced Claude Code’s memory and CPU usage. \n\n Bun 1.5 is available now , bringing ahead-of-time ( AOT ) compilation to a stable release for the first time, alongside a slew of new developer tools. The long and short of all this is that developers can now…"
tags: ["AI", "Developer tools", "JavaScript", "TypeScript"]
orgs: ["Anthropic"]
topics: ["agents & coding", "products & launches", "business & funding", "models & research"]
content_source: "summary"
word_count: 1193
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50980549"
score: 27
comments: 1
community: "Hacker News"
---

# Bun 1.5: the compiler behind Claude Code’s 40% memory cut opens to everyone

The New Stack · Paul Sawers · 2026-12-20

We knew it was likely coming, but Bun , the JavaScript runtime acquired by Anthropic last year, has shipped the compiler that substantially reduced Claude Code’s memory and CPU usage. 

 Bun 1.5 is available now , bringing ahead-of-time ( AOT ) compilation to a stable release for the first time, alongside a slew of new developer tools. The long and short of all this is that developers can now compile their JavaScript and TypeScript applications directly into native machine code before they run, making them faster to start and less resource-intensive. 

 The release comes as Bun creator Jarred Sumner argues that the growing role of AI agents in software development will make resource efficiency increasingly important to JavaScript’s future on the server. 

 The road to native code 

 Bun emerged in 2022 as a faster alternative to Node.js for running JavaScript outside the browser. The open source project reached its first stable release in late 2023, combining a JavaScript runtime, package manager, bundler and test runner in a single toolkit, going on to find a home inside some of the biggest names in AI. 

 Among the companies that had already adopted Bun was Anthropic, which was using Bun to power Claude Code when it acquired the company behind the project last December . The acquisition would allow Anthropic to invest directly in the underlying infrastructure powering its coding agent, while keeping Bun open source. Not everyone has been enamored with developments since the acquisition, however — as The New Stack reported in May , some developers have raised concerns about memory leaks and a backlog of unresolved issues. 

 Meanwhile, one of the recurring themes in developer tooling this year has been the migration of existing codebases to Rust — Bun itself underwent such a transformation , moving its codebase from Zig to Rust. 

 Anthropic, however, has found a way to reap some of the performance benefits of native code without rewriting Claude Code. Sumner confirmed earlier this month that compiling Claude Code ahead of time had reduced its memory and CPU usage by 40% apiece, while improving startup times by 20% and shrinking the binary by 22%. 

 As The New Stack reported at the time , the new Claude Code binaries were only available as a preview, while the AOT compiler itself had yet to make its way into a stable Bun release. Sumner told The New Stack that Anthropic had no dates to share for either. 

 Less than two weeks later, the arrival of Bun 1.5 brings that same compiler to the wider JavaScript developer community. 

 “For JavaScript on the server to stay relevant when agents write all the code, it needs to use less memory, use less CPU, [and] share objects across threads.” 

 Taking to X on Saturday, Sumner spelled out what he thinks JavaScript needs to remain competitive. 

 “For JavaScript on the server to stay relevant when agents write all the code, it needs to use less memory, use less CPU, [and] share objects across threads,” Sumner writes . 

 For JavaScript on the server to stay relevant when agents write all the code, it needs to: 1. Use less memory 2. Use less CPU 3. Share objects across threads Ahead of time compilation is 1 & 2. And 3 isn’t far away. https://t.co/T5d8oFQEpr — Jarred Sumner (@jarredsumner) December 19, 2026 

 With Bun 1.5, Sumner is addressing the first two of those requirements, with work on the third apparently nearing completion. In a separate post on Reddit , Sumner indicates that support for multithreaded JavaScript with shared objects could arrive as early as next week, with further Node.js compatibility improvements also in the pipeline. 

 Bun 1.5 also makes its ambitions as an all-in-one JavaScript toolkit more apparent. With its new integrated type checker ( Bun Check ), linter ( Bun Lint ), and formatter ( Bun Fmt ), developers can perform more of their everyday development tasks without installing and maintaining separate tools. Bun’s test runner can also now execute tests written for Vitest, potentially removing another external dependency. 

 Beyond Claude Code 

 With the new bun compile command, developers can turn their existing JavaScript and TypeScript applications, including their npm dependencies, into standalone executables compiled to native machine code. Bun has supported standalone executables since 2023, though these have relied on its JIT compiler. 

 Compiling and running a TypeScript application as a native executable. (Image: Bun) 

 In a video marking the launch, Sumner calls Bun 1.5 a “huge release,” explaining why the way JavaScript has traditionally been executed in browsers makes less sense in server environments. 

 “JavaScript was originally designed for browsers with short-lived and constantly changing scripts, running a just-in-time compiler alongside your code was the only option for browsers to have good performance,” Sumner says. “But for a server, this doesn’t really make sense because it’s just really expensive. The code that is about to be run is known ahead of time.” 

 By doing the compilation work in advance, developers can eliminate much of the computational overhead associated with running a just-in-time (JIT) compiler alongside their applications. 

 “So what if we compile it ahead of time?” Sumner adds. “This is what languages like Go and Rust do, and today so does JavaScript.” 

 Moving that work to build time is particularly beneficial for applications that are frequently started and stopped, such as command-line tools and serverless functions. And this is also pertinent to AI agents, which may invoke numerous tools and spin up short-lived execution environments in the course of completing a single task. 

 There are benefits for web servers, too. In Bun’s own tests, an application built with the Express web framework started 3.5 times faster than it did using Bun’s JIT compiler, while consuming 39% less memory under load. For companies running hundreds or thousands of JavaScript applications in the cloud, such resource savings could ultimately translate into lower infrastructure costs. 

 Bun’s AOT performance gains using the Express web framework. (Image: Bun.) 

 Some developers have already been running their own benchmarks. Albert Gao, a lead engineer at Citi, put the new compiler through its paces using the Hono web framework, reporting that his application started 13.5 times faster than with Node.js 26 and consumed 83% less memory after loading. 

 Even compared with Bun’s existing bytecode caching mechanism, the engineer reported a threefold improvement in startup speed and a 67% reduction in memory usage. 

 “Your mileage will vary since benchmarks are highly workload-dependent. So definitely test it against your own code,” he writes on X . 

 “We think ahead-of-time compilation is the future of server-side JavaScript.” 

 There are trade-offs, however. Bun’s own benchmarks show that once the JIT compiler has had time to warm up, the AOT-compiled Express server handles 11% fewer requests per second, while the equivalent figure for Fastify is 20%. There are also some compatibility limitations, including with OpenTelemetry’s automatic instrumentation. 

 Nonetheless, Sumner is betting that AOT compilation could change the calculus for developers weighing up which language to use on the server. 

 “We think ahead-of-time compilation is the future of server-side JavaScript,” Sumner says. 
 The post Bun 1.5: the compiler behind Claude Code’s 40% memory cut opens to everyone appeared first on The New Stack .
