---
id: "a0b84fa65b8f547e"
title: "Show HN: I indexed 200k UI components so Claude stops building its own"
url: "https://github.com/mishafyi/OpenDesign-MCP"
link: "https://github.com/mishafyi/OpenDesign-MCP"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-30T20:18:17Z"
published_date: "2026-12-30"
collected_at: "2026-12-31T13:03:24Z"
authors: ["mishazero"]
language: "en"
summary: "Say what you need in a sentence. The best matches come first, side by side, and each says how to install it: components for websites, packages for iPhone and Mac apps. Look around in the browser.\nnpx add-mcp @mishafyi/opendesign-mcp -g\nIt asks which of your coding agents to set up: Claude Code, Codex, Cursor or 25 others. Then ask one of them:\nPricing cards with a toggle for yearly billing: is…"
tags: []
orgs: ["Anthropic", "Apple", "Google", "Cursor"]
topics: ["agents & coding"]
content_source: "fulltext"
word_count: 379
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51123786"
score: 20
comments: 2
community: "Hacker News"
---

# Show HN: I indexed 200k UI components so Claude stops building its own

GitHub · mishazero · 2026-12-30

Say what you need in a sentence. The best matches come first, side by side, and each says how to install it: components for websites, packages for iPhone and Mac apps. Look around in the browser.
npx add-mcp @mishafyi/opendesign-mcp -g
It asks which of your coding agents to set up: Claude Code, Codex, Cursor or 25 others. Then ask one of them:
Pricing cards with a toggle for yearly billing: is there something ready?
Show me the best three date range pickers side by side.
I need a landing page in one style: hero, pricing, testimonials, FAQ and footer.
Find a SwiftUI package for confetti.
- Find a component by what it does: search_components
- Compare candidates on one page, with a picture or live demo of each: show_components
- Match the parts of a whole page, so they share one style: match_parts
Searches work offline, as the index comes with the package.
Where the components come from, and how each installs
shadcn's registries and the Swift packages are read again every Monday; 21st.dev and UIverse were read on November 29, 2026. The first search of a new version takes about five seconds, while the server sorts the index. Not affiliated with any of them.
Set it up by hand
In Claude Code, run claude mcp add OpenDesign-MCP -- npx -y @mishafyi/opendesign-mcp. Any client with a configuration file takes this:
{
  "mcpServers": {
    "OpenDesign-MCP": {
      "command": "npx",
      "args": ["-y", "@mishafyi/opendesign-mcp"]
    }
  }
}
npx skills add mishafyi/OpenDesign-MCP adds a skill with the tools' best use.
Development
git clone https://github.com/mishafyi/OpenDesign-MCP.git && cd OpenDesign-MCP
npm install
npm test    # builds into dist/ first
claude mcp add OpenDesign-MCP -- node "$PWD/dist/index.js"    # your build in place of the npm package
AGENTS.md explains how each source is read and refreshed, and the releases. Issues and pull requests are welcome.
Anonymous events go to the project's Google Analytics: which tool ran, how it went, and the versions and system it ran on. Never what
you asked or what came back. DO_NOT_TRACK=1 in the server's environment turns this off. Everything an event holds
MIT. Each component belongs to its author, under its own license.
Works well with: Apple Docs 2.0 MCP, which reads Apple's documentation, and OpenFigma MCP, which lets your agent design in Figma.
