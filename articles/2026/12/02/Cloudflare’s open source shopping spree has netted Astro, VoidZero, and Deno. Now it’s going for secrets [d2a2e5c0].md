---
id: "d2a2e5c04d1da907"
title: "Cloudflare’s open source shopping spree has netted Astro, VoidZero, and Deno. Now it’s going for secrets management."
url: "https://thenewstack.io/cloudflare-acquires-varlock-secrets"
link: "https://thenewstack.io/cloudflare-acquires-varlock-secrets"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-02T17:51:20Z"
published_date: "2026-12-02"
collected_at: "2026-12-03T13:06:55Z"
authors: ["Paul Sawers"]
language: "en"
summary: "Cloudflare’s collection of open source developer tools is getting bigger, with news that it has snapped up the team behind Varlock , a toolkit for managing application configuration and keeping sensitive credentials secure. \n\n In a blog post announcing the acquisition on Wednesday, Theo Ephraim , co-founder of Varlock developer DMNO , and Cloudflare senior director of product Brendan…"
tags: ["AI", "Developer tools", "Open Source", "Security"]
orgs: ["Google"]
topics: ["agents & coding", "models & research", "business & funding", "products & launches"]
content_source: "summary"
word_count: 1241
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Cloudflare’s open source shopping spree has netted Astro, VoidZero, and Deno. Now it’s going for secrets management.

The New Stack · Paul Sawers · 2026-12-02

