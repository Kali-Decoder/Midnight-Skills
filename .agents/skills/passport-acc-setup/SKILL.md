---
name: passport-acc-setup
description: >
  Download, verify, load, serve and upgrade the Account Custody Contract (ACC) client files that the official Midnight
  Passport SDK (@midnightntwrk/passport, beta, test networks only) needs. Covers the checksum and manifest pin, Node,
  Vite and esbuild loading, the /acc/ route, CI and SDK upgrades. Use when setting up or upgrading a Passport app, or
  on ARTIFACT_PIN, ARTIFACT_INTEGRITY, "ACC manifest hash is not the pinned", "Call loadRuntimes() before you import",
  "Cannot find package '@midnight-ntwrk/compact-runtime'", or an unresolved passport-acc-contract import. For the flows
  themselves use passport-connect or passport-signed-sign-in.
author: Kali-Decoder
---

# Passport ACC Setup

Every Passport account is an on-chain Account Custody Contract (ACC). Your app never compiles or deploys it. It loads a prebuilt client copy, and that copy must match your SDK version exactly.

> **Beta, test networks only.** This skill targets `@midnightntwrk/passport` 0.1.0-beta.0. Do not present it as production ready.

**What this skill produces:**

- `scripts/get-acc.sh` and `scripts/check-acc.mjs`: download and verification, for developers and CI
- `server/acc.ts`: loads the contract in Node and holds the files for the `/acc/` route
- `src/acc.ts`: loads the contract in the browser, with Vite or esbuild
- An upgrade procedure and a table of real error messages

**Primary references** (read at SDK commit `9435319`, 18 Dec 2026):

- Integration guide: https://github.com/midnightntwrk/midnight-passport-sdk/blob/main/docs/passport-integration.md
- Loader source: https://github.com/midnightntwrk/midnight-passport-sdk/blob/main/packages/contract/src/artifact.ts
- Vite reference: https://github.com/midnightntwrk/midnight-passport-sdk/blob/main/examples/dapp-template/vite.config.ts

**Key architecture notes:**

- **The SDK, ZIP and manifest are one set.** The SDK contains the hash of the only manifest it accepts. Upgrade all of them together (§7).
- **`openAccBuild` does not check the contract code.** It checks the manifest hash, and that the key list *declared by* `contract/index.js` matches. A modified `contract/index.js` with that list intact is accepted, and its code runs. Hash the file first, as §2 and §3 do.
- **Files are checked when they are read.** A damaged verifier key is not noticed at startup, only when it is used. `check-acc.mjs` reads them all.
- **Never bypass a failed check.** Do not edit the manifest, and do not pass the hash from the error message as the `pin` argument.
- **A client never needs a proving key.** Those stay with the prover's operator, and the SDK refuses to read them.

---

## Workflow

1. Look for an existing `.passport/` folder or `PASSPORT_ACC_DIR` before you download anything.
2. Install the packages (§1), then download and verify the files (§2).
3. Load the contract where the app needs it: Node (§3), browser (§4) or both.
4. If a browser loads it, serve `/acc/` (§5).
5. Add the check to builds and CI (§6).
6. Run the checks in §9 and report what ran.

Which parts you need:

| App | Needs |
|---|---|
| Server-side sign-in only | §1 to §3. The browser needs no ACC files |
| Browser connect button | §1, §2, §4, §5 |

---

## 1) Install

```bash
npm install --save-exact \
  @midnightntwrk/passport@0.1.0-beta.0 \
  @midnightntwrk/ledger-v9@1.0.2 \
  @midnightntwrk/midnight-js-protocol@5.0.3 \
  @midnight-ntwrk/compact-runtime@0.21.0
```

- **Always give the exact Passport version.** npm's `latest` tag points to an empty placeholder release.
- Install `compact-runtime` directly. The contract file imports it, and under pnpm it is not found otherwise.
- Use Node 22.15 or newer, and commit the lockfile.

---

## 2) Download and verify

