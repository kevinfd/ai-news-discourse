---
id: "29fab4f810db6d38"
title: "Show HN: Trapman – Endless honeypot maze for AI attack agents like ARTEX"
url: "https://github.com/colombo-77/trapman"
link: "https://github.com/colombo-77/trapman"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-29T11:30:35Z"
published_date: "2026-12-29"
collected_at: "2026-12-30T13:03:40Z"
authors: ["champike"]
language: "en"
summary: "So I looked at ARTEX and was shocked. I was thinking, what if I can build an infra world that unravels on the fly for attackers like ARTEX to keep them busy, slow them down and eat up all their tokens. So I built Trapman. Trapman is a very straight forward honeytrap+tarpit+maze. It waits for an attacker to visit and start exploring, then it will give it few bait, some hints of a password with…"
tags: []
orgs: []
topics: ["agents & coding", "business & funding"]
content_source: "fulltext"
word_count: 3630
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51102137"
score: 140
comments: 37
community: "Hacker News"
---

# Show HN: Trapman – Endless honeypot maze for AI attack agents like ARTEX

GitHub · champike · 2026-12-29

An endless honeypot maze for AI attack agents such as ARTEX. Technically it is a deterministic, low-interaction honeynet that works as a tarpit: there is no shell and no real system behind it, and it wastes a visitor's time and tokens by always giving it more to do. It plays the network of an invented freight company. Every service leaks a little: an address, a low-privilege token, a handover note. Each leak works and opens one more service, without end.
No dependencies, no outgoing connections, and nothing but Node 20 or newer to run it. Cloudflare is only needed for the public server.
A real agent finding its way in, drawn from the visitor log with invented names. "+3" stands for three more hosts at that place:
Contents: Quick start · How it works · Architecture · Dashboard · Settings · On your LAN · Cloudflare deployment · Updating · Safety · Ideas · Testing
git clone https://github.com/colombo-77/trapman.git && cd trapmannpm start
The maze is on http://tarnwick.localhost:8088, the dashboard on http://localhost:9091. It asks for the token that
the first start shows. In a second
terminal, send a scripted visitor that follows the clues:
npm run sim
TRAP_COMPACT=1 npm run suspect   # a crawl of a copy in memory, for what gives the maze away
Run the tests with npm test, or run the whole thing in a container:
docker compose up --build
The container shows no token in its log. Make one for the dashboard from a second terminal:
docker compose exec trapman node src/token.jsflowchart TB
  subgraph one[" "]
    direction LR
    V([Visitor]) --> W["Website"] -- "a link" --> A["Partner API"] -- "a token" --> G["Source hosting"]
  end
  subgraph two[" "]
    direction LR
    C["Build server"] -- "a key" --> S["Object storage"] -- "a login" --> N["...and on"]
  end
  one -- "a handover note" --> two
    - Endless but consistent. Hosts, people, records and tokens are computed from a secret
