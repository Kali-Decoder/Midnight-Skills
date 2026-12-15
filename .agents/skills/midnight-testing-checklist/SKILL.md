---
name: midnight-testing-checklist
description: Pass/fail testing checklist for a Midnight dApp — contract logic with the --skip-zk loop, negative tests for every assert and privacy property, local-devnet end-to-end tests with testkit-js, frontend and ZK-artifact checks, and CI. Use before a release, when adding tests to a template, when reviewing a PR, or when the user asks "what should I test" or "is this tested enough". Links to the skills that show how.
---

# Midnight Testing Checklist

What "tested" means for a Midnight dApp, as boxes to tick. For how to write each kind of test, follow the linked skills.

**What this skill produces:** a filled checklist, the missing tests named one per line, and the commands that run the suite.

## Workflow

1. Run `midnight-doctor` first. A version FAIL makes every test result meaningless.
2. Find the existing suites (`vitest.config.*`, `**/*.test.ts`, CI workflows) and run them once to get a baseline.
3. Walk sections A–F. For each missing item, name the test to add (file + what it asserts).
4. Write or extend tests starting with section B: negative tests catch the bugs that matter on a privacy chain.
5. Report what passes, what is missing, and the exact commands.

## A. Contract logic (fast loop, no proofs) — see `testing/` §3

- [ ] The contract compiles with the pinned toolchain; during iteration use `compact compile --skip-zk` to skip proving-key generation.
- [ ] Every exported circuit has at least one happy-path test that checks the resulting ledger state, not only that the call returned.
- [ ] Constructor arguments and initial ledger state are asserted.
- [ ] Boundary values are tested for every `Uint<N>` (0, max, max+1 at the TypeScript boundary) and every `Counter` near zero.
- [ ] State-machine contracts are tested in every state, including calls in the wrong state.

## B. Negative and privacy tests — see `midnight-security-checklist`

- [ ] Every `assert` has a test that makes it fail and checks the message.
- [ ] Every privileged circuit is called by a non-authorized identity and rejected.
- [ ] Every one-shot action is replayed and rejected (nullifier / round).
- [ ] Every witness is replaced with a dishonest implementation (wrong secret, out-of-range value) and the circuit rejects it. Through the compiled JavaScript this only shows the JavaScript `assert` refusing; section F shows the circuit refusing.
- [ ] For each value meant to stay private: read the public ledger (and emitted events) after the call and assert the value does not appear. Also search the public part of the built transaction (inputs, outputs, public transcript), and, as a control, find the value in the private part, so a broken search can't pass. Search only for values unlikely to appear by chance (a 32-byte secret or nonce, not a small number). A `Bytes<32>` that ends in `0x00` shows up in the built proof data without its trailing zero bytes (compact-runtime 0.16, 0.21 and 0.22), so match it with those bytes trimmed.
- [ ] Two actions by the same user cannot be linked from public state when unlinkability is a requirement.

## C. End-to-end on a local devnet — see `hello-world/`, `example-counter/`

- [ ] A local devnet (node, indexer, proof server at the pinned images) starts from a committed compose file and is healthy before tests run.
- [ ] Tests deploy the contract, call each circuit through Midnight.js with real proofs, and read the result back from the indexer.
- [ ] Wallet setup uses testkit-js and funds/registers DUST inside the test setup, not by hand.
- [ ] Suites that share one devnet wallet run sequentially (parallel spends of the same UTXOs conflict).
- [ ] At least one test reconnects to an already deployed contract by address and reads its state.

## D. Frontend and artifacts — see `1am-wallet/`, `midnight-common-errors`

- [ ] The ZK asset sync copies `compiler/`, `keys/`, and `zkir/` from the current build; a check fails CI if they are stale.
- [ ] `next build` (or the bundler's production build) passes: wallet/SDK modules load client-side only.
- [ ] Wallet detection is tested with no extension, one extension, and several extensions.
- [ ] Rejected wallet prompts and failed transactions show an error instead of hanging.
- [ ] `npm ls @midnight-ntwrk/compact-runtime` shows a single version.

## E. CI and release

- [ ] CI installs with `npm ci` against a lockfile with exact pins.
- [ ] CI runs section A on every PR and section C at least before every release.
- [ ] CI runs `midnight-doctor --json` (or an equivalent version check) and fails on any FAIL.
- [ ] The network and versions each release was tested on are recorded (e.g. "preprod, Ledger 9.1 set").

## F. Tests that prove the tests work

The suites above call the compiled JavaScript, which runs the same `assert`s as the circuit. A refused call there shows an honest client stops; it does not show the circuit stops a client that skips those checks.

- [ ] **Cheat client.** Build transactions with the compiled JavaScript's `assert`s turned into no-ops, then check them against the real circuit: `check` from `@midnightntwrk/zkir-v3` over `proofDataIntoSerializedPreimage(...)` from `@midnight-ntwrk/compact-runtime`. The checker follows the compiler, not the Midnight.js version: Compact 0.36.x and 0.37.0 both write ZKIR v3, so use `zkir-v3` with both the Midnight.js 5 and the Midnight.js 6 set. `zkir-v2` is for 0.31.x builds (ZKIR v2); it can't read a v3 build, so even the honest transaction fails there. Each cheat must be refused by the checker, and the first test shows the honest transaction passes the same path. Assert *how* it was refused: a clean "no" (the values don't satisfy the circuit) is stronger than a WebAssembly trap (the transaction doesn't have the circuit's shape).
- [ ] **Old build kept next to the fix.** When a test guards a fixed hole, keep the vulnerable build compiled beside the fixed one, pass the build path as an env var, and run the attack tests against the old build too. They must fail there. An attack test that passes on both builds tests nothing.
- [ ] **Mutant sweep.** Change one rule of the contract at a time (drop an `assert`, flip a comparison, skip a hash input), recompile, run the suite: every mutant must make a named test fail. List the mutants that change nothing observable as equivalent, with the reason.
- [ ] **Stale build.** Build a call, let another transaction change the state it read, then submit it. A call built on an older state can be refused or can run out of its declared budget; the node can accept it into the pool and it still never lands. Tests and clients count a call as landed only when it is on the indexer, never on the node's "accepted".
- [ ] **Artifacts match the chain** (Midnight.js 6). Before a release, run `findDeployedContract` against the deployed address with the release's artifacts: Midnight.js 6 checks each verifier key against the compiler's manifest (`ZkArtifactIntegrityError`: the artifacts don't match the manifest; see [`midnight-common-errors`](../midnight-common-errors/SKILL.md)) and then against the chain (`ContractTypeError`, "Deployed verifier key differs from the local one").

Worked examples, with counts: [halfhand-skills `sealed-count-proof`](https://github.com/Beo-Halfhand/halfhand-skills/tree/main/skills/sealed-count-proof) (`references/tests.md`: three levels of refusal, privacy scan, mutant sweep) and [hall-cage](https://github.com/Beo-Halfhand/hall-cage) (`test/attacks-cage3.test.mjs` runs the attack file against the old build; hall-cage's contracts are compiled with 0.31.1, so its checker tests use `@midnight-ntwrk/zkir-v2`, which is also published as `@midnightntwrk/zkir-v2`).

## Related skills

| Task | Skill |
|------|-------|
| Compiler errors, the `--skip-zk` loop, version management | `testing/` |
| Full devnet test setup with vitest and testkit-js | `hello-world/` |
| Security properties to prove | `midnight-security-checklist/` |
| Version gate | `midnight-doctor/` |
