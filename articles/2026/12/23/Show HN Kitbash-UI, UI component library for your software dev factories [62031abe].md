---
id: "62031abe490a62f9"
title: "Show HN: Kitbash-UI, UI component library for your software dev factories"
url: "https://github.com/plattegruber/kitbash-ui"
link: "https://github.com/plattegruber/kitbash-ui"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-23T02:52:30Z"
published_date: "2026-12-23"
collected_at: "2026-12-23T13:03:53Z"
authors: ["pgruber"]
language: "en"
summary: "Hi all! I made a reusable UI component library for your software development factories/multi agent workflows/whatever we're calling them now so that you can focus on the interesting bits. It's got the basic stuff, plus:\n- isometric factory components: conveyor belts, crates, structures, etc.\n- a customizable critter generator if you keep long-lived agents around\n- agentic chat components,…"
tags: []
orgs: []
topics: ["agents & coding", "products & launches", "robotics & autonomy"]
content_source: "fulltext"
word_count: 2223
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51017713"
score: 25
comments: 3
community: "Hacker News"
---

# Show HN: Kitbash-UI, UI component library for your software dev factories

GitHub · pgruber · 2026-12-23

2D and isometric 3D UI primitives for software development factories. Built for agent fleets, pipelines, work queues, and the control rooms around them. Source you own, not a package you pin.
Live example ·
Build your first factory ·
Its own CI, live ·
Component docs (React) ·
(Svelte) · llms.txt ·
AGENTS.md · Changelog
For coding agents: Start with AGENTS.md for architecture and styling rules,
llms.txt for every core function and prop type, and registry.json for
installable component slugs. CI fails if llms.txt or registry.json drifts from source.
Line-drawn parts on a shared grid: stations (machine, press, scanner, robot arm, dock, gate), conveyors that turn corners,
crates, stacks, racks, floor zones, walking agents, carts and drones on routes, gantry cranes, buildings (hall, tank,
tower), beacons, labels and pipes. The scene sorts them in three dimensions, so a cart drives under a crane beam and
a drone flies over a roof, and all motion is plain CSS that runs only while something is working. FactoryFloor
draws a whole production line from data: give it stations and tracked work items, change an item's at, and its
crate rides the belt into the next machine.
A full session UI for coding agents over the Agent Client Protocol: streaming text, thinking, tool calls with their
diffs, plans, permission prompts, JSON Schema forms and URL elicitations, each answered exactly once. Or feed it
whole messages from your backend with upsertMessages, no protocol needed.
A controlled kanban Board (WIP limits; drag with a mouse, a long press or the keyboard), a schedule Timeline with
dependencies, and a TaskGraph. All three read the same status, so a blocked order looks blocked everywhere.
TrendChart, Sparkline, YieldGauge, RunTape, FlowRibbon, CycleStrip and LoadMatrix, drawn as plain SVG
by the core with no chart library. One axis each, direct labels, hover readouts, and a table for screen readers.
Every chart handles empty, single-point and non-finite data.
Each worker drawn as a small character seeded from its name: bots, pods, beasts, people and carts, from 24 to 96 px,
with no model involved. status sets its lamp and whether it moves. pose is any word for what it is doing
(think, a chat tool kind, your own), drawn as posture, props and a corner mark that reads even when still. Swap
parts, add poses or write your own generator with extendCritterKit. Colour has theme tokens of its own
(--color-critter-*): each name is dealt a soft identity tint, and paint repaints any role per critter.
Buttons, status lamps, pipelines, agent cards, work-order lists, attention queues, log streams, meters and stamps, plus native-backed forms, dialogs, sheets, menus, data tables, toasts and streaming Markdown.
Install single components or a whole framework shell with the shadcn CLI. Files are copied into your codebase and import each other with relative paths, so you can move or edit anything.
1. Register @kitbash in components.json:
{
  "registries": {
    "@kitbash": "https://raw.githubusercontent.com/plattegruber/kitbash-ui/main/r/{name}.json"
  }
}
main is the latest. To stay on a release, put its tag in place of main
(https://raw.githubusercontent.com/plattegruber/kitbash-ui/v1.0.0/r/{name}.json): every item, and what it pulls
in, then comes from that release. The changelog says what changes between releases.
No components.json yet? Write this one rather than running shadcn init, which would add shadcn's own theme to
your CSS. aliases are required by the CLI but Kitbash does not use them; tailwind.css is your stylesheet. Kitbash
files are copied as they are whatever rsc says (true in Next); outside a server-components app their
"use client" line does nothing.
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": false,
  "tsx": true,
  "tailwind": { "config": "", "css": "src/index.css", "baseColor": "neutral", "cssVariables": true },
  "aliases": { "components": "@/components", "utils": "@/lib/utils", "ui": "@/components/ui", "lib": "@/lib" },
  "registries": { "@kitbash": "https://raw.githubusercontent.com/plattegruber/kitbash-ui/main/r/{name}.json" }
}
2. Add components (or everything):
npx shadcn@latest add @kitbash/react-board      # one component, plus the core files and theme it needs
npx shadcn@latest add @kitbash/svelte-timeline  # the same for Svelte 5
npx shadcn@latest add @kitbash/react            # everything for React (or @kitbash/svelte)
Items are named react-<component>, svelte-<component> and core-<part> (see registry.json).
They land in kitbash/ inside your source folder: kitbash/core, kitbash/react, kitbash/svelte,
kitbash/styles.
3. Import the stylesheet once (here from a CSS file beside the kitbash/ folder):
@import "./kitbash/styles/fonts.css";
@import "./kitbash/styles/kitbash.css";
kitbash.css includes @source "..", so Tailwind v4 scans the folder wherever you put it. Set data-theme="dark"
on <html> for the dark theme, or let createTheme() follow the system and remember the reader's choice.
kitbash.css imports Tailwind itself, so these two lines replace your @import "tailwindcss". In a fresh app:
- Next.js (app router): make them the whole of app/globals.css: the starter's theme there sets its own fonts
over Kitbash's. Every React file is a client component ("use client"), so a server page can render one straight
away with data (<FactoryFloor stations={…} items={…} />, a chart, a critter). Callbacks, state and scene parts,
which carry functions, go in a client component of your own.
- SvelteKit: put them in place of src/routes/layout.css's @import 'tailwindcss'. The files land in src/kitbash, outside $lib: import them by a relative path (../kitbash/svelte/IsoScene.svelte).
npm run install:smoke does all of this in a fresh Vite, Next.js and SvelteKit app, and checks that each builds,
renders on the server and hydrates cleanly.
Following upstream instead of copying? See Using Kitbash from a local checkout or git submodule for the Vite, Electron and Tauri alias and dedupe config. Either way, read the changelog before you pull a newer copy: its upgrade notes list what can change an app that already uses Kitbash.
The examples import the index.ts barrels you get from installing everything, with @ pointing at your source
folder. With single items, import from the file instead (@/kitbash/react/factory-floor).
import { FactoryFloor, Panel, StatusLamp } from "@/kitbash/react";
export function LineOverview() {
  return (
    <Panel title="Line 1" actions={<StatusLamp status="running" />}>
      <FactoryFloor
        stations={[
          { id: "intake", label: "Intake", status: "done", variant: "dock", queue: 7 },
          { id: "build", label: "Build", status: "running", variant: "press", load: 0.83, agents: 2 },
          { id: "test", label: "Test", status: "failed", load: 0.71, queue: 3 },
          { id: "ship", label: "Ship", status: "idle", variant: "dock" },
        ]}
        rework={{ from: "test", to: "build", active: true }}
        items={[
          { id: "WO-1093", at: "build", status: "running" },
          { id: "WO-1094", at: "test", status: "queued" },
        ]}
        highlight="WO-1093"
        rovers={1}
      />
    </Panel>
  );
}<script lang="ts">
  import { isoFloor, isoStation, isoConveyor } from "@/kitbash/core";
  import { IsoScene, Panel, StatusLamp } from "@/kitbash/svelte";