```bash
# scripts/get-acc.sh
#!/usr/bin/env bash
set -euo pipefail
version=0.1.0-beta.0
sha256=7155a2171ebd44dd800828aa70d7a7f6dd38edaa3d97a788aed225e629559962

name="passport-acc-client-$version"
dir="$PWD/.passport/$name"
zip="$PWD/.passport/$name.zip"

if [ ! -d "$dir" ]; then
  mkdir -p .passport
  curl -fLsS "https://github.com/midnightntwrk/midnight-passport-sdk/releases/download/v$version/$name.zip" -o "$zip"
  printf '%s  %s\n' "$sha256" "$zip" | shasum -a 256 -c -
  unzip -q "$zip" -d .passport
fi
PASSPORT_ACC_DIR="$dir" node scripts/check-acc.mjs
echo "export PASSPORT_ACC_DIR=\"$dir\""
```

```js
// scripts/check-acc.mjs
import { readFile } from 'node:fs/promises';
import { join } from 'node:path';
import { openAccArtifact } from '@midnightntwrk/passport/contract';

const dir = process.env.PASSPORT_ACC_DIR;
if (!dir) throw new Error('Set PASSPORT_ACC_DIR to the extracted ACC folder.');

// Checks the manifest against the pin inside the SDK, then each file against the manifest.
const acc = await openAccArtifact(async (path) => new Uint8Array(await readFile(join(dir, path))));
await acc.read('contract/index.js');
const keys = [...acc.manifest.files.keys()].filter((path) => path.endsWith('.verifier'));
for (const path of keys) await acc.read(path);
console.log(`ACC verified: ${keys.length} verifier keys`, acc.binding);
```

Run `bash scripts/get-acc.sh`, then run the `export` line that it prints.

- **If the checksum fails, stop.** Nothing is extracted. Do not use a mirror or change the expected hash.
- Keep `.passport/` **inside the project folder**, so that the contract finds its runtime in `node_modules`. Add it to `.gitignore`, and never put it in a public or static folder.
- `PASSPORT_ACC_DIR` must be an absolute path. Set it again in each new shell.
- On minimal Linux images without `shasum`, use `sha256sum -c -`.

The ZIP has the contract code and types, the manifest and 53 verifier keys. It has no endpoints, credentials or proving keys. The manifest lists 216 files, because it also describes the operator's full build. The missing ones are normal.

**Origin length:** `originLength: 36` in the output is the byte length of the **Passport** origin, including `https://` and any port. `https://preview.midnightpassport.com` matches. If you run your own Passport locally, it needs an HTTPS origin of exactly 36 characters, such as `https://passport.localhost.test:5193`. Your dApp's origin can be any length.

---

## 3) Load it in Node

```ts
// server/acc.ts
import { readFile } from 'node:fs/promises';
import { join } from 'node:path';
import { pathToFileURL } from 'node:url';
import { nodePlatform } from '@midnightntwrk/passport/adapters/nodejs';
import {
  ACC_MODULE_FILE,
  MANIFEST_FILE,
  openAccArtifact,
  openAccBuild,
} from '@midnightntwrk/passport/contract';

const reader = (accDir: string) => async (path: string) =>
  new Uint8Array(await readFile(join(accDir, path)));

/** Open once at startup. `accDir` is absolute and inside the project. */
export async function openAcc(accDir: string, storeDir: string) {
  await nodePlatform({ storeDir }).loadRuntimes(); // before the contract module is imported
  return openAccBuild(reader(accDir), async (artifact) => {
    await artifact.read(ACC_MODULE_FILE); // openAccBuild does not hash this file itself
    return import(pathToFileURL(join(accDir, ACC_MODULE_FILE)).href);
  });
}

/** Everything a browser may fetch under /acc/. Look requests up here and never touch the disk. */
export async function publicAccFiles(accDir: string): Promise<ReadonlyMap<string, Uint8Array>> {
  const read = reader(accDir);
  const artifact = await openAccArtifact(read);
  const files = new Map<string, Uint8Array>([[MANIFEST_FILE, await read(MANIFEST_FILE)]]);
  for (const path of artifact.manifest.files.keys())
    if (path.endsWith('.verifier')) files.set(path, await artifact.read(path));
  return files;
}
```

