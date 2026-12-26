# Litecoin Core v24.0.1-rc1 — Operation Litecoin
## Supplementary Testing Addendum v4 — Explicit MWEB PSBT, Restart Persistence and Practical RBF

**Status:** Interim technical record; testing continues.  
**Software:** Litecoin Core `v24.0.1-rc1`  
**Platform:** Windows 10 x64; Intel Core i5-3320M; 8 GB RAM; GeForce 710M  
**Environment:** isolated Regtest only; data directory `E:\LitecoinRegtest-MWEB`  
**Executable:** `C:\Program Files\Litecoin\litecoin-qt.exe`  
**Wallets relevant to this addendum:** `MWEB-TestWallet`, `MWEB-Receiver`, `MWEB-WatchOnly`  
**Launch command used for the RBF-enabled session:**

```bat
"C:\Program Files\Litecoin\litecoin-qt.exe" -regtest -datadir="E:\LitecoinRegtest-MWEB" -mempoolreplacement=1
```

> Scope and evidence rule: all results below are from the local Regtest environment. No Mainnet or public Testnet activity is represented. RPC output is reproduced as observed; anomalies are not classified as defects without further reproduction and source-level analysis.

## 1. Explicit MWEB-input PSBT: creation, signing and policy validation

A PSBT was constructed using a specific MWEB input from `MWEB-TestWallet` and a transparent recipient in `MWEB-Receiver`.

- Input transaction: `a6dbc5b32a5cf852998e9e4e7f126fad131484bcd7759daf66cb7175eb00fccf`
- MWEB output identifier (`mweb_out`): `29b62de6c7b8f418492c8f4d97a898bd15b194441f9f8ad55357021eebf4d2ed`
- Input amount: `0.10000000 LTC`
- Recipient: `rltc1qsyydaamc50qqdk47x893jta0qr728tzmnecnkz`
- Recipient amount: `0.09000000 LTC`
- Fee: `0.00002510 LTC`
- MWEB change: `0.00997490 LTC`
- PSBT version: 2; decoded counts: 1 input, 1 output, 1 kernel.

`walletprocesspsbt` returned `complete:true`; `finalizepsbt` returned `complete:true` and raw transaction hex. `testmempoolaccept` returned `allowed:true`, TXID `9db19ffec5c56fdd1a8c7dff55bbd6bf5b2b65f39dbe024e9525d4ac73aa5a6a`, vsize 31, MWEB weight 22, fee `0.00002510 LTC`.

**Important:** this transaction was not broadcast. The subsequent `gettransaction` wallet lookup returned `Invalid or non-wallet transaction id (code -5)`, consistent with the transaction not having been added to wallet history. This validates construction, signing, finalization and mempool-policy acceptance simulation, not actual mempool admission or confirmation.

## 2. Clean GUI shutdown, restart and chain persistence

Litecoin Core was closed using File → Exit and reopened with the same Regtest data directory and original launch command (before the RBF-specific option was added).

After restart, `getblockchaininfo` reported:

- chain: `regtest`
- blocks / headers: 460 / 460
- best block hash: `f7254fef86d18548d6d77e63838cbfd167425d0cb8543bfd53eef43d1834efa4`
- verification progress: 1
- initialblockdownload: true
- pruned: false
- warnings: empty

`MWEB-TestWallet` reopened with SQLite format, wallet version 240000, descriptors enabled, private keys enabled, keypool size 5000, no scan in progress, and transaction count 503 at the first post-restart check. The keypool internal size returned to 5000 after restart (it had been 4999 before shutdown).

The MWEB UTXOs listed in `MWEB-TestWallet` remained present after restart, including the 0.1 LTC output used for the PSBT (`a6dbc5...`, `mweb_out 29b62...`). Other observed MWEB outputs included 0.04887576 LTC, 0.00000001 LTC, 0.00001000 LTC, 11.49963500 LTC, 0.59984400 LTC, and a zero-value entry; all were reported spendable/safe in that wallet's `listunspent` output. These are wallet RPC classifications and are not by themselves proof of every spending path.

`MWEB-WatchOnly` also persisted across restart:

