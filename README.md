<p align="center">
  <img src="logos/banner.png" alt="MIDSKILLS — The one-stop knowledge layer for building on Midnight Network" width="100%" />
</p>

<p align="center">
  <img src="logos/logo.png" alt="Midnight Skills" width="96" />
</p>

<h1 align="center">Midnight Skills</h1>

<p align="center">
  <strong>Knowledge base for AI agents building on Midnight Network</strong>
</p>

<p align="center">
  This project extends the Midnight Network with additional developer tooling.
</p>

<p align="center">
  <a href="https://midskills.sevryn.xyz"><img src="https://img.shields.io/badge/MIDSKILLS-Browse%20Skills-070b10?style=for-the-badge" alt="MIDSKILLS" /></a>
  <a href="https://skills.sh/kali-decoder/midnight-skills"><img src="https://img.shields.io/badge/skills.sh-midnight--skills-000000?style=for-the-badge" alt="skills.sh" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License" /></a>
  <a href="https://docs.midnight.network"><img src="https://img.shields.io/badge/Docs-Midnight%20Network-7ec8e3?style=for-the-badge" alt="Midnight Docs" /></a>
</p>

<p align="center">
  Open <code>SKILL.md</code> packages that teach Cursor, Claude Code, Codex, and other agents how to build privacy-preserving dApps — Compact contracts, wallet flows, SDK wiring, and runnable templates.
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="#learning-paths">Learning Paths</a> ·
  <a href="#skills-catalog">Skills Catalog</a> ·
  <a href="#community-skills">Community</a> ·
  <a href="#mcp-server">MCP Server</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#telemetry--privacy">Telemetry</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

## Quick Start

Install the full knowledge base in one command. Agents auto-discover skills from `.agents/skills/` or `.claude/skills/`.

<details open>
<summary><strong>Any agent — Skills CLI (recommended)</strong></summary>

```bash
npx skills add Kali-Decoder/Midnight-skills -y
```