- `storeDir` is a private, writable folder for the SDK.
- Never build `accDir` from request data. Loading the contract runs its code.
- The result has `module` and `readFor` for the SDK's verification calls, and `verifierKey(circuit)`, which returns hash-checked bytes.

---

## 4) Load it in the browser

```ts
// src/acc.ts
import { browserPlatform } from '@midnightntwrk/passport/adapters/browser';
import { openAccBuild } from '@midnightntwrk/passport/contract';

export const platform = browserPlatform({ namespace: 'my-dapp' });

async function readAcc(path: string): Promise<Uint8Array> {
  const response = await fetch(`/acc/${path}`);
  if (!response.ok) throw new Error(`/acc/${path} answered ${String(response.status)}.`);
  return new Uint8Array(await response.arrayBuffer());
}

async function open() {
  await platform.loadRuntimes(); // must finish before the contract module is imported
  return openAccBuild(readAcc, () => import('passport-acc-contract'));
}

let opened: ReturnType<typeof open> | undefined;
export const acc = () =>
  (opened ??= open().catch((error: unknown) => {
    opened = undefined; // let the next call retry
    throw error;
  }));
```

`passport-acc-contract` is **not an npm package**. It is a bundler alias for the local contract file. The bundled copy is not hashed in the browser, so run `check-acc.mjs` before every build (§6).

### Vite

Use the tested config and type declaration in [`passport-connect/references/vite-setup.md`](../passport-connect/references/vite-setup.md) §2 and §3. It needs the `passportWasm()` plugin, the alias and the `ledger-v9` dedupe. Its `/acc/` route works only in the dev server, so production needs §5.

### esbuild

```js
// scripts/build.mjs
import { join } from 'node:path';
import { build } from 'esbuild';
import { passportWasm } from '@midnightntwrk/passport/adapters/browser/esbuild';

await build({
  entryPoints: ['src/main.ts'],
  outdir: 'dist',
  bundle: true,
  format: 'esm',
  splitting: true, // keeps the contract in its own chunk, so it loads after the runtimes
  platform: 'browser',
  target: 'es2022',
  loader: { '.wasm': 'file' },
  alias: { 'passport-acc-contract': join(process.env.PASSPORT_ACC_DIR, 'contract/index.js') },
  plugins: [passportWasm()],
});
```

The plugin comes from `/adapters/browser/esbuild`, not `/vite`. Serve the emitted `.wasm` files next to the JavaScript. You still need the type declaration from the Vite reference.

---

## 5) Serve `/acc/`

Call `publicAccFiles` once at startup, then answer `GET /acc/<path>` from that map:

```ts
const file = files.get(path); // path without the leading /acc/
return file
  ? new Response(file, { headers: { 'content-type': 'application/octet-stream' } })
  : new Response('Not found', { status: 404 });
```

- The map holds only the manifest and the verifier keys, so contract code, proving keys and `../` paths all return 404.
- **Unknown paths must return 404, not your app's HTML.** With an HTML fallback, the browser reports a wrong manifest hash.
- Put the route before any single-page-app fallback. Purge CDN copies of `/acc/` when you upgrade.

---

## 6) Builds and CI

```json
{
  "scripts": {
    "predev": "node scripts/check-acc.mjs",
    "prebuild": "node scripts/check-acc.mjs"
  }
}
```

pnpm does not run these `pre` scripts by default in every version. There, call the check inside the script: `node scripts/check-acc.mjs && vite build`.

In CI and Docker, run `bash scripts/get-acc.sh` after installing packages, then set `PASSPORT_ACC_DIR`. If you cache `.passport/`, put the SDK version in the cache key.

---

## 7) Upgrade the SDK

