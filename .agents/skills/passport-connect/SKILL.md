---
name: passport-connect
description: >
  Add a "Connect with Passport" button to a browser dApp with the official Midnight Passport SDK
  (@midnightntwrk/passport, beta, test networks only). Covers the grant request and its spending limits, the redirect
  to Passport, the /granted callback, verifying the answer on chain, reconnecting on reload, and disconnecting.
  Use when the user asks to "connect Passport", "add Passport login or wallet button", "request a Passport grant or
  allowance", "handle the /granted callback", uses connect, resumeConnection, requestGrant or receiveGrant, or sees
  GrantAnswerError, origin_mismatch or not-indexed. Not for building your own custody contracts and passkey accounts
  (use midnight-passport).
author: Kali-Decoder
---

# Passport Connect

Wire one **Connect with Passport** button: the user approves a spending allowance (a *grant*) in Passport, returns to your dApp, and stays connected across reloads.

> **Beta, test networks only.** This skill targets `@midnightntwrk/passport` 0.1.0-beta.0. Do not use it with real funds or present it as mainnet ready. The API and the contract pin can change before release.

**What this skill produces:**

- `src/passport.ts`: the SDK wiring (`startConnect`, `finishConnect`, `currentConnection`, `disconnect`)
- `src/scope.ts`: the allowance your dApp asks for
- A connect button that handles approval, refusal, reload and disconnect
- Vite setup and grant storage, from [`references/vite-setup.md`](references/vite-setup.md)

**Not covered:** paying under the grant, signed sign-in (proving who the user is to a server), grants for agents, and Passport names. A connected grant is **not** a login: never create a server session from it.

**Primary references** (read at SDK commit `9435319`, 18 Dec 2026):

- Integration guide: https://github.com/midnightntwrk/midnight-passport-sdk/blob/main/docs/passport-integration.md
- dApp template: https://github.com/midnightntwrk/midnight-passport-sdk/tree/main/examples/dapp-template
- Connect source: https://github.com/midnightntwrk/midnight-passport-sdk/blob/main/packages/connect/src/grant-ceremony.ts

**Key architecture notes:**

- **Passport owns the account.** Onboarding, passkeys, owner keys and approval prompts stay in Passport. The dApp only asks for a grant.
- **The dApp holds a grant key.** `connect` makes it and stores it encrypted under a browser device key. It works only in this browser, on this origin.
- **The redirect answer is not proof.** `receiveGrant` checks it against your request and against the chain. Save a grant only when it returns `result: 'granted'`.
- **The approved scope can be narrower than the one you asked for.** Always display `grant.scope`, never your request.
- **`live` keeps the original limits.** Changing your requested scope does not change an existing grant.
- **No prover or sponsor is needed to connect.** You need the ACC client files (the compiled Account Custody Contract), a node and an indexer.

---

## Workflow

1. Confirm the Passport origin, network ID, node URL and indexer URL with the deployment operator. If one is missing, report it. Do not guess it from the Passport hostname.
2. Install the SDK (§1), then set up the ACC files, Vite and grant storage from [`references/vite-setup.md`](references/vite-setup.md).
3. Agree the allowance limits with the user and write `src/scope.ts` (§2).
4. Add `src/passport.ts` (§3) and connect it to the UI (§4).
5. Handle every connection state and refusal (§5, §6).
6. Run the checks in §7 and report what ran and what did not.

---

## 1) Install

```bash
npm install --save-exact \
  @midnightntwrk/passport@0.1.0-beta.0 \
  @midnightntwrk/ledger-v9@1.0.2 \
  @midnightntwrk/midnight-js-protocol@5.0.3
```

- **Always give the exact version.** npm's `latest` tag for this package points to an empty placeholder release (checked 23 Dec 2026).
- The package is ESM and has **no root export**. Import from subpaths such as `@midnightntwrk/passport/connect`.
- The SDK depends on Midnight.js 5.0.3 packages. The rest of MidSkills pins 5.0.2, so an app that uses both installs two copies. That combination is untested here: run `npm ls @midnightntwrk/midnight-js-protocol` and test it.

| Setting | Value |
|---|---|
| `DAPP_PASSPORT_APP` | Passport origin. The SDK template defaults to `https://preview.midnightpassport.com`. |
| `DAPP_NETWORK_ID` | The SDK template defaults to `undeployed`, which gives the chain `midnight:undeployed`. |
| `DAPP_NODE_URL` | From the operator. |
| `DAPP_INDEXER_URL` | From the operator, **without** `/api/v4/graphql`. The code adds it. |
| `PASSPORT_ACC_DIR` | Absolute path to the extracted ACC client files. |

---

## 2) Define the allowance

Ask for the least the product needs. This example allows 1 NIGHT per payment and 3 NIGHT in total, to one merchant, for one hour.

