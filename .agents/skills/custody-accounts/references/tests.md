# Simulator tests

Save as `src/custody.test.ts`, then run on Node 24 or newer, with `"type": "module"` in `package.json`:

```bash
compact compile +0.36.1 --skip-zk src/custody-account.compact managed
node --test src/custody.test.ts
```

All 10 tests must pass. The one named `KNOWN DEFECT` passes **because the defect exists**. If you fix device removal, change it to expect a rejection.

```ts
import assert from 'node:assert/strict';
import { test } from 'node:test';
import { randomBytes } from 'node:crypto';
import { createConstructorContext, createCircuitContext, sampleContractAddress } from '@midnight-ntwrk/compact-runtime';
import { Contract, ledger, pureCircuits as p } from '../managed/contract/index.js';
import { Device, findUseCounter } from './signer.ts';
import { newViewingKey, sealEntry, openEntry } from './inbox.ts';
import { witnesses, type CustodyPrivateState } from './witnesses.ts';

const b32 = () => new Uint8Array(randomBytes(32));
const hex = (u: Uint8Array) => Buffer.from(u).toString('hex');
const NIGHT = new Uint8Array(32);
const user = { bytes: b32() };
const coinPk = { bytes: b32() };

class Sim {
  c: any = new Contract(witnesses);
  hex = sampleContractAddress(); self = { bytes: new Uint8Array(Buffer.from(this.hex, 'hex')) };
  ps: CustodyPrivateState = {}; state: any; last: any; dev = new Device(); n = new Map<Device, bigint>();
  static async make(activate = true, dev?: Device) {
    const s = new Sim(); if (dev) s.dev = dev; const salt = b32(); const vk = await newViewingKey();
    const i = await s.c.initialState(createConstructorContext(s.ps, coinPk), p.boot_commitment_of(salt, s.dev.pk), vk.encKey);
    s.state = i.currentContractState.data;
    if (activate) { await s.call('activate_initial_device', s.dev.pk, salt); s.n.set(s.dev, 0n); }
    return Object.assign(s, { salt, vk });
  }
  async call(name: string, ...a: any[]) {
    const ctx = createCircuitContext({ circuitId: name, contractAddress: this.hex, coinPublicKeyOrZswapState: coinPk, contractState: this.state, privateState: this.ps, time: 1_800_000_000 } as any);
    const r = await this.c.impureCircuits[name](ctx, ...a);
    this.state = r.context.callContext.currentQueryContext.state; this.last = r; return r.result;
  }
  publicText() {
    const enc = (_k: string, v: any) => typeof v === 'bigint' ? v.toString() : v instanceof Uint8Array ? hex(v) : v;
    return JSON.stringify(this.last.context.callProofDataTrace.at(-1).publicTranscript, enc) + this.state.toString();
  }
  get l() { return ledger(this.state); }
  async gated(name: string, args: any[], extra: any[] = [], d = this.dev) {
    const u = this.n.get(d)!; const nonce = this.l.auth_nonce;
    const auth = d.sign(u, (R, g) => (p as any)['challenge_' + name](this.self, R, d.pk, ...args, ...extra, nonce, g));
    const r = await this.call(name, ...args, ...auth); this.n.set(d, u + 1n); return r;
  }
}
const bad = (f: () => Promise<any>, re: RegExp) => assert.rejects(f, (e: any) => { assert.match(String(e.message ?? e), re); return true; });

test('activation: only the committed key, once', async () => {
  const s = await Sim.make(false);
  await bad(() => s.call('activate_initial_device', new Device().pk, s.salt), /boot commitment mismatch/);
  await s.call('activate_initial_device', s.dev.pk, s.salt);
  await bad(() => s.call('activate_initial_device', s.dev.pk, s.salt), /already activated/);
});
test('gated call before activation fails; deposits work', async () => {
  const s = await Sim.make(false); await s.call('deposit_unshielded', NIGHT, 5n); s.n.set(s.dev, 0n);
  await bad(() => s.gated('withdraw_unshielded', [NIGHT, 1n, user]), /device not authorised/);
});
test('unshielded: deposit, withdraw, overdraw, round', async () => {
  const s = await Sim.make(); const r0 = s.l.round;
  await s.call('deposit_unshielded', NIGHT, 100n); await s.gated('withdraw_unshielded', [NIGHT, 40n, user]);
  assert.equal(s.l.unshielded_balances.lookup(NIGHT), 60n); assert.equal(s.l.round, r0 + 2n); assert.equal(s.l.auth_nonce, 1n);
  await bad(() => s.gated('withdraw_unshielded', [NIGHT, 61n, user]), /insufficient balance/);
  await bad(() => s.gated('withdraw_unshielded', [b32(), 1n, user]), /no balance for color/);
  assert.equal(s.l.unshielded_balances.lookup(NIGHT), 60n);
});
test('signature binding: args, circuit, account, replay, stranger; deposit does not invalidate', async () => {
  const d = new Device(); const s = await Sim.make(true, d); const o = await Sim.make(true, d);
  for (const x of [s, o]) await x.call('deposit_unshielded', NIGHT, 100n);
  const sign = (amt: bigint) => d.sign(0n, (R, g) => p.challenge_withdraw_unshielded(s.self, R, d.pk, NIGHT, amt, user, 0n, g));
  const sigErr = /invalid signature|out of range|Field|exceeds|range/i;
  let a = sign(10n);
  await bad(() => s.call('withdraw_unshielded', NIGHT, 11n, user, ...a), sigErr);
  await bad(() => s.call('withdraw_unshielded', NIGHT, 10n, { bytes: b32() }, ...a), sigErr);
  await bad(() => o.call('withdraw_unshielded', NIGHT, 10n, user, ...a), sigErr);
  await bad(() => s.call('rotate_enc_key', NIGHT, ...a), sigErr);
  const st = new Device(); const sa = st.sign(0n, (R, g) => p.challenge_withdraw_unshielded(s.self, R, st.pk, NIGHT, 10n, user, 0n, g));
  await bad(() => s.call('withdraw_unshielded', NIGHT, 10n, user, ...sa), /device not authorised/);
  await s.call('deposit_unshielded', NIGHT, 1n);
  await s.call('withdraw_unshielded', NIGHT, 10n, user, ...a);
  await bad(() => s.call('withdraw_unshielded', NIGHT, 10n, user, ...a), /device not authorised/);
  const b: any = [...a]; b[1] = 1n; // right counter, old auth_nonce
  await bad(() => s.call('withdraw_unshielded', NIGHT, 10n, user, ...b), sigErr);
});
test('small-order keys rejected', async () => {
  const id = p.public_point(0n); const s = new Sim(); const salt = b32();
  const i = await s.c.initialState(createConstructorContext({}, coinPk), p.boot_commitment_of(salt, id), b32()); s.state = i.currentContractState.data;
  await bad(() => s.call('activate_initial_device', id, salt), /small order/);
  const t = await Sim.make(); await bad(() => t.gated('add_device', [id]), /small order/);
});
test('shielded: deposit, discover, partial spend, change, leak scan', async () => {
  const s = await Sim.make(); const coin = { nonce: b32(), color: b32(), value: 0x1122334455667788n };
  await s.call('deposit_shielded', coin, await sealEntry(s.l.enc_key, coin));
  assert.deepEqual(await openEntry(s.vk.secret, s.l.inbox.lookup(0n)), coin);
  const q = { ...coin, mt_index: 0n }; s.ps = { spend: q };
  const res = await s.gated('withdraw_shielded', [user, coin.color, 0x1000n], [q]);
  assert.equal(res.is_some, true); assert.equal(res.value.value, coin.value - 0x1000n);
  const z = s.last.context.callContext.currentZswapLocalState;
  assert.equal(z.inputs.length, 1); assert.equal(z.outputs.length, 2);
  assert.ok(z.outputs.some((o: any) => hex(o.coinInfo.nonce) === hex(res.value.nonce) && o.recipient.is_left === false));
  assert.ok(!s.publicText().includes(hex(coin.nonce)) && !s.publicText().includes(hex(coin.color)));
  // Positive control: the same scan does find a color that is public by design.
  const open = b32(); await s.call('deposit_unshielded', open, 1n); assert.ok(s.publicText().includes(hex(open)));
  await s.gated('append_inbox', [await sealEntry(s.l.enc_key, res.value)]);
  assert.deepEqual(await openEntry(s.vk.secret, s.l.inbox.lookup(1n)), res.value);
  // spend the change in full: no change left
  const q2 = { ...res.value, mt_index: 1n }; s.ps = { spend: q2 };
  const r2 = await s.gated('withdraw_shielded', [user, coin.color, q2.value], [q2]); assert.equal(r2.is_some, false);
});
test('shielded: prover swaps the coin', async () => {
  const s = await Sim.make(); const color = b32(); const a = { nonce: b32(), color, value: 10n, mt_index: 0n };
  const swap = async (evil: any) => { s.ps = { spend: evil }; return s.gated('withdraw_shielded', [user, color, 5n], [a]); };
  await bad(() => swap({ ...a, color: b32() }), /coin color mismatch/);
  await bad(() => swap({ ...a, nonce: b32() }), /invalid signature|out of range|Field|exceeds|range/i);
});
test('devices: add, use, remove, last-device rule', async () => {
  const s = await Sim.make(); const d2 = new Device(); await s.gated('add_device', [d2.pk]); s.n.set(d2, 0n);
  assert.equal(s.l.device_count, 2n); const k = b32(); await s.gated('rotate_enc_key', [k], [], d2); assert.deepEqual(s.l.enc_key, k);
  const n = findUseCounter(s.l.devices, s.self, d2.pk, 0n)!; assert.equal(n, 1n);
  await s.gated('remove_device', [p.device_entry(s.self, d2.pk, 0n, n)]);
  await bad(() => s.gated('rotate_enc_key', [k], [], d2), /device not authorised/);
  await bad(() => s.gated('remove_device', [p.device_entry(s.self, s.dev.pk, 0n, s.n.get(s.dev)! + 1n)]), /last device/);
});
test('KNOWN DEFECT: a device can plant a second entry and survive removal', async () => {
  const s = await Sim.make(); const evil = new Device(); await s.gated('add_device', [evil.pk]); s.n.set(evil, 0n);
  await s.gated('add_device', [evil.pk], [], evil); // re-adds its own key at counter 0
  assert.equal(s.l.device_count, 3n);
  await s.gated('remove_device', [p.device_entry(s.self, evil.pk, 0n, 0n)]);
  await s.gated('rotate_enc_key', [b32()], [], evil); // still authorised at counter 1
});
test('inbox: round trip; damaged, foreign and unknown entries are skipped', async () => {
  const coin = { nonce: b32(), color: b32(), value: (1n << 127n) + 5n };
  const vk = await newViewingKey(); const e = await sealEntry(vk.encKey, coin);
  assert.deepEqual(await openEntry(vk.secret, e), coin);
  assert.equal(await openEntry((await newViewingKey()).secret, e), null);
  e[100] ^= 1; assert.equal(await openEntry(vk.secret, e), null);
  assert.equal(await openEntry(vk.secret, new Uint8Array(192)), null);
});
```
