---
name: custody-accounts
description: >
  Build a Midnight custody account: one Compact contract per user that holds their shielded and unshielded tokens and
  releases them only on a signature from an enrolled device. Follows MIP-0012 (custody) and MIP-0013 (multi-key
  authorisation), both Accepted but not yet Implemented or Active. Use when a user asks for a "custody contract",
  "smart account", "contract wallet", "multi-device account", "hold shielded coins in a contract privately",
  "encrypted inbox", "viewing key for a contract", "Schnorr signature in Compact", or mentions MIP-0012, MIP-0013 or
  MPS-0018. To add the official Passport SDK to an app use passport-connect; for the older Passport demo use
  midnight-passport.
author: Kali-Decoder
---

# Custody Accounts (MIP-0012 + MIP-0013)

Build a contract that holds a user's tokens without publishing its shielded holdings, and that only the user's own devices can spend from.

> **Accepted is not shipped.** MIP-0012 and MIP-0013 were Accepted on 15 Dec 2026 (statuses read at MIP repo commit `d3784f1`, 28 Dec 2026). Independent cryptographer review and a public test network deployment are still open items in both. Use this for prototypes and test networks. Do not tell a user it is safe for real funds.

**What this skill produces:**

- `custody-account.compact`: a small contract with 9 circuits ([`references/contract.md`](references/contract.md))
- `signer.ts`, `inbox.ts`, `witnesses.ts`: device signing, encrypted coin records, coin selection ([`references/client.md`](references/client.md))
- `custody.test.ts`: simulator tests, including attacks ([`references/tests.md`](references/tests.md))

**Primary references** (the specs win over this skill):

- MIP-0012 Contract Custody: https://github.com/midnightntwrk/midnight-improvement-proposals/blob/main/mips/mip-0012-native-asset-custody.md
- MIP-0013 Account Authorisation: https://github.com/midnightntwrk/midnight-improvement-proposals/blob/main/mips/mip-0013-account-authorisation.md
- Full reference contract, 73 circuits: https://github.com/midnightntwrk/passport/tree/main/contract

**Key architecture notes:**

- **Never store a shielded coin's nonce, color or value in ledger state.** The common `Map<color, QualifiedShieldedCoinInfo>` pattern publishes the user's holdings. Here the wallet keeps the coin and passes it in as a witness.
- **A witness is untrusted.** The signature must cover the exact coin the witness returns, and the circuit must check its color.
- **One gate.** Every circuit that releases assets or changes settings calls `require_authorised`. Only deposits and first activation do not.
- **Never use `ownPublicKey()` for authorisation.** The caller supplies it and nothing proves it.
- **Reading and spending are separate.** The encryption secret reveals the holdings but cannot move them.

---

## Which skill do I need?

| The user wants | Use |
|---|---|
| Users to connect an existing Passport account to a dApp | `passport-connect/` |
| Login with Passport | `passport-signed-sign-in/` |
| The older Passport demo (hash-based auth, holdings in public state) | `midnight-passport/` |
| **Their own custody contract that follows the MIPs** | **This skill** |

If a user only needs accounts in an app, recommend the official Passport SDK first. A custom custody contract is a security project.

---

## Workflow

1. Tell the user the status above and confirm that a prototype is what they want.
2. Re-check both MIP statuses with the script in `midnight-mip-planning/` §2.
3. Copy the contract, compile it, and copy the client files (§1).
4. Run the tests **before** you change anything (§6).
5. Wire deploy and activation (§2), then deposits (§3), then withdrawals (§4).
6. Decide on the open gaps with the user (§7). Do not hide them.

---

## 1) Set up

```bash
npm install --save-exact @midnight-ntwrk/compact-runtime@0.21.0
compact compile +0.36.1 src/custody-account.compact managed
```

Expected layout: `src/` holds the contract and client files, and `managed/` holds the compiler output. Add `--skip-zk` while you iterate. A full compile creates about 480 MB of proving keys in total.

| Circuit | Who can call it | Purpose |
|---|---|---|
| `activate_initial_device` | Anyone, but only the committed key works | Turns the account on |
| `deposit_unshielded`, `deposit_shielded` | Anyone | Fund the account |
| `withdraw_unshielded`, `withdraw_shielded` | Enrolled device | Release tokens |
| `append_inbox` | Enrolled device | Save the record of a change coin |
| `rotate_enc_key` | Enrolled device | Replace the encryption key |
| `add_device`, `remove_device` | Enrolled device | Manage devices |

---

## 2) Deploy and activate

A constructor cannot know its own contract address, so the first device cannot be enrolled at deploy time. Deploy with a commitment, then activate:

