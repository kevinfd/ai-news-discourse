---
id: "cf20e45e93e3b10e"
title: "modus: bare metal lisp for sovereign computing in the infinite zero-day future"
url: "https://modus-lisp.github.io"
link: "https://modus-lisp.github.io"
source: "Lobsters"
domain: "modus-lisp.github.io"
source_type: "community"
collector: "rss"
date: "2026-12-15T22:52:29Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["modus-lisp.github.io via r31r06"]
language: "en"
summary: "A self-hosting Common Lisp that boots on bare metal — directly on hardware or in QEMU, into a Lisp REPL with networking, SSH and cryptography and no OS underneath — and runs hosted on Linux, Windows and macOS as an SBCL-compatible modus command. Its compiler targets a portable virtual machine (MVM) with native translators for nine CPU architectures. \n Comments"
tags: ["lisp", "hardware", "ai", "osdev"]
orgs: ["Apple", "Meta"]
topics: ["products & launches"]
content_source: "fulltext"
word_count: 2403
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# modus: bare metal lisp for sovereign computing in the infinite zero-day future

Lobsters · modus-lisp.github.io via r31r06 · 2026-12-15

crier — the project dispatch
      ·
      from the bare metal up
      ·
      72 repositories
    
A personal computer written from scratch in Common Lisp — a kernel that boots on bare hardware, and above it a desktop, a browser, a text rasterizer, a TLS stack and forty other libraries, each written as though the operating system underneath might not be there. On the machine this is aimed at, it isn't.
      the weekly
      This Week in Modus
What moved, across every repository in the workspace, and why it was hard. Every claim comes out of the commit log, and where one reaches outside it the method note at the foot of the issue says so — along with what was measured and what was left out. Numbering runs from the project's first working week, so № 1 is in March 2025 and the count is the number of weeks that have had commits in them. Every week of the project has an issue.
- 
        
          № 40
12 Dec 26 No machine is foreign Modus boots a real Palm Tungsten|E2 into a desk of nine applications under the pen, and stage, a new game engine, runs in VR as a Meta Quest 2’s own app. The ThinkPad joins WiFi on its own driver, Windows apps get Windows’ own controls, and the ANSI gate, found hollow, is passed in full. The busiest week yet: 799 commits.
- 
        
          № 39
5 Dec 26 No Swift, no Xcode kiln builds Modus’s iPhone, Apple Watch and Apple TV apps with no Swift and no Apple tools. Every repository’s tests move to Lisp and into CI. Modus writes its own SEV-SNP launch firmware, builds its releases inside an attested machine, and boots a Psion. 407 commits.
- 
        
          № 38
28 Nov 26 A PowerBook, for real Modus boots on a real PowerBook G4 over the network and serves SSH, and runs a desk with 3D on a real ThinkPad T420. One file runs on Windows, Linux and macOS; the browser build learns WebAssembly; threads across the org stop sharing state. The busiest week yet: 737 commits.
- 
        
          № 37
21 Nov 26 Twelve PCs, one Quadra Modus boots an emulated Quadra 950 from its own hard-disk driver with no Mac OS, and runs under System 7.5.3 in a partition squeezed from 16.5 MB to 6. A disk with no DOS boots it on twelve PC boards from a 386 to a Celeron. chirp speaks bitchat’s Bluetooth mesh. 389 commits.
- 
        
          № 36
14 Nov 26 Down to 68k Modus fits a REPL in a floppy’s worth of 68k, boots a Mac Classic in MAME from its own SCSI driver, and reaches a prompt on a 1 MB Mac Plus — and runs on an Apple Watch. ex-nihilo draws pictures from a diffusion model in Lisp, vessel takes what runs out of kiln, and seven red gates come back green. 354 commits.
- 
        
          № 4
14 Mar 26 The Fixpoint of Theseus Five SHA-256 comparisons prove the compiler leaves no fingerprint of the machine that ran it: a 32-bit image builds a 64-bit one bit-identical to the 64-bit build. Then Movitz is deleted. 3 commits.
- 
        
          № 3
7 Mar 26 A Pi with no SD card Modus leaves the emulator: real Pi Zero 2 W silicon, booted over USB, reached by SSH across a USB Ethernet gadget it implements itself. The compiler compiles its own 759 functions. 3 commits.
- 
        
          № 2
28 Feb 26 Nine architectures in four commits Work resumes after eleven months, and not where it stopped. A 64-bit rewrite with actors and SMP, a kernel that recompiles itself from source it carries inside, and a portable bytecode ISA with nine backends. 4 commits.
- 
        
          № 1
15 Mar 25 A quick hack, on Movitz The first commit is a prototype: 29,000 lines of Modus on 55,000 lines of somebody else's bare-metal Lisp, booting under QEMU into a REPL with TLS and SSH. It was built in silence, shelved for eleven months, and its date hides a fortnight of work that happened in 2026. 1 commit.
      notes
      Longer pieces
      three claims, and where to check them
      How it is built