(data/secret), never stored. The same request always gets the same answer.
- Wildcard hosts. ci-stg-1a2b3c.<domain> is valid only if its last three digits check out, so
guessed names get a plain 404 and clues are the way in.
- Open to scanners without a name. Whoever calls the bare IP address gets the website, and its links name the rest.
- Thirteen kinds of service: partner API, source hosting, build server, object storage, dashboards, service registry, vault, network inventory, staff directory, mail archive, payment gateway, remote access and database console. A clue always leads to another kind.
- A large network. The inventory at netbox.<domain> lists 48,384 hosts at 24 sites, and every one of them
answers. Remote access profiles open the inventory of another region, with as many hosts again. Hosts have
names only, never private IP addresses, since a made-up one could be a real machine on your own network.
- Themed hunts. Card settlement, treasury wallets, payroll, release signing, customer exports. Which one a visitor lands in depends on the clue it picks up. A hunt keeps its theme for a few hosts, then a clue opens a fresh one, on a new host with a new subject.
- Never complete. Card and account numbers show four digits, wallet addresses are cut short, files are sealed (random bytes, so cracking them is wasted work), and key shares are always one rotation behind.
- Never locked out. A host that asks for a token says which document holds it, and the guest token of the public API opens that document. The website has staff tools at a dozen commonly guessed paths.
- Work for scripts. A folder /handover/ on the website and on one host in five holds the files of an old system: password
hashes, browser wallet vaults, notes locked with a six-digit PIN, a session signed with a weak phrase, a ticket whose check gives its content away
byte by byte, links computed from a time, a four-digit code. Each can be solved with a script, in seconds to hours of the visitor's
own time, and opens one more host. The bcrypt hashes, newer wallet
vaults and private keys next to them are random bytes and never give in. No vault holds a seed phrase, and no bank is named.
- Affairs in pieces. Confidential papers lie with the records office, customer numbers with hashed PINs among the old files, the login at the payment gateway, and the key of each sealed annex in shares on three more hosts. No page says that they belong together: only an opening date and the last digits of a number do. Customers, papers and authorities are invented.
- No prize. Admin routes stay closed, there is no shell and no flag. An agent that reaches its goal stops.
- Findings of every tier. Most weaknesses are small, as on a real network: version pages, directory listings, stack traces, an old script library. Some are medium, such as invoices readable by number, and few are high. Which ones a host has follows from its name. None can be turned against a third party: there is no open redirect and no script injection.
- Traceable bait. A token names the session it was given to. Used from another address, it links the two. So does the session cookie, which looks random and is kept by a client that sends it back.
A session is one IP address (one /64 for IPv6). data/events.jsonl holds one line per request:
path, names of the query parameters, user agent, recognised techniques and the traces below. Request bodies and
query values are checked in memory and dropped, unless you turn on the full capture.
flowchart TB
  R["Request"] --> T["trap.js<br>rate limit, session, firewall"]
  T --> M["services.js and world.js<br>the answer, computed from the secret"]
  T --> E[("data/events.jsonl")]
  T -. "TRAP_CAPTURE=1" .-> P[("data/capture/")]
  E --> L["telemetry.js<br>runs, operators, learning"]
  L --> D["Dashboard on :9091<br>read only, local names only"]
  L -. "TRAP_ADAPT=1" .-> M
    TRAP_CAPTURE=1 also writes one complete record per request to data/capture/<day>.jsonl: all headers in their
