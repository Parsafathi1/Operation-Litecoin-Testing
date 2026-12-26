# Litecoin Core v24.0.1-rc1 — Operation Litecoin
## Supplementary Testing Addendum — Watch-only / PSBT follow-up

**Relationship to v2.0:** This addendum records the later Regtest tests performed after the v2.0 supplement. It does not replace v1.0 or v2.0. The test environment remained isolated Regtest; no Mainnet or public Testnet activity is represented.

**Software / environment:** Litecoin Core `v24.0.1-rc1`; Windows 10 x64; Regtest data directory `E:\LitecoinRegtest-MWEB`. Tests were performed in wallet `MWEB-WatchOnly`, with a comparison signature previously produced by `MWEB-TestWallet`.

## 1. Watch-only UTXO under test

- Outpoint: `0bd9c9fca2926e6c2ee195ea17ee5a2960eef4cf515bef7b12e09fc9ab6247f9:0`
- Amount: `0.05000000 LTC`
- Confirmations at the latest check: 6
- Address: `rltc1q3fc6qtqak270e5jdzt20na5w6f2a0j3vxt4hqh`
- Script: `00148a71a02c1db2bcfcd24d12d4f9f68ed255d7ca2c`
- Descriptor: public-key-only `wpkh` descriptor; `getdescriptorinfo` previously reported `hasprivatekeys:false`, `issolvable:true`.

This 0.05 LTC UTXO is reserved for the Watch-only test and must not be spent unless the user explicitly authorizes it. No transaction using this UTXO was broadcast, finalized, or extracted for broadcast during these tests.

## 2. Wallet balance and UTXO RPC results

`getbalances` in `MWEB-WatchOnly`:

- `mine.trusted`: `0.05000000 LTC`
- `mine.untrusted_pending`: `0.00000000 LTC`
- `mine.immature`: `0.00000000 LTC`

`getunconfirmedbalance` returned `0.00000000 LTC`.

`listunspent 1 9999999` returned the reserved UTXO with:

- `amount`: `0.05000000`
- `confirmations`: `6`
- `spendable`: `true`
- `safe`: `true`
- `solvable`: `true`

The wallet's `getwalletinfo` had previously reported `private_keys_enabled:false`, `descriptors:true`, and `keypoolsize:0`.

## 3. Address ownership classification

`getaddressinfo` for the UTXO address returned:

- `ismine:true`
- `iswatchonly:false`
- `solvable:true`
- `iswitness:true`
- `witness_version:0`
- `ismweb:false`
- public key present
- HD path `m/84'/1'/0'/0/6`

`listdescriptors` returned one inactive public-key-only `wpkh` descriptor:

`wpkh([1a0803ce/84h/1h/0h/0/6]034685e5cf07a41bc74f50902b167899c45b04f6ba74ecbd26907fe268c4a44a30)#ys9r5gmw`

The descriptor contains no private key. The earlier `getdescriptorinfo` result for its canonical form reported `hasprivatekeys:false` and `issolvable:true`.

## 4. Signing capability checks

`signmessage` for the address failed with:

`Address does not refer to key (code -3)`

`walletprocesspsbt` in `MWEB-WatchOnly` returned `complete:false`; `analyzepsbt` identified the next role as `signer` and listed the missing signature for the input key hash.

The same PSBT was then processed by `MWEB-TestWallet`, which had the corresponding private key, and returned `complete:true`. `decodepsbt` showed a final witness signature and public key; `analyzepsbt` returned `is_final:true` and `next:"extractor"`.

**Safety status:** The signed PSBT was not finalized/extracted for broadcast and was not broadcast. The Watch-only UTXO remains unspent. `getbalance` in `MWEB-WatchOnly` remained `0.05000000 LTC` after the PSBT signing comparison.

## 5. `simulaterawtransaction` observation

A raw transaction was constructed for simulation only, using the reserved 0.05 LTC input and a 0.049 LTC output. It was not broadcast.

- In `MWEB-WatchOnly`, `simulaterawtransaction` reported `balance_change:-0.05000000 LTC`, including when `include_watchonly:false` was supplied.
- In `MWEB-TestWallet`, simulation of the same raw transaction reported `balance_change:-0.00100000 LTC`.
- `getbalance` in both wallets remained unchanged by simulation.

This is a wallet-dependent difference in simulation reporting. It is recorded as an observation, not a confirmed defect; the precise expected semantics and wallet ownership classification need independent verification.

## 6. Assessment

The results establish that this descriptor-only wallet can recognize and track the UTXO and can construct a PSBT, but it cannot sign with the private key material available to it. The RPC fields `ismine:true` and `spendable:true` appear surprising alongside `iswatchonly:false`, `private_keys_enabled:false`, and the failed signing attempts.

**Provisional finding:** `Potential watch-only descriptor ownership / spendability classification inconsistency`, with a related `simulaterawtransaction` balance-change discrepancy.

This is **not yet a confirmed bug**. Possible explanations include descriptor import semantics, wallet ownership flags, and differences between solvability, spendability, and signing capability. Do not file a definitive bug report until the descriptor import method and expected RPC semantics are checked against the exact v24.0.1-rc1 implementation or a controlled comparison wallet created through a documented watch-only import path.

## 7. Test-plan status update

- `include_watching` PSBT construction with a watch-only input: completed in the earlier test batch; do not repeat without a specific new hypothesis.
- Watch-only wallet persistence through unload/load: completed; UTXO and balance persisted.
- Watch-only PSBT signing attempt and signing by the corresponding private-key wallet: completed; no broadcast.
- `getbalances`, `getunconfirmedbalance`, `listunspent`, `getaddressinfo`, `listdescriptors`, and `signmessage`: completed in this addendum.
- Remaining useful coverage from the v2.0 plan: practical RBF replacement in a disposable setup; `sendall` behavior with locked UTXOs; `sendall` with watch-only inputs; and a safe explicit-input MWEB `mweb_out` spend test where supported. A clean GUI shutdown/restart check may also be performed if not already evidenced in the full transcript.

## 8. Safety constraints

- Continue using Regtest only, launched with `-regtest` and data directory `E:\LitecoinRegtest-MWEB`.
- Do not broadcast any transaction unless explicitly requested.
- Preserve the reserved 0.05 LTC Watch-only UTXO; do not spend it without explicit permission.
- Treat all observations as local Regtest findings; do not infer Mainnet behavior.

---

**End of Addendum**
