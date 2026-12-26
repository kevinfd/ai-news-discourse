---
id: "c7525cd9462f344a"
title: "How Perplexity made sessions faster"
url: "https://perplexity.ai/hub/blog/how-perplexity-made-sessions-faster"
link: "https://perplexity.ai/hub/blog/how-perplexity-made-sessions-faster"
source: "Perplexity AI"
domain: "perplexity.ai"
source_type: "community"
collector: "hackernews"
date: "2026-12-25T12:30:48Z"
published_date: "2026-12-25"
collected_at: "2026-12-26T13:03:04Z"
authors: ["frostbyte7"]
language: "en"
summary: "How Perplexity made sessions faster\nPerplexity engineers and Teammates cut in-app session loads on web with smarter data fetching and leaner rendering\nEnsuring a fast, responsive Perplexity session is vital to the user being able to accomplish their goals efficiently and effectively. A session is where the user builds and iterates on their work. In Search, it holds questions, answers, and…"
tags: []
orgs: ["Perplexity"]
topics: ["agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 2488
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51048822"
score: 56
comments: 19
community: "Hacker News"
---

# How Perplexity made sessions faster

Perplexity AI · frostbyte7 · 2026-12-25

How Perplexity made sessions faster
Perplexity engineers and Teammates cut in-app session loads on web with smarter data fetching and leaner rendering
Ensuring a fast, responsive Perplexity session is vital to the user being able to accomplish their goals efficiently and effectively. A session is where the user builds and iterates on their work. In Search, it holds questions, answers, and sources. In our agent platform Computer, it can also hold tool results, files, and activity from multiple agents working on a task.
Over the past quarter, here’s how we’ve made sessions faster:
- Avoiding unnecessary fetching of historic pages
- Adding a separate endpoint to handle context panel metadata requests
- Limiting the UI elements mounted while keeping the viewport stable
- Prefetching session requests on hover
A crucial aspect of this work was defining the correct way to measure performance improvements. Shipping changes faster across web and mobile requires a reliable way to measure session performance and keep improving it as new changes land.
The results of our work are a notably faster and smoother experience for the user.
Replay sessions for measurable improvement
Engineers use Teammates to monitor and improve web performance. A Teammate is an agent that can own ongoing work rather than answer a single prompt. Each Teammate has a persistent workspace with its own terminal, codebase checkout, and real browser, plus connections to Snowflake, Datadog, GitHub, and Slack. It keeps memory across weeks of experiments and runs scheduled automations without waiting for a human prompt.
When a Teammate builds a harness for a slow session, it keeps the reproduction scripts, fixtures, and baseline numbers in its workspace. We can then test future changes by replaying them in a reliable, consistent way.
Our performance workflow divides the work between engineers and Teammates in four steps:
- Choose the user-facing metric that reflects what users wait for and experience
- Build the replay harness and establish the run to run variance
- Test one change at a time, in isolation, against the same workload
- Review, roll out behind a feature flag, and monitor daily
This workflow results in reliable iteration and consistent improvement.
Measure what the user experiences
We introduced two new metrics that we collect from real user sessions to understand how quickly content appears in a session and how responsive the page remains afterwards:
- thread-loaded to measure the time from navigation start until the first viewable content renders
- thread-blocking to measure main-thread blocking during the next 10 seconds
In Datadog, we also track visible-content timing with two milestones: when session data becomes available, and when the UI reaches a render-frame marker. That marker is our approximation of when content becomes visible. Both milestones are measured from navigation start. The first tells us how long the session data took to arrive, and the gap between the two tells us how long we spent processing and rendering it.
Every weekday morning, a Teammate pulls the previous day’s numbers for both metrics for signed-in users, along with our Datadog vitals, and compares them against the same weekday a week earlier. The Teammate also goes through the pull requests that merged in that window. If a metric moved and a merged change looks responsible, it reproduces the slowdown in the harness and opens a draft pull request with before-and-after numbers. An engineer still reviews and merges every fix.
On web for signed-in users, since early September:
- Median session load dropped from 1.34 s to 1.14 s, 15% lower.
- Median session load during in-app navigations dropped from 860 ms to 545 ms, 37% lower.
- p95 session-blocking dropped from 3.35 s to 2.65 s, 21% lower.
This shows a notable speedup for users.
Fetching data when it’s needed
A session requires fetching a lot of data. Fetch too little data and the user will have to wait on the UI to update. Fetch too much data and the overall performance will suffer. Making a session fast requires measuring changes and determining where the optimal balance lies.
Load only recent history
Our session API already returned history in pages, and the UI updated automatically when each batch arrived. For the duration of the session, the client would continue fetching pages until either the fetch limit or end of history was reached. This resulted in many unnecessary page fetches, even if our user had only opened the session to read a single message.
Now the client stops after the first page and saves the cursor. It fetches the next page when the user scrolls up to the top of the loaded history. The boundary logic also checks scroll direction and separates user scrolling from programmatic scrolls and layout changes, so those don’t start an unnecessary fetch.
Before inserting older entries, we record the visible entry and its pixel offset. After the insert, we restore that position so the message someone was reading stays in place.
A separate endpoint to load entry metadata
Fetching less history exposed a different problem. The context panel is the sidebar that shows the sources, files, and other information used in a conversation. The context panel built much of its content on the client from the entries that were already loaded. With only one page loaded, a file from earlier in the session could be missing from the panel. Walking those entries also added work on the main thread as the conversation grew, even without user input.
We added a separate entry-metadata/ endpoint so the context panel could fetch that information independently of the conversation. The panel’s sections share one response through a common provider. While an answer is streaming, we merge new sources and files into that backend snapshot, so the panel can update without waiting for another history page or metadata request.
Reduce unnecessary requests
Moving the context panel logic to the backend fixed the dependency issue on the client. But the server still needs to walk a session history, load its entries, and unpack them to collect the information needed. This can be expensive on long-running sessions, so we reduced repeated work here by:
- Removing redundant metadata refreshes when an answer finishes streaming.
- Stopping unnecessary retries for sessions with permanent errors, such as deleted or inaccessible sessions.
We also introduced incremental refreshes using a capped read of recent entries.
Prefetch session data on hover
We also looked at how much time passed before the first session request even started. Our Web Platform team made edge updates so that Search and Computer routes serve a dedicated HTML document. That document preloads session data before the app mounts. The early preload request uses the same query cache and pagination parameters as the mounted page. When the page is ready, it adopts the request already in flight. That lets the network request run while the app initializes, without fetching the same page twice.
For navigation in the app, we added prefetch on hover. Session data can start to load when the user hovers over a session in the sidebar for about 100 ms.
Clicking the session reuses that request through the same query cache. We skip hover prefetching on data-saving and slow connections.
Better data fetching reduces session blocking and loading times
We ran a controlled browser test with a synthetic 1,000-entry session and pagination enabled. The data fetching changes reduced session-blocking time from 560 ms to 198 ms, about 65%.
In a separate Computer test, the document and preload changes moved the median start of the session request from 1,130 ms to 683 ms after navigation. Median session-loaded fell from 2,063 ms to 1,618 ms, about 22%.
For SPA navigations within the web app, median session load fell from 860 ms to 545 ms, about 37%.
Rendering sessions efficiently
Even with less history loaded, sessions could still mount more UI than someone could see. Applying the same type of thinking we did for fetching data to loading the UI allowed us to further improve how fast sessions can be.
Workflow virtualization with a stable viewport
Context panel lists could grow to hundreds or thousands of rows. In the conversation itself, we already virtualized individual workflow entries, but adjacent steps in the same animated workflow could mount and unmount independently, leaving gaps and flickering as someone scrolled.
The tricky part was keeping the viewport stable as these lists changed. Answers grow as they stream, and source cards and files have different heights. In the context panel itself, clearing cached measurements when new items arrived left existing rows positioned using estimates. Those rows hadn’t actually resized, so ResizeObserver didn’t report new measurements to correct them. In the session conversation, continuous streaming updates could also delay mounting newly visible content.
In session conversations, we virtualize related workflow entries as one group. Tool calls, their results, and the text around them now mount and unmount together. We also moved mounting visible content out of a React transition, where continuous streaming updates could delay it. Mounting now runs at normal priority; unmounting content that has moved offscreen can still be deferred.
For the context panel, we added a shared virtualized list that mounts the visible rows and a small buffer around them. Short lists keep their existing rendering.
We preserve measured heights when items are added, and re-measure individual rows when their sizes change. Navigating to an offscreen source or file scrolls it into view and mounts it.
Reduce unnecessary retries and rerenders
We found several places where an update to a streaming answer would cause other parts of the session to re-render, even though their content hadn’t changed. Some callbacks and context values depended on the active session entry, which changes with every chunk. Passing those new references through shared context made the update spread to its consumers.
We narrowed subscriptions and kept callback references stable where a callback only needs the latest entry at call time. A toolbar action, for example, can read the current answer through a reference when someone clicks it; the handler doesn’t need a new identity for every streamed chunk. For data used during rendering, we preserved references only while the contents were unchanged. Citations still update when new sources or claims arrive.
Markdown parsing was causing another extra update. A chunk would first render with the old parsed result, then an effect would parse the new content and trigger a second commit. We moved parsing into the render path, keeping one parser instance in the hook and advancing it only when the content changes. That removed the second commit for each chunk.
Safari specific slowdowns
Despite these changes, Safari was still doing a surprising amount of work compared with other browsers. One of our Teammates ran browser profiles that identified the problem as an open-source scroll component we were using. On every render, the component passed a fresh object to dangerouslySetInnerHTML for an inline stylesheet. Although the CSS text hadn’t changed, React rewrote the style element, and WebKit recalculated styles across the page each time.
We patched the component to reuse the object, which removed the unnecessary style recalculations.
Major reduction in time between frames
To measure the rendering changes, we replayed a long answer into a 30-turn session in a production build.
In WebKit, median time between frames fell from 119 ms to 13 ms, an 89% reduction, while p95 fell from 161 ms to 40 ms, a 75% reduction.
Applying lessons learned to mobile devices
The mobile teams have been working on similar problems as seen with sessions in the web app: starting session requests sooner and reducing the work triggered by streaming updates.
Speed up iOS history fetching
We changed how we fetch Computer history on iOS. As in the web app, a batch can include background agent work that never appears in the conversation, so 10 API entries don’t necessarily give us 10 visible rows. We now request larger batches, add 10 visible entries per page, and keep the rest buffered for later. For older history, we start fetching when someone begins scrolling and hold the results until they’re needed. We also fixed two sources of movement in the list:
- We gave timestamp separators their own rows, instead of allowing an older page to add a separator as the scroll anchor.
- We stopped rows from animating to their final height while positioning an opened session.
We also found that the first request to open a session was waiting for the navigation animation to finish. We moved it to start as soon as someone taps, so the request runs while the screen opens.
Starting a new answer on iOS was also triggering UI work for older messages that hadn’t changed. We narrowed which rows listened to streaming state and stabilized the other inputs that were causing unnecessary updates.
More efficient Android streaming updates
On Android, we noticed each streaming update was decoding and processing agent workflow steps that hadn’t changed. Applying a JSON patch already preserved the object identity of unchanged steps. We used that to reuse decoded steps by comparing their references, avoiding a full comparison of each step’s contents on every update.
We also track which assets each mapped step uses. An unrelated asset update no longer forces every step through the mapper again. We only repeat that work when the step, or an asset it depends on, changes. We checked correctness separately across 35 fixtures, which produced identical mapped output and Markdown trees.
Much faster session opening on both iOS and Android
On iOS, we measured the median time from a tap on a session until the session appeared in position. In a long-session simulator test, the request and positioning changes cut that time from 4.68 seconds to 1.28 seconds, about 73%.
- In a separate iOS UI test that inserted ten older entries, median movement of the visible content fell from 40.3 points to zero. This was measured across three runs per configuration on an iPhone 17 Pro simulator.
- Reducing unnecessary row updates also cut main-thread CPU time at the start of streaming from 109 ms to 22 ms, about 80%, in a 30-entry simulator test.
On Android, reusing unchanged workflow steps cut total processing time across 13 recorded streams from 34.1 seconds to 8.0 seconds, about 77%, on a Motorola razr 50 ultra.
Conclusion
Keeping sessions fast is ongoing work for our core experience, web platform, and mobile teams. Coding agents are helping us ship faster, and our performance checks need to keep up.
Most of the improvement came from running a reproducible loop with Teammates. We reproduce a slow session in a replay harness, test one change at a time under the same conditions, roll out wins behind a feature flag, and check our metrics each day as new pull requests merge. As we build more features, sessions will have more history, files, and activity to handle. Having Teammates run that loop alongside engineers lets us keep shipping quickly without letting performance slip.
