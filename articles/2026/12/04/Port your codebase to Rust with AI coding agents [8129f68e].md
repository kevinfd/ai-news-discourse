---
id: "8129f68e260304e7"
title: "Port your codebase to Rust with AI coding agents"
url: "https://github.com/erkamyaman/rust-anything"
link: "https://github.com/erkamyaman/rust-anything"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-04T22:30:07Z"
published_date: "2026-12-04"
collected_at: "2026-12-05T13:03:50Z"
authors: ["bakigul"]
language: "en"
summary: "Port your app to Rust with your coding agent, and prove the port still behaves the same. Free and open source, runs on your machine, no account.\n13.8K GitHub stars · 1.1K forks · 86 contributors (read 2026-12-04) · #1 Rust repository of the day and the week on Trendshift · live on Product Hunt today\nRust Anything has no translator inside. Your coding agent writes the Rust. Rust Anything records…"
tags: []
orgs: ["Anthropic", "Google", "Cursor"]
topics: ["products & launches", "agents & coding", "models & research"]
content_source: "fulltext"
word_count: 1657
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50767806"
score: 12
comments: 2
community: "Hacker News"
---

# Port your codebase to Rust with AI coding agents

GitHub · bakigul · 2026-12-04

Port your app to Rust with your coding agent, and prove the port still behaves the same. Free and open source, runs on your machine, no account.
13.8K GitHub stars · 1.1K forks · 86 contributors (read 2026-12-04) · #1 Rust repository of the day and the week on Trendshift · live on Product Hunt today
Rust Anything has no translator inside. Your coding agent writes the Rust. Rust Anything records what the original code does, replays every recorded case against the port, and only calls the port done when every case matches. Docs
Contents: Why · Install · Try it · Results · How it works · Languages · Commands · Security and privacy · Consulting · Sponsors · License · Community
Coding agents made rewriting cheap. The hard part is the question after: is the Rust version the same? Same output, same errors, same edge cases.
- Done means same behavior, not "it compiles". gate passes only when every recorded case matches, and cargo fmt, clippy, cargo test, an unsafe check and a stub check pass.
- One function at a time. Callers keep the same API, the rest of the app stays where it is, and disable switches back.
- Whole apps too. A Rust front door sits in front of a CLI or server and sends each request to Rust or to the original, so the app works at every step.
- Runs on your machine. No telemetry and no account. The plan (analyze) needs no model and costs no tokens.
- Checked on real code. Prettier: 17,224 of 17,224 recorded runs byte-identical. ESLint: 10,585 of 10,585. ffmpeg's libavutil: 226,447 of 226,447 recorded calls. See Results.
Paste this into your coding agent:
Install Rust Anything with npm i -g rust-anything, then run rust-anything setup. Run rust-anything go -- <slow command of this app> and finish the port until rust-anything gate passes.
Or install it yourself:
cargo install rust-anything   # or: npm install -g rust-anything
rust-anything setup           # adds it to Claude Code, Codex, Cursor, Gemini CLI and OpenCode
rust-anything doctor          # checks the runtimes your original needs, with the fix for each
Or with a package manager (the .deb is attached to each release; more in install):
brew install erkamyaman/tap/rust-anything                              # macOS, Linux
scoop bucket add erkamyaman https://github.com/erkamyaman/scoop-bucket  # Windows
scoop install erkamyaman/rust-anything
sudo apt install ./rust-anything_*_amd64.deb                           # Debian, Ubuntu
nix run github:erkamyaman/rust-anything                                # Nix
Agents: read rustanything.ai/llms.txt for the install steps, every command and the porting workflow.
Paste this into your agent after the install, with the command that is slow in your app:
Run rust-anything go -- <slow command of this app> and finish the port until rust-anything gate passes.
go profiles the workload, picks the hottest function that can be ported, bridges it, records it, hands the port to your agent and gates it. Want the plan first? rust-anything analyze . gives a ranked list of what to port and what is risky, with no model and no tokens.
Real code someone else wrote, run through Rust Anything. Every row links to the full run, with dates, commands and the cases that failed on the way (all runs).
Rust is not automatically faster. A small function called across a bridge one call at a time is often slower than the JIT, and bench shows it. Port what is hot, or batch it.
What counts as done. Behavior, not your tests. record runs the original on generated and given inputs and saves what each call returns, throws and prints. A port is done when gate passes: every recorded case matches (an error must have the original's type; its message text is not compared), and fmt, clippy, cargo test, the unsafe check, the stub check and the check for recorded answers pasted into the port all pass. Your own tests run too.
Your tests become cases. record --from-tests -- npx jest (or pytest) runs the original's own suite and records the calls it makes to the unit. --pin-clock fixes the clock and random numbers on both sides (TS/JS with the napi bridge, and Python), so date-dependent code can match. Calls whose arguments include a function, a symbol, a cycle, a RegExp or an Error are left out of what --from-tests records.
Whole apps: CLIs and servers. app record records a CLI (exit code, stdout, stderr, files written) or, with --http, a server's answers to every request. app front-door scaffolds rust/app, a Rust binary that owns the entry point and hands everything not ported yet to the original. app wire moves units over one at a time, app replay must stay at 100% while the fallback rate drops to zero, and app lift leaves a pure Rust app.
Side effects count. A port that forgets to send the webhook or the email must fail. app record --effects http,smtp (or --effect-env WEBHOOK_URL=http-url) points the app at local stand-ins that record every outgoing call and mail, and --db-dump "sqlite3 app.db .dump" records the database after each request; replay checks the port does the same.
What app lift waits for. rust-anything obligations <repo> lists what the original offers (exports, commands, flags, routes, environment variables, the places it fails on purpose), and --evidence links each item to the recorded cases that exercise it. obligations --check says what still blocks app lift: an item no case exercises, a family nobody attested, an expected file with a ... line, a fallback the front door took that no case explains. Only exports can be listed in full; the rest is what the detectors recognise, and a person attests it (obligations attest) or waives an item with a reason (obligations waive); each decision writes an ADR. The MCP server offers obligations, obligations_check and obligations_fallbacks; the first two only read, the third writes only when given write or inputs, and none of them waives, attests or binds a case to an obligation: deciding is left to you. A port made with an earlier release stops at its next app lift until obligations <repo> --check lists nothing.
The original keeps changing? app drift replays the original against its recording and lists what now answers differently, and the GitHub Action runs gate on every push.
You make the calls. When you correct the port's behavior, rules --add "<rule>" keeps it, and every later agent prompt includes it. Everything rust-anything generates lives in <repo>/rust/; enable edits the original's files with one removable block, and setup writes your agents' config.
Report or migrate, you pick. analyze and profile only report: a ranked plan of what to port, and what is hot under a real workload. They are plain commands, so the report costs no tokens. go migrates one unit: it bridges the hottest function, records it, hands the port to your agent, then builds, diffs and gates it, and switches it on only when everything matches. It needs profile, so it runs for TS/JS, Python, Go, Ruby and Java; it switches on in place for TS/JS and Python (disable switches it back off), and for the others it stops after gate and bench. PowerShell units go through bridge, record, diff, gate and enable by hand: profile does not run PowerShell.
How long a run takes. One go run ports one unit, with at most --rounds agent turns (3 by default): one for the port, then one per failing diff or gate. A whole app is one run per unit, so you can stop after any of them.
Cheap model for the plan, strong model for the port. The plan needs no model. For the port, pass any agent command: rust-anything go --agent "claude --model <model>" -- <workload>.
Agents. rust-anything setup adds it to Claude Code, Codex, Cursor, Gemini CLI and OpenCode. Any other MCP client can run rust-anything mcp, and the skill also installs on its own with npx skills add erkamyaman/rust-anything (see install).
Verified means ported end to end on real code someone else wrote; Tested means covered by this repository's tests on fixtures. Every run, with dates and how it was checked: docs/STATUS.md.
Recording runs the original's real code. Work on a copy, and point a server at a test database.
record --sandbox and app record --sandbox run it with no network, the repository read-only
and a CPU limit (sandbox-exec on macOS, bubblewrap on Linux; doctor checks for it). There is no
memory limit on macOS, and the Linux path has not been run yet (see STATUS).
rust-anything runs on your machine. The CLI, the MCP server and the skill send none of your code, recordings or results anywhere, collect no telemetry, and need no account. What reaches the network is what you or your agent run: Cargo, the package managers your original needs, and the RustSec database when gate runs cargo deny or cargo audit. Details: Privacy.
Moving a codebase to Rust? I offer consulting for Rust migrations: hello@rustanything.ai
  Made in Türkiye 🇹🇷 by erKam Yaman
X: @RustAnything · @erkamyaman_ng
Rust Anything is free and open source. If it helps your work, sponsoring keeps it going.
Your safety comes first: sponsors get a logo and a link here, and a shout-out on social media. No paid recommendations and no setup guides for third-party AI API resellers, so nothing here steers your code, keys or data somewhere you didn't choose.
There is no Rust Anything coin or token. Anyone offering or selling one is not affiliated with this project or with me, so don't trust anything shady or dodgy that uses these names.
Sponsoring as a company, or anything else? hello@rustanything.ai
Licensed under MIT. © Erkam Yaman. Ports and generated code in your repository are yours.
Unless you explicitly state otherwise, any contribution you intentionally submit for inclusion in rust-anything is licensed under MIT, without any additional terms or conditions.
Questions and ideas on Discord. Bugs and requests in issues; new to the repo? Start with a good first issue.
Every contributor gets a badge and share cards in their own language: find yours.
