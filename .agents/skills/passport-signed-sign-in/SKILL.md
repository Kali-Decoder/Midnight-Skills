---
name: passport-signed-sign-in
description: >
  Log users in to a web app with Midnight Passport and create a server session, using the official Passport SDK
  (@midnightntwrk/passport, beta, test networks only). Covers the server-issued nonce, signInUrl, the /signed-in
  callback, server-side verifySignIn, replay and login-CSRF protection, and every refusal reason. Use when the user
  asks for "sign in with Passport", "Passport login", "authenticate a Midnight user", "verify a Passport signature on
  the server", or uses signInUrl, readSignInAnswer or verifySignIn. No spending is involved. To request a spending
  allowance use passport-connect.
author: Kali-Decoder
---

# Passport Signed Sign-In

Log a user in with their Passport passkey: your server issues a one-time nonce, Passport signs it, and your server verifies the answer before it creates a session. Nothing can be spent.

> **Beta, test networks only.** This skill targets `@midnightntwrk/passport` 0.1.0-beta.0. Do not present it as production ready.

**What this skill produces:**

- `server/passport-sign-in.ts`: opens the verifier, starts a sign-in, verifies the answer
- A nonce store with atomic, session-bound use
- `src/sign-in.ts`: the browser half, with **no SDK, WASM or contract files in the client**
- Two POST routes and a `/signed-in` page

**Primary references** (read at SDK commit `9435319`, 18 Dec 2026):

- Integration guide: https://github.com/midnightntwrk/midnight-passport-sdk/blob/main/docs/passport-integration.md
- Verification source: https://github.com/midnightntwrk/midnight-passport-sdk/blob/main/packages/connect/src/sign-in.ts
- Message rules: https://github.com/midnightntwrk/midnight-passport-sdk/blob/main/packages/protocol/src/sign-in.ts

**Key architecture notes:**

- **Only the server decides who is logged in.** The SDK's dApp template verifies in the page because it has no server. Do not copy that for a real session.
- **The nonce belongs to one browser session.** If any unused nonce is accepted, an attacker can log a victim in to the attacker's account.
- **Send the raw URL fragment to the server.** A parsed answer holds `Uint8Array`s. `JSON.stringify` breaks them, and a valid sign-in is then refused as `signature`.
- **The user needs a Passport name.** Verification proves that the name points to the account and that the account owns it, so your server needs the network's name registry root.
- **A sign-in is not a spending grant, and a grant is not a login.** For an allowance, use `passport-connect/`.

---

## Workflow

1. Get the values in §1 from the deployment operator. Report any that are missing. Do not guess them.
2. Install the packages and the ACC files on the **server** (§1).
3. Add the server module (§2) and a nonce store (§3).
4. Add the two routes and session cookies (§4).
5. Add the browser code (§5).
6. Handle refusals and outages separately (§6).
7. Run the checks in §7 and report what ran.

---

## 1) Install and configure

```bash
npm install --save-exact \
  @midnightntwrk/passport@0.1.0-beta.0 \
  @midnames/sdk@4.0.0-preview.1 \
  @midnight-ntwrk/compact-runtime@0.21.0
```

- **Always give the exact Passport version.** npm's `latest` tag points to an empty placeholder release.
- `@midnames/sdk` is an optional peer of the SDK, but name checks need it.
- `compact-runtime` is imported by the compiled account contract. Install it directly: under pnpm the contract cannot find it otherwise.
- Use Node 22.15 or newer.

Then download and verify the ACC (Account Custody Contract) client files with [`passport-connect/references/vite-setup.md`](../passport-connect/references/vite-setup.md) §1. Skip its Vite sections. Keep `.passport/` **inside the server's project folder**, so that the contract can resolve its runtime from `node_modules`, and never serve that folder.

| `SignInConfig` field | Value |
|---|---|
| `dappOrigin` | Your exact origin, such as `https://dapp.example`. A trailing slash or path makes `verifySignIn` throw |
| `passportApp` | Passport origin. The SDK template defaults to `https://preview.midnightpassport.com` |
| `networkId` | The SDK template defaults to `undeployed` |
| `nodeUrl`, `indexerUrl` | From the operator. The indexer URL has no `/api/v4/graphql` |
| `namesRoot` | Name registry root for that network, 64 lowercase hex, from the operator |
| `accDir` | Absolute path to the extracted ACC files |
| `storeDir` | A private, writable folder |

