# Litecoin Core v24.0.1-rc1 — Operation Litecoin
## Supplementary Testing Addendum v6 — Parent/Child RBF Completion and Consolidated Coverage Register

**Prepared:** 23 December 2026  
**Status:** Interim technical record; local Regtest testing continues  
**Software:** Litecoin Core `v24.0.1-rc1`  
**Platform:** Windows 10 x64  
**Hardware:** Intel Core i5-3320M, 8 GB RAM, NVIDIA GeForce 710M; 512 GB SSD + 500 GB HDD  
**Regtest data directory:** `E:\LitecoinRegtest-MWEB`  
**Executable:** `C:\Program Files\Litecoin\litecoin-qt.exe`  
**Wallets evidenced in the test record:** `MWEB-TestWallet`, `MWEB-Receiver`, `MWEB-WatchOnly`, `MWEB-PubkeyWatch`; `MWEB-LegacyWatch` is known in the working environment, but no distinct completed test result for it is established in the reports reviewed.  
**Current launch command:**

```bat
"C:\Program Files\Litecoin\litecoin-qt.exe" -regtest -datadir="E:\LitecoinRegtest-MWEB" -mempoolreplacement=1
```

> **Scope and safety:** All transaction experiments in this report are confined to the isolated local Regtest chain. No Mainnet or public Testnet transaction was broadcast. The reserved Watch-only UTXO listed in Section 7 must remain untouched. Historical documents v1–v5 remain the detailed evidence record; this v6 addendum consolidates status and adds the completed manual Parent/Child replacement result. It does not replace the earlier reports.

---

## 1. Executive summary

The original wallet, backup/restore, MWEB lifecycle, transaction-validation, `sendall`, PSBT, Watch-only, restart-persistence and basic RBF work is substantially complete. The Parent/Child RBF experiment, which was the active test at the end of v5, is now complete at both the Wallet RPC and mempool-policy levels:

- `bumpfee` refused to process the Parent because the wallet recognized an unconfirmed descendant (`Transaction has descendants in the wallet`, code `-8`).
- A manually constructed and signed replacement spending the same original confirmed input was accepted by the local Regtest mempool.
- The original Parent and its Child were both confirmed absent from the mempool by direct `getmempoolentry` checks (code `-5`), while the replacement appeared in `getrawmempool`.

The outstanding local Regtest coverage is now narrower than the earlier v5 estimate implied. The principal unfinished items are: a meaningful `sendall` test using a dedicated Watch-only input; a redesigned locked-versus-unlocked `sendall` comparison if that question remains important; and several optional or previously untested MWEB/RPC edge cases listed in Section 10. The reserved 0.05 LTC Watch-only UTXO is not an eligible test input and must not be spent, locked or unlocked.

### Current high-level status

| Area | Status | Summary |
|---|---|---|
| Installation, Regtest setup and wallets | **Completed** | Litecoin Core v24.0.1-rc1 installed and run in isolated Regtest. |
| Wallet basics and backup/restore | **Completed** | Disposable wallet creation, receive/send, history, backup and restore comparison recorded. |
| MWEB activation and core flows | **Completed** | Regtest activation at height 432; peg-in, peg-out, same-wallet and cross-wallet transfers tested. |
| Amount and transaction validation | **Completed with bounded observations** | Invalid/edge values tested; observed low-value boundary is configuration-specific. |
| `sendall` core behavior | **Completed** | MWEB-only and mixed transparent+MWEB success cases; broad validation and parameter parsing covered. |
| `sendall` locked-input behavior | **Inconclusive** | Earlier locked and unlocked attempts both returned insufficient funds; no causal conclusion. |
| `sendall` with Watch-only input | **Open** | Prior candidate wallet had no UTXOs; a dedicated disposable input is still needed. |
| PSBT / `add_to_wallet` | **Completed** | Controlled options comparison, mempool admission and confirmation recorded. |
| Watch-only recognition and signing | **Completed with anomaly under investigation** | Descriptor tracking, persistence and signing limitations tested; classification discrepancy is not a confirmed bug. |
| Explicit MWEB-input PSBT | **Completed to policy simulation** | Constructed, signed, finalized and `testmempoolaccept` returned allowed; deliberately not broadcast. |
| Clean shutdown/restart | **Completed** | Chain and wallet persistence verified at height 460. |
| Basic opt-in RBF | **Completed** | Replacement verified after enabling `-mempoolreplacement=1`. |
| Parent/Child RBF conflict | **Completed** | Manual replacement evicted Parent and Child; Wallet RPC restriction independently recorded. |
| Mainnet/public Testnet sync and prolonged stability | **Out of current Regtest scope / not tested** | No conclusions can be drawn. |

