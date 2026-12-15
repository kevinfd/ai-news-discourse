---
id: "53b1b3682669a1f7"
title: "Show HN: Pomar – Small, fast compiling, system programming language"
url: "https://bbodi.github.io/pomarlang"
link: "https://bbodi.github.io/pomarlang"
source: "Compiles in a blink. Hides nothing."
domain: "bbodi.github.io"
source_type: "community"
collector: "hackernews"
date: "2026-12-14T15:18:16Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["bbodi"]
language: "en"
summary: "Pomar is a small system language that builds 50k lines in ~48 ms and 48 MB of RAM, with every mutation, allocation, and resource hand-over visible right at the call site. These three priorities lead the design:\n- instant build times\n- easy to read, context-free greppable syntax, with call site mandatory mutability markers and linear types\n- AI-friendly (fast build times, low memory usage, whole…"
tags: []
orgs: []
topics: ["agents & coding"]
content_source: "fulltext"
word_count: 226
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50891170"
score: 59
comments: 73
community: "Hacker News"
---

# Show HN: Pomar – Small, fast compiling, system programming language

Compiles in a blink. Hides nothing. · bbodi · 2026-12-14

The Core Thesis
Three priorities, in strict order.
            Every feature in pomarlang answers to the same hierarchy: compile speed first, local call-site visibility
            second, and zero implicit behavior third.
          
        
          
            01 / SPEED & FOOTPRINT
Instant, lightweight builds
              A single-binary C99 compiler with flat 16-byte AST nodes, one checking walk per function, and parallel
              native codegen via tinygen.
              No borrow-checker solver, no LLVM. Under 50 MB peak RAM on 50k lines, so many editors and AI agents build side by side.
            
02 / LOCAL TRUTH
Every effect is greppable
              You never jump to a definition to learn whether a line mutates state, hands over a handle, touches a global,
              or asks the OS for memory. A call with no mark changes nothing (except synchronized std/thread primitives).
            
03 / CLARITY
Built for humans & AI agents
              The whole language fits in doc/guide.md (<1,000 lines) and AGENTS.md (<160 lines).
              The compiler reports every error in one pass, suggests the closest name, and flags C-style habits under --deny-warnings.
              pomar api shows each module's panics: and cost: contracts.
            
        
          
            set
            Every variable or field assignment
          
            &mut / mut
            Every mutable borrow or receiver
          
            own
            Every linear resource hand-over
          
            #alloc
            Every OS memory or thread creation
          
            #unsafe
            Every FFI call, raw op, or global write
          
            orelse
            Every error or optional exit path
          
            pkg:: Camel snake CAPS
            Consistent naming: package::, types, values & constants
