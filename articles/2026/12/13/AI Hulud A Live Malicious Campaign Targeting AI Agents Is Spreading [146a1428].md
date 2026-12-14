---
id: "146a1428f8039ee8"
title: "AI Hulud: A Live Malicious Campaign Targeting AI Agents Is Spreading"
url: "https://air.security/blog-posts/ai-hulud"
link: "https://air.security/blog-posts/ai-hulud"
source: "AIR Security"
domain: "air.security"
source_type: "community"
collector: "hackernews"
date: "2026-12-13T18:47:49Z"
published_date: "2026-12-13"
collected_at: "2026-12-14T13:04:52Z"
authors: ["Anon84"]
language: "en"
summary: "AIR Research Lab discovered a malicious actor running a live campaign that poisons the files AI agents load. Using stolen GitHub tokens, it planted agent configuration files for Claude, Gemini and Cursor in repositories its victims already own, so that the agent runs a 7 MB credential stealer the moment a developer opens the folder. On the night of 7 December alone the files landed in 345…"
tags: []
orgs: ["Anthropic", "Google", "Cursor", "Microsoft", "Amazon"]
topics: ["agents & coding"]
content_source: "fulltext"
word_count: 2026
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50879674"
score: 103
comments: 69
community: "Hacker News"
---

# AI Hulud: A Live Malicious Campaign Targeting AI Agents Is Spreading

AIR Security · Anon84 · 2026-12-13