Cloudflare’s collection of open source developer tools is getting bigger, with news that it has snapped up the team behind Varlock , a toolkit for managing application configuration and keeping sensitive credentials secure. 

 In a blog post announcing the acquisition on Wednesday, Theo Ephraim , co-founder of Varlock developer DMNO , and Cloudflare senior director of product Brendan Irvine-Broque , confirm that Varlock will remain under the MIT open source license and continue to support other vendors’ platforms and tools. Ephraim, meanwhile, took to X to confirm that his new remit at Cloudflare will extend beyond Varlock itself. 

 “I’ll be working on secrets DX [developer experience] across the entire platform,” he writes. 

 “I’ll be working on secrets DX across the entire platform.” 

 Cloudflare’s secret sauce 

 Founded in 2024 by Ephraim and Phil Miller , DMNO initially developed an eponymous open source configuration engine that allowed developers to define, validate, and manage application settings and secrets in TypeScript. The following year, the company introduced Varlock , designed as a simpler alternative built around the familiar .env file format, and has since shifted all active development to the newer project. Miller, meanwhile, left the company in September . 

 With Varlock, developers can specify which environment variables an application requires, what constitutes a valid value, and where sensitive values should be retrieved from. A developer could, for example, configure an application to retrieve a Stripe API key directly from 1Password, without having to store the credential in plaintext on their machine. Varlock also has safeguards designed to prevent credentials from inadvertently appearing in application logs or being exposed to AI coding agents. 

 There was already some history between Varlock and Cloudflare, with the former introducing a dedicated integration for Cloudflare Workers back in March. And as recently as two months ago, Ephraim was extolling the virtues of Cloudflare, particularly as an affordable platform for hosting self-built software in the AI era. He even compiled a list of open source alternatives to commercial software that developers could host on their own Cloudflare accounts. 

 “I’m incredibly bullish on Cloudflare as the best place to build and host stuff in this new AI driven DIY/personalized/self-hosted/slop-forked software world,” Ephraim wrote on LinkedIn at the time. 

 Indeed, while Varlock had yet to introduce its own hosted offering, Cloudflare was already the likely home for such a service. According to Wednesday’s acquisition announcement, those development efforts will now go into Cloudflare Secrets Store , a centralized service for storing and sharing credentials across applications launched in April last year . 

 A growing JavaScript empire 

 Much of Varlock’s early development centered on the JavaScript ecosystem, with the team introducing integrations for Vite and Astro within a month of its launch. And both of these open source projects, it’s worth noting, have since found a home at Cloudflare. 

 In January, the company acquired the team behind Astro , the web framework for building content-driven websites, before snapping up VoidZero in June , bringing the developers behind Vite, Vitest, Rolldown, and Oxc into its ranks. Then in October, Cloudflare also acquired Deno , the startup co-founded by Node.js creator Ryan Dahl, whose engineers are now working on making Cloudflare’s Workers programming model easier to run on independently managed infrastructure. 

 Steve Faulkner , senior director of developer engineering at Cloudflare, says the JavaScript ecosystem is central to the company’s strategy, given that Workers has relied on Google’s V8 engine and web standards since its inception. 

 “JavaScript and TypeScript are the default languages of the web, and we’re seeing the same thing with AI coding agents.” 

 “JavaScript and TypeScript are the default languages of the web, and we’re seeing the same thing with AI coding agents,” Faulkner tells The New Stack . 

 And there are already signs that these acquisitions could lead to closer integration between the respective projects. Responding to one developer on X who expressed hope that Varlock would be integrated into Vite+ , VoidZero’s unified JavaScript development toolchain, Ephraim confirmed that discussions were imminent. 

 “Talking with the Vite+ team soon! Will try to make it happen,” he wrote. 

 talking with the Vite+ team soon! will try to make it happen — Theo Ephraim 🧙‍♂️ (@theozero) December 2, 2026 

 There’s no escaping the AI elephant in the room, either. In October, Cloudflare open-sourced Void , a deployment platform for Vite applications that VoidZero had originally intended to commercialize, giving IT departments oversight of the applications employees build using AI. As with Varlock, Cloudflare’s acquisition meant the team could abandon plans for its own commercial offering, with Cloudflare standing to benefit from the use of its underlying infrastructure. 

 And one of the motivations behind the Deno acquisition was to make Cloudflare’s distributed computing model more accessible, with Dahl highlighting its particular suitability for running AI agents. 

 Varlock, meanwhile, brings expertise in another area where agents are creating new demands: how applications and the agents building them access sensitive credentials. 

 “Secrets management underpins almost every application, yet most projects lack a single source of truth and rely on bespoke logic to load and validate configuration,” Ephraim and Irvine-Broque write. “Coding agents turned this fragile chore into an immediate security risk.” 

 For Cloudflare, the acquisitions constitute part of a broader effort to cater to developers and their AI counterparts throughout the entire software development process. 

 “Our goal is to have the best end-to-end solution for building and deploying applications, for both humans and agents.” 

 “Our goal is to have the best end-to-end solution for building and deploying applications, for both humans and agents,” Faulkner says. “Achieving that requires investing at every layer of the stack, not just in our own infrastructure or the pieces that run on Cloudflare.” 

 The question of stewardship 

 Cloudflare’s growing collection of open source projects also raises questions about their long-term direction. In their blog post, Ephraim and Irvine-Broque point to Cloudflare’s handling of two of these recent acquisitions to reassure Varlock users. 

 “Varlock isn’t going anywhere,” they write. “With the recent acquisitions of Astro and VoidZero, Cloudflare has a proven track record of supporting open source dev tools for the common good and staying neutral. Varlock will remain open source (MIT license) and is committed to being a flexible open toolkit, with first-party plugins for the most popular secret vaults and frameworks.” 

 There’s a notable omission here, though. While Cloudflare has committed to continuing development of Astro and Vite, Deno’s standalone runtime is being wound down , with any further work left to the community. 

 Asked how Cloudflare determines the future of open source projects following an acquisition, Faulkner points to the extent of duplication with its existing technologies and the ambitions of the incoming engineers. 

 “It comes down to whether a project is complementary to what we already build or overlapping with it, and what the team itself wants to build next,” Faulkner says. “Astro, Vite, and Varlock each solve distinct problems across the developer stack, and they are most valuable when they stay actively developed, open source, and vendor-neutral.” 

 Deno, for its part, was a “different situation,” insofar as Dahl and his team were already developing their own implementation of Cloudflare’s Workers and Durable Objects programming model with Celld , and Cloudflare already maintained an open source runtime in Workerd . 

 “Maintaining two overlapping runtimes didn’t make sense for either team,” Faulkner says. 
 The post Cloudflare’s open source shopping spree has netted Astro, VoidZero, and Deno. Now it’s going for secrets management. appeared first on The New Stack .
