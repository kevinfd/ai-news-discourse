---
id: "b9f41ff57616bcc1"
title: "Show HN: Zr – Ruby compiler written in Ruby"
url: "https://github.com/ryanseys/zr"
link: "https://github.com/ryanseys/zr"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-25T21:17:37Z"
published_date: "2026-12-25"
collected_at: "2026-12-26T13:03:04Z"
authors: ["ryanseys"]
language: "en"
summary: "In typical Ruby Christmas spirit, I’m sharing a Ruby compiler I built (with AI) that compiles Ruby to native binaries generating arm64 assembly code directly from Ruby code. You can create Mach-O binaries directly from Ruby without any C compiler necessary. Zr is self-hosting so the zr binary can compile itself from Ruby source to the same bytes. I’m sure there are plenty of bugs left to fix.…"
tags: []
orgs: ["Apple", "Intel"]
topics: ["products & launches"]
content_source: "fulltext"
word_count: 1107
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51054032"
score: 20
comments: 3
community: "Hacker News"
---

# Show HN: Zr – Ruby compiler written in Ruby

GitHub · ryanseys · 2026-12-25

A Ruby compiler, written in Ruby. zr compiles Ruby programs to native binaries and WebAssembly modules. A compiled program gives exactly the output that ruby gives. When zr cannot promise this for a program, it refuses to compile it, and gives the line.
$ cat hello.rb
puts "Hello, #{ARGV.first || "world"}!"
$ zr build hello.rb -o hello
$ ./hello Ruby
Hello, Ruby!
The compiler, the runtime, the core library, the parser and the garbage collector are all Ruby. zr's own code has no C or assembler.
Status: pre-1.0, not yet for production. zr compiles large programs, bundler among them. The command line and the environment variables can change in a minor release until 1.0. See the changelog, and the roadmap for what comes next.
$ ruby -v            # ruby 4.0 or later
$ gem install zr
$ zr doctor          # what this host has, and what zr can do here
$ zr run hello.rb
How to install zr shows how to get ruby, and what to do when a step fails. You need:
- ruby 4.0 or later. zr matches one ruby, the one that zr version names. On a ruby of another series, zr gives a warning. The gem has no dependencies: it
carries its ruby's standard library itself, so the install downloads
only zr;
- to run the binaries, an Apple Silicon Mac with macOS 14 or later, or aarch64 Linux. Any host builds macOS binaries, WebAssembly modules and objects;
- wasmtime, to run WebAssembly modules;
- OpenSSL 3 (brew install openssl@3), only for a macOS program that
requires openssl.
The install compiles nothing. zr links a macOS binary itself, so it
needs no C compiler and no linker. The first build on a machine builds
zr's runtime into a cache (some minutes), and says so when it starts. zr cache size shows the cache, and
zr cache clean --all frees all of it.
$ zr run app.rb arg1 arg2                    # compile, run with the arguments, then delete the build
$ zr build app.rb -o app                     # a native binary
$ zr build app.rb -o app.wasm --emit wasm    # a WASI module
$ zr build app.rb -o app.o --emit obj        # an object file
$ zr build app.rb -o app --target aarch64-linux-musl
$ zr doctor                                  # check this host, and what it can build
$ zr help build                              # the options of a command
On a Linux host, zr run and zr build make a Linux binary for that
host. On a host that runs no binary that zr builds (an Intel Mac),
add --emit wasm and run the module with wasmtime:
zr run --emit wasm hello.rb Ruby.
A binary contains your program, Ruby's core library and the runtime.
It needs no ruby and no gems to run. zr exits with status 2 for a
usage error or a bad ZR_* value, 3 when it refuses a program, and 130
for Ctrl-C; see
The zr command.
New to zr? Start with the tutorial Compile your first program, and read Questions and answers.
require "zr"
result = Zr.build("app.rb", out: "app", settings: { jobs: 2 })
result.path  # => "/abs/app"
A program that zr refuses raises Zr::Refused, with its file and line,
and each error that the caller can fix includes Zr::Error. See
The Ruby API.
An experimental target builds and passes a slice of the program tests in CI; a tested one passes all of them.
Some features depend on the target. For example, a WASI module has no fibers, threads or ractors. See Targets.
- Hosts. zr builds binaries for macOS on Apple Silicon, and for aarch64 and x86_64 Linux (static with musl, or dynamic with glibc). It builds no binary for an Intel Mac or for Windows, and does not run on Windows (use WSL 2). Any host builds macOS binaries, WASI modules and objects.
- Size. A binary contains the whole runtime, so even "hello
world" is tens of megabytes; a program that calls eval also
carries the compiler. Performance gives the size of the
newest measurement.
- Libraries. A program can require all of ruby's library,
and a pure-Ruby gem through a literal $LOAD_PATH. For a gem with a
C extension, zr uses its Ruby port of the C when it has one. With --native-ext, a binary runs the gem's real C extension instead,
through zr's own copy of ruby's C API, on macOS and on aarch64
Linux. The tests run 28 such gems, among them nokogiri, msgpack, puma,
byebug and google-protobuf, and compare their output with ruby's. A
static Linux binary cannot open OpenSSL. See
How to use a library or a gem
and How to use a C extension.
- Refusals. A few forms and libraries are refused at build time. What zr supports lists them, and Differences from ruby lists the other differences, all on purpose.
Over the benchmark programs, a binary takes less time than ruby and than ruby with YJIT (the geometric mean), and it starts faster. Arithmetic on large bignums and Regexp are slower than in ruby. Performance has the numbers for every program, and the build times.
app.rb ─► prism ─► HIR ─► IR ─┬─► aarch64 machine code ─► binary
                              └─► WebAssembly ─► WASI module
- prism parses the program. zr uses a Ruby port of the parser that ruby uses.
- The HIR is the program as a plain tree: desugared, with names resolved. zr refuses a form that it does not support here.
- The IR is one SSA form that every backend reads.
- The runtime is compiled into every program: a kernel in the typed Ruby (plain Ruby syntax, machine types), and the core library in ordinary Ruby.
The pinned ruby is the only source of expected outputs. zr must match ruby's output byte for byte. See Architecture and The contract.
How to run the tests tells how to set up a
checkout and run the tests near a change. The
full test suite runs on an Apple Silicon Mac; on Linux, you can work
on the Linux targets and on wasm32-wasi.
Tools and the rest of
docs/ give the details.
See How to release zr.
zr ports the work of others to Ruby: prism parses, Onigmo matches regular expressions, and zlib, libyaml, Ryu and fpconv are in the runtime. The benchmarks come from spinel. ruby's own library and the C halves of its gems are the reference for all of it.
zr's own code is under the MIT License. The vendored and
derived parts keep their own licenses, so the gem also carries code
under the Ruby, BSD-2-Clause, BSD-3-Clause, Zlib, Apache-2.0,
Boost-1.0, Unicode-3.0 and CC0-1.0 licenses.
THIRD_PARTY_NOTICES.md lists each one.
