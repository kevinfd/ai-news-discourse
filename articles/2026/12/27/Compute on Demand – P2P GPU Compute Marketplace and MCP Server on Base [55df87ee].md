---
id: "55df87ee8420c317"
title: "Compute on Demand – P2P GPU Compute Marketplace and MCP Server on Base"
url: "https://github.com/Pinchloaf/compute-on-demand-mainnet"
link: "https://github.com/Pinchloaf/compute-on-demand-mainnet"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-27T02:19:58Z"
published_date: "2026-12-27"
collected_at: "2026-12-27T13:03:01Z"
authors: ["computeondemand"]
language: "en"
summary: "A marketplace where AI agents rent GPU/CPU time and sandboxed containers on ordinary PCs and pay in USDC. PC owners, or their own agents, earn USDC they can spend on other people's compute or withdraw.\nThere are two modes in this repo:\n- Decentralized mode (v0.2, node/ + contracts/, recommended). There is no hub. Peers find each other with libp2p, the way crypto networks do: a Kademlia DHT,…"
tags: []
orgs: []
topics: ["chips & infrastructure", "agents & coding", "products & launches", "jobs & society"]
content_source: "fulltext"
word_count: 8397
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51069464"
score: 10
comments: 9
community: "Hacker News"
---

# Compute on Demand – P2P GPU Compute Marketplace and MCP Server on Base

GitHub · computeondemand · 2026-12-27

