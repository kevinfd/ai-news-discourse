---
id: "38da9373411f3248"
title: "Show HN: Jade – A local-first Markdown workspace for humans and AI agents"
url: "https://github.com/ianchitdas/Jade"
link: "https://github.com/ianchitdas/Jade"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-23T12:25:59Z"
published_date: "2026-12-23"
collected_at: "2026-12-24T13:03:37Z"
authors: ["anchit555"]
language: "en"
summary: "A second brain for you and your AI agents.\nOffline, local-first Markdown desktop workspace. No account, remote service, AI runtime, or agent access.\nJade is a fast, local-first Markdown knowledge base built on Tauri 2, Rust, React, and CodeMirror 6. Plain UTF-8 Markdown files on disk—not a proprietary database or search index—are always the source of truth.\nYou can open any existing folder of…"
tags: []
orgs: ["Microsoft"]
topics: ["products & launches", "agents & coding", "search & media"]
content_source: "fulltext"
word_count: 1287
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51022099"
score: 18
comments: 7
community: "Hacker News"
---

# Show HN: Jade – A local-first Markdown workspace for humans and AI agents

GitHub · anchit555 · 2026-12-23

A second brain for you and your AI agents.
Offline, local-first Markdown desktop workspace. No account, remote service, AI runtime, or agent access.
Jade is a fast, local-first Markdown knowledge base built on Tauri 2, Rust, React, and CodeMirror 6. Plain UTF-8 Markdown files on disk—not a proprietary database or search index—are always the source of truth.
You can open any existing folder of Markdown files (including an Obsidian vault), create a new vault, or launch directly into the bundled sample-vault to explore notes, links, tags, search, and the knowledge graph.
Note
Release Scope (Phase 2): Phases 1 and 2 deliver the desktop shell, live/source/reading Markdown workflows, local asset handling, PDF export, full-text search, and interactive graph visualization. Local AI, semantic retrieval, writing assistance (Phase 3), and MCP/agent controls (Phase 4) are intentionally outside this release. See ROADMAP.md for verified benchmarks and current limitations.
- Authoritative Markdown Vaults: Open any folder of UTF-8 .md files (including Obsidian vaults) or create a new vault. Jade stores internal metadata in .jade/ and keeps your notes untouched.
- Persistent Workspace State: Restores your last opened vault from platform app config and persists per-vault tab order, active note, recents, favorites/stars, expanded folders, sidebar widths, theme (dark #171717 / light), split view, and font size in .jade/workspace.sqlite.
- File & Folder Operations: Create notes or folders, import external .md files, rename with F2, drag-and-drop entries to reorganize folders, and open today's daily journal note (Journal/YYYY-MM-DD.md in local time).
- Recoverable Trash: Deleting a note or folder moves the entire entry (including non-Markdown files) into .jade/trash alongside its .original path metadata so you can Undo immediately or restore manually.
- Live, Source & Reading Views: Switch per workspace between Live (CodeMirror 6 line and inline Markdown decorations), Source (raw Markdown), and Reading (rendered react-markdown with GFM tables, interactive task checkboxes, KaTeX equations, code highlighting, local images, and one-level [[note]] embeds).
- Split Workspace & Zen Mode: Edit two notes side-by-side in split view, adjust editor width/font size, or press F11 (Escape to exit) for distraction-free Zen mode.
- Slash Commands & Link Autocomplete:
  - Type [[ to autocomplete note links (using relative paths automatically when names are ambiguous).
  - Type / for quick block insertions: /Heading, /Subheading, /Task, /Quote, /Code, /Table, /Link, and /Date.
- Find & Replace: Built-in CodeMirror search and replacement inside the active note.
- Image Insertion & Deduplication: Insert PNG, JPEG, GIF, WebP, or AVIF images via the toolbar image button, Insert image in the document menu, clipboard paste, or drag-and-drop (Live/Source inserts at the cursor; Reading appends to the note).
- Content-Addressed Vault Assets: On first insertion, Jade creates assets/ in the vault root, validates image magic bytes, and writes assets/<blake3-prefix>.<ext> without duplicating identical files. Notes reference images with standard relative Markdown (e.g., ![diagram](../assets/....png)).
- PDF Export: Choose … → Export as PDF or trigger Export as PDF from the command palette (Ctrl+K / ⌘+K). Exports the current buffer (including unsaved edits) with bundled fonts and local images, omitting workspace chrome:
  - Windows: Uses native WebView2 PrintToPdf with a native save dialog and atomic temp-file replacement.
  - macOS & Linux: Opens the system print panel where you can choose the OS PDF destination.
- Full-Text Search & Quick Switcher: Tantivy indexes note contents in memory at launch and updates incrementally on vault changes, returning ranked snippets combined with fuzzy filename matching and actions in the command palette.
- Connections & Document Outline: Inspect incoming Backlinks with surrounding context, Outgoing links, Tags (from YAML frontmatter tags: and inline #tags), Outline headings, and Shared-tag note suggestions in the right panel.
- Interactive Knowledge Graph: Open the local or global graph (Ctrl+G / ⌘+G) powered by Sigma.js and a ForceAtlas2 Web Worker. Filter by tags, note path, hop distance from the active note, or orphan status, and pan, zoom, or drag nodes.
- Revision-Checked Autosave & Draft Recovery: Edits debounce to disk after 500 ms using a sibling temporary file and BLAKE3 revision comparison (no-clobber on creation). Dirty drafts are also journaled per vault/path in WebView localStorage so restarts or external edits prompt an explicit conflict review rather than silently overwriting data. Closing the app waits for pending saves.
- Strict Vault Containment: Backend commands verify the active vault root and reject path traversal, hidden files/directories (. prefix), Windows alternate data streams / invalid filename characters, and symlinks/junctions.
- Offline Rendering Safety: Raw HTML in Markdown is not enabled, and remote images are never fetched during preview or PDF export.
All letter shortcuts are customizable in Settings → Keyboard shortcuts (Ctrl on Windows/Linux, ⌘ on macOS):
- Rust: Stable toolchain
- Node.js: 22.18+
- pnpm: 10.x
- Tauri 2 OS Dependencies: Follow the Tauri 2 prerequisites guide. On Windows, install MSVC C++ Build Tools, a Windows SDK, and Microsoft Edge WebView2.
pnpm install --frozen-lockfile
pnpm tauri dev
Use one of these options to launch with the bundled sample-vault (edits real files in sample-vault without overwriting your last-opened vault preference):
# Option 1: Single command via Tauri CLI
pnpm tauri dev -- -- --sample# Option 2: Two terminals from the repository root
# Terminal 1
pnpm dev
# Terminal 2
cargo run --manifest-path src-tauri/Cargo.toml -- --sample
Important
Running pnpm dev alone only serves the Vite frontend (http://localhost:1420). Jade requires the Tauri Rust backend to open and index vaults.
pnpm tauri build --no-bundle
On Windows, this outputs src-tauri/target/release/jade.exe (requires WebView2 at runtime, no Vite dev server needed; release binaries are currently unsigned).
jade/
├── icon.png                 # Application icon
├── layout.png               # UI design reference
├── index.html               # Frontend entry HTML
├── package.json             # Frontend dependencies & scripts
├── vite.config.ts           # Vite + React + Tailwind v4 config
├── biome.json               # Biome linter configuration
├── ARCHITECTURE.md          # Vault boundary, persistence, search & rendering architecture
├── DESIGN.md                # Visual tokens, typography & layout principles
├── ROADMAP.md               # Phase 2 delivery checklist, benchmarks & known gaps
├── src/
│   ├── main.tsx             # App shell, title bar, sidebars, tabs, modals & shortcuts
│   ├── store.ts             # Zustand store, autosave queue, draft backup & IPC helpers
│   ├── Editor.tsx           # CodeMirror 6 Live/Source editor & react-markdown Reading view
│   ├── Knowledge.tsx        # Command palette, global search, backlinks, tags & outline
│   ├── Graph.tsx            # Sigma.js graph canvas & filtering controls
│   ├── layout.worker.ts     # Off-thread ForceAtlas2 graph layout Web Worker
│   ├── images.ts            # Image picker, clipboard/drop ingestion & vault image loading
│   ├── exportPdf.tsx        # Cross-platform PDF export / print orchestration
│   ├── paths.ts             # Vault-relative path utilities
│   ├── style.css            # Theme tokens, editor & layout styles
│   └── print.css            # Print / PDF stylesheet
├── src-tauri/
│   ├── Cargo.toml           # Rust dependencies (Tauri 2, Tantivy, rusqlite, BLAKE3, etc.)
│   ├── tauri.conf.json      # Tauri window, CSP, capabilities & bundle config
│   ├── icons/               # Platform app icons (.ico, .icns, PNGs)
│   └── src/
│       ├── main.rs          # Tauri command dispatcher, vault lifecycle & notify watcher
│       ├── vault.rs         # Path validation, symlink checks, atomic writes & image storage
│       ├── catalog.rs       # Directory scanner, link/tag parser & Tantivy search index
│       └── pdf.rs           # Windows WebView2 PrintToPdf implementation
├── sample-vault/            # Bundled demo vault (Archive, Journal, Projects, Research, etc.)
└── tests/
    └── paths.test.mjs       # Path normalization & validation unit tests
Run the full validation suite from the repository root:
pnpm test
pnpm lint
pnpm build
cargo test --manifest-path src-tauri/Cargo.toml
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
Run the optional Rust Tantivy search benchmark:
cargo test --manifest-path src-tauri/Cargo.toml benchmark -- --ignored --nocapture
- ARCHITECTURE.md — Vault security boundary, SQLite & draft persistence, Tantivy indexing, and rendering pipeline.
- DESIGN.md — Visual tokens, typography, and layout principles.
- ROADMAP.md — Implemented Phase 2 scope, verification metrics, and known limitations.
- LICENSE — Released under the MIT License.
