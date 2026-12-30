# Custody account contract

Save as `src/custody-account.compact`. It follows MIP-0012 §3 to §6 and the base Jubjub scheme of MIP-0013 §3 to §6. The gaps are listed in `../SKILL.md` §7.

Rules when you change it:

- A new gated circuit needs its own `challenge_*` circuit with a unique `midnight:account:auth:v1:<circuit-name>` tag of at most 64 bytes.
- The challenge covers every argument in order, then every witness value, then `auth_nonce` and the grind counter.
- Do not reorder or retype the hashed tuples. Any change breaks existing signatures and entries.

```compact
pragma language_version >= 0.28.0;

import CompactStandardLibrary;

// ── Private input ───────────────────────────────────────────────────────────
// The wallet's own record of a held coin. Never read it from ledger state.
witness held_coin(color: Bytes<32>): QualifiedShieldedCoinInfo;

// ── Public state: custody (MIP-0012 §3) ─────────────────────────────────────
export ledger round: Counter;
export ledger enc_key: Bytes<32>;                          // X25519 public key
export ledger inbox: Map<Uint<64>, Bytes<192>>;            // encrypted coin descriptions
export ledger inbox_count: Uint<64>;
export ledger unshielded_balances: Map<Bytes<32>, Uint<128>>;
export ledger spec_version: Uint<32>;

// ── Public state: devices (MIP-0013 §3) ─────────────────────────────────────
export ledger devices: Set<Bytes<32>>;                     // single-use entries
export ledger device_epoch: Uint<32>;                      // only recovery changes this
export ledger device_count: Uint<8>;
export ledger auth_nonce: Uint<64>;                        // only gated calls change this
export ledger boot: Bytes<32>;
export ledger booted: Boolean;

constructor(boot_commitment: Bytes<32>, encryption_key: Bytes<32>) {
  boot = disclose(boot_commitment);
  enc_key = disclose(encryption_key);
  spec_version = 1;
}

// ── Shared hashes. Exported so the signer uses the same encoding ────────────
export pure circuit public_point(scalar: Field): JubjubPoint {
  return ecMulGenerator(scalar as JubjubScalar);
}

export pure circuit boot_commitment_of(salt: Bytes<32>, pk: JubjubPoint): Bytes<32> {
  return persistentHash<[Bytes<32>, Bytes<32>, JubjubPoint]>(
    [pad(32, "midnight:account:boot:v1"), salt, pk]);
}

export pure circuit device_entry(
  self: ContractAddress, pk: JubjubPoint, epoch: Uint<32>, counter: Uint<64>
): Bytes<32> {
  return persistentHash<[Bytes<32>, ContractAddress, JubjubPoint, Uint<32>, Uint<64>]>(
    [pad(32, "midnight:account:device:v1"), self, pk, epoch, counter]);
}

// ── Challenges (MIP-0013 §5.1): tag, account, R, pk, args, witnesses, nonces ─
export pure circuit challenge_withdraw_unshielded(
  self: ContractAddress, r: JubjubPoint, pk: JubjubPoint,
  color: Bytes<32>, amount: Uint<128>, recipient: UserAddress,
  nonce: Uint<64>, grind: Uint<64>
): Bytes<32> {
  const tag = persistentHash<[Bytes<64>]>([pad(64, "midnight:account:auth:v1:withdraw_unshielded")]);
  return persistentHash<[Bytes<32>, ContractAddress, JubjubPoint, JubjubPoint, Bytes<32>, Uint<128>, UserAddress, Uint<64>, Uint<64>]>(
    [tag, self, r, pk, color, amount, recipient, nonce, grind]);
}

export pure circuit challenge_withdraw_shielded(
  self: ContractAddress, r: JubjubPoint, pk: JubjubPoint,
  recipient: ZswapCoinPublicKey, color: Bytes<32>, amount: Uint<128>,
  coin: QualifiedShieldedCoinInfo,   // the witness value: the signature covers this exact coin
  nonce: Uint<64>, grind: Uint<64>
): Bytes<32> {
  const tag = persistentHash<[Bytes<64>]>([pad(64, "midnight:account:auth:v1:withdraw_shielded")]);
  return persistentHash<[Bytes<32>, ContractAddress, JubjubPoint, JubjubPoint, ZswapCoinPublicKey, Bytes<32>, Uint<128>, QualifiedShieldedCoinInfo, Uint<64>, Uint<64>]>(
    [tag, self, r, pk, recipient, color, amount, coin, nonce, grind]);
}

export pure circuit challenge_append_inbox(
  self: ContractAddress, r: JubjubPoint, pk: JubjubPoint,
  entry: Bytes<192>, nonce: Uint<64>, grind: Uint<64>
): Bytes<32> {
  const tag = persistentHash<[Bytes<64>]>([pad(64, "midnight:account:auth:v1:append_inbox")]);
  return persistentHash<[Bytes<32>, ContractAddress, JubjubPoint, JubjubPoint, Bytes<192>, Uint<64>, Uint<64>]>(
    [tag, self, r, pk, entry, nonce, grind]);
}

export pure circuit challenge_rotate_enc_key(
  self: ContractAddress, r: JubjubPoint, pk: JubjubPoint,
  new_key: Bytes<32>, nonce: Uint<64>, grind: Uint<64>
): Bytes<32> {
  const tag = persistentHash<[Bytes<64>]>([pad(64, "midnight:account:auth:v1:rotate_enc_key")]);
  return persistentHash<[Bytes<32>, ContractAddress, JubjubPoint, JubjubPoint, Bytes<32>, Uint<64>, Uint<64>]>(
    [tag, self, r, pk, new_key, nonce, grind]);
}

export pure circuit challenge_add_device(
  self: ContractAddress, r: JubjubPoint, pk: JubjubPoint,
  new_pk: JubjubPoint, nonce: Uint<64>, grind: Uint<64>
): Bytes<32> {
  const tag = persistentHash<[Bytes<64>]>([pad(64, "midnight:account:auth:v1:add_device")]);
  return persistentHash<[Bytes<32>, ContractAddress, JubjubPoint, JubjubPoint, JubjubPoint, Uint<64>, Uint<64>]>(
    [tag, self, r, pk, new_pk, nonce, grind]);
}

export pure circuit challenge_remove_device(
  self: ContractAddress, r: JubjubPoint, pk: JubjubPoint,
  entry: Bytes<32>, nonce: Uint<64>, grind: Uint<64>
): Bytes<32> {
  const tag = persistentHash<[Bytes<64>]>([pad(64, "midnight:account:auth:v1:remove_device")]);
  return persistentHash<[Bytes<32>, ContractAddress, JubjubPoint, JubjubPoint, Bytes<32>, Uint<64>, Uint<64>]>(
    [tag, self, r, pk, entry, nonce, grind]);
}

// ── The single authorisation seam (MIP-0012 §4, MIP-0013 §4) ────────────────
circuit assert_usable_key(pk: JubjubPoint): [] {
  // With a small-order key the signature equation passes without a private key.
  assert(ecMul(pk, 8 as JubjubScalar) != ecMulGenerator(0 as JubjubScalar), "device key has small order");
}

circuit require_authorised(
  pk: JubjubPoint, use_counter: Uint<64>, sig_r: JubjubPoint, sig_s: Field, challenge: Bytes<32>
): [] {
  assert_usable_key(pk);
  const current = disclose(device_entry(kernel.self(), pk, device_epoch, use_counter));
  assert(devices.member(current), "device not authorised");
  devices.remove(current);
  devices.insert(disclose(device_entry(kernel.self(), pk, device_epoch, (use_counter + 1) as Uint<64>)));

  const c = challenge as Field;
  assert(ecMulGenerator(sig_s as JubjubScalar) == ecAdd(sig_r, ecMul(pk, c as JubjubScalar)), "invalid signature");

  auth_nonce = (auth_nonce + 1) as Uint<64>;
  round.increment(1);
}

circuit append_entry(entry: Bytes<192>): [] {
  inbox.insert(inbox_count, disclose(entry));
  inbox_count = (inbox_count + 1) as Uint<64>;
}

// ── Activation: call it straight after deploy (MIP-0013 §3.1) ───────────────
export circuit activate_initial_device(pk: JubjubPoint, salt: Bytes<32>): [] {
  assert(!booted, "already activated");
  assert_usable_key(pk);
  assert(boot_commitment_of(salt, pk) == boot, "boot commitment mismatch");
  devices.insert(disclose(device_entry(kernel.self(), pk, device_epoch, 0)));
  device_count = 1;
  booted = true;
  boot = pad(32, "");
  round.increment(1);
}

// ── Permissionless deposits ─────────────────────────────────────────────────
export circuit deposit_unshielded(color: Bytes<32>, amount: Uint<128>): [] {
  const c = disclose(color);
  const a = disclose(amount);
  assert(a > 0, "amount must be positive");
  receiveUnshielded(c, a);
  const held = unshielded_balances.member(c) ? unshielded_balances.lookup(c) : 0 as Uint<128>;
  unshielded_balances.insert(c, (held + a) as Uint<128>);
  round.increment(1);
}

export circuit deposit_shielded(coin: ShieldedCoinInfo, entry: Bytes<192>): [] {
  receiveShielded(disclose(coin));
  append_entry(entry);
  round.increment(1);
}

// ── Authorised operations ───────────────────────────────────────────────────
export circuit withdraw_unshielded(
  color: Bytes<32>, amount: Uint<128>, recipient: UserAddress,
  pk: JubjubPoint, use_counter: Uint<64>, sig_r: JubjubPoint, sig_s: Field, grind_nonce: Uint<64>
): [] {
  require_authorised(pk, use_counter, sig_r, sig_s,
    challenge_withdraw_unshielded(kernel.self(), sig_r, pk, color, amount, recipient, auth_nonce, grind_nonce));
  const c = disclose(color);
  const a = disclose(amount);
  assert(unshielded_balances.member(c), "no balance for color");
  const held = unshielded_balances.lookup(c);
  assert(held >= a, "insufficient balance");
  unshielded_balances.insert(c, (held - a) as Uint<128>);
  sendUnshielded(c, a, right<ContractAddress, UserAddress>(disclose(recipient)));
}

export circuit withdraw_shielded(
  recipient: ZswapCoinPublicKey, color: Bytes<32>, amount: Uint<128>,
  pk: JubjubPoint, use_counter: Uint<64>, sig_r: JubjubPoint, sig_s: Field, grind_nonce: Uint<64>
): Maybe<ShieldedCoinInfo> {
  const coin = held_coin(color);
  assert(coin.color == color, "coin color mismatch");   // the witness is untrusted
  require_authorised(pk, use_counter, sig_r, sig_s,
    challenge_withdraw_shielded(kernel.self(), sig_r, pk, recipient, color, amount, coin, auth_nonce, grind_nonce));
  const result = sendShielded(
    disclose(coin), left<ZswapCoinPublicKey, ContractAddress>(disclose(recipient)), disclose(amount));
  // result.change is already a live coin owned by this contract. Do not re-send it to self.
  return disclose(result.change);
}

export circuit append_inbox(
  entry: Bytes<192>,
  pk: JubjubPoint, use_counter: Uint<64>, sig_r: JubjubPoint, sig_s: Field, grind_nonce: Uint<64>
): [] {
  require_authorised(pk, use_counter, sig_r, sig_s,
    challenge_append_inbox(kernel.self(), sig_r, pk, entry, auth_nonce, grind_nonce));
  append_entry(entry);
}

export circuit rotate_enc_key(
  new_key: Bytes<32>,
  pk: JubjubPoint, use_counter: Uint<64>, sig_r: JubjubPoint, sig_s: Field, grind_nonce: Uint<64>
): [] {
  require_authorised(pk, use_counter, sig_r, sig_s,
    challenge_rotate_enc_key(kernel.self(), sig_r, pk, new_key, auth_nonce, grind_nonce));
  enc_key = disclose(new_key);
}

export circuit add_device(
  new_pk: JubjubPoint,
  pk: JubjubPoint, use_counter: Uint<64>, sig_r: JubjubPoint, sig_s: Field, grind_nonce: Uint<64>
): [] {
  require_authorised(pk, use_counter, sig_r, sig_s,
    challenge_add_device(kernel.self(), sig_r, pk, new_pk, auth_nonce, grind_nonce));
  assert_usable_key(new_pk);
  const entry = disclose(device_entry(kernel.self(), new_pk, device_epoch, 0));
  assert(!devices.member(entry), "device already present");
  devices.insert(entry);
  device_count = (device_count + 1) as Uint<8>;
}

export circuit remove_device(
  entry: Bytes<32>,
  pk: JubjubPoint, use_counter: Uint<64>, sig_r: JubjubPoint, sig_s: Field, grind_nonce: Uint<64>
): [] {
  require_authorised(pk, use_counter, sig_r, sig_s,
    challenge_remove_device(kernel.self(), sig_r, pk, entry, auth_nonce, grind_nonce));
  const e = disclose(entry);
  assert(device_count > 1, "cannot remove last device");
  assert(devices.member(e), "unknown device entry");
  devices.remove(e);
  device_count = (device_count - 1) as Uint<8>;
}
```