---

## 2. Evidence set and relationship between reports

The project history is distributed across the following reports. Read them together; this v6 document is the current navigation and status register.

| Report | Subject | What it establishes |
|---|---|---|
| `Litecoin_Operation_Litecoin_Test_Report_v1.md` (11 Dec 2026) | Initial testing baseline | Environment, initial wallets, backup/restore, MWEB activation, peg-in/peg-out, transfers, amount boundaries, early observations and initial outstanding plan. |
| `Litecoin_Operation_Litecoin_Test_Report_v2_Supplement.md` (13 Dec 2026) | `sendall` and wallet RPC supplement | `sendall` success/validation/fee/target/input behavior, MWEB input syntax validation, `lock_unspents`, `sequence`, `replaceable`, `locktime`, PSBT and `add_to_wallet` comparison. |
| `Litecoin_Operation_Litecoin_Test_Report_v3_WatchOnly_Addendum.md` (18 Dec 2026) | Watch-only / PSBT follow-up | Public-only descriptor, tracked UTXO, balances and ownership flags, signing checks, PSBT comparison, simulation discrepancy and safety reservation. |
| `Litecoin_Operation_Litecoin_Test_Report_v4_RBF_Restart_MWEB_PSBT.md` (22 Dec 2026) | Restart, explicit MWEB PSBT and RBF | Clean restart at height 460; explicit MWEB-input PSBT through `testmempoolaccept`; simple opt-in RBF; locked-input and Watch-only `sendall` limitations. |
| `Litecoin_Operation_Litecoin_Test_Report_v5_Parent_Child_RBF.md` (22 Dec 2026) | Parent/Child RBF first phase | Parent and child creation, descendant evidence and `bumpfee` Wallet RPC rejection. |
| **This v6** | Completion and consolidated status | Manual Parent replacement accepted; Parent and Child eviction verified; corrected replacement fee arithmetic; master remaining-work register. |

The detailed tables of every `sendall` parser permutation and every input-validation error remain in v2. They are not reproduced line-by-line here, to avoid creating a second conflicting copy of the detailed transcript. The coverage categories and their status are consolidated below.

---

## 3. Environment and chain state

### 3.1 Configuration

- Core version: `v24.0.1-rc1`.
- Network: `regtest` only.
- Data directory: `E:\LitecoinRegtest-MWEB`.
- RBF-enabled launch option: `-mempoolreplacement=1`.
- Primary spend/mining wallet: `MWEB-TestWallet`.
- Receiving / RPC test wallet: `MWEB-Receiver`.
- Watch-only wallets used in the test sequence: `MWEB-WatchOnly` and `MWEB-PubkeyWatch`.

The last explicitly documented post-restart blockchain snapshot reported `blocks=headers=460`, best block hash `f7254fef86d18548d6d77e63838cbfd167425d0cb8543bfd53eef43d1834efa4`, `verificationprogress=1`, `pruned=false`, and no warnings. The Parent/Child replacement experiment was performed afterward in the mempool without mining a new block. Height 460 is therefore the latest explicitly verified height in the retained evidence, not a fresh post-v6 RPC observation.

### 3.2 MWEB activation