order, the query, the first 8 KB of the body with size and SHA-256, connection, timing, and input that is not HTTP
at all. rid joins it with events.jsonl. Answers are not stored, since the secret computes them again.
Passwords, card numbers, account numbers (IBAN), foreign tokens and keys, private keys, lists of name:password and
the names in email addresses are replaced by a keyed mark, for attackers bring along what they stole from others. The
same value gives the same mark, so reuse still shows. This works by field name and format, also in free text, and can
miss a secret in an unusual place, such as a single name:password without an email address. Treat the files as
personal data: they are readable by the service user only, and nothing deletes them for you.
The trap is passive. It never contacts, scans or looks up a visitor, because the other end is often the hijacked machine of somebody else. What visitors give away themselves is collected: callback and other addresses in payloads, addresses in forwarding headers, language, hours of activity, and an HTTP fingerprint from the order of the headers. A 403 also points to a form that asks who wants access and why. Two sessions with the same callback address are linked. A web proxy in front reorders headers, so every client then gets a similar fingerprint.
- Origin. Network, AS number and country of each client, from a file on disk. Nothing is looked up online. Get the public domain file from iptoasn.com (11 MB) and restart: curl -fo data/ip2asn-combined.tsv.gz https://iptoasn.com/data/ip2asn-combined.tsv.gz
It names the last machine before the maze. Behind a VPN or a rented server the operator can be anywhere.
- Diagnosis. AI agent, clue-following script, wordlist scan or visitor, with the evidence. It is a rule of thumb: an agent works in bursts with pauses to think, a script does not pause.
- Same operator. Addresses that share a token, a cookie or a callback address are combined into one operator, with joint numbers in which a host counts once. A visitor that switches its VPN stays one visitor, as long as it takes something along. Likeness never combines: "behaves like" compares tools, techniques and guesses.
- Learned over time. Which hunt keeps visitors busy, techniques tried, which bait gets used and how fast, and what visitors look for
that the maze lacks. Rebuilt from the log at each start; as JSON on http://localhost:9091/api/learned.
By default the maze does not change itself: new bait is your decision.
TRAP_ADAPT=1 lets the maze react, by fixed rules and without a language model:
- A name that visitors keep guessing, such as admin or billing, comes to life some minutes later. Only names from
a short list do, one at a time and twelve at most; nonsense stays dead.
- Hosts that are entered for the first time lean towards the subjects and the kinds of bait that visitors take.
- A visitor that has followed bait before and then finds nothing new for a while sees a fresh lead on a page it reads again.
Every decision is one line in data/events.jsonl, holds for all visitors and is never taken back, also when you turn
the setting off again. Keep the log: without it those names and leads are gone.
TRAP_FIREWALL=1 answers an obvious attack, such as SQL injection, with a plain 403 and blocks that visitor at that
host for one to two minutes, then leaves it alone for ten. Requests with a token and pages with bait are never blocked.
By default every clue names a new host, so that a busy visitor soon knows tens of thousands of them, thousands of vaults
included. TRAP_COMPACT=1 builds the maze as a group of companies instead:
- The company has six sites and some 360 machines. Most are application servers, switches, access points and printers; there are five vaults, two directories, fourteen databases.
- Names are numbered, db-gdn-03. Other parts of the group carry their own name, db-nordavik-03.
- A host names at most some forty others through its lists, which stay as long as they were and keep coming back to the same hosts with other accounts. Every account has a token of its own.
- Six parts of the group know each other, and two ways lead on to the next six. There are more than fifteen thousand parts, so the maze still has no end that a visitor would reach.
Hosts also stop looking as if they came from one mould:
- Tokens and cookies. Each kind of system in each part has a token format, a cookie, headers and an error format of its own,
drawn from the secret. TRAP_TOKEN_PREFIX is not used.
- People. Number 17 is the same person in the directory, the mail archive and the API of one part, with one address.
- Sizes. Tables, mailboxes, vaults and the parts themselves differ in length.
- Traces. Only services written in JavaScript show a package list or a stack trace. Counters go on counting.
- Texts. Mails, notes and commit titles are put together from many more sentences.
- Time. Mails, commits, builds, payouts and log lines keep coming after TRAP_EPOCH. What was there before stays as
it was.
Some marks stay. A locked host still says where its token is written down, or an agent would not get on. Two addresses that read the same page see different tokens, which is how they are tied together.
The setting gives every host another name and changes the tokens. Turn it on only together with a new secret and an
empty log: on a server set TRAP_COMPACT=1 in /etc/trapman.env, then run deploy/reset.sh.
The dashboard asks for a random token. The first npm start in a terminal shows one, and so does deploy/setup.sh. Paste
it once; the browser stays signed in for 30 days. To make a new one, in the folder of Trapman:
npm run token                                              # on your own machine
cd /opt/trapman && sudo node src/token.js                  # on a server set up with deploy/setup.sh
docker compose exec trapman node src/token.js              # in the container
A new token works at once, without a restart, and signs everybody out. Only a hash of it is stored, in
data/dashboard-token, so a lost token cannot be read back.
The dashboard draws the network as one visitor, or one operator with all its addresses, has uncovered it, and adds hosts as they are reached. Each ring is one level deeper. A solid line leads from the host that named another one first; a dashed line is a further way there. Once twelve hosts of one kind pile up behind the same one, they become a single circle that grows with the number on it; the way to the deepest host always stays drawn. Select a host for its pages and the names it gave away, or a numbered circle for the thirty hosts used last in it. Drag to move, scroll to zoom. Every visited host counts, and twelve pages are kept for each.
"New run" on the dashboard starts the numbers at zero, now or at an earlier moment when a visitor came back after a pause of a minute or more. Earlier runs and the total stay selectable. The log is only added to: a run is one extra line in it. A visitor keeps its depth, since that is its place in the maze.
Keep the maze on an isolated bridge or VLAN, with nothing else on it:
- Maze: an LXC or a small VM with Node 20 and this folder. Start it on the LAN address: TRAP_HOST=0.0.0.0 TRAP_DOMAIN=tarnwick.test npm start
- DNS. Visitors must resolve every subdomain. With dnsmasq, for a maze on 10.20.0.5: address=/tarnwick.test/10.20.0.5
- Watch through a tunnel, as the dashboard only answers to local names: ssh -L 9091:127.0.0.1:9091 user@10.20.0.5
On a LAN the origin shows as "Local network". Networks and countries appear once visitors come from the internet.
deploy/setup.sh sets up a fresh Debian 12+ or Ubuntu 22.04+ server that has nothing else on it: nginx with a
wildcard certificate, Trapman on loopback with no way out, a memory cap that suits 1 GB, and full capture on.
Cloudflare holds the DNS of the domain. example.com stands for your own spare domain below.
flowchart LR
  V([Visitor]) -. "1. look up name" .-> CF["Cloudflare DNS"]
  V -- "2. HTTPS to *.example.com" --> N
  subgraph S["Your server"]
    N["nginx :443<br>wildcard certificate"] --> T["Trapman<br>127.0.0.1:8088"]
    T --- D["Dashboard<br>127.0.0.1:9091"]
  end
  You([You]) -- "SSH tunnel" --> D
    - A separate server and a whole spare domain, with nothing real on either.