- reserved outpoint: `0bd9c9fca2926e6c2ee195ea17ee5a2960eef4cf515bef7b12e09fc9ab6247f9:0`
- amount: `0.05000000 LTC`
- address: `rltc1q3fc6qtqak270e5jdzt20na5w6f2a0j3vxt4hqh`
- confirmations at check: 6
- wallet balance: `0.05000000 LTC`
- `private_keys_enabled:false`, descriptors enabled, keypool 0
- `listunspent`: `spendable:true`, `safe:true`, `solvable:true`

This UTXO is reserved for Watch-only testing and must not be spent, locked or unlocked without explicit user authorization. The apparent `spendable:true` classification is not proof that the watch-only wallet can sign: previous `walletprocesspsbt` testing returned `complete:false` in WatchOnly, while the signing wallet completed the same PSBT. Record this as a wallet metadata/classification inconsistency requiring further investigation, not a confirmed defect.

## 3. Practical BIP125 RBF replacement

### 3.1 Initial transaction

A new recipient address was generated in `MWEB-Receiver` with label `RBF-Test`:

`rltc1q033jauce4z4h0cetcjrp5teyd2n9lgm3x8gy2h`

From `MWEB-TestWallet`, a transparent transaction for `0.01000000 LTC` was sent with `replaceable=true` and requested fee rate 10 sat/vB.

- Original TXID: `d6ae0d4ca32aec99586bce689334be3b46c2016ca856d441fb923e02981f5da8`
- `getmempoolentry`: vsize 177; weight 708; MWEB weight 0
- actual fee: `0.00001820 LTC` (approximately 10.28 sat/vB)
- `bip125-replaceable:true`
- `unbroadcast:true`

### 3.2 First replacement attempt and fee-floor response

`help bumpfee` confirmed that the RPC accepts an options object and that the requested `fee_rate` is in sat/vB and must be at least 1 sat/vB above the original rate.

A first attempt with `fee_rate=15` failed with:

`Insufficient total fee 0.00002655, must be at least 0.00002705 (oldFee 0.0000182 + incrementalFee 0.00000885) (code -8)`

This establishes the exact minimum total fee calculated by this node for that replacement attempt. It does not imply a universal fixed fee floor.

### 3.3 Replacement creation and initial mempool discrepancy

A second attempt with `fee_rate=17` returned:

- Replacement TXID: `0d1c7265b112a6598628ccbd0bff69558f8628b156ab8c9624c1c5abdd8b8b76`
- `origfee`: `0.00001820 LTC`
- `fee`: `0.00004692 LTC`
- `errors`: empty

Immediately afterward, `getmempoolentry` for the replacement returned `Transaction not in mempool (code -5)`, while `getrawmempool` still showed the original transaction. `gettransaction` for the replacement nevertheless showed `replaces_txid` pointing to the original; the original wallet record showed the replacement in `walletconflicts`.

At that point, `getmempoolinfo` showed:

- `enablerbf:false`
- `fullrbf:false`
- `unbroadcastcount:1`
- `size:1`

This indicated that the node's mempool replacement policy was not enabled, despite the original transaction being explicitly BIP125 replaceable. The initial conclusion was therefore not to call the mempool replacement successful.

### 3.4 Enable mempool replacement and verify after restart

The node was cleanly restarted with the additional startup option:

`-mempoolreplacement=1`

After restart:

- `getblockchaininfo`: chain `regtest`, blocks/headers 460/460; best block hash unchanged.
- `getmempoolinfo`: `enablerbf:true`, `fullrbf:false`, `size:1`, `bytes:276`, `total_fee:0.00004692 LTC`, `unbroadcastcount:0`.
- `getrawmempool` contained only the replacement TXID `0d1c7265...dd8b8b76`.
- Original transaction's wallet record showed `replaced_by_txid` equal to the replacement TXID.
- Replacement transaction's wallet record showed `replaces_txid` equal to the original TXID, `trusted:true`, `confirmations:0`, and `bip125-replaceable:"yes"`.

**Conclusion:** practical BIP125 replacement was successfully completed and verified in the local Regtest mempool after enabling `-mempoolreplacement=1`. The replacement was not mined/confirmed during this test; the chain remained at height 460. The test proves local mempool replacement under this configuration, not public-network propagation or confirmation.

## 4. Other post-v3 tests and limitations retained from the test log

### 4.1 `sendall` with a locked transparent UTXO

A 12.5 LTC transparent UTXO in `MWEB-TestWallet` was locked and then unlocked using `lockunspent`; `listlockunspent` reflected the lock. `sendall` to an MWEB destination returned `Insufficient funds (-4)` both while the UTXO was locked and after it was unlocked. The test therefore did **not** establish whether locking caused the failure. Do not repeat without a materially different test design.