</script>
<Panel title="Cell B">
  {#snippet actions()}<StatusLamp status="running" />{/snippet}
  <IsoScene
    extent={[8, 4, 2.4]}
    label="Build cell"
    parts={[
      isoFloor({ size: [8, 4] }),
      isoStation({ at: [1, 1, 0], variant: "press", status: "running" }),
      isoConveyor({ at: [3, 1.65, 0], length: 2.6 }),
      isoStation({ at: [5.6, 1, 0], status: "queued", load: 0.4 }),
    ]}
  />
</Panel>import { factoryFloor, isoScene, toHtml } from "@/kitbash/core";
const svg = toHtml(isoScene(factoryFloor({ stations }), "floor-1"));
All geometry, SVG drawing, state logic, class recipes and prop types live in src/core as framework-free
TypeScript. The React and Svelte shells are thin renderers over the same component names and props.
Porting to another framework takes three pieces: a VNode renderer (about 30 lines), a Chart host that measures
width and tracks the pointer, and markup for the handful of components that take children or events (button, panel,
form controls, tabs, tooltip, dialog). Everything else is render(coreFunction(props)).
- Motion means compute. Only things that are working move.
- Texture carries meaning. Hatch = in progress, cross-hatch = scrap, dots = waiting.
- One loud colour. Signal orange is for what is moving right now.
- Drawn, not floated. Hairlines and hard offsets; no blur, no glass.
- One vocabulary. Six statuses, the same status prop everywhere, in 2D and isometric.
Map your domain's states onto these six at your app's edge, and keep your own words in label:
Queues and attention: if readers must tell "waiting on you" from "waiting on another job" at a glance, put
the ones waiting on them in a queue of AttentionCards (attentionPrimary(queue) picks which one holds the
view's primary button) rather than inventing a seventh status. A view holds one primary button.
You own the source, so edit tokens in kitbash.css or a component's files directly. A new palette is a set of --bl-*
values; Theming lists them and the contrast each must reach, and checkTheme() checks yours. For
local overrides, every component merges className / class last and exposes data-part hooks:
<AgentCard className="[&_[data-part=name]]:text-base" … />
Contracts, edge cases and integration patterns live outside this file:
- Build your first factory: a fifteen-minute walk from nothing to a working factory:
a FactoryFloor from your data, a yard of buildings around it in an IsoScene, a part of your own (render, apart, travel) and how to test it, and the rules for motion and access.
- Chat over ACP and polling: wiring @agentclientprotocol/sdk (createAcpChat, connectAcpChat), how each permission and elicitation ends, SchemaForm conventions, a chat fed by polling
(upsertMessages), and what the chat does not cover.
- Components and patterns: the controlled Board and DataTable helpers, tracked
crates (placeItems), more isometric parts (isoRover, isoCrane, isoArm, isoRack, isoZone, buildings) and
how to kitbash a floor that holds together, forms and
layout, decisions and slash commands, toasts versus callouts, and the security rules of streaming Markdown.
- Critters: where they stand: why critters are built the way they are, known weaknesses, open questions and the next phases.
- Using Kitbash from a local checkout or git submodule: Vite, Electron and Tauri aliases,
React or Svelte dedupe, tsconfig.json paths, and the theme helper.
- Running in Tauri: an ACP connection in the webview or owned by Rust, capabilities, the
content security policy (img-src), and coming back after a reload. Not yet run in a Tauri project.
- Theming: the token contract: every --bl-* token a theme defines and what it is for, the
contrast each must reach, and checkTheme() to check your own theme on a page or in a test.
- What is checked, and what is not: unit and DOM tests, the design-rule checker, axe-core in both themes, Chromium end-to-end runs against a scripted ACP agent, and what has never been run (a real agent process, Safari, Firefox, Windows, a screen reader).
npm install
npm run dev                # React docs at /, Svelte docs at /svelte.html, the example app at /example.html,
                           # GitHub Actions as a factory at /live.html
npm run build              # tsc + svelte-check + production build
npm run check              # types, design-rule checker, unit, DOM and mounted-shell tests, formatting
npm run a11y               # axe-core (WCAG 2.1 A and AA) on every page, light and dark
npm run e2e                # the chat on both docs pages, driven in Chromium against a scripted ACP agent
npm run browsers           # the built site in Firefox and WebKit: errors, drawings, motion, keys, the chat
                           # (once: npx playwright install firefox webkit)
npm run visual             # screenshots of the iso kit, charts and critters against tests/visual/baselines
npm run visual:update      # rewrites the baselines that changed: look at each before committing it
npm run registry           # regenerates registry.json, r/*.json and llms.txt
npm run registry:consumer  # installs a few registry items into an empty folder and compiles them there
npm run install:smoke     # installs a set of items into fresh Vite, Next.js and SvelteKit apps, builds and loads them
The example app (/example.html in npm run dev; the front page on
GitHub Pages) is a simulated software factory built from Kitbash
components, the way an app would use them (src/example/, React). Its five tabs share one simulation:
- Control Room: the fleet in seven views (the isometric floor, agent cards, a board, a timeline, a task graph, load and a table). Select a station, an order or an agent in any view and the inspector follows it.
- Chat: the foreman, a scripted agent with slash commands, sub-agents, plans and questions. What you decide there changes the factory.
- Review: the pull requests waiting on you, with the diff, the checks and the builder's notes; approve one or send it back with a note.
- Projects: each repository's live orders, its roadmap as a timeline and a graph, and its health.
- Settings: the model tier, merge policies, the daily budget, notifications drawn from a JSON Schema, and a reset.
Live (/live.html; on Pages) is the same kit on real
data: a public repository's GitHub Actions as a factory (src/live/, React). Each workflow is a line whose stations
are its jobs (or the steps of its one job), each run a crate at the stage it has reached, with the figures, the runs
as a table and a log of what changed. It reads GitHub's public API from the browser without signing in, at most once
a minute and with conditional requests, shows the hourly budget it has left, and backs off when refused. Add
?repo=owner/name for another repository; with ?fixture=1, or when GitHub cannot be asked, it shows a recording
(src/live/fixture.json, made by node scripts/record-live.mjs) and says so. GitHub's statuses map onto Kitbash's
six: queued, requested and pending are queued; in progress is running; waiting and action required are
blocked; success is done; failure, timed out and startup failure are failed; cancelled, skipped, neutral and
stale are idle.
The React and Svelte docs (/, which is docs.html on Pages, and /svelte.html) show every component in each
shell on a simulated live line.
CI (.github/workflows/ci.yml) runs all of the checks above and fails if the generated registry or llms.txt is
stale.
MIT