1. From the new release's guide, get the SDK version, ZIP name and SHA-256. If one is missing, stop and ask. Never reuse the old values.
2. Install the new exact SDK version, and check whether its other package versions changed.
3. Change `version` and `sha256` in `get-acc.sh` and run it. Each version gets its own folder, so files never mix.
4. Update `PASSPORT_ACC_DIR` everywhere: shells, CI, Docker and hosting.
5. Check `originLength` in the output against the Passport origin you use.
6. Rebuild, deploy, and purge cached `/acc/` files.
7. Ask the operator whether their prover and Passport app support the new build.
8. Run each flow again on a test network, then delete the old folder.

---

## 8) Troubleshooting

Check `error.code` and `error.reason`. The `name` of these errors is only `Error`.

| Error | Cause | Fix |
|---|---|---|
| `ARTIFACT_PIN`: "The ACC manifest hash … is not the pinned …" | ZIP and SDK versions differ, the manifest was edited or reformatted, or `/acc/` returned HTML | Open `/acc/passport-manifest.json`. If it is HTML, fix the route. Otherwise download the matching ZIP again |
| `ARTIFACT_INTEGRITY`, reason `hash` | The file was changed or damaged, or a cache served an old one | Delete that version's folder and run `get-acc.sh`. Purge caches |
| `ARTIFACT_INTEGRITY`, reason `build` | The loaded module is from another build, or the alias points to the wrong file | Fix the alias, clear the bundler cache, rebuild |
| `ARTIFACT_INTEGRITY`, reason `proving-key` | Code asked for a `.prover` file | Remove that read |
| `ARTIFACT_INTEGRITY`, reason `unlisted` | The path is not in the manifest | Fix the path |
| `ENOENT` | Wrong `PASSPORT_ACC_DIR`, or a listed file that the client ZIP does not include | Check the path. Clients need only the contract and `.verifier` files |
| "Call loadRuntimes() before you import a module that uses the Midnight runtimes…" | The contract was imported too early, or the bundle has two runtime copies | Import it only inside `openAccBuild`, after `loadRuntimes()`. Run `npm ls @midnightntwrk/ledger-v9` |
| "Cannot find package '@midnight-ntwrk/compact-runtime'" | It is not installed directly, or `.passport/` is outside the project | See §1 and §2 |
| `passport-acc-contract` cannot be resolved | The bundler alias is missing, or for a type error, the declaration | See §4 |
| `BINDING_UNKNOWN` or `ACCOUNT_STATE` | The files are fine, but the on-chain account is from another build or is not a Passport account | Check the network and the account address |

---

## 9) Verify before handoff

- [ ] `get-acc.sh` finished with `ACC verified: 53 verifier keys`
- [ ] Type check and **production** build pass
- [ ] In the production app, `/acc/passport-manifest.json` returns 200
- [ ] `/acc/contract/index.js` and `/acc/keys/deposit_unshielded.prover` return 404
- [ ] `.passport/` is in `.gitignore` and not publicly served
- [ ] `check-acc.mjs` runs before every build
- [ ] Missing operator values (node, indexer, prover, sponsor) were reported, not guessed

This proves that the app has the exact files the SDK expects. It does **not** prove that connecting, signing in or paying works on a network. Test those with their own skills.

**What was tested for this skill (23 Dec 2026):** the code above ran on Node 24 with the published 0.1.0-beta.0 package and the real release ZIP. Production bundles from Vite 8.3.7 and esbuild 0.28.2 loaded the contract and read a verified key in headless Chromium, using the `/acc/` map. Every `ARTIFACT_…` row above was triggered, as were the early-import, missing-runtime and HTML-fallback cases, and a modified contract was refused before its code ran. **Not tested:** an SDK upgrade, since only one beta exists, a Docker build, Windows, and the two account errors in the last row, which come from the SDK source.

---

## Related skills

| Task | Skill |
|---|---|
| Add a Connect with Passport button | `passport-connect/` |
| Log a user in and create a server session | `passport-signed-sign-in/` |
| Build your own passkey accounts (a separate prototype, not this SDK) | `midnight-passport/` |
| Check general Midnight package versions | `midnight-version-matrix/` |