Read `dappOrigin` from configuration, never from the request's `Host` header.

---

## 2) Server module

```ts
// server/passport-sign-in.ts
import { randomBytes } from 'node:crypto';
import { readFile } from 'node:fs/promises';
import { join } from 'node:path';
import { pathToFileURL } from 'node:url';
import { createIndexer } from '@midnightntwrk/passport/adapters/indexer';
import { createNames } from '@midnightntwrk/passport/adapters/names';
import { nodePlatform } from '@midnightntwrk/passport/adapters/nodejs';
import {
  readSignInAnswer,
  signInUrl,
  verifySignIn,
  type SignInVerification,
  type SignInVerifier,
} from '@midnightntwrk/passport/connect';
import { ACC_MODULE_FILE, openAccBuild } from '@midnightntwrk/passport/contract';

const LIFETIME_MS = 5 * 60_000;

export interface SignInConfig {
  readonly dappOrigin: string; // exact origin, no path or trailing slash
  readonly passportApp: string; // Passport origin
  readonly networkId: string;
  readonly nodeUrl: string;
  readonly indexerUrl: string; // base URL, without /api/v4/graphql
  readonly namesRoot: string; // hex, for the same network
  readonly accDir: string; // absolute path to the extracted ACC client files
  readonly storeDir: string; // private writable directory for the SDK
}

export interface NonceStore {
  put(nonce: string, sessionId: string, ttlMs: number): Promise<void>;
  /** Atomically deletes the entry. True only if this session held it and it had not expired. */
  take(nonce: string, sessionId: string): Promise<boolean>;
}

/** Open once when the server starts, and reuse it. */
export async function openVerifier(config: SignInConfig): Promise<Omit<SignInVerifier, 'useNonce'>> {
  if (config.namesRoot === '') throw new Error('Set DAPP_NAMES_ROOT: sign-in needs a registry.');
  const platform = nodePlatform({ storeDir: config.storeDir });
  await platform.loadRuntimes(); // must finish before the contract module is imported
  const build = await openAccBuild(
    async (path) => new Uint8Array(await readFile(join(config.accDir, path))),
    async (artifact) => {
      await artifact.read(ACC_MODULE_FILE); // openAccBuild does not hash this file itself
      return import(pathToFileURL(join(config.accDir, ACC_MODULE_FILE)).href);
    },
  );
  const indexerUrl = `${config.indexerUrl}/api/v4/graphql`;
  const indexerWsUrl = `${indexerUrl.replace(/^http/, 'ws')}/ws`;
  return {
    readFor: build.readFor,
    module: build.module,
    indexer: createIndexer({ indexerUrl, indexerWsUrl, nodeUrl: config.nodeUrl, http: platform.http }),
    names: createNames({
      networkId: config.networkId,
      indexerUrl,
      indexerWsUrl,
      rootResolver: config.namesRoot,
      parent: 'passport.night',
    }),
  };
}

/** Returns the Passport URL to open. `sessionId` is this browser's pre-login session. */
export async function startSignIn(
  config: SignInConfig,
  nonces: NonceStore,
  sessionId: string,
): Promise<string> {
  const nonce = randomBytes(32).toString('hex');
  await nonces.put(nonce, sessionId, LIFETIME_MS);
  const now = Date.now();
  return signInUrl(
    config.passportApp,
    {
      domain: new URL(config.dappOrigin).host,
      uri: `${config.dappOrigin}/`,
      chainId: `midnight:${config.networkId}`,
      nonce,
      issuedAt: new Date(now).toISOString(),
      expirationTime: new Date(now + LIFETIME_MS).toISOString(),
    },
    `${config.dappOrigin}/signed-in`,
  );
}

export type SignInResult = SignInVerification | { readonly ok: false; readonly reason: 'no-answer' | 'refused' };

/** `fragment` is the raw `location.hash` from /signed-in. Create a session only on `ok: true`. */
export async function finishSignIn(
  config: SignInConfig,
  verifier: Omit<SignInVerifier, 'useNonce'>,
  nonces: NonceStore,
  sessionId: string,
  fragment: string,
): Promise<SignInResult> {
  const answer = readSignInAnswer(fragment); // checks the form only
  if (answer === undefined) return { ok: false, reason: 'no-answer' };
  if (answer.result !== 'signed') return { ok: false, reason: 'refused' };
  const passport = new URL(config.passportApp);
  return verifySignIn(
    { ...verifier, useNonce: (nonce) => nonces.take(nonce, sessionId) },
    answer.signIn,
    answer.assertion,
    {
      origin: config.dappOrigin,
      chainId: `midnight:${config.networkId}`,
      now: Date.now(), // milliseconds
      toleranceMs: LIFETIME_MS, // covers the time the user spends in Passport
      passport: { rpId: passport.hostname, origin: passport.origin },
    },
  );
}
```