- The compiler leaves no fingerprint of the machine that ran it. A 32-bit image builds a 64-bit one that is bit-identical to the 64-bit build's, checked by five SHA-256 comparisons across three architectures — № 4. The whole self-hosting loop runs with no host Lisp in it at all — № 20.
- Nothing is graded by the thing that wrote it. The Common Lisp is measured
      against a conformance suite written by somebody with no stake in it, through a harness rebuilt
      after it was caught losing 17,587 tests in silence
      (№ 6). Fonts are checked against
      ttx and HarfBuzz, the Bitcoin engine against Bitcoin Core's own compiled library
      at zero divergence (№ 15), the video encoder
      against libvpx, the SVG renderer against Chromium. New libraries build the oracle before they
      build the feature (№ 17).
- One C library, in one file. Putting pixels on a hosted operating system's screen means asking its window server, so glass-sdl binds libSDL2 — and that is the only third-party native library the workspace links, alongside two POSIX calls where a hosted Lisp has to ask the host. The other foreign code in the tree is oracles: Core's library, Chromium, ffmpeg, linked so the implementations can be told they are wrong.
      for machines
      The same archive, without the page
Legibility is the argument this project makes about software, so it would be strange to
    make the archive itself awkward to read. Every issue has a Markdown mirror at its own address
    with index.md on the end — same text, no chrome. The rest is where a
    machine would look for it:
- /feed.xml — Atom, one entry per issue, each pointing at both the page and its Markdown.
- /llms.txt — the whole archive as one annotated index, in the llms.txt convention.
- /index.json — the ledger: every issue with its number, date span, commit count, repositories touched, and both URLs.
- /sitemap.xml and /robots.txt — crawlable, and explicitly welcome to be.
None of it is written by hand. bin/mirror reads the site's own HTML back and
    regenerates the lot, so the mirrors cannot drift from the pages they mirror;
    bin/mirror --check fails if they have.
      72 repositories, one machine
      The workspace