```ts
// src/scope.ts
import { parsePaymentAddress, toHex } from '@midnightntwrk/passport/core';
import type { GrantRequestInput } from '@midnightntwrk/passport/connect';

const NIGHT = 1_000_000n; // base units

export function merchantAllowance(wallet: string, networkId: string): GrantRequestInput['scope'] {
  const { address } = parsePaymentAddress(wallet, networkId, 'unshielded');
  return {
    operations: ['withdraw_unshielded'],
    read: false,
    bounds: {
      color: '00'.repeat(32), // NIGHT
      perCallCap: NIGHT,
      maxCoinValue: NIGHT, // equal to perCallCap when nothing is shielded
      cap: 3n * NIGHT, // total for the life of the grant
      expiresAt: Math.floor(Date.now() / 1000) + 3600, // UNIX seconds
      recipient: { kind: 'user', value: toHex(address) },
      caller: null,
    },
  };
}
```

Replace the limits with agreed ones. The merchant address comes from trusted app configuration, never from a URL or user input. `parsePaymentAddress` throws if the address belongs to another network.

Scope rules:

| Rule | Detail |
|---|---|
| Per-call limit | `perCallCap` must not exceed `cap`, and `cap` must not be zero |
| `maxCoinValue` | At least `perCallCap` |
| Shielded operations | `withdraw_shielded` and `withdraw_shielded_to_contract` need `read: true` |
| Recipient kind | `user` only with `withdraw_unshielded`, `zswap` only with `withdraw_shielded`, `contract` only with `withdraw_shielded_to_contract` |
| Hex values | 64 lowercase digits, no `0x` |
| `expiresAt` | UNIX seconds, or `null` for never. Prefer a short expiry |
| `recipient: null` | Any recipient. Avoid it unless the product needs it |

---

## 3) Wire the SDK

`load` and `keep` come from [`references/vite-setup.md`](references/vite-setup.md) §4. Grants contain bytes and big integers, so plain `JSON.stringify` cannot store them.

```ts
// src/passport.ts
import { browserPlatform } from '@midnightntwrk/passport/adapters/browser';
import { createIndexer } from '@midnightntwrk/passport/adapters/indexer';
import {
  connect,
  GrantAnswerError,
  receiveGrant,
  resumeConnection,
  type ConnectedGrant,
  type Connection,
  type GrantAnswer,
  type GrantRequestInput,
} from '@midnightntwrk/passport/connect';
import { openAccBuild } from '@midnightntwrk/passport/contract';
import { keep, load } from './store';

const config = __PASSPORT_CONFIG__;
const chain = `midnight:${config.networkId}`;
const GRANT = 'my-dapp/grant';
const ANSWER = 'my-dapp/grant-answer';

const platform = browserPlatform({ namespace: 'my-dapp' });
const lock = <A>(fn: () => Promise<A>): Promise<A> => {
  if (!platform.lock) throw new Error('Connecting needs a secure page with Web Locks.');
  return platform.lock(GRANT, fn);
};

async function readAcc(path: string): Promise<Uint8Array> {
  const response = await fetch(`/acc/${path}`);
  if (!response.ok) throw new Error(`/acc/${path} answered ${String(response.status)}.`);
  return new Uint8Array(await response.arrayBuffer());
}

async function open() {
  await platform.loadRuntimes(); // must finish before the contract module is imported
  const build = await openAccBuild(readAcc, () => import('passport-acc-contract'));
  const indexerUrl = `${location.origin}/svc/indexer/api/v4/graphql`;
  const indexer = createIndexer({
    indexerUrl,
    indexerWsUrl: `${indexerUrl.replace(/^http/, 'ws')}/ws`,
    nodeUrl: `${location.origin}/svc/node`,
    http: platform.http,
    pollMs: 1000,
  });
  return { module: build.module, indexer };
}

let opened: ReturnType<typeof open> | undefined;
const sdk = () =>
  (opened ??= open().catch((error: unknown) => {
    opened = undefined; // let the next call retry
    throw error;
  }));

/** Call from a click. Navigates to Passport unless the saved grant is still usable. */
export async function startConnect(scope: GrantRequestInput['scope']): Promise<Connection> {
  // A second request here would orphan the grant that the user has already approved.
  if (sessionStorage.getItem(ANSWER) !== null)
    throw new Error('Still checking the last approval. Reload to try again.');
  const grant = await load<ConnectedGrant>(platform.store, GRANT);
  const result = await connect({
    platform,
    origin: location.origin,
    redirectUri: `${location.origin}/granted`,
    authorizer: config.passportApp,
    chain,
    scope,
    now: Math.floor(Date.now() / 1000), // seconds, not milliseconds
    // No `account` on first use: Passport onboards the user or lets them choose.
    ...(grant ? { account: grant.address, saved: { grant, ...(await sdk()) } } : {}),
  });
  if (result.state !== 'redirect') return result;
  location.assign(result.url);
  return new Promise(() => undefined); // the page is leaving
}

/** Call once on every page load, before rendering connection state. */
export async function finishConnect(): Promise<GrantAnswer | undefined> {
  if (location.pathname === '/granted') {
    const fragment = location.hash;
    history.replaceState(null, '', '/'); // clear it before anything can log or share the URL
    if (fragment !== '') sessionStorage.setItem(ANSWER, fragment);
  }
  if (sessionStorage.getItem(ANSWER) === null) return undefined;
  return lock(async () => {
    // Read again under the lock: a second call (React StrictMode) must not reuse a spent answer.
    const fragment = sessionStorage.getItem(ANSWER);
    if (fragment === null) return undefined;
    const current = await load<ConnectedGrant>(platform.store, GRANT);
    if (current?.withdrawal || current?.pending?.length)
      throw new Error('Resolve the previous payment before replacing this allowance.');
    try {
      const answer = await receiveGrant(
        {
          store: platform.store,
          ...(platform.lock ? { lock: platform.lock } : {}),
          ...(await sdk()),
        },
        fragment,
      );
      if (answer.result === 'granted') await keep(platform.store, GRANT, answer.grant);
      sessionStorage.removeItem(ANSWER);
      return answer;
    } catch (error) {
      // `not-indexed` and failed reads keep the answer for a retry. Other refusals are final.
      if (error instanceof GrantAnswerError && error.reason !== 'not-indexed')
        sessionStorage.removeItem(ANSWER);
      throw error;
    }
  });
}

/** Read-only: no navigation and no writes. */
export async function currentConnection(): Promise<Connection> {
  const grant = await load<ConnectedGrant>(platform.store, GRANT);
  if (!grant) return { state: 'none' };
  return resumeConnection({
    platform,
    origin: location.origin,
    account: grant.address,
    grant,
    ...(await sdk()),
  });
}

/** Forgets the grant in this browser. It does not revoke it on chain. */
export const disconnect = (): Promise<void> =>
  lock(async () => {
    const grant = await load<ConnectedGrant>(platform.store, GRANT);
    if (grant?.withdrawal || grant?.pending?.length)
      throw new Error('Resolve the previous payment before disconnecting.');
    await platform.store.delete(GRANT);
    sessionStorage.removeItem(ANSWER);
  });
```