### 4.2 Watch-only `sendall`

`MWEB-PubkeyWatch` had an empty `listunspent` result. There was no eligible input in that wallet for a meaningful `sendall` watch-only-input test. This coverage remains unavailable/incomplete; do not repeat against the same empty wallet state.

### 4.3 Explicit MWEB input and PSBT

The explicit MWEB-input PSBT test in Section 1 was completed successfully through `testmempoolaccept`, but was deliberately not broadcast. This is distinct from the previously completed MWEB-to-MWEB `sendall` test recorded in v2.

## 5. Consolidated project coverage status

The following is a navigation summary across v1, v2, v3 and this addendum; it does not replace those detailed reports.

| Area | Recorded coverage / status |
|---|---|
| Installation and launch | Litecoin Core v24.0.1-rc1 installed and launched on Windows 10; exact OS build/architecture details should remain as recorded in v1 unless independently verified. |
| Wallet basics | Wallet creation, address generation, send/receive, balances and history exercised. |
| Backup / restore | Disposable wallet backup and restoration; balance, transaction count and derived address compared successfully. |
| MWEB activation | Active at height 432 in the current Regtest chain. Historical activation/reindex and block-432 observations are documented in v1. |
| Peg-in / peg-out | Transparent-to-MWEB peg-in and MWEB-to-transparent peg-out completed. |
| MWEB transfers | Same-wallet and cross-wallet MWEB transfers completed; MWEB-to-MWEB `sendall` completed in v2. |
| Amount / validation boundaries | Invalid address, negative/zero/sub-satoshi and low-value cases exercised; observed 2,939-sat rejection / 2,940-sat acceptance is configuration-specific, not a universal minimum. |
| `sendall` | MWEB-only and mixed transparent+MWEB flows; destination/amount validation; fee and confirmation-target parsing; explicit inputs; input validation; lock behavior attempt inconclusive; watch-only case unavailable due to no UTXOs. |
| Wallet RPC / transaction construction | `lock_unspents`, sequence, locktime, replaceable, PSBT options, `add_to_wallet` comparisons and explicit input selection exercised. |
| Watch-only | Public-only descriptor, ownership/solvability/signing checks, PSBT comparison and persistence across unload/load/restart examined. `spendable:true` despite no private keys remains an observed classification inconsistency, not a confirmed defect. |
| Explicit MWEB-input PSBT | Constructed, signed, finalized and accepted by `testmempoolaccept`; not broadcast. |
| Clean shutdown / restart | GUI clean shutdown and restart verified; chain height/hash, wallet load, balances and MWEB UTXO persistence checked. |
| Practical RBF | Successfully replaced an opt-in BIP125 transaction after restarting with `-mempoolreplacement=1`; mempool and wallet conflict/replacement records verified. |
| Full Mainnet / public Testnet sync and prolonged stability | Not tested; no conclusions inferred. |

## 6. Current operational state and safety constraints

- Regtest data directory remains `E:\LitecoinRegtest-MWEB`; chain height 460 at the latest reported checks.
- RBF-enabled launch option: `-mempoolreplacement=1`.
- The RBF replacement transaction is in the local Regtest mempool; the original transaction has been replaced there.
- No transaction in this addendum was sent to Mainnet or public Testnet.
- The reserved Watch-only UTXO `0bd9c9...:0` (0.05 LTC) must remain untouched absent explicit authorization.
- Existing test outcomes should not be repeated unless the new test changes a meaningful variable or addresses a documented evidence gap.

## 7. Suggested next coverage

The next useful transaction-policy test is a controlled descendant-conflict / replacement-chain scenario: create an opt-in replaceable parent, create a child spending one of its outputs, then evaluate the documented wallet and mempool behavior when attempting to replace the parent. Use disposable Regtest funds and retain raw RPC outputs. Keep the test separate from the already completed simple one-transaction RBF case.

Additional outstanding coverage includes a meaningful watch-only `sendall` test with a dedicated spendable-looking watch-only input (without touching the reserved 0.05 LTC UTXO), and a redesigned locked-UTXO `sendall` comparison that can isolate the effect of the lock. Full-node Mainnet/public Testnet synchronization and prolonged stability remain outside the completed test scope.