Each piece is a library in its own right, clean-room and in portable Common Lisp, and each is used by something else here rather than written to be admired. They are grouped by what they are for; the dependencies run mostly downward, and occasionally sideways in ways worth noticing — the B-tree under the Bitcoin node is also the B-tree under the filesystem that a git repository lives in.
- modus
- A bare-metal Lisp operating system. Boots on hardware or QEMU into a REPL with networking, SSH and crypto, on a portable VM targeting nine architectures.
- vessel
- What runs inside an image: the device app, the desktop and its gateway, and the per-device glue. A kiln fires vessels.
- bobbin
- Actors, channels and an owner loop, with messages always copied: Modus’s share-nothing threads as one design on every Lisp.
- kiln
- The whole workspace fired into a Lisp personal computer with one command, and into the apps and images for every device Modus runs on.
- glass
- A framebuffer, a window manager and a from-scratch VNC/RFB server.
- glass-sdl
- A glass desktop in a native window. The one place in the workspace that binds a C library, on purpose.
- glass-mcclim
- McCLIM support kept outside glass, so glass need not know McCLIM exists.
- glass-webrtc
- The gateway that puts a glass desktop through a browser’s WebRTC stack.
- warp
- A delta protocol rather than a renderer: keyed, budgeted, staleness-annotated updates over typed projections, with a separate encoding per consumer. A browser's DOM and a stream of tokens are peer encodings; neither is privileged.
- warren
- A Finder-style Miller-column file browser.
- loom
- The browser shell that drives the weft engine.
- spool
- A podcast client — feeds over weft, audio through reed.
- scribe
- First-class text rendering: sfnt/WOFF2, CFF, variable fonts, hinting, colour emoji, script fallback.
- weft
- A web rendering engine — HTML and CSS parsing, layout, paint.
- shuttle
- A JavaScript engine: source to bytecode to a VM, clean-room.
- gesso
- 2D vector graphics — affine transforms, paths, fills, strokes.
- stencil
- An SVG parser and renderer.
- pigment
- Image codecs: PNG, GIF, JPEG, WebP, SVG and data: URIs.
- folio
- A PDF parser and renderer.
- reed
- Audio codecs — decoders for the formats a podcast arrives in.
- reel
- Video codecs — H.264, VP8, VP9, MPEG-1/2, MPEG-4, Theora, FFV1, HEVC — each bit-exact against ffmpeg or its conformance suite.
- cassette
- Containers — MP4, Matroska/WebM, AVI, Ogg, MPEG streams — and a player that hands the tracks to reel and reed.
- webp-pure
- WebP decoding to RGB, on reel’s VP8 key-frame path. pigment reaches for it.
- trellis
- Automatic graph layout from the published algorithms, checked against a thousand graphs that ELK laid out. It draws the graph above.
- comb
- Regular expressions: shuttle’s engine, graded against test262, with cl-ppcre’s API beside its ECMAScript one.
- stage
- A game engine shaped like Unity’s: scenes, components, physics, glTF, and VR on a headset’s own runtime.
- mill
- A tensor engine and neural-graph interpreter, extracted from chord once it became clear the engine was not about speech.
- chord
- Text to speech — an ONNX graph interpreter running on mill.
- stave
- A streaming Zipformer speech recognizer.
- illatio
- Language-model inference and training in Common Lisp — GGUF, quantized kernels, Metal from Lisp — down to a 284B model streamed from an SSD.
- ex-nihilo
- Pictures out of nothing: a diffusion model’s encoder, transformer and decoder in Common Lisp, on illatio’s GPU layers.
- seal
- A clean-room TLS 1.3 and 1.2 client, and since August the workspace's one HTTP and WebSocket client — it absorbed four hand-rolled ones, including the last library here that was reaching for OpenSSL.
- natrium
- Constant-time crypto: the NaCl/libsodium surface, dependency-free.
- secp256k1-fast
- secp256k1, ECDSA and BIP-340 Schnorr, with its own SHA-256 and HMAC.
- conch
- An SSH-2 client: curve25519 KEX, ed25519, channels.
- cl-tor
- A Tor client — ntor circuits, directory validation.
- cl-transport
- One outbound dial: direct, SOCKS5, or through a pluggable transport.
- cl-frpc
- An frp reverse-proxy client, so a machine behind NAT can be reached.
- beacon
- A Nostr relay — append-only event log, unboxed in-memory indexes, sharded fanout.
- cl-nostr
- A Nostr client — how a session tells you it is up.
- webrtc-data
- A WebRTC data-channel peer: SDP, ICE, DTLS, SCTP.
- webrtc-media
- The media plane — SRTP/SRTCP, RTP framing, G.711; the VP8 encoder moved to reel.
- wax
- A signer: one seed, a key per role, and nothing signed without a policy.
- witness
- A web of trust for facts about remote machines — who attested an enclave, who reproduced its build — published on Nostr.
- chirp
- A bitchat client: the Bluetooth mesh chat’s wire protocol, talking to the App Store app, with the radio left to whoever hosts it.
- cl-smb
- An SMB 2/3 client, from Microsoft’s published specifications: file shares on Samba, a Mac, a NAS or Windows, signed and pipelined.
- sqlite-pure
- SQLite from scratch — reads and writes the file format, and shares a live database with the C one.
- quill
- A terminal line editor: Emacs keys, history, completion. No FFI, no dependencies.
- cl-fips
- A FIPS peering node — Noise links, spanning tree, transit forwarding; interoperates with the upstream node.
- cl-marmot
- MLS over Nostr (RFC 9420) — encrypted group messaging, 22/22 interop with White Noise.
- json-simple
- JSON, jzon-compatible to the byte, with jzon as the oracle on every push.
- fs-fat
- FAT32 and exFAT, readers and writers.
- cl-sev-snp
- Attestation verifier — SEV-SNP reports and AWS Nitro documents, AMD's chain checked in pure CL.
- emissary
- A key that acts for the principals on its allowlist — authenticated requests over DMs, Marmot groups and FIPS.
- png-pure
- A PNG encoder on cram — grey, grey+alpha, RGB and RGBA.
- pagetree
- A copy-on-write B+tree key/value store — crash-safe, no mmap. The substrate under both the Bitcoin node's UTXO set and the filesystem below.
- cabinet
- A hierarchical filesystem — inodes, directories and contents in one pagetree keyspace. It exists so that things which expect a filesystem can run where there is no filesystem.
- cairn
- git from scratch — object model, packfiles, index, merge, and both transports, validated against real git. It can keep a repository inside a cabinet, which is how kiln clones this whole organisation with no git binary in the image.
- dist
- A self-hosted Quicklisp distribution for these libraries.
- cram
- DEFLATE and zlib, with Z_SYNC_FLUSH for streaming. The
          workspace's compression: scribe, glass, pigment and cairn all dropped third-party codecs
          for it.
- zstd-pure
- Zstandard, compressor and decompressor.
- brotli-pure
- Brotli, the whole of RFC 7932 — which is what WOFF2 fonts arrive in.
- fs-apple
- Apple disk and file formats — the partition map, PackBits — read and written in place, on SBCL and on a Macintosh alike.
- fs-ext4
- ext2, ext3 and ext4: read, journalled writes, format and shrink.
- operandi
- A Lisp-native ReAct agent loop, local or hosted.
- operandi-gui
- That agent as a warp app: a chat window, standalone or phone-reachable.
- skep
- An agent workspace over Nostr, interoperable with an existing agent protocol and proven against its real client rather than a mock.
- cl-consensus
- A clean-room Bitcoin consensus engine and full node.
- cl-deposits
- The Bitcoin Deposits protocol, clean-room — quorum-cosigned ledgers over Nostr, reserves validated by cl-consensus.
- cl-payments
- Lightning from scratch — verified against Core Lightning and LND on a private signet.
- apothecary
- A Scruple full node, miner and wallet, checked against the reference node and the live network. Experimental.
