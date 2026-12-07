---
id: "ee15c5b8f713bdb5"
title: "LLM UI smells and how to avoid them"
url: "https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb"
link: "https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb"
source: "GitHub"
domain: "gist.github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-06T13:36:11Z"
published_date: "2026-12-06"
collected_at: "2026-12-07T13:04:59Z"
authors: ["supermatt"]
language: "en"
summary: "\"The worst thing you can have in cinema is an unmotivated camera move. If you're panning across a scene, you better be following something moving through it, and that thing must have importance to the story. Otherwise, it's just 'Look at me, I'm a director' bullshit. A dolly-zoom that doesn't convey vertigo is just a director showing off a trick.\"\nThe exact same sickness has infected…"
tags: []
orgs: []
topics: ["models & research", "agents & coding"]
content_source: "fulltext"
word_count: 1282
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50783703"
score: 1009
comments: 321
community: "Hacker News"
---

# LLM UI smells and how to avoid them

GitHub · supermatt · 2026-12-06

"The worst thing you can have in cinema is an unmotivated camera move. If you're panning across a scene, you better be following something moving through it, and that thing must have importance to the story. Otherwise, it's just 'Look at me, I'm a director' bullshit. A dolly-zoom that doesn't convey vertigo is just a director showing off a trick."
The exact same sickness has infected AI-generated software. LLMs constantly inject the digital equivalent of unmotivated camera moves: scroll parallax for the sake of parallax, ambient glowing purple orbs, glassmorphism blur filters, and gratuitous metadata eyebrows.
This guide outlines why models generate UI slop, catalogues the loudest smells, and provides practical rules for building restrained, human-grade interfaces.
In filmmaking, camera placement, lighting, and movement exist solely to serve the narrative and orient the audience. In UI/UX design, visual flourish and layout exist solely to orient the user, communicate state, and reduce cognitive friction.
- Slop: Adding an animated gradient border, a glowing backdrop blur, a pulsing green dot, and a monospace eyebrow because "it looks like modern software."
- Craft: Asking, "Does this flourish communicate a state change or guide attention to a high-priority action?" If the answer is no, it is unmotivated. Cut it.
If an element does not help a user understand what the tool does, where they are, or what action to take next, it is visual noise.
Understanding the root cause helps you diagnose and prevent it:
- Distributional Convergence (The "Statistical Mean"):
LLMs generate the most probable next token. Unconstrained, an LLM's visual choices converge on the statistical average of every generic Tailwind/Dribbble/tutorial page scraped between 2019 and 2024: purple gradients, rounded cards, Inter font, 3-column feature grids.
- The RLHF "Flamboyance" Trap:
Models are tuned using human feedback. Evaluators rating responses quickly tend to reward output that looks high-effort, flashy, and complete at a glance. Flashy marketing fluff, decorative badges, and whiz-bang styling score higher with hasty reviewers than quiet, functional restraint.
- Context Leakage (The Agent "Thinking Out Loud" on the Canvas):
When an LLM is prompted with implementation details, instructions, or goals, it frequently bleeds that internal prompt context into user-facing copy and decorative headers. A developer says "Make this run client-side in the browser", and the LLM plasters "100% Client-Side WebAssembly Processing" across the header.
- The Smell: A tiny, uppercase, tracking-spaced, monospace label stamped above every single header or card:
01 — FUNCTION, NOT FORM // ACTIVE | 37 UNITS or // SYSTEM STATUS: OPTIMAL.
- Why it happens: The model tries to make a generic container look "technical", "structured", or "futuristic." It's decorative cargo-culting.
- The Fix: Remove the eyebrow. If the header alone (Project Settings) communicates what the section is, you don't need // 02 — CONFIGURATION MODULE.
- The Smell: The UI constantly explains its own backend, architecture, or prompt parameters to the end user:
  - "Built with Hugo. Written from Neovim."
  - "All files processed locally in your browser for privacy." (on an internal utility)
  - "One campus. One app." (leaking the executive client brief)
  - "Real services, no mocks." (in code or test descriptions)
  - "Your upload is in the queue." / "Not processed yet." (the server's state, not the person's)
  - [Save 3 contacts as known people] (a database field, relation: known, turned into a label)