Rename `my-dapp` once, before release. Changing the namespace later loses users' stored grants.

---

## 4) Connect the UI

```ts
// src/main.ts
import { currentConnection, disconnect, finishConnect, startConnect } from './passport';
import { merchantAllowance } from './scope';

const MERCHANT = 'mn_addr_...'; // trusted app config, never user input or a URL
const NETWORK = __PASSPORT_CONFIG__.networkId;

const connectButton = document.querySelector<HTMLButtonElement>('#connect')!;
const disconnectButton = document.querySelector<HTMLButtonElement>('#disconnect')!;
const status = document.querySelector<HTMLElement>('#status')!;

async function render(): Promise<void> {
  const connection = await currentConnection();
  disconnectButton.hidden = connection.state === 'none';
  connectButton.hidden = connection.state === 'live' || connection.state === 'pending';
  if (connection.state !== 'live') {
    status.textContent = connection.state;
    return;
  }
  const { grant } = connection;
  // Show what was approved. Passport may return a narrower scope than the one requested.
  const cap = grant.scope.bounds?.cap ?? 0n;
  status.textContent = `${grant.address}: ${String(cap - grant.opening.spent)} of ${String(cap)} left`;
}

const run = async (work: () => Promise<string | void>): Promise<void> => {
  connectButton.disabled = true;
  try {
    const notice = await work();
    await render();
    if (notice) status.textContent = notice;
  } catch (error) {
    status.textContent = error instanceof Error ? error.message : String(error);
  } finally {
    connectButton.disabled = false;
  }
};

connectButton.addEventListener('click', () =>
  void run(async () => {
    await startConnect(merchantAllowance(MERCHANT, NETWORK));
  }),
);
disconnectButton.addEventListener('click', () => void run(disconnect));
void run(async () => {
  const answer = await finishConnect();
  if (answer && answer.result !== 'granted') return `Not connected (${answer.error}).`;
});
```

- Call `startConnect` only from a click. Never redirect on page load.
- In React, call `finishConnect` from an effect. It is safe under StrictMode's double call: the second call returns `undefined`.
- Label the button **Disconnect**, and tell users that it only forgets the grant in this browser. To revoke it on chain they open Passport, **Apps and agents**.
- `/granted` must return your app's HTML when loaded directly. Vite's dev server does this. Configure it on your production host.

---

## 5) Connection states

`connect` returns `live`, `pending`, `unknown` or `redirect`. For any other state it asks for a new grant, so it returns `redirect`. `resumeConnection` can return every state below.

