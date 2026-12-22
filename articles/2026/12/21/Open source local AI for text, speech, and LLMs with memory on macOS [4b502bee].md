---
id: "4b502bee879edf96"
title: "Open source local AI for text, speech, and LLMs with memory on macOS"
url: "https://aws.amazon.com/blogs/machine-learning/open-source-local-ai-for-text-speech-and-llms-with-memory-on-macos"
link: "https://aws.amazon.com/blogs/machine-learning/open-source-local-ai-for-text-speech-and-llms-with-memory-on-macos"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-21T18:55:13Z"
published_date: "2026-12-21"
collected_at: "2026-12-22T13:03:44Z"
authors: ["Joseph Cottingham"]
language: "en"
summary: "Knowledge workers context-switch constantly, and reaching for local AI assistance adds another switch to the pile. You’re drafting an email, editing a Slack message, or writing code comments. Each time you need it, you copy text out of your app, switch to a chat window, paste, prompt, wait, copy the result, and paste it back. Five context switches per interaction, dozens of times per day. For…"
tags: ["Foundational (100)", "Technical How-to"]
orgs: ["Amazon", "Google", "Apple"]
topics: ["products & launches", "models & research", "chips & infrastructure", "policy & regulation"]
content_source: "fulltext"
word_count: 3162
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Open source local AI for text, speech, and LLMs with memory on macOS

AWS Machine Learning Blog · Joseph Cottingham · 2026-12-21