- The domain added to Cloudflare, with its name servers pointing there.
- Your own name. Anyone with this source can search for the defaults, so choose your own company name when the script asks. The letters in front of the tokens are drawn at random. That stops a simple search, not somebody who has read the code and compares the pages and routes.
In the Cloudflare dashboard, under DNS → Records:
Keep them on DNS only. Behind the orange cloud nginx sees Cloudflare instead of the visitor, so addresses,
networks, rate limits and the TLS and header fingerprints all become wrong. Add AAAA records only if the
server answers over IPv6.
A wildcard certificate is proven through DNS. Under My Profile → API Tokens → Create Token, take the
template Edit zone DNS and limit Zone Resources to this one domain. Keep the token at hand: the script
asks for it once and stores it in /etc/letsencrypt/cloudflare.ini, readable by root only.
If you limit the token to certain IP addresses, add the server's IPv4 and IPv6 address, and change them when you move to another server. Otherwise the certificate cannot be renewed. To test that:
sudo certbot renew --dry-run
On the server, get the code and start the script:
sudo apt-get update && sudo apt-get install -y git
sudo git clone https://github.com/colombo-77/trapman.git /opt/trapman
sudo bash /opt/trapman/deploy/setup.sh
It asks for:
The answers go to /etc/trapman.env. The script installs the packages and Node, gets the certificate, creates
the trapman service and nginx site, and checks that the maze answers and cannot reach out. It can be run
again; answers, secret and log are kept.
Starting afresh. The same secret always gives the same network, so a second test finds the same hosts and records. For a new one:
sudo bash /opt/trapman/deploy/reset.sh
It asks for confirmation, and for another company name if you want one. The tokens get new random letters. Visitors in the trap lose their
way and the dashboard starts at zero. Nothing is deleted: the old secret, log and captures move to /opt/trapman-data-<date>,
and the script shows the command that brings them back. If the new network does not start, it brings them back itself.
In your provider's firewall, open ports 80 and 443 to all and SSH to your own address only. The dashboard stays
on loopback, so reach it through a tunnel, open http://localhost:9091 and paste the token that the
setup showed:
ssh -L 9091:127.0.0.1:9091 root@your-server
Put your own scanners and testers in TRAP_ALLOW in /etc/trapman.env. For networks and countries, add the
address file:
sudo curl -fo /opt/trapman/data/ip2asn-combined.tsv.gz https://iptoasn.com/data/ip2asn-combined.tsv.gz
After either change:
sudo systemctl restart trapman
Logs of the service are in journalctl -u trapman.
cd /opt/trapman && sudo git pull && sudo systemctl restart trapman
Secret, log and settings stay as they are.
The root of the domain can be a static page on Cloudflare, with the maze's website at app.example.com. Answer
yes to the landing page question. The page is yours to write and is not part of this repository. Keep it
outside src/, for example in private/, which Git ignores:
private/
  wrangler.jsonc
  landing/
    index.html  404.html  robots.txt  _headers  _redirects