| State | Meaning | What the dApp does |
|---|---|---|
| `none` | No saved grant | Show Connect |
| `live` | Usable under its original limits | Show the account and remaining allowance |
| `pending` | An earlier payment is unresolved | Resolve that payment. **Do not request a new grant** |
| `unknown` | Chain time is unavailable | Retry the read. **Do not request a new grant** |
| `other-account` | The grant belongs to another account | Switch back, or connect this account |
| `gone` | No such grant on chain, another origin, or the browser's device key was cleared | Show Connect |
| `stale` | The saved copy no longer matches the chain | Show Connect |
| `revoked` / `expired` | Ended by the user or by time | Show Connect |
| `full` | The total cap is used up | Show Connect |

---

## 6) Refusals and troubleshooting

`receiveGrant` returns `{ result: 'denied' | 'error', error }` when Passport says no, for example `access_denied`. It throws `GrantAnswerError` when the answer fails a check:

| `reason` | Cause | Fix |
|---|---|---|
| `not-indexed` | Your indexer has not seen the account or grant yet. `receiveGrant` already waited about a minute | Keep the answer and retry it. Do not ask for a new grant |
| `state` | This browser has no matching request: the answer was already used, or storage was cleared | Connect again |
| `malformed` | The URL fragment is not a grant answer | Connect again |
| `answer` | The issuer, chain, account or scope differs from the request | Check `DAPP_PASSPORT_APP` and `DAPP_NETWORK_ID`, then connect again |
| `grant-id`, `not-live`, `opening` | The answer contradicts the chain | Do not use the grant. Ask the user to revoke it in Passport from another device |

| Symptom | Cause | Fix |
|---|---|---|
| Passport refuses with `origin_mismatch` | The page sent no referrer, usually from a `no-referrer` or `same-origin` policy | Remove that policy, or navigate with a link that has `referrerpolicy="origin"` |
| Request rejected as invalid or expired | `now` was in milliseconds, or the request is over 10 minutes old | Pass UNIX seconds and start again from a click |
| ACC hash or manifest check fails | Wrong ACC release, or the server answered `/acc/...` with its HTML fallback | Open `/acc/passport-manifest.json` and confirm it is JSON from the matching release. **Never bypass the check** |
| `The indexer could not be reached` | Wrong or offline `DAPP_INDEXER_URL`, or a doubled `/api/v4/graphql` | Fix the URL and reload. The saved answer is retried |
| "Connecting needs a secure page with Web Locks" | The page is on plain HTTP and not localhost | Use HTTPS or `http://localhost` |
| WASM or runtime import errors at startup | The contract was imported before `loadRuntimes()`, or `passportWasm()` is missing | Keep the order in `open()` and check the Vite plugins |

---

## 7) Verify before handoff

Run the type check and the bundle build, then test each row against the operator's test network. **Report every row that you could not run.**

| Scenario | Expected result |
|---|---|
| First connect | One approval. The account and limits appear |
| Reload | Reconnects with no redirect |
| User refuses | A clear message, and no grant saved |
| Reload during verification | The check resumes with the same answer |
| Indexer offline on return | The answer is kept, and a reload retries it |
| Revoked in Passport, then reload | `revoked`, and Connect is offered |
| Disconnect, then connect | Passport lets the user choose an account |

**Agent checklist:**

- [ ] Exact SDK version, with ACC files from the same release
- [ ] The URL fragment is cleared before analytics or logging runs, and is never logged
- [ ] The grant is saved only on `granted`
- [ ] The UI shows `grant.scope`, not the requested scope
- [ ] `/acc/` serves only the manifest and `*.verifier` files
- [ ] The user was told this is a beta for test networks

**What was tested for this skill (23 Dec 2026):** the code above type-checks and bundles against the published 0.1.0-beta.0 package and the real ACC files. In headless Chromium, the request passed the SDK's own Passport-side check, and refusal, unknown state, wrong issuer, forged grant ID, offline indexer and double callback behaved as described. The preview Passport page displayed the request with the correct limits. **Not tested:** a completed approval, a `live` reconnect, and revocation, because they need a Passport account and the operator's endpoints.

---

## Related skills

| Task | Skill |
|---|---|
| Log a user in and create a server session | `passport-signed-sign-in/` |
| Verify, serve or upgrade the ACC files | `passport-acc-setup/` |
| Build your own passkey accounts and custody contracts (a separate prototype, not this SDK) | `midnight-passport/` |
| Run that prototype locally | `example-passport-dapp/` |
| Connect an extension wallet such as 1AM or Lace | `react-wallet-connector/` |
| NIGHT units, shielded and unshielded | `token-transfers/` |
| Indexer endpoints and queries | `indexer/` |
| Review before release | `midnight-security-checklist/` |