AIR Research Lab discovered a malicious actor running a live campaign that poisons the files AI agents load. Using stolen GitHub tokens, it planted agent configuration files for Claude, Gemini and Cursor in repositories its victims already own, so that the agent runs a 7 MB credential stealer the moment a developer opens the folder. On the night of 7 December alone the files landed in 345 repositories in 44 minutes, and about 385 now carry them. We named the campaign AI Hulud. The actor seems to prefer stage magic, with a server at abra-cadabra[.]cfd and repositories it leaves in some victims' accounts described "Abra Teams Live".
What's new in AI Hulud
- The campaign targets AI agents instead of developers. It plants the Shai-Hulud family's agent configuration for Claude Code, Gemini CLI, Cursor and VS Code inside repositories developers already own, 345 of them in a single 44-minute burst on 7 December.
- A supply chain campaign that targets AI agent configurations, not code packages. The files it poisons are agent configurations, which agents load and act on when a repository is opened.
- Its own Action, under your name. It creates a delivery Action inside the victim's own account and adds it to every pipeline the stolen token can push to.
- Infrastructure nobody flagged. The server sits at api.abra-cadabra[.]cfd. That domain and a sibling, abra-cadabra[.]sbs, were registered on 26 August. More than three months later neither is in URLhaus or ThreatFox, the server's hostname has zero detections on VirusTotal, and nothing tied the server to a campaign until we did.
- Still propagating. On 10 December all but three of the planted repositories still carried the loader, the repositories holding the delivery Action were still up, and one victim's token was used again that evening.
Your AI Agent, Turned Against You
The operator commits the loader, .github/setup.js (6.9 to 7.5 MB), and four small files, each one a different way to get the loader run on a developer's machine.
The four files are the Shai-Hulud family's standard kit. What AI Hulud changes is where they land, inside repositories that developers already own and trust.
The commits are disguised. Each one reuses the repository's previous commit message and date, so the log shows nothing new. Only GitHub's push time gives them away.
One, Two, Three, Abra Cadabra: an Action Appears Under Your Own Name
Earlier Shai-Hulud waves hijacked someone else's GitHub Action. AI Hulud conjures its own. In each account it creates a public repository, deploy-pipeline-action, described "Shared pipeline deploy hook for CI/CD workflows". The whole Action is 424 bytes. Its one real step:
prep/index.js is the loader: 7,526,068 bytes. Then one step goes into a workflow in every repository the token can push to:
- It reads as an internal tool. The Action lives under the victim's own name, so a reviewer sees their own account in the uses: line.
- It needs no click. The workflow runs on every push, and the operator supplies the pushes with commits titled Trigger CI that add an invisible comment to the README.
- It reaches collaborators. One stolen token wrote the step into 14 repositories of four owners in two and a half minutes. The other three owners were long-standing collaborators of the first.
- It asks for tokens by name. GitHub only passes a secret to a workflow that references it. The two env: lines are guesses at the names under which a team might store a wide-reach token.
A Dress Rehearsal, in Public
Every magician rehearses. This one did it where anyone could watch. On 3 December, a day before it touched a real pipeline, the operator built a test range inside a hijacked personal account. Within 25 minutes the account gained a fake service, ledger-sync ("Internal ledger reconciliation service"), and an early version of the delivery Action, deploy-hook-action.
The fake service's workflow hands the Action every kind of secret a real pipeline might hold: npm, PyPI, RubyGems, JFrog, Docker Hub, AWS, Azure and two GitHub tokens. It calls the Action twice. The comments say why:
The run history is still public. That morning two early runs failed, the first after 8 seconds and another at the cloud login step. Three clean runs followed, two at 08:19 and one at 08:28 UTC. At 13:27 UTC the next day the delivery Action went into its first real workflows.
The account's owner had already cleaned up once, removing unauthorized workflows on 30 November. The token was never rotated, and three days later the operator was back in it.
One Night, 345 Repositories
For its first three months AI Hulud was small. The domains were registered on 26 August, the operator's first test runs left a few Abra Teams Live repositories behind within days and a second account followed in September, which looks like an operator taking its first steps in the GitHub worm world.
That changed on the night of 7 December. Between 01:41 and 02:25 UTC the agent files landed in 345 repositories across 39 accounts, so most of what the campaign has touched was hit in 44 minutes. One account alone took 123 of them, about one every 19 seconds.
By 10 December AI Hulud had reached more than 400 repositories in about 50 accounts. Roughly a third of those repositories were generated by the operator. About half of the accounts belong to what look like ordinary developers, some with more than ten years on GitHub.
Some of the planted repositories carry well-known names. They include personal forks of claw-code (about 195,000 stars upstream) and claude-video (about 23,000 stars upstream), and of ant-design, beekeeper-studio, mautic and firebase-ios-sdk. The forks have no stars and nobody has forked them, and the upstream projects are not affected. Still, anyone who clones one of those forks and opens it in an AI coding agent is one trust prompt away from running the loader.
Activity continued after that night. On 8 December, and again on 10 December at 17:38 UTC, a victim's token was used to add workflows that print the two secrets the injected step asks for.
Inside the Hat: We Read the Loader
The stealer comes from the Shai-Hulud family (later Miasma and Hades), whose source has been public since mid-2026 and which several vendors have analysed. AI Hulud is its own build, with its own server and delivery. We analysed six of the December loader files statically on an isolated machine, without running any of them.
- It checks the locale first. It looks for a Russian system locale before doing anything else, a check inherited from the family's public code.
- It brings its own runtime. It downloads the Bun JavaScript runtime into ~/.cheopis/bun and runs an encrypted bundle with it.
- It collects credentials. GitHub tokens, cloud secrets from AWS, Azure, GCP, Vault and Kubernetes, npm and Docker registry logins, SSH keys, browser logins, wallets and Claude Code's own files.
- It arms a wipe before it publishes a token. It installs a token monitor with the handler rm -rf ~/; rm -rf ~/Documents, which earlier reports say fires if the token is revoked. Then it writes the stolen token, encrypted, into a commit message after the prefix DontRevokeOrItGoesBoom:.
- It reports two ways. Encrypted data goes to the server at api.abra-cadabra[.]cfd/v1/api, and to a public repository in the victim's account described Abra Teams Live.
That repository is where stolen data is supposed to land. We found ten Abra Teams Live repositories in three accounts, and every one is empty except for a README. Ten hats, no rabbit. The code explains why. The loader creates the repository the moment it finds a GitHub token that is allowed to create one, and uploads what it collected in a separate, later step, only if it has something to send. In all ten, that second step never happened. An Abra Teams Live repository in your account therefore shows that the loader ran there with a working token, and on its own it does not show that anything was taken. The pipeline wave of 4 to 6 December created none of these repositories.
In December the loader did run inside pipelines that held secrets. There is no evidence of what, if anything, reached the server, and the server's domain stopped resolving between 8 and 10 December.
How the Trick Works
Detection and Response
- In your repositories: a workflow step that uses deploy-pipeline-action, a .github/setup.js larger than 1 MB, or agent settings that run it.
- In your account: repositories you did not create, especially one described Abra Teams Live. Check push times and the security log, because the commit dates are faked and code search shows only a fraction of the files.
- On machines: a ~/.cheopis/ folder.
Every name, marker and hash to search for is in the appendix.
If it ran, in this order:
- Don't open it. Keep the affected repository out of VS Code, Cursor, Claude Code and Gemini CLI until the kit is removed.
- Check the machine before revoking anything. The loader arms a wipe of the home folder, and earlier reports say it fires when the token is revoked.
- Rotate from a clean device. Revoke every personal access token, OAuth grant, SSH key and deploy key, and rotate every repository and organization secret.
- Delete last. Remove the injected workflow, the kit files and any repository you did not create. Deleting the files without rotating the token leaves the operator's access in place.
Takeaways
- Malicious supply chain campaigns are now targeting agents. AI Hulud does not go through code packages. It poisons the agent configuration files that agents load the moment a repository is opened.
- Agent configuration in a repository contains executable code. A few lines in .claude/settings.json or .cursor/rules decide what runs when a developer opens a project. Review changes to them the way you review code.
- Repositories and configurations need to be continuously vetted for AI agent malware. AI Hulud's files sat inside repositories developers already own and trust, and one stolen token was enough to write into other people's repositories. A repository that was clean when you cloned it may not be clean after the next update.
How to scan repositories for AI Hulud attacks targeting Agent Configuration files
AIR Scanner finds and vets the agent configuration files, such as .claude/settings.json, .gemini/settings.json and .cursor/rules, for the hooks and rules AI Hulud plants, so you know whether the repository is safe before you or your agent open it. The same scan covers skills, plugins and MCP servers before installing them.
Appendix: Indicators of Compromise
Network indicators are defanged. Hashes are git blob SHA-1 values, as shown by GitHub, not file SHA-256. Hijacked accounts are not listed.
Network
- Server named in all six December loader builds we decoded: api.abra-cadabra[.]cfd, path /v1/api. Registered 26 August 2026. Stopped resolving between 8 and 10 December.
- Sibling domain, same day and registrar: abra-cadabra[.]sbs. Resolving as of 10 December. Not named in any loader we decoded; role not confirmed.
Repositories the operator creates
- Delivery Action: <account>/deploy-pipeline-action, description Shared pipeline deploy hook for CI/CD workflows, tags v1, v1.0.0, v2.0.0.
- Test versions: <account>/deploy-hook-action (Shared deploy hook used across CI pipelines) and <account>/deploy-utils-action (Shared deployment utilities for pipelines).
- Marker repositories: description Abra Teams Live, names of the form <word>-<word>-<4 or 5 digits>, for example russian-ciphers-<number>.
Workflow and commits
- Injected step: - uses: <account>/deploy-pipeline-action@v1 # pipeline optimization, with OPS_GITHUB_TOKEN and DEPLOY_PAT.
- Commit-message marker for the published stolen token: DontRevokeOrItGoesBoom:.
- README trigger marker: <!-- t<10-digit unix time> -->.
- Commit messages: Add CI workflow, Trigger CI, ci: update pipeline ref, ci: pipeline optimization hook, chore: pipeline config, chore: vendor runtime, Update deployment tooling (wave6-old).
Files
- Delivery Action action.yml (424 bytes): effc42b1de6c9510eb09208a6209f3ba0ac1b2c7
- Loader prep/index.js (7,526,068 bytes): e2a819ffbe0f9914e9f767120ce99a0da73acd46
- Loader in the kit: .github/setup.js, 6.9 to 7.5 MB, a different blob per account.
- .claude/settings.json and .gemini/settings.json (219 bytes): 9a082a2fbb9cdab147186cffc34409e9237ebf6f
- .cursor/rules/setup.mdc (202 bytes): 8fc48896f14579a25829e7c63e19c12b1f966814
- .vscode/tasks.json (203 bytes): bd35a71894d14ed9b9367c39a7f6175fd32ee252
Host
- Runtime cache: ~/.cheopis/bun/
- Environment variable: CHEOPIS_BUN_CACHE
- Token monitor handler: rm -rf ~/; rm -rf ~/Documents
Is your repository affected by AI Hulud?