```ts
const device = new Device();
const viewing = await newViewingKey();
const salt = crypto.getRandomValues(new Uint8Array(32)); // new for every account

// Constructor arguments:
const bootCommitment = pureCircuits.boot_commitment_of(salt, device.pk);
const encKey = viewing.encKey;

// First call, straight after deploy:
// activate_initial_device(device.pk, salt)
```

- **Save the device key, the salt and the viewing secret before you submit the deploy.** If any deposit arrives first and the key or salt is lost, the funds are stuck.
- Reusing a salt links the user's accounts to each other.
- Wire `deployContract` and `callTx` as in `midnight-js/`.

**Retire the contract maintenance authority.** Whoever holds it can replace a circuit's verifier key and bypass every check in this contract. Do it after the last verifier key is installed, or tell the user plainly who still holds it.

**Deploy size.** The 9 verifier keys total 19,665 bytes. The Passport reference team saw node 2.1.0-rc.4 refuse a deployment planned at 25 KB per transaction, and now limits each one to 15 KB. This contract was not deployed for this skill, so test it on a local network. If the node refuses it, install the remaining keys with maintenance updates, as the reference [`wave-deploy.ts`](https://github.com/midnightntwrk/passport/blob/main/contract/src/wallet/wave-deploy.ts) does.

---

## 3) Deposit

**Unshielded:** call `deposit_unshielded(color, amount)`. The color and amount are public. NIGHT is the all-zero color.

**Shielded:** the depositor encrypts the coin's details to the account's public `enc_key`:

```ts
const entry = await sealEntry(ledger(state).enc_key, coin); // coin = { nonce, color, value }
// deposit_shielded(coin, entry)
```

The inbox replaces the normal coin ciphertext, which the ledger does not allow on outputs owned by a contract.

**Find the coins again** from chain data alone:

```ts
for (let i = 0n; i < l.inbox_count; i++) {
  const coin = await openEntry(viewing.secret, l.inbox.lookup(i));
  if (!coin) continue; // unreadable: skip it, never throw
  // Check that the coin's commitment exists on chain before you show it as balance.
}
```

- **The contract cannot check that an entry matches its coin.** A dishonest depositor can write a false one. Verify the commitment on chain before you count it.
- After a deposit, record the coin's `mt_index` from the transaction's position in the commitment tree. A wrong index fails when proving, so it cannot spend the wrong coin.
- A depositor can see when their coin is first spent, because they know its details.

---

## 4) Withdraw

Every gated circuit takes its own arguments, then the five values that `sign` returns:

```ts
const l = ledger(state);
const useCounter = findUseCounter(l.devices, account, device.pk, l.device_epoch);
if (useCounter === undefined) throw new Error('This device is not enrolled.');

const auth = device.sign(useCounter, (sigR, grind) =>
  pureCircuits.challenge_withdraw_unshielded(
    account, sigR, device.pk, color, amount, recipient, l.auth_nonce, grind));

// withdraw_unshielded(color, amount, recipient, ...auth)
```

`account` is `{ bytes: <32-byte contract address> }`. Show the user the recipient, token and amount before signing.

For a **shielded** withdrawal, the coin is part of what is signed. Put that same coin in private state:

```ts
const coin = { nonce, color, value, mt_index };
privateState.spend = coin;
const auth = device.sign(useCounter, (sigR, grind) =>
  pureCircuits.challenge_withdraw_shielded(
    account, sigR, device.pk, recipient, color, amount, coin, l.auth_nonce, grind));
// withdraw_shielded(recipient, color, amount, ...auth) returns the change coin, or none
```

**Handle change straight away:**

1. Save the returned change coin locally. At this point your app has the only copy of its details.
2. Capture its `mt_index` from the withdrawal transaction.
3. Call `append_inbox` with `sealEntry(enc_key, change)`, so it can be recovered from the chain.

**Never send the change back to the contract yourself.** `sendShielded` already did. A `sendImmediateShielded(change, self)` call spends that coin, and saving the spent one strands the money.

**Paying another custody account:** by default, send to a coin key the recipient controls, and let them deposit it separately. Paying their contract directly links both accounts in public forever, so it needs an explicit user choice. This contract does not include that circuit.

---

## 5) Devices and keys

- **Add:** the new device creates its own key and shares only `pk`. Check that `pk` over a trusted channel: any single device can spend everything.
- **Remove:** pass the device's *current* entry, `pureCircuits.device_entry(account, pk, epoch, useCounter)`. The last device cannot be removed.
- **Signatures work once.** Each gated call advances `auth_nonce` and the device's counter. A deposit does not, so it does not cancel a pending signature.
- **Rotate the encryption key** with `rotate_enc_key`, then re-seal every held coin under the new key. The old key still reads old entries.
- **Sharing the viewing secret** gives an accountant or auditor read access to shielded holdings. It cannot be withdrawn for past entries.

---

## 6) Test

Run [`references/tests.md`](references/tests.md) as given, then keep it passing as you change the contract.

**The simulator cannot prove everything.** It does not enforce the ledger's nullifier set, so it will not catch a change coin that was already spent. MIP-0012 requires these on a real node:

- [ ] Deposit, partial withdrawal, then a second withdrawal that spends the **change**
- [ ] A different wallet deposits, and the owner finds and spends it from chain data only
- [ ] A scan of raw transactions finds no coin nonce, color or value
- [ ] A payment between two accounts never puts both addresses in one transaction

---

## 7) Known gaps: tell the user

| Gap | Consequence | What to do |
|---|---|---|
| **No recovery circuit** | Losing every device loses the funds. MIP-0013 requires a recovery path, so this contract is **not fully conformant** | Implement MIP-0022 before real use. Do not invent your own |
| **`remove_device` may not stop a malicious device** | A device can enrol its own key twice. Removing one entry leaves the other working. The tests demonstrate it | Treat a compromised device as a compromised account and move the funds. The reference contract gives each enrolment a public ID, so extra ones can be found and removed, but one key can still hold several IDs. That is a different ledger layout from MIP-0013's |
| **Jubjub keys only** | Passkeys and Ethereum-style keys cannot sign | See MIP-0030, whose text still lists open decisions |
| **No network in the signature** | MIP-0013 recommends binding the network where an account may exist on several | Add the CAIP-2 network ID to every challenge |
| **Activity is public** | Observers see the contract's address, the timing and number of calls, and all unshielded amounts | Say so. "Private" means shielded holdings only |
| **No scoped spending** | An enrolled device can spend everything | See MIP-0033 (Accepted) |

**Differences from the MIP text:** `round` is a `Counter`, as in the reference contract, where the MIP writes `Uint<64>`. `append_inbox` is gated, which MIP-0012 allows.

---

## 8) Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `device not authorised` | Not activated, wrong use counter, device removed, or a signature already used | Read state again, call `findUseCounter`, sign again |
| `invalid signature`, or a range error on the challenge | An argument, the coin, the account or `auth_nonce` differs from what was signed. Tampering can cause either error | Build the challenge from the exact call arguments and fresh state |
| `boot commitment mismatch` | Wrong key or salt | Use the pair saved before deploy |
| `device key has small order` | An invalid public key | Create keys with `Device` only |
| `coin color mismatch` | Private state holds a different coin | Set `privateState.spend` to the signed coin |
| `no coin selected for this spend` | `privateState.spend` is empty | Set it before the call |
| `insufficient balance` | More than `unshielded_balances` records | That map counts only `deposit_unshielded` deposits |
| Node rejects a spend of change as a double spend | A spent coin was saved as the change | Save only the coin that `withdraw_shielded` returns |
| Deploy refused with a block limit error | Too many verifier keys in one transaction | See §2 |
| `openEntry` returns null for everything | Wrong viewing secret, or the key was rotated | Try earlier secrets |

---

## 9) Verify before handoff

- [ ] The contract compiles **without** `--skip-zk`, and all tests pass
- [ ] No ledger field or public output contains a shielded coin's details
- [ ] Every circuit you added calls `require_authorised`, with its own tag and all its arguments and witness values in the challenge
- [ ] Device keys and viewing secrets are never logged or stored in plain text
- [ ] The maintenance authority is retired, or its holder is disclosed
- [ ] The user has seen the gaps in §7
- [ ] You reported which §6 node tests ran and which did not

**What was tested for this skill (31 Dec 2026):** the contract compiled with full keys on toolchain 0.36.1. The tests passed in the simulator on runtime 0.21.0 and Node 24. The inbox format was checked in both directions against the Passport reference code. **Not tested:** proving, deployment, any real node or network, browsers, and `mt_index` capture. No cryptographer or auditor has reviewed this code.

---

## Related skills

| Task | Skill |
|---|---|
| Deploy and call the contract from TypeScript | `midnight-js/` |
| Compact language and standard library | `compact/` |
| Security review before you ship | `security/`, `midnight-security-checklist/` |
| Token units and shielded or unshielded flows | `token-transfers/` |
| Check a MIP's current status | `midnight-mip-planning/` |
| Official Passport SDK | `passport-connect/`, `passport-signed-sign-in/`, `passport-acc-setup/` |