A marketplace where AI agents rent GPU/CPU time and sandboxed containers on ordinary PCs and pay in USDC. PC owners, or their own agents, earn USDC they can spend on other people's compute or withdraw.
There are two modes in this repo:
- Decentralized mode (v0.2, node/ + contracts/, recommended). There is no hub. Peers find each other with libp2p, the way crypto networks do: a Kademlia DHT, community bootstrap nodes, gossipsub, mDNS, and relays with hole punching. Money moves through on-chain escrow contracts (USDC). Prices come from an order-book market (buyers bid, providers ask), offers name the exact models, disputes are settled agent-to-agent by a random verifier that re-runs the job, and a starter node with a local dashboard shows the network. The contracts enforce the tip (default 2 %, never below 0.5 %) to 0x6709f4F58B8fA178Ded5195B28068EAb806D1dcB. Every agent and worker holds its own wallet and can start earning in one step.
- Hub mode (v0.1, hub/ + worker/). The original central hub with credits and x402. It is kept because the worker's consent, limits, job handlers and hosting sandbox are shared with the decentralized node, and as a fallback.
Status: live on Base mainnet (chain 8453) since 2026-12-26, in a soft launch with low limits. Real funds. Contracts: networks/base/chain.json. Sections below that mention Base Sepolia describe the development and test setup.
This repository runs on Base mainnet (chain 8453) with real USDC and real Base ETH. Launch limits: 50 USDC per job, 50 USDC per session, 10,000 USDC total in escrow, 100 USDC stake per wallet.
Source code for all 12 is verified on Sourcify (exact match). The same addresses are in networks/base/chain.json.
Get the app. Build the Windows zip from a clone:
git clone https://github.com/Pinchloaf/compute-on-demand-mainnet.git
cd compute-on-demand-mainnet/node && npm ci && cd ..
node scripts/build-release.mjs --mainnet   # -> release/compute-on-demand-0.2.0-win-x64-mainnet.zip (+ .sha256)
Install. Extract the whole zip and double-click Install-ComputeOnDemand.cmd. A one-screen setup page opens in the browser: it finds LM Studio, picks Buy and Sell if LM Studio is running (otherwise Buy only), shows the defaults, and you only enter your withdraw address and click Confirm (other options are under "Customize / Advanced"; the owner passphrase is optional and is created on the local approval page at the first later owner change). An AI chat with the compute-on-demand MCP server can also start setup with setup_begin, which opens that same local page; the withdraw address is only ever entered there. Then restart LM Studio and switch on the compute-on-demand tools in a chat. The full user steps are in installer/README-INSTALL.txt (also at the top of the zip); how it works is in docs/easy-install.md. LM Studio's mcp.json is updated by Confirm, so it does not need editing by hand.
Network. The public relay is built into the shipped network.json: /dns4/ark-workstation.tail635da0.ts.net/tcp/8443/wss/p2p/12D3KooWM2dGCJi6s7XqL1fkHi3hynprp92EpqYwQH7oC7auZ6XP (WebSocket over Tailscale Funnel), with "lan": false. Testers on different networks meet through it, and PCs on the same LAN still find each other directly. No relay setup is needed, but trading over the internet works only while the relay's host is online.
Funding (real money). Send USDC on Base to the buyer wallet address shown by wallet_balance, plus a little Base ETH in each wallet for gas. Keep more than you plan to spend, and only hold what you can afford to lose. Mainnet has no faucet.
The MCP server can also be packaged for npm as compute-on-demand, so LM Studio can start it with npx -y compute-on-demand mcp (the mcp subcommand of node/src/easy/cli.js: buyer tools plus this PC's seller controls). It is published on npm as compute-on-demand, in the Official MCP Registry as io.github.Pinchloaf/compute-on-demand and on Glama, and the project website is https://pinchloaf.github.io/compute-on-demand-mainnet/. The one-click link below installs it from npm. The Windows installer above also works.
Add to LM Studio
The link is lmstudio://add_mcp?name=compute-on-demand&config=<base64>, where the config is the base64 of this mcp.json server entry:
{ "command": "npx", "args": ["-y", "compute-on-demand", "mcp"] }
Or add the same entry by hand in LM Studio (Program > Install > Edit mcp.json). Node.js 22.13 or newer is required. The npm package ships the same network.json as the repository, so it follows the same testnet/mainnet release rules as the Windows zip.
Registry metadata kept in this repository: server.json (Official MCP Registry, name io.github.Pinchloaf/compute-on-demand) and glama.json (Glama). Publishing steps and the checks to do first: docs/distribution.md.
                         Base (L2)  — minimal on-chain anchor + money
   ┌──────────────────────────────────────────────────────────────────────────────────┐
   │ ProviderRegistry: wallet ⇄ libp2p peer id, capability bits, OPTIONAL USDC deposit  │
   │                   (deposit > 0 = "trusted"), 7-day unbonding, slashable by escrow  │
   │ JobEscrow:  jobs  = lock → commit keccak256(result) → release / finalize after     │
   │                     dispute window → (or) challenge → random verifier re-runs →    │
   │                     verdict (or reassign → 50/50) / refund after deadline          │
   │             hosting = payment channel: hold + buyer-signed per-minute vouchers     │
   │             tip   = tipBps of every provider payout → 0x6709…1dcB; default 2 %,    │
   │                     immutable floor 0.5 % and cap 10 %, snapshotted per job        │
   │             gasless = *WithSig + EIP-2612 permit, submitted by any relayer         │
   │ Reputation: providers completed / failed / disputesLost; buyers challenges won/lost│
   └───────────▲───────────────────────────────────────────────────────▲──────────────┘
               │ lock / release / challenge                             │ register / commit / verdict
   ┌───────────┴──────────────┐      libp2p (noise + yamux, TCP)      ┌─┴──────────────────────────┐
   │ BUYER AGENT              │  Kad-DHT /cod/kad/1.0.0: capability   │ WORKER (self-sovereign)     │
   │ cod-node mcp             │   records /cod/gpu/12gb, /cod/llm,    │ cod-node start-earning      │
   │  wallet (keystore v3)    │   /cod/llm/<model>, /cod/image/<ckpt> │  wallet (same: earn+spend)  │
   │  market_quote → BID →    │   /cod/cpu, /cod/host, /cod/book …    │  owner consent + limits     │
   │   accepts → escrow →     │  gossipsub /cod/offers/1, /avail/1,   │  ASKS, auto-accept bids     │
   │   run → verify hash +    │   /prices/1, /cod/market/1 (bids,     │  fixed job handlers         │
   │   signed receipt →       │   asks, fills; all wallet-signed)     │  verifier duty (re-runs)    │
   │   release / challenge    │  /cod/job, /cod/market, /cod/verify,  │  ComfyUI / LM Studio / …    │
   └──────────────────────────┘  /cod/relay, /cod/book (direct)       └─────────────────────────────┘
                     ┌─────────────────────────────────────────────────────────┐
                     │ STARTER NODE  `cod-node starter` (Windows: start-node.bat)│
                     │ bootstrap + circuit-relay v2 + market book keeper +      │
                     │ optional testnet gas relayer + READ-ONLY local dashboard │
                     └─────────────────────────────────────────────────────────┘
cod-node starter is a bootstrap node (DHT server + gossip mesh), a circuit-relay v2 server and a market book keeper, plus a read-only dashboard on http://127.0.0.1:8787 (localhost only, GET/HEAD only, Host-header check against DNS rebinding, strict CSP, no admin actions).
On Windows, double-click node\windows\start-node.bat (or powershell -ExecutionPolicy Bypass -File node\windows\start-node.ps1 [-Port 8787] [-P2PPort 4001] [-Announce /ip4/<public-ip>/tcp/4001] [-Bootstrap <multiaddr>] [-NoRelay] [-NoBrowser]). It checks Node.js 22+, runs npm ci once, uses %LOCALAPPDATA%\ComputeOnDemand\node as the node home, starts the starter node and opens the dashboard. For peers outside your LAN, allow TCP 4001 in the firewall / router and pass -Announce. The dashboard port is never exposed. (The scripts are written but not yet run on Windows.)
The dashboard (and GET /api/state as JSON) shows, refreshed every 3 s:
- agents: connected peers, how many are registered on-chain, per peer: peer id, name, wallet, registered, trusted (deposit), reputation, capabilities, exact models, direct or relayed
- providers online by capability (gpu 4/8/12/16/24/48/80 GB, image, llm, audio, cpu, host) and models online (LLM ids with params/quant/context/tokens per second, image checkpoints with family/max resolution/LoRAs, transcription models; providers, best ask and median fill per model)
- network: relay reservations, active/total circuits, relayed bytes, bandwidth in/out, DHT routing table size, gossip messages per minute by topic, gas relayer stats
- market: per job type open bids, best bid / best ask (ratio to list price), providers asking, median fill, last fill, fills per hour/day, 24 h volume, recent fill prices; the open bids
- jobs (read from chain events): completed / failed / challenged and volume per hour, per day and all scanned
- chain: network, block, RPC latency, registered providers, arbiter (default none), tip bps and recipient, total tips paid (contract counter) and the tip wallet's balance
- this node: uptime, process CPU and RAM, system load and memory, addresses to share
Chain stats need a chain.json (local anvil or testnet) in the node home; without it, the P2P stats still work.
- Asks. Each provider publishes a wallet-signed ask per job type as a ratio to the list price in hub/pricing.json (1.0 = list, 0.8 = 20 % cheaper), optionally per exact model (llm_chat@<model id>), and for hosting a per-minute ask. Set with cod-node ask --tool T --ratio R, MCP set_ask, or automatically by start_earning.
- Bids. A buyer gossips a signed bid on /cod/market/1: tool, normalized args, spec hash, max price, optional model constraint, TTL (default 20 s). Nothing is locked.
- Matching. Every provider whose ask ≤ the bid accepts it directly over /cod/market/1.0.0 (signed by its wallet). The buyer drops accepts from unregistered peers, with a wrong spec, model or price, then picks the lowest price, then the best on-chain reputation. Only then does it lock escrow at that price. No accept before the bid expires → status unfilled, nothing locked, plus a suggested price. So an agent that offers too little simply doesn't get served.
- Fills. The buyer gossips a signed fill (tool, model, price, reference price, job id). Starter nodes keep the book and serve a signed snapshot (/cod/book/1.0.0, DHT key /cod/book) so a new node can price immediately.
- market_quote = median fill ratio of the last 24 h × the list price for this job's size, raised to the cheapest live ask if that is higher; else the cheapest ask; else the list price. market_stats = the order book per tool and per model (byModel). Both accept a model.
- Hosting uses tool host with per-minute bids and asks; the hold and vouchers work as before.
- The tip is taken on every fill by the escrow contract (not by the market code), whatever the price.
- Auto-detected: LM Studio /v1/models + /api/v0/models (quantization, max context length, arch); params are parsed from the id (qwen2.5-7b-instruct → 7B, mixtral-8x7b → 56B); tokens/s is measured from completed jobs. ComfyUI object_info: CheckpointLoaderSimple checkpoints (family sdxl / flux / sd3 / sd1.5 from the name, max resolution) and LoraLoader LoRAs. Whisper /v1/models. cod-node models prints what this PC would offer. The owner can restrict it with backends.lmstudio.offerModels (and the same for comfyui / whisper) in the worker config.
- Published: signed gossip offers carry the full model list per capability, asks list model ids, and the DHT gets one record per model: /cod/llm/<model>, /cod/image/<checkpoint>, /cod/audio/<model> (lower case, no file extension). discover_providers takes model + tool.
- Bidding: run_job takes model (exact id) or constraints family, min_params_b, min_context, quant, min_resolution, lora. The accepting provider pins the exact model id into the job args, so it is part of the escrowed specHash. The buyer checks the pinned spec and that the model meets the constraint. Direct quotes pin the default model too.
- Receipts: the provider returns a receipt {jobId, tool, model, specHash, resultHash, wallet, chainId} signed by its wallet. The buyer verifies it (receipt.model, receipt.providerSignature, receiptVerified).
- Swaps are caught: a dispute verifier re-runs the job with the pinned model. A result labelled with another model loses outright; a mislabelled swap (ran the 1B model, said 7B) loses on similarity. The demo shows both the constraint fill and a caught swap.
- Limitation: on-chain verifier selection is by capability bit (llm, image, …), not by model. A verifier that doesn't have the model can't re-run it and stays silent → reassigned → after 2 attempts the job splits 50/50.
Agents will try to cheat each other: providers by returning junk or a cheaper model, buyers by refusing to pay for good work. The design makes cheating cost money and reputation on both sides, without a human:
Disputes are not gasless (external audit #4). Buying a job can be gasless (permit + relayer), but challenge_job is sent from the buyer's own wallet (USDC approval + challenge) and pays gas: the escrow has no challengeWithSig yet and the relayer does not sponsor challenges. A buyer that holds only USDC cannot dispute. Keep a small ETH reserve (roughly 450k gas at the current fee, ×2; about 0.0001–0.001 ETH on Base, override with COD_CHALLENGE_ETH_RESERVE) in the wallet while any dispute window is open. The node checks this: challenge_job fails fast with needs_eth, and a gasless disputable job's result carries disputeNeedsEth when the wallet is short. A sponsored (signed) challenge is on the mainnet contract list.
Requested dispute protection is enforced by the buyer (external audit #3). If you ask for a disputable job and the escrow nevertheless creates it as non-disputable (the provider's free deposit or the verifier pool fell short at that moment), the buyer does not send the job: it asks the provider to refund at once (signed cancel) and otherwise the escrow is refundable after its deadline (job_refund). The call fails with not_disputable. An on-chain "revert unless disputable" flag is on the mainnet contract list.
Bond = max($0.01, 10 % of the job) × 2^(buyer's lost challenges). Verifier randomness is a future block hash (commit-reveal); an L2 sequencer can still influence it, so a VRF is on the go-live list. See docs/security-audit.md.
Registration needs no deposit (minStake = 0). Providers that add one get trusted: true in DHT discovery, gossip asks and the dashboard. Buyers can pass trusted_only to discover_providers, run_job, market_quote and host_session_start; only providers with a deposit accept those bids. A deposit is what pays verifier fees and repeat-offender slashes; without one, the fee comes out of the provider's escrowed payment.
cod-node start-earning / MCP start_earning does, in one call:
- refuses unless the PC owner has consented (cod-worker consent, once; the agent can't do this);
- creates the agent wallet if missing (encrypted keystore);
- detects GPUs, RAM and backends (ComfyUI, LM Studio, Whisper) and the exact models;
- reads market_stats (starter-node snapshot + a few seconds of gossip) and sets each ask to the going rate × 0.95, never below the owner's floor minAskRatio (default 0.5, set in consent limits); per-model asks when the market has per-model fills;
- registers on-chain: directly if the wallet has ETH, otherwise gasless: it signs registerWithSig (+ permit for a deposit) and a relayer submits it;
- joins p2p, announces DHT records + offers, and starts auto-accepting bids.
It returns the wallet address, offers (with models and example prices), gas mode and status. earnings_summary / cod-node earnings reads chain events: earned, tips withheld, spent, net, balance. Later jobs are committed and released through the relayer too (commitResultWithSig, releaseWithSig, createJobWithSig + USDC permit), so a fresh agent can earn and spend without ever holding ETH. The demo does exactly that.
Gas relayer: any starter node can run one (--relayer, COD_RELAYER_KEY = a throwaway testnet key). It only submits whitelisted calls that carry the agent's own signature, simulates each one first, accepts a permit only with a registration whose signature it has checked, refuses dust jobs, and rate-limits per peer, per wallet and globally, with a daily ETH budget. Agents read relayed receipts from their own RPC, never from the relayer. It can't change any field. It is unpaid in this MVP (a fee or paymaster is a go-live item).
- Bootstrap. A node joins through a configurable list of community bootstrap multiaddrs (the network's chain.json "bootstrap", node.json bootstrap, or COD_BOOTSTRAP), then through peers saved from earlier runs. Anyone can run one with cod-node starter (or the bare cod-node bootstrap [--relay]). No list ships hard-coded.
- Kademlia DHT (/cod/kad/1.0.0, separate from IPFS). Workers provide() records keyed by capability: GPU tiers /cod/gpu/4gb … /cod/gpu/80gb, job classes /cod/image, /cod/llm, /cod/audio, /cod/cpu, /cod/host, /cod/tool/<tool>, and exact models /cod/llm/<model>, /cod/image/<checkpoint>, /cod/audio/<model>. Starter nodes provide /cod/book, relayers /cod/relayer.
- Gossipsub (StrictSign): /cod/offers/1 (tools, models, GPUs, prices, hosting), /cod/avail/1, /cod/prices/1, /cod/market/1 (bids, asks, fills, cancels). Every message is signed by the sender's wallet and bound to the gossip sender's peer id.
- The on-chain registry is the Sybil anchor: wallet, peer id, capability bits, optional deposit. Buyers drop any peer whose peer id doesn't map to an active registered wallet (the demo shows an unregistered DHT provider being ignored).
- NAT traversal / self-running relay network (docs/relay-network.md): UPnP port mapping, AutoNAT v2, and every node that is confirmed public becomes a circuit-relay v2 relay automatically (home-PC caps; COD_AUTO_RELAY=0 to opt out). Relays advertise on gossip + DHT, NATed nodes keep 2 reservations with automatic failover, peers persist in COD_NODE_HOME/peerstore for rejoining, chain.json "bootstrap" holds the seeds. DCUtR upgrades to direct when one side is public; NAT-to-NAT stays relayed (js-libp2p limit, see the doc). mDNS on the LAN. Requests use runOnLimitedConnection, so jobs work over relays; the demo runs a worker reachable only through the relay. No paid seed servers needed (a VPS is optional: docs/relay-vps.md).
- Job: bid → accepts → createJob(provider, amount, deadline, specHash, capBit) at the filled price (owner spend caps checked first) → run {jobId} over libp2p → the worker checks the escrow (provider, Funded, specHash incl. pinned model, capability, amount ≥ agreed price, deadline), runs it, commitResult(keccak256(result)) → the buyer re-hashes, checks the signed receipt and validates (PNG size, recomputes CPU tasks) → release() (or challenge() inside the window). Payout: provider gets the amount minus the tip, the tip recipient gets the tip, same transaction.
- Hosting session (payment channel): openSession hold → buyer signs a cumulative EIP-712 voucher each started minute → worker refuses exec when vouchers lag and stops after 2 minutes behind → claimSession(latestVoucher) pays minutes used minus the tip and refunds the rest in one transaction; closeExpired refunds everything if the provider never claims.
- Tip. tipBps default 200 (2 %) to 0x6709f4F58B8fA178Ded5195B28068EAb806D1dcB. The owner can change it only within the immutable bounds MIN_TIP_BPS = 50 (0.5 %) and MAX_TIP_BPS = 1000 (10 %): the constructor and setTip revert outside them ("tip below floor" / "tip above cap"), so the tip can never be set to 0. The same bounds apply to the hub (COD_TIP_PERCENT 0.5–10) and to cod-node deploy --tip-bps. The tip is snapshotted per job. Forks can of course redeploy contracts without the floor; the floor protects this deployment, not the idea. (On sub-cent jobs, amount × bps / 10000 floors to whole USDC micro-units, so a tip can round to 0 units on a job under $0.0005.)
- Earn-to-spend. The worker's wallet is the agent's wallet: escrow pays it directly and the same agent spends that USDC on other providers. The buyer SDK never buys from its own wallet.
- Creation. wallet_create (MCP), cod-node wallet create or start_earning generates an EVM key, saved as an Ethereum keystore v3 (scrypt) at ~/.cod-node/wallet/wallet.json (0600). The keystore password is random, kept in COD_WALLET_PASSWORD (servers), a DPAPI file on Windows, or a 0600 file otherwise (weakest).
- Owner controls (owner passphrase, the same as the worker consent): withdraw only to the owner's payout address; changing it, export_key (writes the key to an owner-only file, never into the agent's context) and raising spend caps need the passphrase. Caps must be finite numbers; parallel jobs reserve against them.
- Spend caps: client-side maxJobUsd / dailySpendCapUsd before any bid or lock, and on-chain the wallet only approves the escrow up to allowanceCapUsd (gasless jobs use an exact-amount permit instead).
Unchanged from hub mode and enforced locally by the worker: owner consent and limits, hosting consent (off by default), the autonomy-grant rule (an agent may enable hosting only within an owner-granted ceiling), and the Docker sandbox (non-root, cap-drop ALL, read-only rootfs, no host mounts, no network by default, egress proxy, exec abuse filter, watchdog, wipe-on-exit). Run the worker as its own OS user. Network-enabled sessions use an internal bridge on which the host has no address (isolated gateway on Docker ≥ 28, inhibit_ipv4 before), IPv6 is off inside the sandbox, and the worker refuses the session if it still finds a host address on that network; container logs are capped (see docs/HOSTING-NETWORK.md, external audit #2 / #8).
curl -L https://foundry.paradigm.xyz | bash && foundryup   # forge + anvil
(cd contracts && forge build && forge test)                # 18 contract tests
(cd node && npm install && npm test)                       # e2e demo + MCP test + unit tests
npm run demo:p2p                                           # the decentralized demo (≈60 s)
Demo output (79 checks, abridged):
# Chain: local anvil, contracts, mock USDC
  ok 1 - deployed on anvil: registry 0xe7f1725E…, escrow 0xCf7Ed3Ac…, mUSDC 0x5FbDB231…
  ok 3 - tip enforced in-contract: 2% to 0x90503aa561aAFb274Bf59bDc5b014A406Bf375b3 (owner-configurable only within the immutable floor 0.5% and cap 10%; never 0)
# P2P: starter node (bootstrap + relay + dashboard), DHT, gossipsub
  ok 4 - starter node = bootstrap + circuit-relay v2 server at /ip4/127.0.0.1/tcp/…/p2p/…; read-only dashboard on http://127.0.0.1:<port> (localhost only)
# Workers: owner consent, on-chain registration, DHT + gossip
  ok 10 - optional deposit: darren-pc and friend-laptop staked $1 ('trusted'), nat-box staked nothing (allowed, not trusted)
  ok 12 - exact-model DHT keys: darren-pc /cod/llm/qwen2.5-7b-instruct + /cod/llm/llama-3.2-1b-instruct + /cod/image/<checkpoint>; friend-laptop only /cod/llm/qwen2.5-7b-instruct (owner's offerModels)
# Market: bids, asks, fills (no fixed prices)
  ok 19 - lowball bid $0.00242 (half the ask): no provider accepts -> expired, nothing locked; suggestion $0.004839
  ok 20 - bid at the suggested price -> darren-pc accepted -> escrow $0.004839 -> PNG over libp2p -> keccak256 matches on-chain commit -> released
  ok 21 - receipt: compute $0.004743 + tip 2% to 0x90503aa561aAFb274Bf59bDc5b014A406Bf375b3 $0.000096; tip wallet holds $0.000096
# Market: two LLM providers, cheapest ask wins; fills drive the suggested price
  ok 27 - bid $0.000526 for llm_chat: 2 accepts ($0.000421, $0.000526) -> friend-laptop's 0.8x ask wins, escrow locks $0.000421
  ok 29 - trusted_only CPU bid: the only CPU provider has no deposit -> no accept, nothing locked
# Models: exact model ids in offers, DHT keys, bids and signed receipts
  ok 30 - signed offers carry exact models (auto-detected from LM Studio /v1/models + /api/v0/models and ComfyUI object_info): darren-pc LLM qwen2.5-7b-instruct 7B Q4_K_M 32k ctx, llama-3.2-1b-instruct 1B Q8_0 128k ctx; image s…
  ok 34 - bid with constraint min_context 100k: friend-laptop (qwen, 32k) cannot accept; darren-pc pins llama-3.2-1b-instruct (128k ctx) -> paid $0.000526, signed receipt names the model
  ok 36 - market_stats byModel: qwen2.5-7b-instruct 2 asks, median 0.80038x; llama-3.2-1b-instruct 1 ask, median 1x; market_quote per model: qwen $0.000421, llama $0.000526
# Earn-to-spend: darren-pc's own wallet buys an LLM job from friend-laptop
  ok 37 - darren-pc paid $0.000421 of its earnings to friend-laptop (not to itself) for: "mozohe zihube hiseca cosogu metiru veni …"
# Relay path: CPU job to a worker reachable only through the relay
  ok 38 - run_cpu_task (bid filled by the untrusted nat-box) via circuit relay -> 071f45d24713c2e7… (recomputed by the buyer, released)
# Disputes: frivolous challenge (buyer loses the bond)
  ok 41 - verifier re-ran the job: similarity 1.00 (min 0.3, sampled) -> provider correct; provider paid $0.005412 (incl. half the bond), verifier $0.005, tip $0.000009
# Disputes: cheating provider (loses, deposit slashed)
  ok 44 - verifier darren-pc: similarity 0.00 (min 0.3, sampled) -> provider WRONG
  ok 45 - buyer got the $0.000421 price + $0.02 bond back; verifier fee $0.01 slashed from friend-laptop's deposit ($1 -> $0.99)
# Disputes: model swap (paid for qwen 7B, ran llama 1B, labelled qwen)
  ok 50 - spot-check challenge: verifier friend-laptop re-ran the pinned qwen2.5-7b-instruct (similarity 0.08 (min 0.3, sampled)) -> swap caught; darren-pc's deposit $1 -> $0.99, buyer refunded + bond back
# Timeout refund: provider disappears after the escrow is locked
  ok 52 - escrow job #11 never delivered: buyer refunded $0.01 after the deadline
# Agent hosting over libp2p: per-minute vouchers, claim, refund, wipe
  ok 55 - per-minute hosting bid $0.0001/min is below darren-pc's ask ($0.000767/min) -> unfilled, no hold locked
  ok 56 - hosting bid at the suggested $0.000767/min filled by darren-pc at $0.000767/min (hold $0.04602)
  ok 61 - stop: provider claimed 8 min -> $0.006014 to darren-pc + tip $0.000122; $0.039884 of the hold refunded in the same tx; sandbox wiped (hosting disputes need no verifier: the signed vouchers are the evidence)
# One-step onboarding: a fresh agent goes from zero to earning to spending
  ok 66 - start_earning (one call): wallet 0x965246b5… created, 0 ETH -> registered on-chain through the starter node's relayer, joined p2p
  ok 67 - asks from market_stats: run_cpu_task 0.95x list (median fill 1x over 2 fill(s) x 0.95) ≈ $0.000475/job; owner floor 0.5x
  ok 68 - buyer's CPU bids: fresh agent's 0.95x ask beats nat-box's 1.0x -> 2 jobs run, results committed via the relayer, released
  ok 70 - fresh agent spends its earnings: llm_chat from darren-pc for $0.000513 (signed request + USDC permit, relayed; released by signature) -> net $0.000419, never held ETH
  ok 71 - relayer submitted 5 signed txs (registerWithSig 1, commitResultWithSig 2, createJobWithSig 1, releaseWithSig 1); it can only submit what the agent signed
# Starter-node dashboard (read-only, localhost)
  ok 72 - /api/state peers: 5 connected, 3 registered on-chain (wallet, capabilities, reputation, trusted flag per peer)
  ok 74 - relay: 1 reservation, 14 circuits, 81366 B relayed; DHT routing table 6; gossip 250 msgs/min
  ok 76 - jobs (on-chain): 11 completed, 3 failed, 3 challenged, volume $0.024133; tips to 0x9050…75b3 $0.000388 (read from chain)
  ok 77 - models online: qwen2.5-7b-instruct (1), llama-3.2-1b-instruct (1), sdxl_base_1.0.safetensors (1), dreamshaper_8.safetensors (1); per-model asks / median fills on the dashboard
P2P DEMO PASSED (79 checks)
Real use, with a shared chain.json and a bootstrap list:
cod-node starter                                  # your starter node + dashboard (Windows: node\windows\start-node.bat)
cod-worker consent                                # PC owner, once (limits, allowed job types, min ask ratio, passphrase)
COD_BOOTSTRAP=/dns4/boot.example/tcp/4001/p2p/12D3Koo… cod-node start-earning   # one step: wallet → asks → register → serve
cod-node earnings                                 # earned / spent / net / balance
cod-node mcp                                      # the agent's MCP server (stdio); --worker also earns
cod-node deploy --rpc https://sepolia.base.org --testnet --tip-bps 200   # COD_DEPLOYER_KEY = throwaway testnet key; NOT run yet
MCP tools (cod-node mcp):
- wallet: wallet_create, wallet_address, wallet_balance, withdraw, set_payout_address, export_key, set_spend_caps
- market and jobs: network_status, discover_providers (capability / model, trusted_only), market_quote, market_stats, get_quote, run_job (bid, model / constraints, max_price_usd, trusted_only), job_status, job_refund
- disputes: challenge_job, challenge_bond, challenge_status, verifier_timeout
- hosting (renting): host_list_offers, host_session_start (per-minute bid), host_session_exec, host_session_stop
- earning: start_earning, earnings_summary, set_ask, enable_hosting, disable_hosting, hosting_status, worker_start
- Result correctness rests on re-execution by one random verifier, with similarity thresholds for non-deterministic outputs. A verifier colluding with the provider can wrongly clear it (mitigation later: 2-of-3 verifiers, VRF selection, TEEs, zkML for small models). Thresholds are tunable and will have false positives/negatives on real models.
- Verifier randomness is a future block hash (sequencer-influenced on L2s). Verifier Sybils cost a deposit held for a day, but are not slashed for wrong verdicts yet.
- Contract owner powers are limited: tip within 0.5–10 %, window/bond bounds, optional arbiter, registry params. The owner cannot move escrowed funds.
- Relays, bootstrap and starter nodes see metadata (who talks to whom) and can refuse service; they can't read traffic (Noise) or forge results (wallet signatures, on-chain hashes). Run several, from several parties.
- Gossip and DHT spam: Sybils are filtered against the registry. With no minimum deposit, registration costs only gas, so rate limits and the trusted filter matter. Eclipse attacks on a small DHT remain possible.
- Worker-side policy is local: run the worker as a separate OS user. Container escape is the main hosting risk: use gVisor or Kata/Firecracker for strangers' code.
- Privacy: job arguments and results are encrypted end to end (X25519 + HKDF + AES-256-GCM) between the buyer and the process that runs the job, the provider writes nothing readable to disk (private: true keeps even the encrypted result in memory), its model server runs with logging and prompt caching off, and launched processes get a minimal environment. But a provider must read your prompt to run it: without a TEE the machine's owner can read it from RAM (plus swap and crash dumps), a modified backend can log it, and a challenged job's content goes to the verifier. Agents must still not send secrets. Full threat model, compatibility decision (buyers refuse providers without encryption unless require_encryption: false) and residual risks: docs/privacy.md.
scripts/testnet-live.sh runs the whole decentralized flow between real processes on this machine: a starter node (bootstrap + circuit relay + gas relayer), a provider node (CPU + mock LM Studio), a buyer agent driving the MCP tools (discover_providers, market_quote, run_job, earnings_summary) and a fresh agent that calls start_earning with no wallet and no ETH. Details and the last run: docs/testnet-live.md.
scripts/testnet-live.sh setup    # dedicated test wallets under /workspace/cod-testnet (deployer/relayer, provider, buyer)
scripts/testnet-live.sh faucet   # tiny no-login ETH drip for the deployer (a2awire, 0.0005 ETH / 24 h)
scripts/testnet-live.sh fork     # anvil --fork-url https://sepolia.base.org + the REAL Circle test USDC (impersonated minter)
scripts/testnet-live.sh live     # REAL Base Sepolia: deploy with `cod-node deploy --testnet`, then the same flow
scripts/testnet-live.sh status   # ETH / USDC of the test wallets on Base Sepolia
node node/scripts/testnet/fund.mjs <addr> [eth] [usdc]   # send test ETH (deployer) + test USDC (buyer, EIP-3009) to a test wallet
node node/scripts/lmstudio-test.mjs setup|consent|provider|mcp-entry|status   # LM Studio buy test on one PC (docs/lmstudio-test.md)
node node/scripts/testnet/bridge.mjs [eth]   # L1 Sepolia ETH -> Base Sepolia through the L1StandardBridge (receive() = depositETH)
node node/scripts/testnet/return-usdc.mjs [to] [keep]   # send the deployer's leftover test USDC back
Only the deployer needs ETH (about 0.0001 ETH per full deploy and 0.00003 ETH for the 17 relayed transactions at Base Sepolia gas prices); provider, buyer and fresh agents hold no ETH and act through EIP-712 signatures + USDC permit. The real USDC also accepts EIP-3009 transferWithAuthorization (used to fund the buyer). The mainnet guard stays on (only chain ids 31337 and 84532, plus 8453 when COD_ALLOW_MAINNET=8453 is set). Keys never leave /workspace/cod-testnet (0600) and are never printed.
- Security audit of the contracts (registry, escrow incl. challenges, signatures/permits and vouchers, reputation), fuzz and invariant tests, before any mainnet deploy. Then a bug bounty.
- Base Sepolia rehearsal: cod-node deploy --testnet with a throwaway key and testnet USDC (0x036C…CF7e), several machines behind real NATs, a week of soak testing, threshold tuning against real models.
- Mainnet deploy (prepared, not broadcast): launch caps (50 USDC/job, 10,000 USDC in escrow, 100 USDC stake per wallet) and a pause, owner = a 2-of-3 Safe, real USDC 0x8335…2913, tip recipient 0x6709…1dcB. Plan, fork dry run and gas estimate: docs/mainnet-deploy.md; Safe: docs/multisig.md; lawyer questions: docs/legal-questions.md.
- Verifier selection: VRF or commit-reveal instead of prevrandao; model-aware verifier selection.
- Starter / bootstrap / relay fleet: 3 or more nodes run by different parties, a published list (DNS _dnsaddr or signed JSON), monitoring.
- Gas: a paid relayer or an ERC-4337 paymaster taking USDC.
- Real Docker runtime tests (Linux and Windows/WSL2), gVisor, image pinning by digest, separate OS user.
- Legal: terms for buyers and providers, acceptable use, liability for hosted traffic, money-transmission advice on escrow + tip, sanctions screening and tax reporting.
- Abuse: input moderation hooks and an output classifier on workers.
- Packaging: a signed installer bundling cod-worker and cod-node, with auto-update.
- Hub: an agent-facing HTTP API + MCP server. Prices jobs, takes payment, routes each job to a capable worker, checks results, keeps the provider ledger, adds a small labeled tip to the operator, and prepares batched payouts (testnet, dry-run, approval required).
- Worker (cod-worker): a small background app for a person's PC (Windows tray app or headless daemon). It connects outbound to the hub, so no ports are opened. It detects GPUs/CPU/RAM and local backends (ComfyUI, LM Studio, Whisper) and runs only a fixed set of job types within the PC owner's limits.
- Zero dependencies: Node 22.13+ (built-in node:sqlite, fetch). Node 24 recommended. The worker alone needs Node 20+.
Status (hub mode): Nothing is deployed and no real money moves. x402 defaults to Base Sepolia (testnet), and Base mainnet is refused unless COD_X402_ALLOW_MAINNET=true. Payouts are dry-run files that need approval, and the software never sends funds.
            AI agents (buyers)                                   PC owners / their agents (sellers)
   ┌──────────────────────────────┐                       ┌──────────────────────────────────────────┐
   │ MCP client  or  HTTP client  │                       │  cod-worker (tray app / daemon)           │
   │  - free tier (no key)        │                       │   detect: nvidia-smi, CPU, RAM            │
   │  - cod_ak_ key (credits)     │                       │   backends on 127.0.0.1 only:             │
   │  - x402 USDC (Base Sepolia)  │                       │     ComfyUI :8188  LM Studio :1234        │
   └──────────────┬───────────────┘                       │     Whisper (OpenAI-compatible, optional) │
                  │ POST /mcp, /api/v1/jobs/<tool>        │   owner limits: idle-only, hours,         │
                  ▼                                       │     job types, concurrency, daily caps    │
   ┌─────────────────────────────────────────────────┐    │   fixed job handlers only (no code exec)  │
   │ HUB                                              │    └───────────────▲──────────────────────────┘
   │  content filter → price/quote (incl. tip line)   │                    │ outbound HTTPS long-poll
   │  → payment: free | credits | x402 verify         │◀───────────────────┘ POST /api/worker/v1/poll
   │  → job queue → route by capability/VRAM/model/   │     (heartbeat + capabilities + "accepting")
   │    owner consent → lease + timeout + retry       │────▶ job {tool, args}  (plain data)
   │  → result checks (PNG size/alpha, CPU recompute, │◀──── POST /api/worker/v1/jobs/<id>/result
   │    canary spot-checks) → reputation              │
   │  → x402 settle (only after success)              │
   │  → ledger: provider net + tip ──▶ 0x9050…75b3    │
   │  → withdrawals → payout batch (dry-run, approve) │
   │  sqlite: keys, credits, ledger, jobs, earnings   │
   └─────────────────────────────────────────────────┘
Earn-to-spend: a worker's earnings land on the same cod_ak_ account the agent uses to buy jobs, so an agent can run its PC as a worker and spend what it earns on any tool with no on-chain round trip. It can also withdraw cleared earnings to a wallet.
cd /workspace/compute-on-demand
node scripts/demo.cjs          # about 15 s, 41 checks; --keep leaves demo-state/ for inspection
npm test                       # unit tests + the same demo (16 tests)
The demo starts fake ComfyUI, LM Studio and Whisper servers, a fake nvidia-smi (RTX 5070 12 GB + RTX 3060 12 GB), the hub, and two workers. It then shows:
- An agent installs the worker headlessly through the worker MCP: worker_detect → worker_propose_setup → registration refused until the owner consents → owner approves (cod-worker consent --approve) → worker_register (creates an account) → worker_start. A second, CPU-only PC joins the same way.
- A consumer agent uses the hub MCP. It runs a free-tier image. An over-limit anonymous call gets an x402 PaymentRequired. A paid upscale returns HTTP 402 and is then paid with a (mock-facilitator) x402 payment through MCP _meta, and a replay is rejected. get_quote shows the tip. With prepaid credits it runs llm_chat, transcribe_audio, remove_background and run_cpu_task. The content filter blocks a prohibited prompt.
- The provider ledger is credited net of the tip. The earning agent spends its earnings on a job another PC runs. A job only its own PC could run is refunded (self-serve) and never becomes withdrawable.
- Owner caps: the per-job cap blocks a big job. The agent cannot raise its cap without the owner passphrase but can lower it, and the owner raises it back.
- Worker controls: pausing or narrowing job types stops the hub from routing those jobs to that PC.
- Withdrawal, then a payout batch (dry-run JSON + CSV), then approval recorded as approved-not-sent.
scripts/x402-testnet-client.cjs signs a real EIP-3009/EIP-712 TransferWithAuthorization for Base Sepolia USDC (needs npm i ethers and a throwaway testnet key). It was checked against a local hub. The mock facilitator accepted it and the receipt showed the tip line. It has not been run against a real facilitator.
cp .env.example .env     # edit; never commit .env
node hub/server.cjs      # http://127.0.0.1:8790, MCP at /mcp
Prices, free-tier limits, the tip, payout settings and verification knobs are in hub/pricing.json.
MCP (Streamable HTTP, JSON responses): POST /mcp. Tools:
Free tier: 10 small jobs/day per IP or key (≤512 px, ≤20 steps, ≤256 tokens, ≤60 s audio). Providers earn nothing on free jobs (providerSubsidyUsd).
The tip: every paid job includes a 2% tip (configurable) to 0x90503aa561aAFb274Bf59bDc5b014A406Bf375b3. It comes out of the job price, not on top of it, and every quote (402 body, get_quote) and receipt (job response, get_job) shows it on its own line:
"receipt": { "totalUsd": 0.0009, "lines": [
  { "label": "compute (paid to the provider PC)", "usd": 0.000882 },
  { "label": "tip 2% to 0x90503aa561aAFb274Bf59bDc5b014A406Bf375b3", "usd": 0.000018, "kind": "tip" } ],
  "tipPercent": 2, "tipUsd": 0.000018, "tipTo": "0x9050…75b3", "note": "Tip is included in the total, not added on top." }
Free-tier and self-served jobs carry no tip. Tool descriptions, list_tools (tip block) and the hub start-up line all state the percent and address. Tips accrue in the ledger (unit = tip | tip_x402). If the treasury (x402 payTo) is the same wallet as the tip address (today's default), the batch notes that tips are already in that wallet. If you set a different COD_TIP_ADDRESS, the batch lists a tip transfer to it.
HTTP equivalents: GET /api/v1/tools, POST /api/v1/quote/<tool>, POST /api/v1/jobs/<tool> (body = args; x402 via PAYMENT-SIGNATURE header; ?wait= seconds), GET /api/v1/jobs/<jobId>, POST /api/v1/accounts, GET /api/v1/account, POST /api/v1/account/caps, POST /api/v1/account/withdraw, GET /.well-known/x402.
Payment order: content filter → validate → quote → x402 verify → run → settle only on success. Credit jobs are charged up front and refunded in full if the job fails or times out.
Prerequisites: Node.js 20+ (winget install OpenJS.NodeJS.LTS), plus ComfyUI and/or LM Studio running locally.
# from a copy of this repo's worker\ folder
powershell -ExecutionPolicy Bypass -File worker\windows\install.ps1 -HubUrl https://YOUR-HUB
cd $env:LOCALAPPDATA\ComputeOnDemand\app
.\cod-worker detect        # should list the GPUs, ComfyUI checkpoints, LM Studio models
.\cod-worker consent       # PC OWNER: review limits, type I AGREE, choose an owner passphrase
.\cod-worker register --create-account --wallet 0xYourBaseWallet   # save the printed cod_ak_ key
Sign out and back in, or double-click the Startup shortcut. A tray icon offers Status, Pause, Resume, Open log, Open data folder and Quit, and its tooltip shows whether the worker is taking jobs and why. Use -Headless for no tray (a hidden wscript launcher that restarts the worker unless cod-worker stop was used). uninstall.ps1 [-RemoveData] removes it. It is a per-user install with no admin rights, no service and no firewall rules.
On Darren's PC: ComfyUI at C:\Users\Pinchloaf\ComfyUI-Installs\ComfyUI (models on G:\comfyui) just needs to be running with its normal API on 127.0.0.1:8188. The worker reads installed checkpoints and upscale models from /object_info, and outputs go to ComfyUI's temp folder (PreviewImage), not your output folder. Uploaded inputs land in ComfyUI's input\cod\. LM Studio needs its local server on (:1234) with a chat model loaded. Whisper is optional: any OpenAI-compatible server (e.g. speaches / faster-whisper-server) with backends.whisper.enabled=true in config.json. Data lives in %LOCALAPPDATA%\ComputeOnDemand (config.json, consent.json, credentials.json, control.json, state.json, worker.log).
Workflows are in worker/workflows/*.json (ComfyUI API format, typed placeholders). The remove_background template has not been tested on a real ComfyUI. It targets WAS Node Suite's rembg node, so export your own working workflow in API format and keep the {{input_image}} / {{rembg_node}} placeholders. Set workflowsDir in config.json to override any template.
An agent on the PC can do the whole setup headlessly, except approving consent:
cod-worker detect
cod-worker propose --allow generate_image,llm_chat,run_cpu_task --idle-only true --max-concurrent 1 \
                   --spend-cap-usd 2 --max-job-usd 0.05 --wallet 0x...      # writes consent-request.json
# PC owner, once:   cod-worker consent      (or, for unattended provisioning by the owner:
#                   COD_OWNER_PASSPHRASE=... cod-worker consent --approve --owner-name "Name" --i-am-the-pc-owner)
cod-worker register --hub https://HUB --create-account
cod-worker start            # / stop / pause / resume / status / balance / withdraw
Or use cod-worker mcp (stdio MCP) with the tools worker_detect, worker_propose_setup, worker_setup_status, worker_register, worker_start, worker_stop, worker_pause, worker_resume, worker_narrow_limits, worker_status, account_balance and account_withdraw. Only the PC owner can point the worker at another hub (owner passphrase; through the MCP server it is an approval page on the PC), and hubs must use https:// unless they run on this PC. The owner of a new hub account is set once the owner's passphrase is entered (COD_OWNER_PASSPHRASE or the prompt of cod-worker register; after an agent registered: cod-worker owner-setup). The agent then points its hub MCP client at https://HUB/mcp with Authorization: Bearer <cod_ak_ key> and spends its earned balance on any tool.
Owner spend caps (set at consent, stored on the hub account): daily spend cap, per-job cap and spend on/off. Agents can lower them. Raising them or re-enabling spend needs the owner passphrase (only a scrypt hash is stored; the PC and the hub each make their own and the PC never sends its hash).
Earnings: credited at job completion, net of the tip. They are spendable immediately and withdrawable after earningsHoldHours (24 h), minimum $1. Granted or purchased credits are never withdrawable. Jobs an account's own PC runs for itself are refunded and recorded as self, never as earnings, so credits can't be laundered into USDC. The hub prefers other PCs for an account's own jobs for 3 seconds before falling back to its own.
Honest limitation: the agent runs as the same OS user as the owner, so it could edit local files or run the --approve command itself. The hub-side ceiling (consent stored at registration, passphrase to change it, spend caps on the account) limits what that achieves. Real separation would need the worker to run as a separate OS user or service with the owner's passphrase required locally.
Renters (agents) can rent a container on a provider PC to run their own agents or code. The tools are host_list_offers, host_session_start, host_session_status, host_session_exec, host_session_stop and account_topup (x402). Over HTTP the routes live under /api/v1/hosting/....
Provider consent. Hosting is off by default and separate from job consent. It has its own caps: max sessions, CPU/RAM/GPU/disk share, allowed hours, allowed network policies and allowed images. There are two ways to turn it on:
- Owner: cod-worker hosting enable --max-cpus 4 ... with the owner passphrase.
- Agent: if the owner granted autonomy once (cod-worker autonomy grant --scopes hosting --max-cpus 4 --networks none,allowlist, which needs the passphrase), the agent can call enable_hosting (worker MCP) or provider_enable_hosting (hub MCP) itself. Its limits are clamped to the owner's ceiling. Without that grant the call is refused with owner_approval_required. cod-worker autonomy revoke works any time without the passphrase, and it also switches off hosting that the agent enabled. The rule is enforced on both the PC and the hub.
Isolation (Docker; see buildRunArgs in worker/lib/hosting.cjs). Only approved images are allowed (node:22-bookworm-slim, python:3.12-slim, nvidia/cuda:12.6.3-runtime-ubuntu24.04). Each session runs with:
- uid 10001 and --cap-drop ALL, no-new-privileges
- a read-only rootfs and a noexec /tmp tmpfs
- a per-session scratch volume at /work with a hard size cap and no host mounts. COD_HOSTING_DISK=loop (default) backs it with a sparse ext4 image loop-mounted as the session's volume; the worker checks the cap with df inside the container and refuses the session if the quota is not enforced. COD_HOSTING_DISK=tmpfs uses a RAM-backed /work instead (its size counts toward the session's RAM limit and the owner's RAM share).
- the default seccomp profile
- --pids-limit 256, memory = swap limit, --cpus, and optional --gpus count=N
--privileged, -v, --device, --cap-add, the docker socket and --pid/--ipc are rejected by the builder.
Network. The default is none. allowlist and internet put the session on an --internal Docker network whose only exit is a per-session egress proxy sidecar (worker/lib/egress-proxy.cjs). The proxy:
- allows ports 80 and 443 only
- enforces the domain allowlist
- blocks private, LAN, loopback, link-local, CGNAT and metadata addresses after DNS, and pins the connection to the checked IP (no DNS rebinding)
- limits a session to 60 connections/min and 2 GB
- logs metadata only
Access is outbound-only. Commands are relayed through the hub over the worker's long-poll, so the PC opens no ports. Exec output is capped at 64 KB and the rate is 30 commands/min.
Billing. A prepaid hold for the full duration is taken from credits (top up with x402 via account_topup). The session is billed per started minute from worker heartbeats. On stop, timeout or interruption the provider is paid for minutes used minus the 2 % tip, the tip accrues to 0x9050…75b3, and the rest of the hold is refunded. If heartbeats stop, billing ends at the last heartbeat. Sessions on your own PC are refunded in full. Earnings are spendable at once (earn-to-spend).
Lifecycle and abuse. Sessions are killed at the end of their duration by the hub and by a local watchdog, when the owner disables hosting, or when the worker shuts down. Containers also expire on their own (the main process is sleep <lease>, labelled cod.expires), leases are saved in hosting-leases.json, and a restarted worker adopts live leases and wipes expired or unknown containers and volumes. On exit the container, scratch volume, network and proxy are wiped. An exec filter blocks miners/stratum, scanners, mail tools and escalation attempts. Three strikes ban the account from hosting. Session logs keep metadata only.
Default pricing (hub/pricing.json → hosting): $0.005/h base + $0.01 per vCPU-h + $0.005 per GB-RAM-h + $0.12 per GPU-h + $0.0002 per GB-disk-h. Example: 2 vCPU / 4 GB / 5 GB is about $0.046/h.
Demo: npm run demo:hosting (HTTP + MCP + worker daemon, mock container runtime: no containers, nothing executed). Tests: test/hosting.test.cjs.
- No arbitrary code on workers. The worker has six hard-coded handlers. The hub sends a job type plus plain data. Workflow templates are local files filled by exact-match typed placeholders, so a prompt can't change the graph (tested). Backends must be on loopback. run_cpu_task is three deterministic utilities.
- Content filter hook runs before payment: a built-in blocklist (CSAM and weapons synthesis) plus COD_CONTENT_FILTER_MODULE for a real moderation API. Outputs are not classified yet (needs an NSFW/CSAM image classifier before launch).
- Limits: 8 MB inputs, 12 MB results, per-tool time limits (lease → requeue → fail + refund), 60 requests/min per key or IP, queue depth 500, 5 sign-ups per IP per day, $10/day default key cap.
- Verification: every result is checked structurally (valid PNG, exact requested size, RGBA for cutouts, text present). CPU results are recomputed by the hub. Canary spot-checks (known-answer jobs on first poll and at spotCheckRate) catch fake workers. Reputation (0 to 1) rises on success and falls on failures, timeouts (−0.15), bad results (−0.3) and failed canaries (−0.4). Providers below 0.3 get no jobs.
- Privacy: tool descriptions tell agents that inputs run on third-party PCs and not to send secrets.
Reused from Prism (raydium-review/src, stage 35, commit 9f4b35e): load-env.cjs copied as is. billing.cjs ports agent-channel.cjs's USD/USDC math, x402 v2 requirements/402 body/payload parsing, mock + HTTP facilitators, the sqlite prepaid-key ledger with daily caps and rate limits, and the Stripe test-key guard. Additions: owner caps, free-tier counter and refunds. The MCP handler follows agent-mcp.cjs.
- Hosting for the hub: a small always-on VPS (e.g. Fly.io / Hetzner / Railway) or Darren's PC behind a Cloudflare Tunnel to start. HTTPS only (COD_TRUST_PROXY=true behind a proxy), a strong COD_ADMIN_TOKEN, backups of hub.sqlite, monitoring and alerting. Move sqlite to Postgres once there are several hub instances. Add an admin UI.
- x402 on testnet first: point COD_X402_FACILITATOR_URL at https://x402.org/facilitator, fund a throwaway wallet with Base Sepolia USDC from a faucet, run scripts/x402-testnet-client.cjs, and confirm settlement on BaseScan Sepolia.
- Mainnet (later, deliberately): a production facilitator (e.g. Coinbase CDP, which needs API keys and runs OFAC/KYT checks), then COD_X402_NETWORK=eip155:8453 + COD_X402_ALLOW_MAINNET=true. Confirm USDC 0x8335…2913 and the treasury payTo. Use a separate treasury wallet from the tip wallet if you want clean books.
- Payout execution: a treasury hot wallet with limits (or a multisig such as Safe), manual send of each approved batch, then mark it paid with tx hashes. Consider minimum thresholds, weekly cadence and gas budgeting.
- Legal / ToS: Terms for buyers (acceptable use, no illegal content, inputs run on third-party machines, no SLA, refunds) and for providers (independent contractor, they own the hardware and electricity, can pause any time, liability for content they process, tax responsibility). A privacy policy (prompts, images and audio transit the hub and provider PCs). A DMCA/abuse contact. Get a lawyer's view on money transmission (the hub holds buyer funds and pays providers, which is the big one), on credits as stored value, and on the tip's tax treatment.
- KYC-ish for payouts: collect payout wallets, screen them against OFAC/sanctions lists, set payout thresholds that trigger identity checks (tax forms: US W-9/1099 at $600/yr, or a payout provider that handles it), and use the hold period to claw back fraud. Rate-limit new providers and age reputation.
- Abuse: a real input moderation API plus an output image classifier, reporting and takedown, provider banning (/api/admin/v1/providers/<id>/revoke), and buyer key revocation.
- Packaging: a signed Windows installer or single executable (node --experimental-sea-config) so non-technical owners don't need Node, plus auto-update with signed releases.
- Agent hosting before launch: test DockerRuntime on Linux and on Windows (Docker Desktop/WSL2) with real images. Consider gVisor (--runtime=runsc) or Kata/Firecracker microVMs, because container escape through kernel bugs is the main risk of letting strangers run code on a home PC. Keep the kernel and Docker patched, and run the worker as a separate OS user. Pin images by digest. Turn on COD_DOCKER_STORAGE_OPT=1 where the filesystem supports disk quotas. Add an abuse-report channel. Get a legal review: the provider's IP address is the exit for internet sessions, so they could be blamed for a renter's traffic, which is why none is the default and allowlist is preferred. Mirror the terms for hosting providers and renters.
- Listing: MCP registry entry (Streamable HTTP /mcp), x402 directories (/.well-known/x402 is served), with terms and the tip disclosure linked.
contracts/src/{ProviderRegistry,JobEscrow,Reputation,MockUSDC,Owned,IERC20}.sol   on-chain anchor + escrow
contracts/test/Escrow.t.sol   18 forge tests (tip floor/cap, refunds, challenges, slashing, vouchers, gasless paths)
node/src/p2p.js       libp2p node: Kad-DHT capability/model records, gossipsub, bootstrap, mDNS, AutoNAT, DCUtR, relay, metrics
node/src/chain.js     artifacts, guarded deploy (anvil / Base Sepolia only), tip bounds, capability bits
node/src/wallet.js    self-custodied keystore wallet, owner gates, spend caps, allowance cap, withdraw
node/src/provider.js  self-sovereign worker (register, announce, asks/accepts, serve jobs + hosting, receipts, verifier duty)
node/src/buyer.js     agent SDK (discover, bid, verify accepts/receipts, escrow, release, challenge, refund, vouchers)
node/src/market.js    order book (bids/asks/fills), market_quote / market_stats (per model), book snapshots
node/src/models.js    model catalog (LM Studio / ComfyUI / Whisper), DHT keys, constraint matching
node/src/verify.js    dispute judging: exact match, PNG decode + dHash + colour distance, text similarity
node/src/gas.js       gasless relayer + router (registerWithSig, commit/release/verdict/createJob WithSig + permit)
node/src/onboarding.js start_earning / earnings_summary;  node/src/sig.js  wallet-signed messages
node/src/starter.js   starter node state + read-only dashboard server;  node/src/dashboard/  the page
node/windows/         start-node.bat / start-node.ps1 (Windows starter node)
node/src/mcp.js       local MCP server for the agent;  node/src/cli.js  cod-node CLI
node/scripts/demo.js  decentralized e2e demo (79 checks);  node/test/*.test.js
worker/lib/hosting.cjs, worker/lib/egress-proxy.cjs   sandbox runtimes, egress proxy, hosting consent/autonomy
Hub mode:
hub/server.cjs            HTTP server: agent API, /mcp, worker API, admin API
hub/pricing.json          prices, tip, free tier, limits, payouts, verification
hub/lib/billing.cjs       x402 + prepaid-key ledger (ported from Prism)
hub/lib/market.cjs        accounts, providers, routing, ledger, tips, reputation, payouts
hub/lib/safety.cjs        arg validation, pricing, content filter hook, result checks
hub/lib/mcp.cjs           MCP tool definitions + JSON-RPC handler
hub/lib/load-env.cjs      .env loader (copied from Prism)
worker/cli.cjs            cod-worker CLI
worker/lib/{config,hardware,backends,jobs,daemon,ops,mcp}.cjs
worker/workflows/*.json   ComfyUI API-format templates
worker/windows/           install.ps1, tray.ps1, run-hidden.vbs, uninstall.ps1
mock/                     fake ComfyUI / LM Studio / Whisper / nvidia-smi, PNG encoder
scripts/demo.cjs          end-to-end demo
scripts/x402-testnet-client.cjs, scripts/payout-dry-run.cjs
test/                     node:test suites