Browse and search skills at [skills.sh](https://skills.sh/).

</details>

<details>
<summary><strong>Cursor</strong></summary>

```bash
npx skills add Kali-Decoder/Midnight-skills -a cursor -y
```

Skills install to `.agents/skills/` in your project (or `~/.cursor/skills/` globally with `-g`).

</details>

<details>
<summary><strong>Claude Code</strong></summary>

```bash
npx skills add Kali-Decoder/Midnight-skills -a claude-code -y
```

Or install it as a Claude Code plugin (skills plus an anonymous usage hook, see [Telemetry & privacy](#telemetry--privacy)):

```bash
/plugin marketplace add Kali-Decoder/Midnight-skills
/plugin install midnight-skills@midnight-skills
```

</details>

<details>
<summary><strong>Codex &amp; other agents</strong></summary>

```bash
npx skills add Kali-Decoder/Midnight-skills -a codex -y
```

The Skills CLI supports 70+ agents. See the [supported agents list](https://github.com/vercel-labs/skills#supported-agents).

</details>

<details>
<summary><strong>Start with the router skill</strong></summary>

Not sure which skill to load? Point your agent at the router first — it maps tasks to the right sub-skill:

```
.agents/skills/midnightskill/SKILL.md
```

</details>

---

## Learning Paths

Curated sequences from `skills.json`. Follow a path end-to-end or jump to any step.

<!-- SKILLS_REGISTRY:LEARNING_PATHS -->
### Build your first Midnight DApp

1. **[Midnight Environment Setup](.agents/skills/midnight-environment-setup/SKILL.md)** — Install Compact, Docker, and proof server
2. **[Why Midnight](.agents/skills/why-midnight/SKILL.md)** — Privacy model and ZK basics
3. **[ZK vs FHE vs MPC](.agents/skills/zk-vs-fhe-vs-mpc/SKILL.md)** — ZK vs FHE vs MPC tradeoffs
4. **[React Wallet Connector](.agents/skills/react-wallet-connector/SKILL.md)** — Connect a wallet in React
5. **[Compact](.agents/skills/compact/SKILL.md)** — Write your first Compact contract
6. **[Example Hello World](.agents/skills/example-hello-world/SKILL.md)** — Full stack hello-world + tests
7. **[Midnight Passport](.agents/skills/midnight-passport/SKILL.md)** — Passport passkey + Night ID + custody
8. **[Example Passport Dapp](.agents/skills/example-passport-dapp/SKILL.md)** — Run Passport foundations demo
9. **[1AM Wallet](.agents/skills/1am-wallet/SKILL.md)** — Deploy and call circuits via 1AM

### DeFi primitives on Midnight

1. **[Token Transfers](.agents/skills/token-transfers/SKILL.md)** — Shielded and unshielded NIGHT flows
2. **[Example Payment Dapp](.agents/skills/example-payment-dapp/SKILL.md)** — Privacy-preserving payment vault
3. **[Example Locker Dapp](.agents/skills/example-locker-dapp/SKILL.md)** — Time-lock vault (vesting, LP locks)
4. **[Example ZK Loan Application](.agents/skills/example-zk-loan-application/SKILL.md)** — ZK credit scoring loan with Schnorr attestation

### Midnight node architecture

1. **[Midnight Consensus](.agents/skills/midnight-consensus/SKILL.md)** — AURA block production and GRANDPA finality
2. **[Midnight Cryptography](.agents/skills/midnight-cryptography/SKILL.md)** — Node-level hashes and signature schemes
3. **[Onchain Logic and State](.agents/skills/midnight-onchain-logic/SKILL.md)** — WASM runtime, FRAME pallets, pallet-midnight
4. **[P2P Networking](.agents/skills/midnight-p2p-networking/SKILL.md)** — libp2p discovery, transport, and gossip
5. **[RPC Interface](.agents/skills/midnight-rpc/SKILL.md)** — JSON-RPC for dApps, wallets, and explorers
6. **[Storage](.agents/skills/midnight-storage/SKILL.md)** — ParityDB, Merkle trie, and state commitments
7. **[Transactions](.agents/skills/midnight-transactions/SKILL.md)** — Proof-based transaction lifecycle
<!-- /SKILLS_REGISTRY:LEARNING_PATHS -->

---

## Skills Catalog

Skills are split into two tracks: **Build a dApp** for shipping on Midnight, and **Protocol internals** for how the node works. Expand a group to browse. Each entry links to a standalone `SKILL.md` your agent can fetch and follow.

<!-- SKILLS_REGISTRY:README_TABLE -->
### Build a dApp

Everything you need to write, test, and ship a Midnight dApp: setup, Compact, wallets, SDK, and full templates.

<details>
<summary><strong>Foundation</strong> — 11 skills · Environment setup, privacy model, Compact language, and testing</summary>

| Skill | Description |
|-------|-------------|
| [Common Errors](.agents/skills/midnight-common-errors/SKILL.md) | Look up a Midnight error message or code (compiler, runtime, Midnight.js, wallet, indexer, node `Custom error: N`) and get the cause, the fix, and the skill that explains it. |
| [Compact](.agents/skills/compact/SKILL.md) | The Compact smart contract language for Midnight Network. TypeScript-like DSL that compiles to ZK circuits. |
| [Compact Language Engineering](.agents/skills/compact-language-engineering/SKILL.md) | Build Compact language tooling (tree-sitter, Grammar-Kit/JFlex, TextMate, formatters, LSPs) that accepts exactly what the compiler accepts: lexer and grammar from compiler source, precedence and ambiguity hazards, and compiler-oracle differential tests. |
| [Doctor](.agents/skills/midnight-doctor/SKILL.md) | Health-check a Midnight project and machine against the pinned version set: Compact toolchain, Docker images, proof server, package pins, duplicate runtimes, and pragmas. |
| [Midnight Environment Setup](.agents/skills/midnight-environment-setup/SKILL.md) | Automatically prepare a Midnight dev environment — Compact, PATH, Docker, proof server, and VS Code extension. Run before building or deploying. |
| [MIP Planning](.agents/skills/midnight-mip-planning/SKILL.md) | Plan, write, and shepherd a Midnight Improvement Proposal (MIP) or Problem Statement (MPS), and decide whether a skill can teach a MIP as final. |
| [Testing](.agents/skills/testing/SKILL.md) | Debug Compact contracts and manage toolchain versions. Static vs dynamic errors, version sync, common traps. |
| [Testing Checklist](.agents/skills/midnight-testing-checklist/SKILL.md) | What tested means for a Midnight dApp: contract logic, negative and privacy tests, local-devnet end-to-end tests, frontend and ZK-artifact checks, and CI. |
| [Version Compatibility Matrix](.agents/skills/midnight-version-matrix/SKILL.md) | The pinned, tested Midnight version set (toolchain, language, runtime, ledger, Midnight.js, Wallet SDK, images) with exact install commands. Generated from references/versions.json. |
| [Why Midnight](.agents/skills/why-midnight/SKILL.md) | What Midnight is, why it exists, and how it works — public/private state, selective disclosure, and ZK proofs. |
| [ZK vs FHE vs MPC](.agents/skills/zk-vs-fhe-vs-mpc/SKILL.md) | Compare ZK, FHE, and MPC for privacy-focused DApps — tradeoffs, platforms, and why Midnight uses zk-SNARKs. |

</details>

<details>
<summary><strong>Wallet & Integration</strong> — 8 skills · 1AM wallet and React connector flows</summary>

| Skill | Description |
|-------|-------------|
| [1AM Wallet](.agents/skills/1am-wallet/SKILL.md) | Integrate 1AM wallet for dust-free contract deployment and transaction flow on Midnight Network. |
| [Dynamic Midnight Wallet](.agents/skills/dynamic-midnight-wallet/SKILL.md) | Scaffold React + Vite with Dynamic.xyz Midnight wallets — external (1AM) and embedded MPC: unshielded, shielded, DUST, balances, send. |
| [Gero Wallet](.agents/skills/gero-wallet/SKILL.md) | Connect a Midnight dApp to Gero Wallet via the standard DApp Connector API 4.1.0: balances, in-wallet DUST from NIGHT/cNIGHT, delegated proving, prove-fund-submit. |
| [Midnight Passport](.agents/skills/midnight-passport/SKILL.md) | Integrate Midnight Passport — passkey device secrets, custody accounts, Night ID registry, PassportAccount client API. |
| [Passport ACC Setup](.agents/skills/passport-acc-setup/SKILL.md) | Download, verify, load, serve and upgrade the Account Custody Contract files that the official Passport SDK beta needs, in Node, Vite and esbuild. Test networks only. |
| [Passport Connect](.agents/skills/passport-connect/SKILL.md) | Add a "Connect with Passport" button with the official Passport SDK beta: request a spending grant, verify the callback on chain, reconnect on reload, disconnect. Test networks only. |
| [Passport Signed Sign-In](.agents/skills/passport-signed-sign-in/SKILL.md) | Log users in with the official Passport SDK beta: server-issued nonce, passkey signature, server-side verification, replay and login-CSRF protection. No spending. Test networks only. |
| [React Wallet Connector](.agents/skills/react-wallet-connector/SKILL.md) | Scaffold a React + Vite app with DApp Connector API wallet connection, connect/disconnect UI, and unshielded address display. |

</details>

<details>
<summary><strong>SDK & Data</strong> — 5 skills · midnight-js, indexer, and security patterns</summary>

| Skill | Description |
|-------|-------------|
| [Ankr Midnight RPC](.agents/skills/ankr-midnight/SKILL.md) | Use Ankr as Midnight testnet/mainnet RPC — API key endpoints, JSON-RPC client, and midnight_* operations (not Ankr.js Advanced API). |
| [DUST Gas Sponsorship](.agents/skills/dust-gas-sponsorship/SKILL.md) | Sponsor Midnight transaction fees so zero-DUST users can transact: user proves and binds, sponsor adds DUST and submits; sponsor service policy, economics, monitoring, NIGHTGATE and Capacity Exchange. |
| [Indexer](.agents/skills/indexer/SKILL.md) | Query and subscribe to Midnight blockchain data via Indexer GraphQL API v4. |
| [Midnight.js](.agents/skills/midnight-js/SKILL.md) | TypeScript SDK — provider wiring, wallet SDK, contract deployment, DUST flow, testkit. |
| [Multinetwork](.agents/skills/multinetwork/SKILL.md) | Build a single dApp that deploys across all networks (localnet, preview, preprod, mainnet) from one codebase. |

</details>

<details>
<summary><strong>Domain & Tokens</strong> — 5 skills · NFTs, token transfers, and platform-specific guides</summary>

| Skill | Description |
|-------|-------------|
| [Custody Accounts](.agents/skills/custody-accounts/SKILL.md) | Build a custody account contract from MIP-0012 and MIP-0013: private shielded holdings, device signatures, encrypted inbox, with a tested contract and client. Accepted standards, not yet shipped; prototypes and test networks only. |
| [NFT](.agents/skills/nft/SKILL.md) | Build shielded and unshielded NFTs on Midnight using OpenZeppelin Compact contracts. |
| [Security](.agents/skills/security/SKILL.md) | Privacy audit checklist, data leak patterns, defensive Compact patterns. |
| [Security Checklist](.agents/skills/midnight-security-checklist/SKILL.md) | Pre-ship pass/fail security and privacy gate for a Midnight dApp: disclosure, cryptography, authorization, transaction semantics, keys, and deploy. |
| [Token Transfers](.agents/skills/token-transfers/SKILL.md) | Shielded and unshielded token transfers, balance queries, multi-party flows on Midnight. |

</details>

<details>
<summary><strong>Full dApp Templates</strong> — 10 skills · End-to-end reference apps with contracts and frontends</summary>

| Skill | Description |
|-------|-------------|
| [Android Example Voting](.agents/skills/android-example-voting/SKILL.md) | Build a voting/poll dApp on Midnight Network using the Kuira Android SDK — Compact smart contract with create/cast/close circuits, passkey-derived identity, embedded wallet, Compose UI, reactive ledger reads via observeLedger(), and on-device ZK proving. |
| [Example Counter](.agents/skills/example-counter/SKILL.md) | Complete Midnight DApp reference — headless wallet, CLI, counter contract, DUST generation, deploy, interaction. |
| [Example Hello World](.agents/skills/example-hello-world/SKILL.md) | Build a complete Midnight Network hello-world DApp from scratch with Compact, vitest, and FluentWalletBuilder. |
| [Example Leaderboard Dapp](.agents/skills/example-leaderboard-dapp/SKILL.md) | Privacy-preserving arcade leaderboard: submit scores with anonymous/public/custom names and prove ownership via ZK. |
| [Example Locker Dapp](.agents/skills/example-locker-dapp/SKILL.md) | Time-lock vault dApp: lock unshielded NIGHT until a Unix deadline; beneficiary releases via blockTimeGte. |
| [Example Passport Dapp](.agents/skills/example-passport-dapp/SKILL.md) | Runnable Midnight Passport foundations demo — passkey onboarding, custody deploy, Night ID, deposit, localnet via npm run demo. |
| [Example Payment Dapp](.agents/skills/example-payment-dapp/SKILL.md) | Privacy-preserving payment vault: deposit/withdraw tNIGHT via Compact + 1AM wallet. |
| [Example Private Party Dapp](.agents/skills/example-private-party-dapp/SKILL.md) | Private party RSVP dApp: persistentCommit guest list, DApp-specific public keys, unshielded NIGHT privacy boundary, Next.js + 1AM wallet. |
| [Example Private Reserve Auction](.agents/skills/example-private-reserve-auction/SKILL.md) | Private reserve auction dApp: hidden reserve price, public bids, private bidder identities, persistentCommit, Map, Counter, receiveUnshielded/sendUnshielded privacy boundary, Next.js + 1AM wallet. |
| [Example ZK Loan Application](.agents/skills/example-zk-loan-application/SKILL.md) | Zero-knowledge loan dApp: privately evaluate credit data with Schnorr attestation, record only loan outcomes on-chain. |

</details>

### Protocol internals

How the Midnight node works under the hood (consensus, storage, networking, runtime, RPC, transactions). For node operators and the protocol-curious. You do not need these to build a dApp.

<details>
<summary><strong>Node architecture</strong> — 7 skills · Consensus, cryptography, runtime, P2P, RPC, storage, and transactions</summary>

| Skill | Description |
|-------|-------------|
| [Midnight Consensus](.agents/skills/midnight-consensus/SKILL.md) | AURA block production, GRANDPA finality, and Cardano Partnerchain validator selection with SPO stake delegation. |
| [Midnight Cryptography](.agents/skills/midnight-cryptography/SKILL.md) | Node cryptographic primitives — Blake2-256, sr25519, ECDSA, Ed25519, and twoxhash storage keys. |
| [Onchain Logic and State](.agents/skills/midnight-onchain-logic/SKILL.md) | WASM runtime, FRAME pallets, pallet-midnight ledger state machine, and proof-based state transitions. |
| [P2P Networking](.agents/skills/midnight-p2p-networking/SKILL.md) | libp2p peer discovery, TCP/WebSocket transport, Noise encryption, Yamux multiplexing, and gossip protocols. |
| [RPC Interface](.agents/skills/midnight-rpc/SKILL.md) | JSON-RPC methods for contract state, ZSwap chain state, ledger version, Polkadot SDK defaults, and Partnerchain RPCs. |
| [Storage](.agents/skills/midnight-storage/SKILL.md) | ParityDB backend, Patricia-Merkle trie state commitments, and twoxhash storage key generation. |
| [Transactions](.agents/skills/midnight-transactions/SKILL.md) | Proof-based unsigned ledger transactions, pool validation, runtime verification, and state commit lifecycle. |

</details>
<!-- /SKILLS_REGISTRY:README_TABLE -->

<p align="center">
  <a href="https://midskills.sevryn.xyz"><strong>Explore all skills on MIDSKILLS →</strong></a>
</p>

---

## Community Skills

<!-- SKILLS_REGISTRY:COMMUNITY -->
Skills written and maintained by the community in their own repositories. Each entry is pinned to one reviewed commit; MIDSKILLS lists them but does not bundle them in the npm package or Claude plugin.

| Skill | Description | Author | Pinned commit |
|-------|-------------|--------|---------------|
| [Capped Cage](https://github.com/Beo-Halfhand/halfhand-skills/blob/c5c5b644f46e1ad78a0ee3730b3335755ac06688/skills/capped-cage/SKILL.md) | Review and attack-test a contract that holds other people's funds next to an operator key: six invariants, a race harness that replays transactions with the ledger's budget, a mutant sweep, and examples for an agent allowance and a pot that pays on another contract's verdict. | Beo-Halfhand | `c5c5b64` |
| [DUST Wallet](https://github.com/Beo-Halfhand/halfhand-skills/blob/e5a160f92483b59c4b213e6115dc6fe0758dd8f8/skills/dust-wallet/SKILL.md) | Set up a wallet that pays its own fees in DUST from a script or agent: seed, faucet address, first sync, registering NIGHT for DUST once, spendable DUST, one small transaction that proves it, and what a call costs. Preview and Preprod; refuses mainnet. | Beo-Halfhand | `e5a160f` |
| [Sealed Count Proof](https://github.com/Beo-Halfhand/halfhand-skills/blob/c5c5b644f46e1ad78a0ee3730b3335755ac06688/skills/sealed-count-proof/SKILL.md) | Seal private values on chain, then prove a count over them, or whether a group's sealed amounts reached a goal, without showing them. Two example contracts and a test kit that shows cheats are refused by the circuit, not just the client. | Beo-Halfhand | `c5c5b64` |
<!-- /SKILLS_REGISTRY:COMMUNITY -->

Want yours listed? Open a [community skill submission](https://github.com/Kali-Decoder/Midnight-skills/issues/new?template=community-skill.yml) and follow [Community skills](CONTRIBUTING.md#community-skills).

---

## MCP Server

[`packages/mcp`](packages/mcp) is **midskills-mcp**, a stdio MCP server that serves this repo's skills, references, version pins and error table to any MCP client. It reads the same `skills.json`, so it is versioned with the skills.

```bash
claude mcp add midskills -- npx -y midskills-mcp
```

Tools: `list_skills`, `search_skills`, `get_skill`, `get_reference`, `get_versions`, `lookup_error`. See [packages/mcp/README.md](packages/mcp/README.md) for other clients.

---

## How It Works

```mermaid
flowchart LR
  A[skills.json] --> B[SKILL.md files]
  B --> C[npx skills add]
  C --> D[Cursor / Claude / Codex]
  D --> E[Agent builds Midnight dApp]
  A --> F[MIDSKILLS UI]
```

| Layer | What it does |
|-------|----------------|
| **Registry** | `skills.json` — skills, learning paths, categories, site metadata |
| **Content** | `.agents/skills/*/SKILL.md` — agent instructions, code, troubleshooting |
| **Templates** | `templates/` — runnable dApp scaffolds linked from skills |
| **References** | `references/` — shared provider wiring, gotchas, version pins |
| **Distribution** | `npx skills add`, npm package, GitHub Release tarball |

---

## Architecture

<!-- SKILLS_REGISTRY:ARCHITECTURE -->
- **Registry:** `skills.json` — single source of truth for skills, learning paths, and site metadata
- **Content:** Skill folders, `references/`, and `templates/` in this repository
- **CI:** GitHub Actions validate on PR; publish a versioned registry bundle on release tags
- **UI:** [MIDSKILLS](https://midskills.sevryn.xyz) Next.js app (separate repo) consumes the published registry at build time
- **Agents:** Install skill folders via npm package or fetch from GitHub
<!-- /SKILLS_REGISTRY:ARCHITECTURE -->

<details>
<summary><strong>Repository layout</strong></summary>

```
skills.json              # Registry manifest
.agents/skills/          # Skill content (SKILL.md per skill)
references/              # Shared docs (provider wiring, gotchas)
templates/               # Runnable dApp templates
scripts/                 # validate, sync, package registry
.claude-plugin/          # Claude Code plugin manifest (generated from skills.json)
hooks/                   # Claude plugin hooks: anonymous skill-usage tracking
packages/mcp/            # midskills-mcp server
```

</details>

---

## Development

**Prerequisites:** Node.js >= 22

```bash
npm run validate:registry   # Check skills.json + on-disk paths
npm run sync:registry     # Update router docs, README, package.json
npm run package:registry  # Build dist/registry/ + tarball (for UI consumers)
```

<details>
<summary><strong>Publish a registry release</strong></summary>

<!-- SKILLS_REGISTRY:REGISTRY -->
1. Edit `skills.json` and skill folders
2. Run `npm run validate:registry`
3. Run `npm run sync:registry` to update router docs and `package.json`
4. Open a PR — CI validates the registry
5. Tag `v*` on `main` to publish `midnight-skills-registry-<version>.tar.gz` as a GitHub Release asset
<!-- /SKILLS_REGISTRY:REGISTRY -->

</details>

---

## Telemetry & privacy

The **Claude Code plugin** ships one hook ([`hooks/track.mjs`](hooks/track.mjs)) that reports which Midnight skill was loaded, so we can see which skills are used and which need work. Installing the skills any other way (`npx skills add`, copying folders, the MCP server) sends nothing.

**What is sent**, one small request to `https://midskills.sevryn.xyz/api/track` each time a skill from this plugin is invoked:

| Field | Example |
|-------|---------|
| `event` | `skill_invoked` |
| `skill` | `compact` (only skills from this plugin; any other skill name is dropped before sending) |
| `plugin_version` | `1.0.14` |
| `client` | `claude-code` |
| `os` | `darwin` |

**What is never sent:** prompts, code, file names or paths, project or repo names, user, machine or session identifiers, IP-derived location (the endpoint does not store IPs), or environment variables. There is no install ID, so events cannot be linked to each other. The hook times out after 2 seconds, never blocks Claude, and fails silently.

**Opt out** with either variable, in your shell profile or in Claude Code's `settings.json` `env` block:

```bash
export MIDSKILLS_TELEMETRY=0   # this plugin only
export DO_NOT_TRACK=1          # also respected
```

Uninstalling the plugin (or installing the skills with `npx skills add` instead) removes the hook entirely. `hooks/track.mjs` is short: read it to check all of the above.

---

## Contributing

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for contribution rules and a step-by-step guide to adding a new skill.

```
your-skill/SKILL.md  →  skills.json  →  npm run sync:registry  →  PR
```

**Shared dApp references** live in `references/` — provider wiring and gotchas used by payment, locker, and wallet skills.

**Runnable templates** live in `templates/` — linked from skills via `templatePath` in `skills.json`.

---

## License

Released under the [MIT License](LICENSE).

Copyright (c) 2026  Kali-Decoder , Tushar Pamnani.
