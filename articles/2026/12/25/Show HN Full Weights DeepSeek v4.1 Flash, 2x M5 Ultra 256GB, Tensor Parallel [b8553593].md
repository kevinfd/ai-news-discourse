---
id: "b8553593681eca3b"
title: "Show HN: \"Full Weights\" DeepSeek v4.1 Flash, 2x M5 Ultra 256GB, Tensor Parallel"
url: "https://github.com/cr0sh/leo-public"
link: "https://github.com/cr0sh/leo-public"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-25T16:15:17Z"
published_date: "2026-12-25"
collected_at: "2026-12-26T13:03:04Z"
authors: ["namjh"]
language: "en"
summary: "Leo serves DeepSeek-V4.1-Flash-1214 on two Mac Studio M5 Ultra (64-core GPU) connected by Thunderbolt 5 RDMA. It is a tensor-parallel inference server written in Rust on MLX, with its own Metal kernels, speculative decoding and an OpenAI-compatible HTTP API for text and images.\nIt supports this model on this hardware and nothing else. There are no prebuilt binaries: you build it from…"
tags: []
orgs: ["DeepSeek", "OpenAI", "Apple"]
topics: ["models & research", "chips & infrastructure"]
content_source: "fulltext"
word_count: 1196
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51050915"
score: 40
comments: 8
community: "Hacker News"
---

# Show HN: "Full Weights" DeepSeek v4.1 Flash, 2x M5 Ultra 256GB, Tensor Parallel

GitHub · namjh · 2026-12-25

Leo serves DeepSeek-V4.1-Flash-1214 on two Mac Studio M5 Ultra (64-core GPU) connected by Thunderbolt 5 RDMA. It is a tensor-parallel inference server written in Rust on MLX, with its own Metal kernels, speculative decoding and an OpenAI-compatible HTTP API for text and images.
It supports this model on this hardware and nothing else. There are no prebuilt binaries: you build it from source.
Measured on two Mac Studio M5 Ultra, each with a 64-core GPU and 256 GB of memory, on macOS 27.3 with the
system settings below and no power limit. Decode is measured with thinking on, temperature 1.0 and
top_p 1.0, speculative decoding included.
- One stream depends on the text: 113.0 on prose, 122.5 on code, 125.3 with 16.6K-token prompts.
- Eight streams are counted from the moment all of them decode until the first one ends.
- Prefill is the time the ranks compute. For 8K and 32K, part of the model's Engram tables was read from the SSD, as in normal use. Right after a restart, when almost none of them are in memory, an 8K prompt can take about 1 s longer.
- The builds measured are from the two days before this release. Methods and more numbers: docs/design.md section 6 and docs/ops.md section 8.
- Two Mac Studio M5 Ultra. Leo is developed and tested only on the model with the 64-core GPU and 256 GB of memory. The weights take 160 GB on each.
- Two Thunderbolt 5 cables between them. The examples use the ports en4 and en3.
- macOS 27 or later on both.
- SSD space: the download is 510 GB, on the first Mac only. Both Macs need another 203 GB or so for the Engram tables; on the first they are hard links into the download and take no extra space.
- On the Mac that builds: Xcode with the Metal toolchain (xcodebuild -downloadComponent MetalToolchain),
CMake and rustup. rust-toolchain.toml selects the Rust version. The other Mac
needs no compiler.
- On the Mac that downloads: the hf command.
The documentation calls the Macs host-a (rank 0: runs the HTTP server, holds the download) and host-b (rank 1: builds, and coordinates the two).
- Enable RDMA over Thunderbolt. Start each Mac in Recovery, open
Utilities → Terminal, run rdma_ctl enable and restart. Afterwards ibv_devices lists rdma_en4 and rdma_en3. See also
MLX's guide.
- Give each link an address on both Macs, one /30 network per cable: # host-a sudo ifconfig en4 alias 10.0.0.1/30 && sudo ifconfig en3 alias 10.0.1.1/30 # host-b sudo ifconfig en4 alias 10.0.0.2/30 && sudo ifconfig en3 alias 10.0.1.2/30
- Change two GPU memory settings on both: sudo sysctl iogpu.wired_limit_mb=237568 sudo sysctl iogpu.disable_wired_collector=1
- Set up SSH from host-b to host-a with a key and without a password prompt, over the en4 address. Connect once by hand
and accept the host key: Leo refuses unknown ones.
The test machines also never sleep: sudo pmset -a sleep 0 disksleep 0 displaysleep 0 powernap 0.
After a restart, the addresses from step 2 and both settings from step 3 are gone. Set them again, or let macOS apply the
settings at every start. For that, save this as /Library/LaunchDaemons/local.leo.sysctl.plist on both Macs:
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>local.leo.sysctl</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/sh</string>
    <string>-c</string>
    <string>for i in $(seq 60); do if /usr/sbin/sysctl iogpu.wired_limit_mb=237568 && /usr/sbin/sysctl iogpu.disable_wired_collector=1; then exit 0; fi; sleep 2; done; exit 1</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
