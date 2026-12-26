---
id: "dc4c35e1a343f4bf"
title: "Show HN: Kiri – macOS text editor with SSH, GB files, and live Markdown preview"
url: "https://github.com/ErikHellman/kiri"
link: "https://github.com/ErikHellman/kiri"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-25T17:15:56Z"
published_date: "2026-12-25"
collected_at: "2026-12-26T13:03:04Z"
authors: ["ehellman"]
language: "en"
summary: "I wanted a text editor that was lightweight and could support my need for doing small edits in all my various projects. This is not a replacement for an IDE, but an editor that lets me read all sorts of files and make quick edits when necessary. I created Kiri with the help of Claude. It can open remote files over SSH, do fast search in huge log files, and it launches in half a second on my…"
tags: []
orgs: ["Anthropic"]
topics: ["products & launches", "search & media"]
content_source: "fulltext"
word_count: 1341
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51051509"
score: 59
comments: 58
community: "Hacker News"
---

# Show HN: Kiri – macOS text editor with SSH, GB files, and live Markdown preview

GitHub · ehellman · 2026-12-25

A beautiful text editor for quick edits. kiri.hellsoft.se · Download for Mac
Kiri is a native text editor for macOS 26. It is made for quick edits: open a file, change it, and go back to work. It starts in about half a second, colors the syntax of common languages and opens files of any size. It does not replace an IDE.
The editor, with tabs and a folder sidebar. Kiri has a light and a dark look.
Markdown with the preview beside the text: View ▸ Preview to the Side (⌥⌃⌘P). The preview follows your typing.
docs/FEATURES.md describes each feature in detail.
Files
- All text files. Kiri detects the encoding and the line endings, and a save keeps them.
- Explicit save. Only a save changes your file. Unsaved text survives a crash.
- Large files and live logs. A log of many GB opens immediately, read-only. Kiri can search it and follow it while it grows.
- Pictures, videos, sounds, MIDI and archives (zip, tar, 7z, pkg), read-only.
- Hex view for all files. You can also change the bytes.
- Symbols of programs and libraries of macOS, Linux, Android and Windows.
- Fonts, certificates and provisioning profiles, read-only.
- Word, Excel, PowerPoint, Pages, Numbers and Keynote documents, read-only, as Quick Look of macOS shows them.
- Files on other computers. Open, edit and save files and folders over SSH, with the hosts and keys that your ssh already uses. Follow a live log. Save with sudo when the host asks for it.
- PDFs with find, Go to Page and links. Mark the text, add notes and text boxes, draw with a pen, and save it all in the file.
Windows
- Tabs in one window. A file that opens never makes a new window.
- Side by side. Show two tabs, or a text and its preview, in one window.
- Folder sidebar with a preview tab, search, rename, new files and the git status of each file.
- Open in Kiri in the context menu of a folder in Finder.
Editing
- Syntax highlighting with Tree-sitter for Swift, JSON, YAML, Markdown, JavaScript, TypeScript, TSX, Python, shell, HTML, CSS, Go, Rust, Java, Kotlin, C#, C, C++ and Zig. A small lexer colors TOML, INI, XML, SQL and more.
- Multi-line editing with many carets.
- Find and replace with regular expressions.
- Command palette for files, tabs, commands and lines.
- Git blame, git changes in the gutter with Revert and in the sidebar, and the git branch in the top bar.
- Markdown preview with tables, task lists, front matter and Mermaid diagrams.
- CSV files as a table that you can sort and filter by its columns.
- Previews of calendars (.ics), mails (.eml) and RTF.
Look and settings
- Six color themes. Each theme has a light mode and a dark mode, and both have a high-contrast version.
- Zoom with a pinch, or with ⌘ and a scroll, for text, pictures, PDFs and diagrams.
- Custom keyboard shortcuts for all menu commands.
- Default app for the files that you select in Settings. Kiri never takes a file type by itself, and you can undo it.
- Accessibility: Kiri follows Reduce Motion, Reduce Transparency and Increase Contrast, and works with VoiceOver.
- Automatic updates with verified signatures. Crash reports and usage counts are anonymous, and each has a switch. See what Kiri collects.
Settings ▸ Shortcuts changes these keys, and gives keys to commands that have none. Help ▸ Keyboard Shortcuts (⌘?) lists all of them.
Files and tabs
Find and go to
Edit
View
Git
App
In the sidebar
Notes:
- These are the keys of a U.S. keyboard. On other layouts macOS moves some of them. For example, on a Swedish keyboard ⌘/ is ⌘´ and ⌘\ is ⌘'. The menus show the key that works. A key that you set does not move.
- If ⌘? opens the Help menu, the macOS shortcut "Show Help menu" is on. Select Keyboard Shortcuts in that menu, or turn the macOS shortcut off in System Settings ▸ Keyboard ▸ Keyboard Shortcuts ▸ App Shortcuts.
- All other commands are in the menus, and thus also in the palette. ⌃F2 moves the keyboard to the menu bar.
To install the kiri command, select Kiri ▸ Install Command Line Tool…. The command is a link from /usr/local/bin/kiri to a script in the app. macOS can ask for an administrator password. To make the link yourself:
sudo ln -sf /Applications/Kiri.app/Contents/Resources/kiri /usr/local/bin/kiri
Help ▸ Command Line Tool and kiri --help show the same information as this section.
kiri                        # open Kiri
kiri notes.md todo.txt      # open files as tabs in the front window
kiri src/main.swift:42:5    # open at line 42, column 5 (or only :42)
kiri ~/project              # open a folder in a new window with a sidebar
kiri myhost:/etc/hosts      # open a file on a host over SSH; ~/ is your home folder there
kiri me@myhost:~/site       # open a folder on a host, in a new window with a sidebar
kiri new.md                 # a file that does not exist opens empty, and a save creates it
kiri -n file.txt            # open in a new window
kiri -w file.txt            # wait until the tab is closed
kiri -- -odd-name.txt       # all text after -- is a path, also if it starts with -
kiri --version              # the version (-v); --help (-h) shows the help
To use Kiri as your editor:
export EDITOR="kiri -w"
git config --global core.editor "kiri -w"
If Kiri runs already, the command uses it. ARCHITECTURE.md describes how the script and the app communicate.
- reads standard input.
- Output that ends within one second opens in a new untitled tab. You can edit and save it.
- Output that continues opens in the read-only viewer for large files. Kiri follows it until the command ends or you press Ctrl+C.
git diff | kiri -                      # the diff in a new untitled tab
pbpaste | kiri -                       # the text of the clipboard
curl -s https://api.github.com/zen | kiri -
adb logcat | kiri -                    # the log of an Android device, live
tail -f /var/log/system.log | kiri -   # a log file, live
You need macOS 26, Xcode 26 or later, and XcodeGen.
brew install xcodegen
scripts/build.sh            # Release build in build/Kiri.app, ad-hoc signed
scripts/build.sh --install  # also copy it to /Applications
scripts/dmg.sh --build      # also pack it into build/Kiri-<version>.dmg
The first build downloads the Tree-sitter grammars. This is about 1.4 GB of git history and takes several minutes. SwiftPM keeps them in ~/Library/Caches/org.swift.swiftpm, so later builds start in seconds.
To develop, generate the project and open it in Xcode:
cd App && xcodegen && ../scripts/packages.sh lock && open Kiri.xcodeproj
- Generated files: Kiri.xcodeproj and Info.plist come from App/project.yml. They are not in git.
- Signing: set DEVELOPMENT_TEAM in App/project.yml for Xcode, or SIGN_IDENTITY for scripts/build.sh.
- Locked packages: App/Package.resolved and KiriKit/Package.resolved lock each Swift package to a commit. A build fails if it needs a different commit. Thus a moved version tag cannot change the build. After you change a version in App/project.yml or KiriKit/Package.swift, run scripts/packages.sh update, review the result and commit both files.
- Disk image: scripts/dmg.sh needs Python 3.10 or later. It installs a pinned dmgbuild into build/dmg-venv. --open mounts the result.
- Release: a version tag starts the release workflow on GitHub. See docs/RELEASING.md.
To run the unit tests, on macOS or Linux:
cd KiriKit && swift test
docs/TESTING.md describes all tests, also the self-tests that run in the app.
Kiri is free and open source, licensed under either of
- Apache License, Version 2.0 (LICENSE-APACHE or https://www.apache.org/licenses/LICENSE-2.0)
- MIT license (LICENSE-MIT or https://opensource.org/licenses/MIT)
at your option.
Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in Kiri by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
Nunito is licensed under the SIL Open Font License 1.1 (KiriKit/Sources/KiriKit/Fonts/OFL.txt). Tree-sitter grammars and queries are MIT licensed (KiriKit/Sources/KiriSyntax/Queries/LICENSES.txt).