Keep `parent: 'passport.night'`. It is the namespace of Passport names in this beta.

---

## 3) Nonce store

```ts
// server/memory-nonces.ts
import type { NonceStore } from './passport-sign-in.ts';

/** Development only: one process, lost on restart. */
export function memoryNonces(): NonceStore {
  const open = new Map<string, { sessionId: string; expires: number }>();
  return {
    put: async (nonce, sessionId, ttlMs) => {
      for (const [key, { expires }] of open) if (expires <= Date.now()) open.delete(key);
      open.set(nonce, { sessionId, expires: Date.now() + ttlMs });
    },
    take: async (nonce, sessionId) => {
      const entry = open.get(nonce); // no await between this read and the delete
      if (entry?.sessionId !== sessionId) return false;
      open.delete(nonce);
      return entry.expires > Date.now();
    },
  };
}
```

With more than one server process, use a shared store. `take` must be **one atomic operation**, never a read followed by a delete:

- **Redis:** store under a key that contains both the session ID and the nonce, with a TTL. `take` is `GETDEL`, and succeeds when it returns a value.
- **SQL:** `DELETE FROM nonces WHERE nonce = $1 AND session_id = $2 AND expires_at > now() RETURNING nonce`, and succeeds when it returns a row.

---

## 4) Routes and sessions

| Route | Does |
|---|---|
| `POST /api/passport/start` | Creates a pre-login session cookie if there is none, calls `startSignIn`, returns `{ url }` |
| `POST /api/passport/finish` | Reads `{ fragment }`, calls `finishSignIn` with the pre-login session ID. On `ok: true`, creates the login session |
| `GET /signed-in` | Returns the app's HTML, including on a direct load |

- Call `openVerifier` once at startup, not per request.
- Pre-login IDs are random and unguessable. Set both cookies `HttpOnly`, `Secure` and `SameSite=Lax`.
- **Issue a new session ID after login.** Do not upgrade the pre-login ID, or a planted ID becomes a logged-in one.
- Accept only `application/json` POSTs from your own origin, limit the body size, and rate limit both routes.
- Key the user record on `account`. Use `name` for display: names can move between accounts.
- Return only `ok`, `name` and `reason` to the browser. Never log the fragment.

---

## 5) Browser

```ts
// src/sign-in.ts
async function post(path: string, body: unknown): Promise<any> {
  const response = await fetch(path, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify(body),
  });
  if (!response.ok) throw new Error(`Sign-in is unavailable (${String(response.status)}). Try again.`);
  return response.json();
}

/** Call from a click. */
export async function startSignIn(): Promise<void> {
  const { url } = await post('/api/passport/start', {});
  location.assign(url);
}

export type SignInOutcome = { ok: true; name: string } | { ok: false; reason: string };

/** Call once on every page load. Returns `undefined` when this load is not a sign-in return. */
export async function finishSignIn(): Promise<SignInOutcome | undefined> {
  if (location.pathname !== '/signed-in') return undefined;
  const fragment = location.hash;
  history.replaceState(null, '', '/'); // clear it before anything can log or share the URL
  return post('/api/passport/finish', { fragment });
}
```