</dict>
</plist>
Then load it once:
sudo chown root:wheel /Library/LaunchDaemons/local.leo.sysctl.plist
sudo chmod 644 /Library/LaunchDaemons/local.leo.sysctl.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/local.leo.sysctl.plisttools/install.sh
This builds MLX 0.33.0 and Leo from source and installs leo with its aliases leoctl, leo-rank and leo-shmd into
~/.cargo/bin, which must be on your PATH. The first build downloads the MLX sources and takes about 6 minutes on an M5
Ultra. --root DIR installs elsewhere.
mkdir -p ~/.config/leo && cp leo.example.toml ~/.config/leo/leo.toml
Set your host names, en4 addresses and SSH aliases in the two [[hosts]] entries, and lock_host to host-b's name.
Remove the [observability] section if you don't run Jaeger and ClickHouse. Then copy Leo and the configuration to host-a:
leoctl sync
Run it again after every change to the configuration and after every new build.
On host-a, download the pinned revision and create the two directories that leo.toml names:
REV=8108c1f477ea07125394e8be834696f6f9b13cfe
hf download deepseek-ai/DeepSeek-V4.1-Flash-1214 --revision $REV
SNAP=~/.cache/huggingface/hub/models--deepseek-ai--DeepSeek-V4.1-Flash-1214/snapshots/$REV
~/.cargo/bin/leo-shmd hf-plan --hf $SNAP --rank 0 --check
~/.cargo/bin/leo-shmd hf-plan --hf $SNAP --rank 1 --check
mkdir -p ~/models/engram-1214 && ln -L $SNAP/model-0004[78]-of-00048.safetensors ~/models/engram-1214/
~/.cargo/bin/leo-shmd hf-meta --hf $SNAP --out ~/models/flash-1214
ln -s ../engram-1214 ~/models/flash-1214/engram
On host-b, copy both directories; host-a is your SSH alias:
mkdir -p ~/models
rsync -a host-a:models/flash-1214/ ~/models/flash-1214/
rsync -a host-a:models/engram-1214/ ~/models/engram-1214/
docs/ops.md section 4 shows how to verify the checksums of the download and of the copy. Do that: Leo does not check the Engram tables when it runs.
Once, on a new installation, with no other Leo process running on either Mac:
leoctl epoch plan              # must report no blockers
leoctl epoch begin --frozen
This switches on the leases that keep two runs from using the Macs at the same time (docs/leases.md). Then load the weights and start the server, each in its own terminal:
leoctl hold --ttl 43200        # keeps the weights in memory for 12 hours; wait for "ready resident"
leoctl serve                   # wait for "ready http://127.0.0.1:18080/v1"
leoctl status shows what is running. leoctl stop --service stops the server, and leoctl request-release frees the
weights.
The API listens on host-b, on 127.0.0.1 only, and has no authentication.
curl http://127.0.0.1:18080/v1/chat/completions -H 'content-type: application/json' -d '{
  "model": "deepseek-v4.1-flash",
  "messages": [{"role": "user", "content": "Hello"}]
}'
It serves /v1/chat/completions, /v1/completions and /v1/models, streamed or not, with tool calls and with images as
base64 data: URLs. Prompts can have up to 1M tokens if enough memory is free; a text prompt of that length needs about
33 GB on each Mac beyond the weights. leoctl serve -- --no-vision starts without image input and saves about 6.5 GB.
- The full test suite does not run from a clone. Many tests of the model compare against recorded reference data and a
reduced test model of several GB, which are not published. They fail without them; they are not skipped. This also applies
to tools/check.sh, which docs/leases.md asks you to run before the first epoch begin.
- The history is not included. Short commit hashes in the documentation refer to the development repository.
Leo's own code is licensed under either the Apache License 2.0 or the MIT license, at your option.
Some directories contain or adapt other projects' code and keep those licenses. Each has a PROVENANCE.md with the source
and the changes:
- oMLX, Apache-2.0: kernels/omlx/, crates/leo-mlx-sys/cpp/omlx/, and the kernels
under kernels/leo/ and kernels/fused/ whose PROVENANCE.md names it
- MLX, MIT: downloaded and patched by the build; some kernels are based on it
- Pillow, MIT-CMU: the image resizing in crates/leo-vision/
- image-webp, MIT or Apache-2.0: third_party/image-webp/
The model's weights are not part of this repository. DeepSeek publishes them under the MIT license.
Unless you state otherwise, any contribution you intentionally submit for inclusion in Leo, as defined in the Apache-2.0 license, is dual licensed as above, without additional terms or conditions.