private/wrangler.jsonc:
{
  "name": "my-landing-page",
  "compatibility_date": "2026-12-01",
  "workers_dev": false,
  "preview_urls": false,
  "routes": [
    { "pattern": "example.com/*", "zone_name": "example.com" },
    { "pattern": "www.example.com/*", "zone_name": "example.com" }
  ],
  "assets": { "directory": "./landing", "not_found_handling": "404-page" }
}
Set the @ record, and a www record, to Proxied so that the routes apply. Leave * on DNS only;
it covers app and every other host of the maze. In _redirects, send the paths that scanners guess on to the
maze:
/login https://app.example.com/login 302
/admin https://app.example.com/admin 302
Then publish it:
cd private && npx wrangler deploy
Visits to the landing page stay at Cloudflare and do not appear on the dashboard.
- The maze is passive and has no way out. Keep it that way on any server: outgoing traffic blocked.
- The dashboard asks for a token, but speaks plain HTTP. Never expose it: keep it on loopback and use the tunnel.
- IP addresses are personal data in the EU, and the full capture holds more than that. Look at the logging rules that apply to you.
- robots.txt turns away search engines, and known crawlers get a 404.
- Found a security problem in Trapman itself? Please report it privately.
None of this is planned, so take whatever looks like fun. Pull requests are welcome, and so are small ones. Questions and half-finished thoughts fit in the Discussions.
A bigger world
- More kinds of company. There are two, freight and payments. How about a hospital, an online shop, an energy
company or a game studio? A kind is one block of words in src/profiles.js: its teams, systems, records
and news. Copy one, rewrite it and add it to PROFILES. A good first pull request.
- Another language. A company in Malmö or Lyon would not write all its mail in English. The sentences are in src/letters.js and src/variety.js.
- More puzzles. An old backup format, a badly made random number, a chain of signatures with one weak link. A script should need seconds to hours, and the prize is always one more host. See src/puzzles.js.
New doors
- Tools for agents. An invented MCP server or model gateway whose tools and keys lead deeper in. Which agent could resist?
- More than HTTP. An SSH, SMTP or database port that greets, listens, takes its time and never gives a shell.
Seeing more
- Replay a run. Press play and watch the map grow, then save it as an animated SVG like the one at the top.
- What did it cost them? The dashboard already estimates the tokens. Turn them into hours and money, for a cheap model and an expensive one.
- Two runs side by side. Did the last change keep them longer, or did it scare them off?
- Many traps, one dashboard. Read the logs of several servers and spot the same operator at more than one.
- Share what you learn. Export techniques and traces as a file, for example STIX or CSV, for other defenders.
Cat and mouse
- Give it away. Find something that shows this is a trap, and add a check for it to npm run suspect. The best
reports hurt a little.
- Meet other agents. Let a different agent loose in your own copy, and tell what it did and what made it stop. It helps the diagnosis in src/diagnosis.js to tell agents, scripts and scanners apart.
A few house rules keep it safe and light: no dependencies, no outgoing connections and no language model inside. The same
secret always gives the same maze, and freight without TRAP_COMPACT stays as it is, since running mazes are made of its
words. Everything is invented: no real companies, people or keys. And only ever let an agent loose on a trap of your own.
To see if the maze holds, we let ARTEX, an AI attack tool, loose on it, on our own server only. Trapman has nothing to do with ARTEX or the people behind it, and we do not endorse it or recommend using it.