Offer one **Sign in with Passport** button that calls `startSignIn`. Call `finishSignIn` once on page load, outside any component that can mount twice: the answer works only once. If the user reloads or loses the page before it finishes, they sign in again.

---

## 6) Refusals and outages

`verifySignIn` **returns** a reason when it refuses, and **throws** when something is broken. Never create a session in either case.

| `reason` | Meaning | Do |
|---|---|---|
| `refused` | Passport returned an error code, for example the user declined | Say so and wait for a new click |
| `no-answer` | The fragment is not a sign-in answer | Start again |
| `issued-at` | More than 5 minutes passed, or the server clock is wrong | Start again. If it affects everyone, sync the clock |
| `expired` | Past the expiration time. With this code `issued-at` normally comes first | Start again |
| `name` | The name does not resolve to the account, the account does not own it, or the account is not a known build | If it affects everyone, check `namesRoot` and the network |
| `signature` | Not signed for this request, or the wrong Passport origin | Check `passportApp`, and that the raw fragment was sent |
| `not-a-device` | The passkey is not a live device of the account | Sign in from a current device |
| `replay` | The nonce was used, expired, or belongs to another session | Start again. Watch for spikes: they can mean an attack or lost cookies |
| `chain`, `domain`, `uri` | Signed for another network or site | Fix the configuration |
| `version`, `malformed` | Unsupported or invalid message | Check the SDK version |

| Thrown error | Cause | Fix |
|---|---|---|
| `NamesUnreachableError` | The registry or the indexer cannot be read | Return 503. The nonce is not used up, so the same answer works again within 5 minutes |
| `RangeError: expected.origin must be an origin` | `dappOrigin` has a path or trailing slash | Use the bare origin |
| `rootResolver must be 64 lowercase hex characters` | Bad `namesRoot` | Get the value from the operator |
| `Cannot find package '@midnight-ntwrk/compact-runtime'` | It is not installed directly, or the ACC folder is outside the project | See §1 |

The nonce is checked last, so a failed check never uses up a good nonce. Times passed to `verifySignIn` are in **milliseconds**, unlike grants, which use seconds. Do not fix clock problems by raising `toleranceMs`.

---

## 7) Verify before handoff

| Scenario | Expected result |
|---|---|
| Sign in | Session for the verified account, and a clean URL |
| Send the same fragment again | `replay` |
| Send it twice at the same moment | Exactly one succeeds, **using your production nonce store** |
| Send it from another browser session | `replay`, and the first session can still use it |
| Decline in Passport | `refused`, no session |
| Wait over 5 minutes in Passport | `issued-at` |
| Indexer offline | 503, no session |

**Agent checklist:**

- [ ] Verification and nonces are on the server
- [ ] `take` is atomic and bound to the session
- [ ] The raw fragment is posted, cleared from the URL and never logged
- [ ] The session ID changes at login
- [ ] Only `account` and `name` from an `ok: true` result are trusted
- [ ] Untested rows and missing operator values were reported

**What was tested for this skill (23 Dec 2026):** the code above ran on Node 24 against the published 0.1.0-beta.0 package. The account was real contract state, built locally from the ACC files, with a software passkey and an in-memory name registry. Success and the refusals `replay`, `issued-at`, `name`, `signature`, `not-a-device`, `chain`, `domain`, `refused` and `no-answer` behaved as described, as did a modified contract file (refused before its code ran), concurrent use, use from another session, and a retry after an outage. A headless Chromium round trip through a stand-in Passport page created exactly one session. The live preview Passport page accepted the request and showed its sign-in prompt. **Not tested:** a sign-in with a real Passport account, a live name registry, and the Redis and SQL stores.

---

## Related skills

| Task | Skill |
|---|---|
| Request a spending allowance | `passport-connect/` |
| Verify, serve or upgrade the ACC files | `passport-acc-setup/` |
| Build your own passkey accounts (a separate prototype, not this SDK) | `midnight-passport/` |
| Indexer endpoints and queries | `indexer/` |
| Review before release | `midnight-security-checklist/` |
