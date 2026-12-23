# Passport Connect: ACC files, Vite and storage

Setup that `passport-connect/SKILL.md` needs before its code runs. It matches `@midnightntwrk/passport` 0.1.0-beta.0 only. For another SDK release, use that release's ZIP and checksum.

## 1) Download and check the ACC client files

The ZIP holds the compiled Account Custody Contract (ACC), its types, the pinned manifest and 53 verifier keys. It has no proving keys, endpoints or credentials. Run this from the app root in a POSIX shell, after installing the SDK:

```bash
set -e
acc=passport-acc-client-0.1.0-beta.0
mkdir -p .passport
curl -fLsS "https://github.com/midnightntwrk/midnight-passport-sdk/releases/download/v0.1.0-beta.0/$acc.zip" -o ".passport/$acc.zip"
printf '%s  %s\n' 7155a2171ebd44dd800828aa70d7a7f6dd38edaa3d97a788aed225e629559962 ".passport/$acc.zip" | shasum -a 256 -c -
unzip -nq ".passport/$acc.zip" -d .passport
export PASSPORT_ACC_DIR="$PWD/.passport/$acc"
```

**Stop if the checksum does not match.** Then let the SDK check every file against its own pin:

```bash
node --input-type=module <<'JS'
import { readFile } from 'node:fs/promises';
import { join } from 'node:path';
import { openAccArtifact } from '@midnightntwrk/passport/contract';

const acc = await openAccArtifact(async path =>
  new Uint8Array(await readFile(join(process.env.PASSPORT_ACC_DIR, path)))
);
await acc.read('contract/index.js');
for (const path of acc.manifest.files.keys()) {
  if (path.endsWith('.verifier')) await acc.read(path);
}
console.log('Verified ACC', acc.binding);
JS
```

Add `.passport/` to `.gitignore`. Export `PASSPORT_ACC_DIR` again in each new shell.

The manifest's `originLength: 36` is the length of the **Passport** origin, which `https://preview.midnightpassport.com` matches. It does not limit your dApp's origin.

## 2) `vite.config.ts`

Tested with Vite 8.3.7, TypeScript 6.0.3 and `@types/node` 22.20.1.

```ts
import { createReadStream, existsSync } from 'node:fs';
import { join } from 'node:path';
import { fileURLToPath } from 'node:url';
import { defineConfig, type Plugin } from 'vite';
import { passportWasm } from '@midnightntwrk/passport/adapters/browser/vite';

const here = fileURLToPath(new URL('.', import.meta.url));
const need = (name: string): string => {
  const value = process.env[name];
  if (!value) throw new Error(`Set ${name}.`);
  return value;
};

const ACC_DIR = need('PASSPORT_ACC_DIR'); // absolute path, outside the public web root
const SERVICES = { node: need('DAPP_NODE_URL'), indexer: need('DAPP_INDEXER_URL') };

function accFiles(): Plugin {
  return {
    name: 'dapp-acc-files',
    // Point only the compiled contract's bare import at the project's v9 runtime.
    resolveId(id, importer) {
      if (
        id === '@midnight-ntwrk/compact-runtime' &&
        importer === join(ACC_DIR, 'contract/index.js')
      )
        return fileURLToPath(
          import.meta.resolve('@midnightntwrk/midnight-js-protocol/v9/compact-runtime'),
        );
    },
    configureServer(server) {
      server.middlewares.use('/acc', (request, response, next) => {
        const path = (request.url ?? '/').split('?')[0]?.replace(/^\/+/, '') ?? '';
        const allowed =
          path === 'passport-manifest.json' || /^keys\/[A-Za-z0-9_]+\.verifier$/.test(path);
        const file = join(ACC_DIR, path);
        if (!allowed || !existsSync(file)) return next();
        response.writeHead(200, { 'content-type': 'application/octet-stream' });
        createReadStream(file).pipe(response);
      });
    },
  };
}

export default defineConfig({
  server: {
    port: 5180,
    strictPort: true,
    host: 'localhost',
    fs: { allow: [here, ACC_DIR] },
    proxy: Object.fromEntries(
      Object.entries(SERVICES).map(([name, target]) => [
        `/svc/${name}`,
        {
          target,
          changeOrigin: true,
          ws: true,
          rewrite: (path: string) => path.slice(`/svc/${name}`.length),
        },
      ]),
    ),
  },
  resolve: {
    alias: { 'passport-acc-contract': join(ACC_DIR, 'contract/index.js') },
    dedupe: ['@midnightntwrk/ledger-v9'],
  },
  define: {
    __PASSPORT_CONFIG__: JSON.stringify({
      passportApp: process.env.DAPP_PASSPORT_APP ?? 'https://preview.midnightpassport.com',
      networkId: process.env.DAPP_NETWORK_ID ?? 'undeployed',
    }),
  },
  plugins: [passportWasm(), accFiles()],
});
```

- `passportWasm()` loads the ledger WASM. The alias maps `passport-acc-contract` to the verified local contract.
- The `/svc/` proxies and `/acc/` middleware exist **only in the dev server**. In production, provide the same routes from your backend, with WebSocket support for the indexer.
- `/acc/` must return only `passport-manifest.json` and `keys/*.verifier`, and a real 404 for anything else. An HTML fallback there fails the hash check.

## 3) `src/env.d.ts`

```ts
declare const __PASSPORT_CONFIG__: {
  readonly passportApp: string;
  readonly networkId: string;
};

declare module 'passport-acc-contract' {
  import type { GrantCheckModule, GrantWithdrawInput } from '@midnightntwrk/passport/connect';

  export const expectedVk: Readonly<Record<string, string>>;
  export const Contract: GrantWithdrawInput['contract'];
  export const ledger: GrantCheckModule['ledger'];
  export const pureCircuits: GrantCheckModule['pureCircuits'];
}
```

## 4) `src/store.ts`

Tags bytes and big integers so that they survive JSON.

```ts
import type { LocalStore } from '@midnightntwrk/passport/core';

const encode = (data: unknown): Uint8Array =>
  new TextEncoder().encode(
    JSON.stringify(data, (_key, value: unknown) =>
      typeof value === 'bigint'
        ? { $bigint: value.toString() }
        : value instanceof Uint8Array
          ? { $bytes: Array.from(value) }
          : value,
    ),
  );

const decode = (bytes: Uint8Array): unknown =>
  JSON.parse(new TextDecoder().decode(bytes), (_key, value: unknown) => {
    if (typeof value !== 'object' || value === null) return value;
    if ('$bigint' in value && typeof value.$bigint === 'string') return BigInt(value.$bigint);
    if ('$bytes' in value && Array.isArray(value.$bytes)) return Uint8Array.from(value.$bytes);
    return value;
  });

export async function load<T>(store: LocalStore, key: string): Promise<T | undefined> {
  const bytes = await store.get(key);
  return bytes === undefined ? undefined : (decode(bytes) as T);
}

export const keep = (store: LocalStore, key: string, data: unknown): Promise<void> =>
  store.set(key, encode(data));
```
