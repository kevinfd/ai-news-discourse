---
id: "c13d0ef006cca052"
title: "An AI coding agent was asked to debug a failing Ruby test — it debugged the wrong program instead"
url: "https://thenewstack.io/ruby-ai-agent-debugger"
link: "https://thenewstack.io/ruby-ai-agent-debugger"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-25T20:09:27Z"
published_date: "2026-12-25"
collected_at: "2026-12-26T13:03:04Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "AI coding agents can run into a peculiar problem when debugging Ruby applications. If the agent’s shell tool waits for a command to finish before returning control, hitting a breakpoint can leave both the agent and the debugger waiting indefinitely. \n\n “A program started by an agent or a script has no one to type at a stop.” \n\n “A program started by an agent or a script has no one to type at a…"
tags: ["AI Agents", "Developer tools", "Programming Languages"]
orgs: []
topics: ["agents & coding", "jobs & society", "products & launches", "business & funding"]
content_source: "summary"
word_count: 822
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# An AI coding agent was asked to debug a failing Ruby test — it debugged the wrong program instead

The New Stack · Amanda Caswell · 2026-12-25

AI coding agents can run into a peculiar problem when debugging Ruby applications. If the agent’s shell tool waits for a command to finish before returning control, hitting a breakpoint can leave both the agent and the debugger waiting indefinitely. 

 “A program started by an agent or a script has no one to type at a stop.” 

 “A program started by an agent or a script has no one to type at a stop,” Koichi Sasada , the author of Ruby’s debugger, writes on GitHub . 

 Batch mode for AI agents 

 On Friday, the Ruby team released Ruby 4.1 , which ships with a new batch mode for its command-line debugger, rdbg, designed specifically with AI coding agents in mind. Agents can now set breakpoints at startup and specify which commands to run at each stop in a single shell invocation. 

 An agent tracing a calculation through a loop, for instance, can set a logpoint using --break 'lib/cart.rb:32 log: total={total}'. Each time Ruby executes line 32, rdbg prints the running total alongside the filename and line number, without the agent having to interrupt execution or make any changes to the source code. 

 Debugging Rake by accident 

 Sasada writes on GitHub that in one of his tests, a coding agent accomplished finding a bug on its first run with only six tool calls. Interestingly, all Sasada had told the agent to do was use rdbg and check rdbg --help , which is where it had learned how to set a logpoint. 

 That said, things got even more complex when Sasada further requested a different agent to debug a failing rake test. Because Rake runs tests in a child process, the agent ended up actually debugging Rake itself and all of its breakpoints persisted in a pending state. It took the agent three failed attempts and 14 tool calls in total to discover the the bug. It did so by running the test file directly under rdbg . Sasada has since included instructions for how to do this within the help text of the debugger. And yet, there’s also a potential issue with how coding agents verify their fixes . Once rdbg -- batch runs out of commands at a breakpoint, it stops the program, meaning a plain Ruby script can then return an exit code of zero, and can do that even if it never got around to executing the code in question. 

 Incidentally, you don’t need to upgrade to Ruby 4.1 to use batch mode . The feature shipped separately on December 16 with version 1.12.0 of the debug gem . It supports Ruby 2.7 and up. 

 Ractor-local garbage collection 

 Ruby 4.1 also addresses a performance bottleneck with Ractors, which previously had to pause execution across an entire process each time Ruby’s garbage collector ran. 

 By introducing the Ractor-local garbage collection , each Ractor can now recover memory from its own heap independently of the others. 

 In a benchmark published alongside the release , the team saw  that parsing 320,000 JSON documents across 16 workers took just 0.96 seconds on Ruby 4.1. That number is down from 8.27 seconds on Ruby 4.0 – a calculation that is based on the median of five runs. 

 While a single Ractor ran marginally slower on Ruby 4.1, Ractors outperformed forked processes at both eight and 16 workers. 

 While a single Ractor ran marginally slower on Ruby 4.1, Ractors outperformed forked processes at both eight and 16 workers. They remain experimental, although, the most recent  release drops the warning which was previously displayed when calling Ractor.new 

 Memory usage on Railsbench fell 16% from Ruby 4.0 to 96 MB, the lowest recorded since Ruby 3.2, largely due to a more compact representation of Ruby’s instruction sequences. 

 ZJIT reaches production parity 

 ZJIT still trailed YJIT by about 3% on average across the 16 benchmarks that most closely resemble real-world applications. Shopify is where ZJIT already manages storefront traffic in all but one region, engineers discovered the performance gap between the two compilers was noticeably finer. 

 To get a better understanding of how the two compared, the engineers at Shopify ran them together, side by side on the same machine 

 To get a better understanding of how the two compared, the engineers at Shopify ran them together, side by side on the same machine. Each one had its own pod and the engineers fed both about 1.71 million live storefront requests over 12 hours in staging . 

 On average, ZJIT took 0.49% longer to process a single  request. But even when engineers put both pods on the exact same build of ZJIT for three and a half hours, the same pod was still 0.36% slower. 

 Shopify’s Takashi Kokubun says he’d consider the two compilers “roughly at parity” once they’d warmed up. 
 The post An AI coding agent was asked to debug a failing Ruby test — it debugged the wrong program instead appeared first on The New Stack .