- Why it happens: The model cannot separate instructions given to it from what the user needs to read.
- The Fix: Audit every string through the user's eyes. Does the person using this tool care about your build tool or architectural constraints? If not, delete it.
- The Smell: Pulsing neon green or blue radar dots beside labels that have no reason to pulse:
  - An ACTIVE badge on a student ID profile that is always active while logged in.
  - A VERIFIED pill next to an internal system logo.
  - LIVE, SYNCED, or SYSTEM READY badges on static pages.
- Why it happens: The LLM's training data is packed with SaaS landing pages showcasing simulated dashboards.
- The Fix: Badges are for exceptional state changes (e.g., DISCONNECTED, ERROR, SYNCING (3 items left)). If a state is normal and perpetual, do not display a badge. Never animate a badge unless it represents an in-flight background process.
- The Smell: An unprovoked #6366f1 / #8b5cf6 indigo/violet primary button, 135° diagonal gradients, and giant blurry gradient "aurora" blobs in the background.
- Why it happens: It is the single most over-represented color scheme in modern template libraries.
- The Fix: Ground your palette. Use high-contrast neutrals with a single, deliberate, brand-specific accent color. Never use a gradient where a flat, confident solid color works better.
- The Smell: Cards featuring a curved notch or colored pill tab sticking out of the top edge ("fingernails"), or nesting cards inside cards inside cards inside a repeat(auto-fit, minmax(280px, 1fr)) grid.
- Why it happens: LLMs struggle with whitespace and visual hierarchy. Rather than using typographic scale or margins to separate content, they wrap everything in a bordered container (border border-slate-200 rounded-xl p-4 shadow-sm).
- The Fix: Separate content with spacing, divider rules, or subtle typographic hierarchy. Establish priority: make the primary workspace large and asymmetric; make secondary details compact.
- The Smell: Every header, navigation link, and bullet point has an emoji prefix:
  - 🚀 Fast Performance
  - ✨ Smart Workflows
  - 💡 Pro Tip
- Why it happens: LLMs reach for emojis as a zero-dependency shorthand for iconography.
- The Fix: Ban emojis in UI controls and headings entirely. If an action or navigation item needs an icon, use a consistent, single-weight icon set (e.g., Lucide, Phosphor, Heroicons) and ensure the icon adds clarity, not just color.
- The Smell: Every screen reads like an insecure startup landing page:
  - Verbs: Elevate, Supercharge, Unleash, Streamline, Empower, Unlock, Transform.
  - Taglines: "Experience the power of task management with our cutting-edge intuitive interface."
  - Empty syntactical formulas: "It's not just a dashboard — it's your command center."
  - Login screens with seven slogans: "YOUR LANGUAGE SPACE — Thoughtful practice. Your pace. Your progress. Sign in to pick up where you left off."
  - A hint beside a button that repeats the button: [Add a reference] "Add a reference to something whose value you know, then type its value."
  - A disabled button labelled with an instruction: [Select items to import]
- Why it happens: RLHF annotators reward enthusiastic, polished-sounding prose. When an LLM doesn't know what a screen does, it fills the void with vacuous corporate optimism.
- The Fix: Write literal, humble, human copy:
  - Bad: "Supercharge your team's velocity with next-generation issue tracking."
  - Good: "Assign bugs, track progress, and ship updates."
  - Bad: "Welcome back, Alex! ✨ Ready to unleash today's potential?"
  - Good: "Projects" or "Open Tasks".
  - Bad: [Add a reference] with a sentence explaining it.
  - Good: [Add a known value] and no sentence.
- The Smell: In an attempt to avoid generic Tailwind purple, the LLM over-corrects to a predictable "indie-hacker aesthetic":
  - Background: Warm oatmeal / cream paper (#FBF9F5)
  - Typography: High-contrast editorial serif (Fraunces, Playfair, Cormorant) paired with JetBrains Mono
  - Accents: Terracotta, clay, or sage green
  - Decorative double slashes (//) on tech headings
- Why it happens: The counter-trend to slop has itself become a statistical average.
- The Fix: Match the design language to the actual medium and problem domain. An enterprise inventory tracker shouldn't look like a 19th-century apothecary catalogue.
Before shipping any UI screen or component, run it through this audit:
If a design choice only exists to announce that the creator knew how to make it, delete it.
Build tools that get out of the way. Make every pixel motivated.
