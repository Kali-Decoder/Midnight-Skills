# Client files

Three files for `src/`. The imports expect the compiler output in `managed/`. `signer.ts` and `inbox.ts` use Web Crypto only. X25519 support in Web Crypto depends on the browser, so check your targets.

## `src/signer.ts`

The signer calls the contract's own exported hash circuits, so both sides always use the same encoding. The key stays in memory only: how you store it is your decision, and it must never reach the prover, a server or a log.

```ts
import type { JubjubPoint } from '@midnight-ntwrk/compact-runtime';
import { pureCircuits } from '../managed/contract/index.js';

/** Order of the JubJub prime subgroup (MIP-0013 §2). */
const R_J = 0x0e7db4ea6533afa906673b0101343b00a6682093ccc81082d0970e5ed6f72cb7n;

const fromLE = (b: Uint8Array) => b.reduceRight((n, byte) => (n << 8n) | BigInt(byte), 0n);

function randomScalar(): bigint {
  for (;;) {
    const s = fromLE(crypto.getRandomValues(new Uint8Array(64))) % R_J; // 512 bits: negligible bias
    if (s !== 0n) return s;
  }
}

/** Builds the challenge for one exact call. Only R and the grind counter vary. */
export type Challenge = (sigR: JubjubPoint, grind: bigint) => Uint8Array;
/** The last five arguments of every gated circuit, in order. */
export type Auth = [pk: JubjubPoint, useCounter: bigint, sigR: JubjubPoint, sigS: bigint, grind: bigint];

export class Device {
  readonly pk: JubjubPoint;
  readonly #sk: bigint;

  constructor(sk: bigint = randomScalar()) {
    if (sk <= 0n || sk >= R_J) throw new Error('device key out of range');
    this.#sk = sk;
    this.pk = pureCircuits.public_point(sk);
  }

  sign(useCounter: bigint, challenge: Challenge): Auth {
    const r = randomScalar(); // fresh for every signature: reuse reveals the key
    const sigR = pureCircuits.public_point(r);
    for (let grind = 0n; ; grind++) {
      const c = fromLE(challenge(sigR, grind));
      if (c < R_J) return [this.pk, useCounter, sigR, (r + c * this.#sk) % R_J, grind];
    }
  }
}

/** Finds a device's current use counter by recomputing its entries. */
export function findUseCounter(
  devices: { member(entry: Uint8Array): boolean },
  account: { bytes: Uint8Array }, pk: JubjubPoint, epoch: bigint, from = 0n, limit = 1000n,
): bigint | undefined {
  for (let n = from; n < from + limit; n++)
    if (devices.member(pureCircuits.device_entry(account, pk, epoch, n))) return n;
  return undefined;
}
```

`findUseCounter` tries 1,000 counters by default. Keep the last known counter and pass it as `from`.

## `src/inbox.ts`

```ts
/** InboxEntry version 1 (MIP-0012 §6.4). Web Crypto only: runs in browsers and Node. */
export interface Coin { nonce: Uint8Array; color: Uint8Array; value: bigint }

const SIZE = 192;
const HEADER = new Uint8Array([1, 1]); // version, suite
const INFO = new TextEncoder().encode('midnight:custody:inbox:v1');

async function aeadKey(secret: CryptoKey, peer: Uint8Array, use: 'encrypt' | 'decrypt') {
  const pub = await crypto.subtle.importKey('raw', peer as BufferSource, 'X25519', false, []);
  const shared = await crypto.subtle.deriveBits({ name: 'X25519', public: pub }, secret, 256);
  const ikm = await crypto.subtle.importKey('raw', shared, 'HKDF', false, ['deriveKey']);
  return crypto.subtle.deriveKey(
    { name: 'HKDF', hash: 'SHA-256', salt: new Uint8Array(0), info: INFO },
    ikm, { name: 'AES-GCM', length: 256 }, false, [use]);
}

/** The secret half can read every deposit. Store it like a password. It cannot spend. */
export async function newViewingKey() {
  const pair = (await crypto.subtle.generateKey('X25519', true, ['deriveBits'])) as CryptoKeyPair;
  return {
    secret: pair.privateKey,
    encKey: new Uint8Array(await crypto.subtle.exportKey('raw', pair.publicKey)),
  };
}

export async function sealEntry(encKey: Uint8Array, coin: Coin): Promise<Uint8Array> {
  if (coin.nonce.length !== 32 || coin.color.length !== 32) throw new Error('nonce and color must be 32 bytes');
  if (coin.value < 0n || coin.value >= 1n << 128n) throw new Error('value must fit in 128 bits');
  const plain = new Uint8Array(80);
  plain.set(coin.nonce, 0);
  plain.set(coin.color, 32);
  for (let i = 0; i < 16; i++) plain[79 - i] = Number((coin.value >> BigInt(8 * i)) & 0xffn); // big-endian

  const eph = await newViewingKey();
  const iv = crypto.getRandomValues(new Uint8Array(12));
  const key = await aeadKey(eph.secret, encKey, 'encrypt');
  const sealed = new Uint8Array(await crypto.subtle.encrypt({ name: 'AES-GCM', iv, additionalData: HEADER }, key, plain));

  const entry = new Uint8Array(SIZE); // bytes 142 to 191 stay zero
  entry.set(HEADER, 0);
  entry.set(eph.encKey, 2);
  entry.set(iv, 34);
  entry.set(sealed.subarray(80), 46); // Web Crypto puts the tag last; the format puts it first
  entry.set(sealed.subarray(0, 80), 62);
  return entry;
}

/** Returns null for anything unreadable. Skip those entries: they are not errors. */
export async function openEntry(secret: CryptoKey, entry: Uint8Array): Promise<Coin | null> {
  if (entry.length !== SIZE || entry[0] !== 1 || entry[1] !== 1) return null;
  const sealed = new Uint8Array(96);
  sealed.set(entry.subarray(62, 142), 0);
  sealed.set(entry.subarray(46, 62), 80);
  try {
    const key = await aeadKey(secret, entry.slice(2, 34), 'decrypt');
    const plain = new Uint8Array(await crypto.subtle.decrypt(
      { name: 'AES-GCM', iv: entry.slice(34, 46), additionalData: HEADER }, key, sealed));
    return {
      nonce: plain.slice(0, 32),
      color: plain.slice(32, 64),
      value: plain.subarray(64).reduce((n, b) => (n << 8n) | BigInt(b), 0n),
    };
  } catch {
    return null;
  }
}
```

`newViewingKey` returns an extractable key, so that the user can back it up.

## `src/witnesses.ts`

```ts
import type { WitnessContext } from '@midnight-ntwrk/compact-runtime';
import type { Ledger, Witnesses } from '../managed/contract/index.js';

export interface QualifiedCoin { nonce: Uint8Array; color: Uint8Array; value: bigint; mt_index: bigint }
/** Set `spend` to the coin you signed for, just before the call. */
export interface CustodyPrivateState { spend?: QualifiedCoin }

export const witnesses: Witnesses<CustodyPrivateState> = {
  held_coin({ privateState }: WitnessContext<Ledger, CustodyPrivateState>, _color: Uint8Array) {
    if (!privateState.spend) throw new Error('no coin selected for this spend');
    return [privateState, privateState.spend];
  },
};
```