The current Regtest chain recorded MWEB activation at height **432**. Earlier signalling and state transitions are documented in v1: `started`, then `locked_in`, then `active`; at height 432 the chain reported `active:true`. The earlier block-432 attempt without an MWEB peg-in returned `bad-txns-vin-empty`; this is recorded as a known historical issue context (Litecoin issue #807), not as a newly discovered defect.

---

## 4. Completed wallet, MWEB and transaction coverage

### 4.1 Wallet lifecycle and backup/restore

The initial tests created disposable wallets (`TestWallet1`, `TestWallet2`, `TestWallet2-Restored`), sent and received funds, backed up a wallet with `backupwallet`, restored it, and compared balance, transaction count and a derived address. The recorded restored snapshot matched the source wallet (8.999718 LTC and two transactions); the same `getnewaddress` result was produced in the original and restored wallets. The original funding TXID for the 10 LTC test is not retained in the available record.

### 4.2 MWEB flows completed

| Flow | Amount | TXID | Recorded confirmation |
|---|---:|---|---|
| Peg-in: transparent → MWEB | 1 LTC | `863bd6d5d21235470e8c25f167f01b9ae9a1c82a1804aa83a61394e8e5dd1c2c` | Block 432; fee 0.00036500 LTC |
| Peg-out: MWEB → transparent | 0.1 LTC | `c73b414eedf2d2551f3d4fc105c7c53f65176acb11a2662f8a7542738e4c755e` | Block 433; fee 0.00028200 LTC |
| Same-wallet MWEB transfer | 0.1 LTC | `a6dbc5b32a5cf852998e9e4e7f126fad131484bcd7759daf66cb7175eb00fccf` | Block 434; fee 0.00003900 LTC |
| Cross-wallet MWEB transfer | 0.1 LTC | `612341f79199b5e5f719f4da7674fe02b942fcbf8e7ae7436a1c907e22205503` | Block 435; receiver showed +0.1 LTC and one confirmation |

The single cross-wallet transfer did not reproduce the reported MWEB-to-MWEB confirmation issue (#1150) in this specific Regtest setup. This is a bounded non-reproduction, not proof that the issue is invalid or resolved.

### 4.3 Amount and boundary observations

The v1 report records insufficient funds, negative amount, sub-satoshi amount, invalid address, zero transparent output, zero MWEB output, 1-satoshi and 1,000-satoshi MWEB sends, plus a low-value peg-out boundary search. The observed boundary in that exact configuration was 2,939 sat rejected and 2,940 sat accepted twice. Accepted small peg-outs reported an 8,400-sat fee. This is an observation about the tested configuration and wallet fee policy, not a universal Litecoin protocol minimum. The contrast between a zero-value MWEB send being accepted and a zero-value transparent output being rejected is also recorded as an observation, not a confirmed defect.

---

## 5. `sendall` and wallet-RPC coverage

### 5.1 Successful functional cases

- MWEB-only `sendall` was successfully mined in block 446. The block hash was `f52c7e9753d81582b079afb030232d854af098f14324e73ef9d8d5c8346f7808`; the transaction TXID was not retained in the available summary.
- A mixed transparent + MWEB `sendall` transaction paid 0.049958 LTC to each recipient, debited 0.099916 LTC in total and charged 0.000084 LTC. TXID: `fb1023f9ee6c1467a166888bfef367e8050f54ca56e7381fdc85ac6a748fa8bf`; confirmed in block 448.
- A separate MWEB-related `sendall` transaction with `add_to_wallet:true` was recorded as TXID `2f4975c36ef70a3512803cbc120f75fb5cff0410fa6fbf22fd5a344a5d8885b9`, amount -0.09999290 LTC and fee -0.00000710 LTC; it was confirmed in block 450.

These successful cases mean ordinary `sendall` to MWEB destinations, including a mixed-output transaction, has already been tested. It must not be treated as an untested core feature.

### 5.2 Validation and parameter families already exercised

The v2 report contains the detailed case-by-case values and responses. The coverage categories are:

- Destination array shape: empty destination list, all destinations with explicit amounts, duplicate destinations, invalid destinations, mixed valid/invalid addresses and malformed destination objects.
- Amount parsing: negative, zero, sub-satoshi, and destination-specific small-amount cases.
- `send_max`: mutually exclusive with explicit inputs; the conflict was tested and rejected. A positive standalone `send_max:true` functional path is not established in the retained evidence.
- Fee-rate handling: positional and `options.fee_rate`; negative, zero, below-minimum, minimum, higher, fractional, numeric-string, boolean and null/default cases. A very high fee rate was observed at transaction-construction stage only; no public-network acceptance claim is made.
- Confirmation target and estimate mode: observed accepted target boundaries 1 and 1008; `economical` and `conservative` accepted; `fast` rejected; invalid target types/ranges tested. The effective estimator target when `conf_target:null` was not independently established.
- Explicit transparent inputs: valid outpoint construction and malformed/missing/invalid `txid` and `vout` combinations.
- Explicit MWEB input object validation: `mweb_out` format, wrong types, missing/nonexistent values, and exclusivity against transparent `txid`/`vout` fields.
- `lock_unspents`: successful construction with `lock_unspents:true`; selected UTXO appeared in `listlockunspent`; successful release used `lockunspent true`. The attempted RPC name `unlockunspent` did not exist (`-32601`).
- `sequence`, `replaceable` and `locktime`: integer/range/type behavior and raw serialized values were examined. Where no explicit sequence was supplied, `replaceable:true` selected sequence `4294967293` (`0xfffffffd`), while `replaceable:false` selected `0xffffffff`. An explicit sequence took precedence in the tested comparison.
- PSBT and `add_to_wallet`: controlled three-way comparison recorded below.

### 5.3 Controlled PSBT / `add_to_wallet` comparison

The same 0.1 LTC transparent input and destination were used in the three-way comparison. All three calls returned the same TXID, `a76a4bfce70650d193ecc87cbd1188ce16d22113752f45ef4a4140386aace75c`.

| Options | Observed response / side effect |
|---|---|
| `{"psbt":true,"add_to_wallet":true,"inputs":[...]}` | Returned PSBT, TXID, hex and `complete:true`; wallet balance and original UTXO remained unchanged. |
| `{"add_to_wallet":false,"inputs":[...]}` with PSBT implicit | Returned PSBT, TXID, hex and `complete:true`; wallet balance and original UTXO remained unchanged. |
| `{"add_to_wallet":true,"inputs":[...]}` with PSBT implicit | Returned TXID and `complete:true`; transaction was added to wallet history and entered local mempool; input treated as spent. |

The wallet-recorded case showed amount -0.09998900 LTC, fee -0.00001100 LTC, `confirmations:0`, and a successful `getmempoolentry`. It was then mined in block 454. The observed behavior matched the documented implication that `psbt:true` leads to `add_to_wallet:false`; no defect was established.

### 5.4 `sendall` locked-UTXO comparison — inconclusive

A 12.5 LTC transparent UTXO was locked with `lockunspent`; `listlockunspent` reflected the lock. `sendall` to an MWEB destination returned `Insufficient funds (-4)` both while the UTXO was locked and after it was unlocked. The experiment did not isolate the effect of the lock and does not establish that locking caused the failure. Do not repeat the same test unchanged. A materially redesigned matched-input comparison is optional and remains open only if this behavioral question is still a priority.

---

## 6. Explicit MWEB-input PSBT

A separate explicit-input PSBT used the MWEB output associated with transaction `a6dbc5b32a5cf852998e9e4e7f126fad131484bcd7759daf66cb7175eb00fccf`, `mweb_out` `29b62de6c7b8f418492c8f4d97a898bd15b194441f9f8ad55357021eebf4d2ed`, amount 0.1 LTC. It paid 0.09 LTC to a transparent recipient, retained 0.00997490 LTC as MWEB change and specified a 0.00002510 LTC fee.

`walletprocesspsbt` and `finalizepsbt` both returned `complete:true`. `testmempoolaccept` returned `allowed:true`, with TXID `9db19ffec5c56fdd1a8c7dff55bbd6bf5b2b65f39dbe024e9525d4ac73aa5a6a`, vsize 31 and MWEB weight 22. The transaction was deliberately **not broadcast**. Therefore the PSBT construction, signing, finalization and mempool-policy simulation are complete; actual mempool admission and confirmation for this particular transaction are not tested.

The v2 `mweb_out` tests also established malformed-input validation and field exclusivity, but did not themselves constitute a successful `sendall` spend using a selected `mweb_out` input.

---

## 7. Watch-only: completed coverage, observed anomaly, and remaining gap

### 7.1 Reserved Watch-only UTXO — do not touch

The following UTXO is reserved and must not be spent, locked, unlocked, finalized for broadcast or otherwise consumed without explicit user authorization:

- Outpoint: `0bd9c9fca2926e6c2ee195ea17ee5a2960eef4cf515bef7b12e09fc9ab6247f9:0`
- Amount: `0.05000000 LTC`
- Address: `rltc1q3fc6qtqak270e5jdzt20na5w6f2a0j3vxt4hqh`
- Script: `00148a71a02c1db2bcfcd24d12d4f9f68ed255d7ca2c`
- Descriptor type: public-key-only `wpkh`; canonical descriptor check reported `hasprivatekeys:false`, `issolvable:true`.

### 7.2 Watch-only tests already completed

- Watch-only wallet recognized and tracked the reserved UTXO; `getbalances`, `getunconfirmedbalance` and `listunspent` were inspected.
- `getwalletinfo` reported `private_keys_enabled:false`, descriptors enabled and keypool size 0.
- `listunspent` reported amount 0.05 LTC, six confirmations at the recorded check, `spendable:true`, `safe:true` and `solvable:true`.
- `getaddressinfo` and `listdescriptors` were inspected. The address fields included `ismine:true`, `iswatchonly:false`, `solvable:true`, `ismweb:false`, witness version 0, public key present and derivation path `m/84'/1'/0'/0/6`.
- `signmessage` failed with `Address does not refer to key (code -3)`.
- `walletprocesspsbt` in `MWEB-WatchOnly` returned `complete:false`; `analyzepsbt` identified the missing signer role/signature. The same PSBT was processed by `MWEB-TestWallet` and returned `complete:true`; the signed PSBT was not finalized/extracted for broadcast and was not broadcast.
- `simulaterawtransaction` using the reserved input and 0.049 LTC output reported `balance_change:-0.05000000 LTC` in Watch-only, even with `include_watchonly:false`; the comparison wallet reported `-0.00100000 LTC`. Neither wallet balance changed. This discrepancy is recorded as an observation, not a confirmed defect.
- Watch-only persistence through unload/load and clean restart was checked; wallet and UTXO remained available.
- `include_watching` PSBT construction with a Watch-only input was completed in an earlier test batch. Do not repeat it without a new hypothesis.

### 7.3 Interpretation

The combined flags `private_keys_enabled:false`, `ismine:true`, `iswatchonly:false` and `spendable:true`, alongside failed signing, are surprising and merit a controlled comparison against the documented descriptor-import path and the exact v24.0.1-rc1 implementation. The current evidence supports a **potential ownership/spendability-classification inconsistency** plus a simulation accounting discrepancy. It does **not** establish a confirmed software defect.

### 7.4 Watch-only `sendall` remains open

`MWEB-PubkeyWatch` had an empty `listunspent` result during the earlier attempt. Consequently, no meaningful `sendall` test with a Watch-only input was possible. This is the reason the test remains open; it is not evidence that Watch-only `sendall` itself failed. The next attempt must use a **new, dedicated, disposable Regtest UTXO** in a controlled public-descriptor wallet. The reserved 0.05 LTC UTXO above must remain untouched.

No separate, conclusive result for `MWEB-LegacyWatch` was located in the reports reviewed; its existence in the working environment should not be counted as completed test coverage.

---

## 8. Restart persistence

A clean GUI shutdown using File → Exit and subsequent restart against the same data directory was completed. The post-restart snapshot reported Regtest height 460 and the same best block hash as before shutdown. `MWEB-TestWallet` reopened with SQLite format, descriptors and private keys enabled, no scan in progress and keypool size restored to 5000. Its MWEB outputs, including the 0.1 LTC output used for the explicit MWEB PSBT, remained present. `MWEB-WatchOnly` also persisted with its reserved 0.05 LTC UTXO and unchanged balance.

This confirms persistence for the tested local data directory and wallets. It does not establish prolonged stability, crash recovery, public-network synchronization or behavior across different storage environments.

---

## 9. RBF results — simple replacement and Parent/Child conflict

### 9.1 Simple opt-in RBF — completed

The initial simple RBF test created an opt-in replaceable transaction (original TXID `d6ae0d4ca32aec99586bce689334be3b46c2016ca856d441fb923e02981f5da8`; original fee `0.00001820 LTC`; vsize 177; `bip125-replaceable:true`). The first `bumpfee` attempt with fee rate 15 was rejected because the proposed total fee was below the calculated requirement (`0.00002655` offered versus `0.00002705` required). A subsequent attempt at fee rate 17 constructed replacement TXID `0d1c7265b112a6598628ccbd0bff69558f8628b156ab8c9624c1c5abdd8b8b76`, with fee `0.00004692 LTC`, but the node had `enablerbf:false`; the replacement was not then in the mempool. The node was restarted with `-mempoolreplacement=1`. After restart, `getmempoolinfo` reported `enablerbf:true`; `getrawmempool` contained only the replacement, and wallet records linked the original and replacement with `replaced_by_txid` / `replaces_txid`. This simple replacement was successfully verified in local Regtest.

### 9.2 Parent/Child setup and Wallet RPC result

Parent:

- TXID: `07d895e1ef9ed6ed39acdc7e8e95cb55adea5b834b9a99f735d8514987e73f9e`
- Recipient output: 0.02000000 LTC to `rltc1q033jauce4z4h0cetcjrp5teyd2n9lgm3x8gy2h`, vout 1.
- Original input: `9ac53044a25ac954299d27be8ac148c7307048b7476ff0d817bcf28b6e135e45:1`.
- `getmempoolentry` showed `descendantcount:2`, `descendantsize:251`, `fees.base:0.00001410 LTC`, `fees.descendant:0.00011410 LTC`, `spentby` the Child TXID and `bip125-replaceable:true`.

Child:

- TXID: `98568da0f82e75d3bdda9c8e7aa9885ee6354df5ef418a29721b1c03eca18e6b`
- Spent the Parent's vout 1 (0.02 LTC), with sequence `4294967293` (`0xfffffffd`).
- Sent 0.01990000 LTC to `rltc1qp2dgmn6s85cl7effeek2uz7ykzvve65eqy2e65`; fee 0.00010000 LTC.
- Signature completed and the Child was broadcast to the local Regtest mempool.

The `bumpfee` call on the Parent returned:

```text
Transaction has descendants in the wallet (code -8)
```

This establishes the observed Wallet RPC restriction for this wallet/test configuration. It does not by itself establish the mempool's independent replacement policy.

### 9.3 Manual Parent replacement — completed in this session

A replacement was manually constructed using the same original Parent input and the same 0.02000000 LTC recipient output. The replacement change output was 0.02980000 LTC to `rltc1qussv96vptsl6fgspf9v2vkck0fv7r78d42324l`.

- Replacement TXID: `06e57a37c4e5297be976154c191c9c0cce5a9dd5b88fc014b66450957e0d1b9b`
- `signrawtransactionwithwallet` returned `complete:true`.
- `sendrawtransaction` accepted the replacement and returned the TXID above.
- `getrawmempool` contained the replacement and the unrelated earlier simple-RBF replacement `0d1c7265...`; neither the original Parent nor Child appeared.
- `getmempoolentry` for the original Parent returned `Transaction not in mempool (code -5)`.
- `getmempoolentry` for the Child returned the same `Transaction not in mempool (code -5)`.

**Conclusion:** in this local Regtest configuration, a manually constructed replacement conflicting with a Parent that had an unconfirmed Child was accepted by the mempool, and both the Parent and Child were evicted. This is distinct from the Wallet RPC `bumpfee` restriction. The result should not be generalized to Mainnet relay/propagation or other node policies.

### 9.4 Fee arithmetic correction for the manual replacement

The preliminary live calculation before signing assumed the Parent input was 0.05000000 LTC and therefore described the replacement fee as 0.00020000 LTC. That input amount assumption was incorrect. The retained `listunspent` evidence shows the Parent's actual input `9ac53044...:1` was **0.04995800 LTC**. The replacement's outputs were 0.02980000 + 0.02000000 = **0.04980000 LTC**. Therefore its actual fee was:

`0.04995800 - 0.04980000 = 0.00015800 LTC`.

The Parent fee was 0.00001410 LTC and the Child fee was 0.00010000 LTC, for combined evicted-package fees of 0.00011410 LTC. The replacement's 0.00015800 LTC fee exceeded that combined amount by 0.00004390 LTC. The mempool accepted it. This correction changes the reported fee amount, not the observed acceptance/eviction result.

---

## 10. Master remaining-work register

The following is the current checklist. Items are separated into required local follow-up, optional local coverage and out-of-scope work. Completed items above should not be repeated without a new hypothesis or evidence gap.

### A. Remaining focused local Regtest tests

| Priority | Item | Why it remains | Safe test-design note |
|---|---|---|---|
| **P1** | Watch-only `sendall` with a dedicated input | Earlier `MWEB-PubkeyWatch` had no UTXOs, so the test was never meaningfully run. | Create/use a disposable public-descriptor Watch-only wallet and fund a fresh dedicated address with Regtest funds. Do not use the reserved 0.05 LTC UTXO. Preserve raw RPC output and signing/transaction state. |
| **P2, conditional** | Controlled locked-versus-unlocked `sendall` comparison | Earlier test returned insufficient funds in both states and was inconclusive. | Only repeat with a materially different matched-input design that controls wallet balance and UTXO eligibility; otherwise leave as inconclusive rather than repeating the old test. |

### B. Additional RPC/MWEB coverage not established as complete

| Item | Existing evidence | Current status |
|---|---|---|
| Standalone positive `send_max:true` path | `send_max:true` combined with explicit inputs was tested and rejected as mutually exclusive. | Positive standalone path not established. |
| `sendall` with explicitly selected MWEB `mweb_out` input | MWEB `mweb_out` field validation was tested; an explicit MWEB-input PSBT was completed through `testmempoolaccept`. | No successful `sendall` spend using selected `mweb_out` is established. Check support and safety before designing. |
| MWEB peg-out accounting while unconfirmed | v1 listed as not tested. | Open: compare `getbalances`, `getunconfirmedbalance` and `getwalletinfo` before mining confirmation. |
| `listunspent` / `avoid_reuse` for MWEB UTXOs | v1 listed as not tested. | Open: requires an `avoid_reuse` wallet/test path. |
| Peg-in PSBT / `createpsbt` processing | Issue #1142 was reviewed; peg-in PSBT path not tested. | Open, only if supported by v24.0.1-rc1 and useful to the test plan. |
| Pre-activation MWEB transaction behavior | An early transaction remained unconfirmed while MWEB was inactive; exact reproduction details for issue #1145 were not completed. | Partial observation; not a completed reproduction. |
| Descriptor import / ownership flag root cause | Watch-only anomaly observed, but import route and expected ownership semantics not fully isolated. | Open investigation; no confirmed bug. |

### C. Out-of-scope / optional phases

- Mainnet or public Testnet initial sync, peer connectivity and transaction propagation.
- Prolonged uptime, resource-use and stability monitoring.
- Broader migration/restore compatibility across software versions or platforms.

No result in the current report establishes any of these behaviors.

---

## 11. Known issues and evidence limitations

1. The TXID for the MWEB-only `sendall` mined in block 446 was not retained in the available summary, although the block hash and successful mining result were retained.
2. The original funding TXID for the initial 10 LTC wallet backup/restore exercise is not retained.
3. Exact console output for every fee-rate and `conf_target` permutation is not reproduced in the reports; v2 records the tested inputs and summarized responses.
4. The `inputs:[]` error occurred when the tested wallet did not have sufficient available UTXOs; it is not treated as a dedicated rule for empty input arrays.
5. The high fee-rate case was observed at transaction-construction stage only.
6. The reserved Watch-only UTXO's `spendable:true` metadata is not proof that the wallet can sign or broadcast a spend.
7. The explicit MWEB-input PSBT was not broadcast; `testmempoolaccept allowed:true` is not the same as actual mempool admission or block confirmation.
8. The latest explicitly verified chain height in the retained post-restart log is 460. The height was not re-queried after the subsequent mempool-only Parent/Child RBF test.
9. The Windows 10 edition/build is not recorded. The environment is described as Windows 10 x64 in later reports.
10. No code-level root cause has been established for the Watch-only classification/simulation discrepancy or other observations.
11. The current evidence is from one local Regtest environment. It does not establish Mainnet or public Testnet behavior.

---

## 12. Public issue cross-reference (context, not automatic reproduction)

| Litecoin issue | Reported topic | Our evidence/status |
|---|---|---|
| #807 | Regtest block-432 `bad-txns-vin-empty` | Same error family observed during the activation attempt; historical/known context. |
| #1142 | Peg-in PSBT processing | Not tested. |
| #1145 | MWEB transaction creation before activation | Early transaction remained unconfirmed, but exact reproduction not completed. |
| #1146 | `sendall` to MWEB destination causing assertion/abort | MWEB-only and mixed MWEB `sendall` succeeded in our tested setup; bounded non-reproduction only. |
| #1147 | Unconfirmed incoming MWEB peg-out accounting visibility | Not tested. |
| #1148 | `listunspent` reused field for MWEB UTXOs in `avoid_reuse` wallets | Not tested. |
| #1150 | MWEB-to-MWEB received coins not confirming | Not reproduced in the single cross-wallet test at block 435; bounded non-reproduction only. |

No new public issue or private security report is claimed by this document. Potential security vulnerabilities should be reported through the project's appropriate private disclosure channel rather than publicly described as a campaign finding.

---

## 13. Current operational notes and non-negotiable test constraints

- Continue using `-regtest` and `E:\LitecoinRegtest-MWEB` for local experiments.
- Keep `-mempoolreplacement=1` enabled when reproducing the RBF cases documented here.
- Do not use Mainnet or public Testnet for any test transaction.
- Do not spend, lock or unlock the reserved `MWEB-WatchOnly` outpoint `0bd9c9fca2926e6c2ee195ea17ee5a2960eef4cf515bef7b12e09fc9ab6247f9:0` (0.05 LTC) without explicit authorization.
- Do not repeat completed wallet, MWEB, PSBT, restart or simple RBF tests absent a specific new hypothesis.
- Treat `complete:true`, `spendable:true`, `safe:true` and `solvable:true` as distinct RPC fields; none alone proves network confirmation or private-key availability.
- Keep construction, signing, `testmempoolaccept`, mempool admission and block confirmation as separate evidence stages.

---

## 14. Final assessment

The core local Regtest test campaign has progressed well beyond the initial baseline. Wallet lifecycle and restoration, MWEB activation and principal transaction flows, `sendall` success and validation, transaction construction options, PSBT/wallet-registration behavior, Watch-only tracking and signing limitations, clean restart persistence, basic RBF, and Parent/Child conflict replacement have all been exercised.

The most important newly completed result in v6 is that manual Parent replacement succeeded at the mempool layer despite the Wallet RPC `bumpfee` refusal, and both the unconfirmed Parent and its Child were evicted. The replacement fee is correctly calculated as 0.00015800 LTC from the actual 0.04995800 LTC input; the earlier provisional 0.00020000 LTC figure was based on an incorrect 0.05 LTC input assumption.

The main unfinished local test is Watch-only `sendall` with a dedicated disposable input. The locked-UTXO `sendall` question remains inconclusive and should only be revisited with a materially improved design. Other remaining MWEB/RPC cases are clearly identified as optional follow-up rather than mislabeled as completed. No confirmed software defect is declared by this report.

**End of Addendum v6.**