Artificial Intelligence
Open source local AI for text, speech, and LLMs with memory on macOS
Knowledge workers context-switch constantly, and reaching for local AI assistance adds another switch to the pile. You’re drafting an email, editing a Slack message, or writing code comments. Each time you need it, you copy text out of your app, switch to a chat window, paste, prompt, wait, copy the result, and paste it back. Five context switches per interaction, dozens of times per day. For anyone working with sensitive content, sending that text to a cloud-hosted chat interface can violate organizational policy entirely.
In this post, we introduce cross-app-local-ai, an open source native macOS application that brings text generation, speech-to-text (STT), and text-to-speech (TTS) to macOS applications that support Accessibility APIs or clipboard access, all through a single hotkey. A per-app memory system learns your writing preferences over time and applies them automatically on future interactions, so the tool adapts to how you actually write in each app. All three AI capabilities can run entirely on-device. Data stays on your machine by default. Cloud inference through Amazon Bedrock is opt-in. The project is available on GitHub under an open source license.
Solution overview
cross-app-local-ai runs as a macOS menu bar application. Press a hotkey, and a floating overlay appears above your current application. The app captures your selected text automatically, refines it with a large language model (LLM), and you can accept the result back into the original app in a single step.
The following screenshot shows the menu bar icon with provider status and quick access to settings:
Figure 1: The cross-app-local-ai menu bar showing the active provider and keyboard shortcuts
The architecture centers on three independent AI services, each backed by a protocol-based provider pattern that supports both local and cloud execution:
Figure 2: High-level architecture showing the three AI services and their local/cloud execution paths
The system exposes three hotkey-triggered workflows:
- Option+Space (text refinement): Captures selected text from the active application, sends it through a context-aware LLM pipeline, and displays the refined result in a floating overlay. Accept to paste back, or iterate with follow-up instructions.
- Cmd+Shift+Z (voice input): Push-to-talk dictation. Hold to record, release to transcribe using WhisperKit on the Neural Engine. The transcription feeds into the LLM pipeline or inserts directly.
- Cmd+Shift+X (read aloud): Speaks selected text using Kokoro-82M neural TTS with word-level highlighting synchronized to the audio.
Prerequisites
To install and use cross-app-local-ai, you need:
- macOS 15 (Sequoia) or later.
- Apple Silicon Mac (M1 or later) with 8 GB RAM minimum (16 GB recommended for quality-tier models).
- Approximately 4 GB of free disk space for default models (LLM + STT + TTS).
- Accessibility permission granted in System Settings > Privacy & Security > Accessibility.
- Microphone access granted for push-to-talk dictation (requested on first use of Cmd+Shift+Z).
- Internet connection for the initial model download. All three AI capabilities run offline afterward.
For optional Amazon Bedrock integration:
- An AWS account with model access enabled for your chosen models.
- AWS Command Line Interface (AWS CLI) v2 installed and configured with credentials in ~/.aws/config.
- The cross-app-local-ai GitHub repository (if building from source: Xcode 16+, XcodeGen through brew install xcodegen).
Model sizes and requirements
The following table summarizes the download size and hardware requirements for every model cross-app-local-ai uses:
Features
cross-app-local-ai’s three AI capabilities each solve a distinct problem: rewriting text you’ve already written, turning speech into text, and turning text into speech. The following sections cover each in turn.
Context-aware text refinement
The LLM pipeline does more than blind text rewriting. It detects which application you’re working in and adjusts its behavior accordingly. Email clients get a professional tone, chat apps get concise and conversational output, and code editors get technically precise comments.
A multi-tier detection system makes this possible. For browsers, it reads the window title to identify web apps. Gmail in Chrome resolves to the “gmail” template, Google Docs resolves to “document”, and Slack web resolves to “slack”. Native apps match by bundle ID. Each detected context loads a Stencil template (.md.jinja files) that shapes the system prompt.
The system also maintains per-app memory. If you consistently ask it to “keep bullet points” in Slack or “use formal tone” in email, it learns those preferences and applies them automatically on future interactions. Every 4 hours, the LLM analyzes your recent interaction history for each app and produces a prose summary of your writing preferences. That summary is capped at 1,500 characters. User-defined rules take explicit precedence over inferred preferences.
The following screenshots show the two-step workflow. First, the overlay captures your selected text and presents Quick Prompts for common refinement actions:
Figure 3: The Rewrite overlay with captured text, Quick Prompts, and a free-form instruction field
After the LLM processes the text, the overlay transitions to a review state where you can accept, reject, or iterate:
Figure 4: The Review overlay showing the refined result with accept, reject, and refine options
Managing per-app memory
Memory is visible and reversible, not a black box that silently shapes your output. The Memory tab in Settings gives you direct control over what the system has learned and how it uses that information.
From Settings > Memory, you can:
- View the learned-preference text for each app, the same prose summary the LLM injects into future prompts.
- Add or edit user-defined rules that always take precedence over inferred preferences.
- Toggle inferred learning off for specific apps while keeping your explicit rules active.
- Clear an app’s learned preferences and let the system start over, or trigger regeneration immediately instead of waiting for the next 4-hour cycle.
If a learned preference turns out to be wrong (for example, the system infers a formal tone from one atypical email), clearing it from the Memory tab removes it immediately rather than waiting for it to age out.
On-device speech recognition
Speech-to-text uses WhisperKit, an Apple Silicon-optimized implementation of OpenAI’s Whisper that runs on the Neural Engine. The default model (whisper-small, 466 MB) balances speed and accuracy. Five tiers are available across 39 languages, ranging from a 75 MB whisper-tiny built for speed to a 3.1 GB whisper-large-v3 built for accuracy.
Neural text-to-speech
Read-aloud uses Kokoro-82M, a non-autoregressive neural TTS model running through CoreML. At 82 million parameters (~170 MB on disk), it produces natural-sounding speech at 24 kHz in a single inference pass on the Neural Engine. A floating panel shows progress with word-level highlighting derived from the model’s predicted duration tensor rather than heuristic alignment. Before speaking, captured text passes through a configurable preprocessing tier. This ranges from speaking the text verbatim to running it through full LLM-powered summarization for long selections (see Speech preprocessing and summarization in the following architecture deep dive section).
The following screenshot shows the Read Aloud panel during playback:
Figure 5: The Read Aloud panel with playback controls and speed adjustment
Flexible model execution
For text generation, the default local models are Gemma 4 E2B (3.1 GB, Q4_K_M quantization) and Gemma 4 E4B (5.0 GB) running through llama.cpp with Metal GPU acceleration.
For cloud model capabilities, Amazon Bedrock integration is built in. Models available on Amazon Bedrock include Anthropic Claude Sonnet 5 and Claude Haiku 4.5, as well as models from the Amazon Nova family such as Amazon Nova Premier and Amazon Nova Lite. For model availability by Region, refer to Supported models by AWS Region in Amazon Bedrock. Authentication uses your existing AWS credentials (~/.aws/config), including credential_process directives for SSO and federation. This means you don’t manage separate API keys for cloud inference. Standard Amazon Bedrock usage charges apply when you choose a cloud model. Local models incur no per-request cost.
Architecture deep dive
The rest of this post walks through how cross-app-local-ai captures and injects text across arbitrary applications, the provider and state machine patterns that hold the app together, and the context-aware prompting and speech preprocessing systems that make each response fit where it lands.
Text capture and injection: the universal bridge
cross-app-local-ai captures text from, and injects text back into, any macOS application that exposes text through the Accessibility API or supports clipboard access, without app-specific integrations or per-application plugins.
The full sequence runs as follows: pressing Option+Space over selected text triggers a two-tier capture attempt (detailed in the following list), which hands the captured text to the LLM for context-aware refinement. The overlay displays the result, and accepting it triggers the injection pipeline: cross-app-local-ai saves your current clipboard contents, verifies the target application’s process ID, brings that application to the foreground, pastes the refined text with a simulated Cmd+V, then restores your original clipboard. The following diagram illustrates this flow for reference:
Figure 6: Two-tier text capture strategy and injection pipeline
Text capture uses a two-tier strategy:
- Tier 1 (Accessibility API): Queries kAXSelectedTextAttribute on the focused window’s AXUIElement. Fast and clipboard-free.
- Tier 2 (Clipboard simulation): Falls back to simulating Cmd+C through CGEvent, polling the clipboard for changes up to 500ms, then restoring the original clipboard contents. This handles Electron apps, Java apps, and custom UI frameworks that don’t expose text via the Accessibility API.
Text injection reverses the process: saves the clipboard, verifies the target application’s process ID, brings it to the foreground, copies the refined text in, and simulates Cmd+V. It then waits a configurable delay (200ms for Electron apps that need time to re-acquire focus at the JavaScript event loop level) before restoring the original clipboard.
Accessibility staleness detection: The system doesn’t rely solely on AXIsProcessTrusted(), which can return stale true after a reinstall or code-signature change. On every injection, it posts a sentinel CGEvent, verifies delivery via an event tap to catch kernel-level blocking, and surfaces guidance to the user.
Provider abstraction
Each AI capability (LLM, STT, TTS) is defined by a Swift protocol, and local and cloud implementations conform to the same interface. A FailedInit sentinel surfaces the original error on first use rather than crashing at startup, so the app stays functional for features that don’t need the failed provider.
Each protocol exposes a small set of methods that any backend must implement: LlmProvider (generate, stream, validate), SttProvider (transcribe, validate), and TtsProvider (speak, pause/stop, voices). LocalLlmProvider and BedrockProvider both conform to LlmProvider, WhisperKitStt conforms to SttProvider, and KokoroTtsProvider and AVSpeechProvider both conform to TtsProvider. The following diagram shows this mapping:
Figure 7: Protocol-based provider architecture
With this pattern, you can add a new backend by implementing generate(), stream(), and validate() against any target, such as Ollama, OpenAI-compatible endpoints, or Amazon SageMaker AI.
Deterministic state machine
The user-facing pipeline is orchestrated by an actor-based deterministic state machine:
Each state transition is a typed message. The state machine prevents double-generation (pressing the hotkey while already generating), injection into the wrong app (target context is captured once during contextCapture and isn’t re-resolved mid-flow), and UI state desynchronization (the overlay’s visual state is derived directly from the agent state).
Design decisions worth highlighting
Building cross-app-local-ai surfaced a handful of engineering decisions that solved specific, non-obvious problems. Each one addresses a failure mode that only shows up under real-world conditions: overflowing token budgets, truncated audio, orphaned downloads, sandboxed credential access, and slow sequential startup.
Backward waterfall chunking (TTS): When text exceeds the 80-phoneme-token budget per synthesis call, the phonemizer measures token counts, then scans backward from the budget boundary to the latest natural punctuation break. This fills each chunk to 3-4 seconds, giving the model enough context for natural prosody instead of splitting at arbitrary character counts.
Truncation recovery (TTS): The CoreML model has a fixed output tensor of 120,000 samples (5.0s at 24 kHz). When predicted duration exceeds that window, the system trims audio to the last complete word boundary and re-synthesizes the remainder as a follow-up chunk, so long sentences don’t lose words at chunk boundaries.
TempFileGuard (model downloads): Multi-GB model downloads use a Swift RAII pattern where deinit deletes the partial file unless persist(``) was called after SHA-256 verification succeeds. Crashes and cancellations clean up after themselves instead of leaving orphaned partial downloads.
XPC credential isolation: The main app runs inside macOS App Sandbox. AWS credential access is isolated to an XPC service outside the sandbox, exposing exactly two typed methods: ping() and fetchCredentials(profile:). The XPC interface validates file ownership and permissions on ~/.aws/config before executing any credential_process directive.
Concurrent service initialization: Loading three models (LLM, STT, TTS) plus warming up the microphone on startup would be slow sequentially, so the app runs them as independent async tasks:
STT is ready for push-to-talk even while a 5 GB LLM model is still loading into GPU memory.
Context-aware prompt resolution
The system turns “which app am I in” into a fully assembled prompt through three detection tiers (bundle ID match, window title pattern, or app name match) that feed a template engine, which resolves the right prompt template and renders it with the relevant context before sending it to the LLM. The following diagram traces that flow:
Figure 8: System prompt resolution flow from app detection through template rendering
The prompt resolution system assembles a complete system prompt from multiple sources:
- App detection (bundle ID, window title pattern, or app name match).
- Template selection (explain mode, app-specific, context-type, or generic fallback).
- Rendering through Stencil with injected variables: mode instructions, learned per-app preferences, user-defined rules, refinement context from previous iterations, and paste-ready formatting instructions.
Speech preprocessing and summarization
Text captured from an arbitrary app is rarely speech-ready. It carries markdown code fences and list markers that shouldn’t be read aloud verbatim, and a long selection doesn’t need to be heard in full every time. cross-app-local-ai handles both problems with three configurable preprocessing tiers:
SpeechTextSanitizer preserves line breaks on purpose. Read-aloud’s word highlighting tracks the spoken word by its character offset into the displayed text, so collapsing paragraph structure would desync the highlight from the audio the moment the text wrapped differently on screen.
Summarization runs through TextMapReduce, a chunk-and-fold utility for processing text longer than a single model call can handle:
Figure 9: The chunk-map-reduce pipeline for summarizing long read-aloud selections
Chunking splits on sentence boundaries and packs each chunk to a configurable token budget (1,200 by default). A chunk boundary lands between sentences rather than inside one. Each chunk is summarized independently (the map step), then rejoined and re-summarized as a single pass (the reduce step), repeating until one result remains or a depth cap of 4 is reached. If a reduce pass stops compressing the text, or the depth cap is hit without converging, the summarize action fails with a Retry option rather than hanging silently.
Summarizing is reversible. Restore Original cancels any in-flight summarize task and reverts to the pre-summary capture, which the app retains rather than discards once summarization starts.
Getting started
This section covers installing cross-app-local-ai, completing first-run setup, and connecting Amazon Bedrock if you want cloud models alongside the local ones.
Installation
Download the latest .pkg installer from GitHub Releases. The installer offers a model choice: Gemma 4 E2B (3.1 GB, for 8 GB RAM Macs) or Gemma 4 E4B (5.0 GB, for 16 GB+ RAM). The app appears as a menu bar icon and starts downloading your chosen model in the background.
From source:
Requires macOS 15+, Xcode 16+, and XcodeGen (with brew install xcodegen).
First-run setup
On first launch, the app requests Accessibility permission (required to capture text selections), downloads the default LLM with SHA-256 integrity verification, and silently prefetches the STT and TTS models in the background. Models are cached in ~/Library/Application\ Support/com.aws.fastlang/models/.
The Settings panel is organized into seven tabs (General, LLM, Speech, Read Aloud, Hotkeys, Prompts, and Memory) and gives you granular control over behavior, dismissal preferences, font scaling, and clipboard handling. The General tab, shown in the following screenshot, includes toggles for launch at login, auto-capturing selected text, and restoring the clipboard after paste, along with font size and overlay dismissal options:
Figure 10: General settings tab with overlay behavior, font size, and dismissal configuration
Configuring Amazon Bedrock
For cloud-powered models:
- Configure AWS credentials in ~/.aws/config (standard access keys or credential_process for SSO/federation)
- Open Settings > LLM > select “Amazon Bedrock”
- Choose your AWS profile and preferred model.
Note: You must enable model access in the Amazon Bedrock console for your chosen models before they appear in the provider list.
The app uses your existing credential chain. If credentials expire at runtime (SSO session timeout), it reconstructs the LLM service with fresh credentials on the next request, no restart needed.
Testing and validation
After installation, verify each capability:
Text refinement:
- Open any text editor (TextEdit, Notes, or VS Code).
- Enter a sentence and select it.
- Press Option+Space.
- The overlay appears with your text and Quick Prompt options.
Speech-to-text:
- Focus a text input in any application.
- Hold Cmd+Shift+Z and speak a sentence.
- Release the keys.
- The transcription appears in the overlay within 1-2 seconds.
Read aloud:
- Select any text in any application.
- Press Cmd+Shift+X.
- A floating panel appears and begins speaking the selected text.
Common issues:
- Overlay does not appear: Verify Accessibility permission is granted in System Settings > Privacy & Security > Accessibility. Remove and re-add the app if the permission appears stale.
- “Model downloading” status persists: Check network connectivity. The default LLM model (3.1 GB) requires a stable connection for the initial download. Progress is visible in Settings > LLM.
- Bedrock returns auth errors: Verify your AWS profile has model access enabled and credentials are current. Run aws bedrock list-foundation-models --region us-east-1 to confirm CLI access.
See it in action
The following video demonstrates cross-app-local-ai across a real workflow: dictation, LLM-assisted editing, text-to-speech, and the Local AI and Memory settings that control it.
We dictate an email directly into Outlook with push-to-talk (Cmd+Shift+Z), then select the draft and trigger the LLM rewrite (Option+Space) to reshape it into a polished message. The video also shows read-aloud (Cmd+Shift+X) for listening back to any selected text, plus a walkthrough of the Local AI settings (model provider, local or cloud) and the Memory settings (per-app learned preferences).
Figure 11: A walkthrough video of cross-app-local-ai across a real workflow: dictation, LLM rewrite, read-aloud, and the Local AI and Memory settings
Conclusion
We described how, with cross-app-local-ai, you can bring text generation, speech recognition, and neural text-to-speech to macOS applications that support Accessibility APIs or clipboard access. Global hotkeys and a floating overlay that stays out of the way of your current window make that system-level integration work. Running models on-device by default with optional Amazon Bedrock integration means privacy and capability coexist in the same workflow.
The project shows what on-device inference can already do on Apple Silicon. Kokoro-82M produces natural speech in a single inference pass, Gemma 4 E2B handles everyday text editing, and WhisperKit runs dictation directly on the Neural Engine.
Get started with the GitHub repository. Contributions are welcome: new LLM/STT/TTS providers, per-app prompt templates, additional language phonemizers, and documentation.
