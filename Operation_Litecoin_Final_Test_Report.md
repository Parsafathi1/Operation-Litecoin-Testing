# Litecoin Core v24.0.1-rc1 — Operation Litecoin
## Final Consolidated Testing Report

**Report version:** Final Consolidated Edition 1.0  
**Prepared:** 23 December 2026  
**Participant:** `@Parsa_fi`  
**Software under test:** Litecoin Core `v24.0.1-rc1`  
**Primary platform:** Windows 10 x64  
**Primary test network:** Isolated local Regtest  
**Primary data directory:** `E:\LitecoinRegtest-MWEB`  
**Report status:** Consolidated technical report for campaign submission; no claim of prior form submission is made.

---

## 1. Executive Summary

This report consolidates the participant's testing of the pre-release Litecoin Core `v24.0.1-rc1` build for Operation Litecoin. Testing was conducted primarily in an isolated local Regtest environment on Windows 10 x64. The work covered installation and launch, wallet operation and backup/restore, MWEB activation and transaction flows, transaction validation boundaries, the `sendall` wallet RPC, explicit input selection, fee and confirmation-target options, PSBT construction and wallet registration, descriptor-based Watch-only behavior, clean shutdown and restart persistence, and opt-in Replace-by-Fee (RBF), including a Parent/Child conflict scenario.

The test campaign reached the following principal outcomes:

1. **Wallet lifecycle and recovery:** Disposable wallet creation, transaction processing, backup, restoration, and comparison of the restored balance, transaction count, and derived address were successful.
2. **MWEB lifecycle:** MWEB activated on the local Regtest chain at height 432. Transparent-to-MWEB peg-in, MWEB-to-transparent peg-out, same-wallet MWEB transfer, and cross-wallet MWEB transfer were completed. A cross-wallet MWEB receipt confirmed in the tested environment.
3. **`sendall`:** MWEB-only and mixed transparent/MWEB destination transactions were successfully constructed and mined. A broad set of destination, amount, fee-rate, confirmation-target, input, sequence, locktime, and option-validation cases was exercised.
4. **PSBT and wallet registration:** Controlled comparisons established the observed relationship between `psbt` and `add_to_wallet`. A separate explicit MWEB-input PSBT was signed, finalized, and accepted by `testmempoolaccept`, but was intentionally not broadcast.
5. **Watch-only `sendall` — end-to-end result:** A dedicated public-descriptor Watch-only wallet received a 0.02 LTC Regtest UTXO. `sendall` constructed a PSBT from that Watch-only input. The corresponding private-key wallet signed the PSBT; finalization succeeded; `testmempoolaccept` returned `allowed:true`; the raw transaction was broadcast; and the transaction was subsequently confirmed in block 462. The originating Watch-only UTXO was no longer listed as unspent. This completes the previously open Watch-only `sendall` test.
6. **Restart persistence:** A clean GUI shutdown and restart using the same Regtest data directory preserved the recorded chain state and the relevant wallet data and MWEB UTXOs.
7. **RBF:** A simple opt-in RBF replacement was verified in the local mempool after enabling `-mempoolreplacement=1`. In a Parent/Child case, Wallet RPC `bumpfee` refused to process the parent because it had an unconfirmed descendant, while a manually constructed replacement was accepted by the local Regtest mempool and evicted both the parent and child.

No new, independently confirmed software defect is declared in this report. Several observations merit further investigation, particularly descriptor-wallet ownership/spendability reporting and `simulaterawtransaction` accounting. Those observations are deliberately classified as **unresolved anomalies**, not confirmed bugs. Several optional RPC/MWEB cases remain untested or inconclusive and are listed in Section 13.

**Scope limitation:** These results establish behavior only in the tested local Regtest configuration. They do not establish Mainnet or public Testnet behavior, public-network propagation, full Mainnet initial synchronization, long-duration node stability, or compatibility across multiple operating systems and Core versions.

## 2. Test Scope and Objectives

The work was organized around the following Operation Litecoin testing areas:

- Installation, launch, and basic operational compatibility.
- Wallet creation, address generation, transaction processing, backup, and restore.
- MWEB activation, peg-in, peg-out, and MWEB-to-MWEB transfers.
- Validation of transaction destinations, amounts, and selected inputs.
- `sendall` behavior with transparent and MWEB destinations.
- Fee-rate, confirmation-target, estimate-mode, sequence, replaceability, locktime, and UTXO-locking options.
- PSBT creation, signing, finalization, policy validation, wallet registration, and broadcast-stage distinctions.
- Descriptor-based Watch-only wallet tracking and signing boundaries.
- Clean shutdown/restart persistence.
- Simple RBF and Parent/Child replacement behavior.

The purpose was to exercise the tested release candidate, retain reproducible evidence, distinguish wallet-RPC behavior from mempool behavior, and identify observations that might warrant follow-up. The report does not treat every unexpected response as a defect. A finding is considered confirmed only where the available evidence establishes both the observed behavior and a reproducible deviation from expected behavior. No such newly confirmed defect was established in this campaign.

## 3. Environment and Test Configuration

### 3.1 Software and hardware

| Component | Recorded configuration |
|---|---|
| Litecoin Core | `v24.0.1-rc1` |
| Operating system | Windows 10 x64 |
| Exact Windows edition/build | Not recorded |
| CPU | Intel Core i5-3320M |
| Memory | 8 GB RAM |
| GPU | NVIDIA GeForce 710M |
| Storage | 512 GB SSD + 500 GB HDD |
| GUI executable | `C:\Program Files\Litecoin\litecoin-qt.exe` |
| Main Regtest data directory | `E:\LitecoinRegtest-MWEB` |
| Earlier Regtest data directory | `C:\LitecoinRegtest` |
| Preserved earlier data backup | `E:\LitecoinRegtest-Backup` |

The later test reports identify the platform as Windows 10 x64. The exact Windows edition and build number were not retained in the available records and are therefore not asserted here.

### 3.2 Regtest launch configuration

The primary environment was started using the following command. The RBF-enabled sessions included the additional `-mempoolreplacement=1` option.

```bat
"C:\Program Files\Litecoin\litecoin-qt.exe" -regtest -datadir="E:\LitecoinRegtest-MWEB" -mempoolreplacement=1
```

Relevant wallets included `MWEB-TestWallet`, `MWEB-Receiver`, `MWEB-WatchOnly`, `MWEB-PubkeyWatch`, `MWEB-LegacyWatch`, and the dedicated `MWEB-Sendall-Watch` wallet used for the final Watch-only `sendall` experiment. Earlier disposable-wallet tests used `TestWallet1`, `TestWallet2`, and `TestWallet2-Restored`.

### 3.3 Network separation

All transaction experiments described as successful in this report were performed on the isolated local Regtest chain. The report does not claim that these transactions were broadcast to Litecoin Mainnet or a public Testnet. Initial GUI observations on the `main` network are limited to an early node-status view and do not establish completion of Initial Block Download (IBD), full synchronization, or public transaction testing.

## 4. Methodology and Evidence Rules

The testing process used Litecoin Core's GUI and wallet/node RPC interface. Where relevant, tests captured RPC responses, transaction identifiers, fee values, block heights, mempool state, wallet balance changes, and UTXO state.

The following evidence stages are treated separately throughout this report:

1. **Construction:** the RPC successfully creates a transaction or PSBT.
2. **Signing:** a wallet reports whether the transaction/PSBT is signed or complete.
3. **Finalization:** `finalizepsbt` returns a finalized raw transaction.
4. **Policy simulation:** `testmempoolaccept` reports whether the transaction would be accepted by the local node's mempool rules.
5. **Broadcast / local mempool admission:** `sendrawtransaction` returns a transaction ID and/or `getmempoolentry` confirms local mempool presence.
6. **Confirmation:** a block includes the transaction and the wallet or chain reports confirmations.

A successful result at one stage is not represented as proof of a later stage. For example, `complete:true` does not itself prove mempool admission; `testmempoolaccept allowed:true` is not actual broadcast; local mempool admission is not public-network propagation; and a Regtest confirmation is not a Mainnet confirmation.

Similarly, wallet fields such as `spendable`, `safe`, `solvable`, `ismine`, `iswatchonly`, and `private_keys_enabled` are treated as distinct metadata. None alone proves that a wallet possesses the private key needed to sign a spend.

## 5. Installation, Wallet Lifecycle, and Backup/Restore

### 5.1 Installation and launch

Litecoin Core `v24.0.1-rc1` was installed and launched on Windows 10. The GUI About information identified the tested version. The local Regtest environment was then used for the transaction and wallet tests documented below.

The early node-status screenshots show an initial Mainnet connection/header-synchronization view, but do not prove that Mainnet IBD completed. No full multi-version or multi-operating-system installation matrix was performed.

### 5.2 Wallet operation and recovery

Disposable wallets `TestWallet1`, `TestWallet2`, and `TestWallet2-Restored` were created. The test sequence included wallet funding, a return transaction, a `backupwallet` operation, and restoration into a separate wallet name.

Recorded details:

- `TestWallet2` received 10 LTC. The original funding TXID was not retained in the available record.
- `TestWallet2` sent 1 LTC back to the first wallet.
- Return transaction TXID: `ff1237d0f1613cea1e2607acfc5106bf923662c7162e043a37183981b2b5d477`.
- Recorded fee: `0.000282 LTC`.
- Recorded confirmation: block 103.
- Backup path: `C:\Litecoinregtest\TestWallet2-backup-new.dat`.
- Restored wallet: `TestWallet2-Restored`.
- Recorded restored snapshot: `8.999718 LTC` and 2 transactions.
- The same `getnewaddress` result was returned in the original and restored wallets: `rltc1qyhkftd8tuppzj93lmx3cwsenvnwv8m36s3g9pf`.

**Result:** The disposable-wallet backup/restore check passed on the tested environment. This test does not establish migration compatibility for encrypted legacy wallets, descriptor-wallet migration, or restoration across different Core versions and operating systems.

## 6. MWEB Activation and Transaction Flows

### 6.1 Activation on Regtest

The current isolated Regtest chain recorded the following MWEB state progression:

| Height | Recorded state |
|---:|---|
| 144 | `started` |
| 251 | 108 of 144 signalling blocks reached; state remained `started` |
| 287 | `status_next: locked_in` |
| 288 | `locked_in` |
| 431 | `status_next: active` |
| 432 | `active:true`, `status:active`, `since:432` |

In an earlier environment, an attempted activation/reindex workflow led to an MSVC assertion in `validation.cpp:5074` (`m_blockman.m_block_index.size() <= 1`). The older data was retained separately and a new isolated Regtest data directory was used for the subsequent activation and transaction tests.

An attempt to mine the activation block without a required MWEB peg-in returned `bad-txns-vin-empty`. The same historical error family is associated with Litecoin issue #807. It is recorded as known context and is not presented as a new finding.

### 6.2 Successful MWEB transaction flows

| Flow | Amount | TXID (short) | Confirmation | Fee |
|---|---:|---|---:|---:|
| Transparent → MWEB peg-in | 1.00000000 LTC | `863bd6d5…e5dd1c2c` | Block 432 | 0.00036500 LTC |
| MWEB → transparent peg-out | 0.10000000 LTC | `c73b414e…8e4c755e` | Block 433 | 0.00028200 LTC |
| Same-wallet MWEB transfer | 0.10000000 LTC | `a6dbc5b3…eb00fccf` | Block 434 | 0.00003900 LTC |
| Cross-wallet MWEB transfer | 0.10000000 LTC | `612341f7…e22205503` | Block 435 | 0.00003900 LTC (recorded in test history) |

The full TXIDs are listed in the Evidence Register (Section 14). For the cross-wallet transfer, `MWEB-Receiver` reported a `+0.1 LTC` receipt and one confirmation. This single test did not reproduce the reported MWEB-to-MWEB received-coin confirmation issue #1150 in this particular Regtest setup. This is a bounded non-reproduction, not evidence that the issue is invalid or universally resolved.

### 6.3 Pre-activation observation

An early 0.1 LTC transaction to an MWEB address was created while MWEB was still inactive at height 105 (`defined`, `active:false`). It remained unconfirmed. The exact reproduction steps for Litecoin issue #1145 were not completed, so this is a partial observation rather than a completed reproduction of that issue.

## 7. Transaction Validation and Amount Boundaries

### 7.1 General validation

The following validation families were exercised:

- Insufficient funds.
- Invalid destination address.
- Negative amount.
- Sub-satoshi amount.
- Zero-value transparent and MWEB destinations.
- Small MWEB transfers.
- Explicit input not found / already spent.
- Malformed or incomplete input objects.

Representative observed responses include:

| Test case | Observed response | Result interpretation |
|---|---|---|
| Spend 0.2 LTC from a wallet with 0.1 LTC | `Insufficient funds` (code `-6`) | Expected rejection in tested wallet state |
| Negative amount `-0.1` | `Amount out of range` (code `-3`) | Rejected |
| Sub-satoshi amount `0.000000001` | `Invalid amount` (code `-3`) | Rejected |
| Invalid address `invalid_address_123` | Invalid Litecoin address (code `-5`) | Rejected |
| Zero transparent output | `Transaction amount too small` (code `-6`) | Rejected |
| Zero MWEB output in the tested context | Accepted and later confirmed | Differential observation; not classified as a defect |

A 1-satoshi and a 1,000-satoshi MWEB send were also accepted and confirmed in the tested Regtest configuration. The recorded fee was `0.00003900 LTC` for each, which exceeded the transferred amount in those examples. These are observations about the tested wallet/configuration and should not be generalized to a universal fee or protocol rule.

### 7.2 Low-value MWEB peg-out boundary

A sequence of small peg-out amounts was tested. The observed boundary in this exact Regtest/wallet configuration was:

- `2,939 sat`: rejected with `Transaction amount too small` (code `-6`).
- `2,940 sat`: accepted; the 2,940-satoshi amount was accepted twice in the recorded sequence.
- Accepted small peg-outs in the boundary search reported a fee of `0.00008400 LTC` (8,400 satoshis).

This is a configuration-specific observed boundary, **not** an established universal Litecoin protocol minimum. Since the reported fee exceeded the small output amount, the behavior warrants additional examination of wallet fee calculation and minimum-output policy before any defect classification.

## 8. `sendall` and Wallet RPC Testing

### 8.1 Successful `sendall` destination flows

Two key positive destination cases were completed before the final Watch-only test:

**MWEB-only destination**

- An MWEB-only `sendall` transaction was successfully mined in block 446.
- Block hash: `f52c7e9753d81582b079afb030232d854af098f14324e73ef9d8d5c8346f7808`.
- The transaction TXID was not retained in the available report record.

**Mixed transparent and MWEB destinations**

- Both a transparent and an MWEB recipient were included in one successful `sendall` transaction.
- Each recipient received `0.04995800 LTC`.
- Total sender debit: `0.09991600 LTC`.
- Fee: `0.00008400 LTC`.
- TXID: `fb1023f9ee6c1467a166888bfef367e8050f54ca56e7381fdc85ac6a748fa8bf`.
- Confirmation: block 448; block hash `93271e9bfe5e1fe974f312d3f0c805b9baa30bfd87c868fd97183825a4f158de`.

These successful cases establish positive `sendall` behavior with MWEB destinations in the tested environment. They do not establish every edge case or public-network policy.

### 8.2 Destination and amount validation

The following `sendall` validation cases were tested:

- Empty destination array.
- All destinations supplied with explicit amounts, leaving no unspecified destination.
- Duplicate destination address.
- Invalid destination address, including mixed valid/invalid lists.
- Malformed destination object with more than one key.
- Negative, zero, and sub-satoshi values.
- `send_max:true` combined with explicit inputs.

Representative results:

| Input/condition | Observed response |
|---|---|
| Empty destination list | Requires at least one address without a specified amount (code `-8`) |
| Every destination has an explicit amount | Same requirement for at least one unspecified amount (code `-8`) |
| Duplicate destination | Duplicate-address parameter error (code `-8`) |
| Invalid destination | Invalid Litecoin address (code `-5`) |
| Malformed destination object | Key-value pair must contain exactly one key (code `-8`) |
| Negative amount | Amount out of range (code `-3`) |
| `send_max:true` together with explicit `inputs` | Mutually exclusive options (code `-8`) |

A positive standalone `send_max:true` path was not established in the retained evidence and remains open.

### 8.3 Fee-rate handling

Both positional `fee_rate` and `options.fee_rate` were exercised. The configured wallet minimum observed in these tests was 10 sat/vB.

Observed behavior included:

- Negative fee rates rejected as out of range.
- 0 and 5 sat/vB rejected as below the configured minimum.
- 10, 15, 20, 10.5 sat/vB and numeric-string forms accepted in the tested call paths.
- Supplying fee rate in both the positional argument and options object was rejected as duplicate specification.
- Boolean `true` was rejected as an invalid numeric value.
- `null` behaved as an unset/default value in the tested cases.
- A very high fee-rate value was accepted at transaction-construction stage only; no public-network acceptance claim is made.

These observations describe parsing and wallet construction in the tested environment, not a guarantee of mempool relay or confirmation for every accepted parameter value.

### 8.4 Confirmation target and estimate mode

`estimate_mode` accepted `economical` and `conservative`; `fast` was rejected. The observed accepted `conf_target` range was 1 through 1008 inclusive. Numeric strings were accepted in tested cases, while fractional and boolean values were rejected. `conf_target:null` was accepted in one tested case, but the effective estimator target was not independently established.

### 8.5 Explicit input selection and validation

A valid explicit transparent input built a transaction using the outpoint `2e614ab106f37209dce5f6c617544ac12fbe8c0a2812b02f24ba336cf0c4d232:0`:

- TXID: `098146e2f6b16c30bb4e50ad0f2d9e0fca5d73085ed3f7fa5c4b049eb21041e9`.
- Output: `0.09998900 LTC`.
- Fee: `0.00001100 LTC`.
- `complete:true`; wallet balance remained unchanged with `add_to_wallet:false`.

The input validator was exercised with unknown TXIDs, nonexistent vouts, missing keys, malformed TXID lengths, numeric TXIDs, negative/fractional/out-of-range vouts, and malformed input object types. The RPC returned parameter/type errors or input-not-found responses as appropriate to the tested input.

For MWEB explicit inputs, `mweb_out` formatting, type validation, missing/nonexistent values, and exclusivity against transparent `txid`/`vout` fields were tested. A successful `sendall` spend using a selected `mweb_out` input was **not** established.

### 8.6 `lock_unspents`, `sequence`, `replaceable`, and `locktime`

- `lock_unspents:true` caused the selected UTXO to appear in `listlockunspent`; the UTXO was subsequently released using `lockunspent true`. The attempted RPC name `unlockunspent` did not exist (`-32601`).
- Integer `sequence` values were serialized into the raw transaction as observed. Tested invalid ranges and non-integer values produced range/type errors or fell back to the default sequence in the recorded parser tests.
- When no explicit sequence was supplied, `replaceable:true` selected sequence `4294967293` (`0xfffffffd`), while `replaceable:false` selected `0xffffffff` in the tested cases.
- An explicit `sequence` value took precedence over the `replaceable` default in the tested comparison.
- Integer `locktime` values from 0 through 4,294,967,295 were accepted in the tested cases; negative and out-of-range values were rejected. `null` behaved like the default/zero value in the tested case.

The detailed parser permutations remain documented in the v2 supplementary record. The findings above consolidate the observed behavior without claiming comprehensive RPC fuzz coverage.

### 8.7 Locked-UTXO `sendall` comparison — inconclusive

A 12.5 LTC transparent UTXO was locked and then unlocked using `lockunspent`. `sendall` to an MWEB destination returned `Insufficient funds (code -4)` both while the UTXO was locked and after it was unlocked. The design did not isolate the effect of the lock. No conclusion is drawn about whether locking caused the failure. The same test should not be repeated unchanged; a materially redesigned matched-input test would be required.

## 9. PSBT and `add_to_wallet` Behavior

### 9.1 Controlled comparison

A controlled three-way comparison used the same 0.1 LTC input and destination. All three calls returned the same transaction ID:

`a76a4bfce70650d193ecc87cbd1188ce16d22113752f45ef4a4140386aace75c`

| Options | Observed response and wallet effect |
|---|---|
| `psbt:true` and `add_to_wallet:true` | Returned PSBT, TXID, hex, and `complete:true`; wallet balance and original UTXO remained unchanged. |
| `add_to_wallet:false`, with PSBT implicit | Returned PSBT, TXID, hex, and `complete:true`; wallet balance and original UTXO remained unchanged. |
| `add_to_wallet:true`, with PSBT implicit | Returned TXID and `complete:true`; transaction was added to wallet history and entered the local mempool; input was treated as spent. |

In the wallet-recorded case, the transaction showed amount `-0.09998900 LTC`, fee `-0.00001100 LTC`, and zero confirmations before mining. `getmempoolentry` confirmed local mempool presence. The transaction was subsequently mined in block 454.

**Assessment:** The observed behavior was consistent with the RPC help text: `psbt:true` implied `add_to_wallet:false`. No defect was established by this comparison.

### 9.2 Explicit MWEB-input PSBT

A separate PSBT used the MWEB output associated with transaction `a6dbc5b32a5cf852998e9e4e7f126fad131484bcd7759daf66cb7175eb00fccf` and `mweb_out` identifier `29b62de6c7b8f418492c8f4d97a898bd15b194441f9f8ad55357021eebf4d2ed`.

- Input amount: `0.10000000 LTC`.
- Transparent recipient: `0.09000000 LTC`.
- MWEB change: `0.00997490 LTC`.
- Fee: `0.00002510 LTC`.
- `walletprocesspsbt`: `complete:true`.
- `finalizepsbt`: `complete:true`.
- `testmempoolaccept`: `allowed:true`.
- TXID: `9db19ffec5c56fdd1a8c7dff55bbd6bf5b2b65f39dbe024e9525d4ac73aa5a6a`.
- vsize: 31; MWEB weight: 22.

This transaction was deliberately **not broadcast**. It proves successful construction, signing, finalization, and policy simulation in the local environment, but not actual mempool admission or block confirmation for this transaction.

## 10. Watch-only Descriptor Wallet Testing

### 10.1 Earlier descriptor-tracking and signing tests

An earlier Watch-only wallet tracked a 0.05 LTC UTXO:

- Outpoint: `0bd9c9fca2926e6c2ee195ea17ee5a2960eef4cf515bef7b12e09fc9ab6247f9:0`.
- Address: `rltc1q3fc6qtqak270e5jdzt20na5w6f2a0j3vxt4hqh`.
- Descriptor type: public-key-only `wpkh`.
- `private_keys_enabled:false`; descriptor data contained no private key.

The wallet reported the UTXO as `spendable:true`, `safe:true`, and `solvable:true`; `getaddressinfo` reported `ismine:true` and `iswatchonly:false`. However, `signmessage` failed with `Address does not refer to key`, and `walletprocesspsbt` in the Watch-only wallet returned `complete:false`. The same PSBT was completed by `MWEB-TestWallet`, which possessed the corresponding private key.

A `simulaterawtransaction` comparison also produced different `balance_change` values between the Watch-only wallet and the private-key wallet for the same simulated transaction, while neither actual wallet balance changed. This remains a wallet metadata/simulation observation, not a confirmed defect.

The earlier 0.05 LTC UTXO is reserved and was not spent in the final Watch-only `sendall` experiment.

### 10.2 Dedicated Watch-only `sendall`: end-to-end test

A separate dedicated Watch-only wallet, `MWEB-Sendall-Watch`, was created specifically to test `sendall` without using the reserved 0.05 LTC UTXO.

**Wallet setup and descriptor import**

- Wallet created with private keys disabled, blank initial state, and descriptors enabled.
- A public receive descriptor from `MWEB-TestWallet` was imported with range `[0,1009]`.
- Dedicated Watch-only address: `rltc1qy7vp6alvs65z9zxtc3m072ugstwgz42v0jr8e3`.

**Funding the dedicated Watch-only address**

- `MWEB-TestWallet` sent `0.02000000 LTC` to the dedicated Watch-only address.
- Funding TXID: `9996d05268f9c38ad29af681812f5769b972ee34cad31a64b8e47d9b7fade294`.
- Output: `vout 1`, `0.02000000 LTC`.
- A block was mined; the UTXO was then visible to the Watch-only wallet with one confirmation and was reported as `spendable:true`, `safe:true`, and `solvable:true`.

**PSBT construction through `sendall`**

`sendall` was called from `MWEB-Sendall-Watch` with the dedicated outpoint explicitly selected, `include_watching:true`, `psbt:true`, and `add_to_wallet:false`. The RPC returned a PSBT with `complete:false`. This established that the Watch-only wallet could construct the spend proposal from the tracked input but could not sign it with its own available key material.

**Signing and finalization**

An initial `walletprocesspsbt` call was accidentally routed to `MWEB-LegacyWatch` and returned `complete:false`; this was not the successful signing step. The correct signing call was then made using `MWEB-TestWallet`, which held the corresponding private key. It returned `complete:true`. `finalizepsbt` also returned `complete:true` and produced the raw transaction.

**Policy validation, broadcast, and confirmation**

- `testmempoolaccept`: `allowed:true`.
- Final transaction TXID: `0f9470d9a4e1f281166928c1ce277aa9f27e5cb338a68741a364bc6ff3ea0173`.
- vsize: 110.
- Actual fee: `0.00001100 LTC`.
- Output amount: `0.01998900 LTC`.
- Fee arithmetic: `0.02000000 - 0.01998900 = 0.00001100 LTC`.
- `sendrawtransaction` returned the final TXID; local broadcast succeeded.
- The transaction was subsequently included in block height 462 and reached one confirmation.
- The originating UTXO was no longer returned as unspent by the dedicated Watch-only wallet after confirmation.

**Result:** The dedicated Watch-only `sendall` path was completed end to end in local Regtest: public-descriptor input tracking → Watch-only `sendall` PSBT construction → signing by the corresponding private-key wallet → PSBT finalization → `testmempoolaccept` acceptance → local broadcast → block confirmation → source input observed as spent.

This result is stronger than the earlier v3 Watch-only PSBT-only test. It does not imply that the Watch-only wallet itself signed the transaction; signing was performed by `MWEB-TestWallet`, which held the private key. The test also does not resolve the separate ownership/spendability classification questions described above.

## 11. Clean Shutdown and Restart Persistence

Litecoin Core was cleanly closed through the GUI using File → Exit and then reopened with the same Regtest data directory.

The recorded post-restart snapshot reported:

- Chain: `regtest`.
- Blocks / headers: `460 / 460`.
- Best block hash: `f7254fef86d18548d6d77e63838cbfd167425d0cb8543bfd53eef43d1834efa4`.
- Verification progress: `1`.
- `pruned:false`.
- Warnings: empty.
- `MWEB-TestWallet` reopened with descriptors/private keys enabled and no scan in progress.
- The wallet's MWEB outputs remained available.
- `MWEB-WatchOnly` and its reserved 0.05 LTC UTXO remained available after restart.

The height 460 snapshot is the last explicitly retained post-restart chain-state snapshot from the v4/v6 records. The later Watch-only `sendall` transaction was independently confirmed at height 462. The restart test establishes persistence for the tested clean shutdown and local data directory; it does not establish crash recovery, prolonged uptime, or cross-version migration.

## 12. Replace-by-Fee (RBF) Testing

### 12.1 Simple opt-in RBF

The first transaction was created with opt-in replaceability:

- Original TXID: `d6ae0d4ca32aec99586bce689334be3b46c2016ca856d441fb923e02981f5da8`.
- Original fee: `0.00001820 LTC`.
- vsize: 177.
- `bip125-replaceable:true`.

A first `bumpfee` attempt at 15 sat/vB failed because its proposed total fee was below the locally calculated requirement. A subsequent attempt at 17 sat/vB produced replacement TXID:

`0d1c7265b112a6598628ccbd0bff69558f8628b156ab8c9624c1c5abdd8b8b76`

The first replacement attempt was not initially present in the mempool because `getmempoolinfo` reported `enablerbf:false`. After a clean restart with `-mempoolreplacement=1`, `getmempoolinfo` reported `enablerbf:true`, the replacement was present in `getrawmempool`, and wallet records linked the original and replacement using `replaced_by_txid` and `replaces_txid`.

**Result:** Simple opt-in RBF replacement was verified in the local Regtest mempool after enabling the node's replacement policy. The replacement was not mined during that specific test.

### 12.2 Parent/Child RBF: Wallet RPC behavior

A replaceable Parent transaction was created:

- Parent TXID: `07d895e1ef9ed6ed39acdc7e8e95cb55adea5b834b9a99f735d8514987e73f9e`.
- Parent output: `0.02000000 LTC`, `vout 1`.
- Child TXID: `98568da0f82e75d3bdda9c8e7aa9885ee6354df5ef418a29721b1c03eca18e6b`.
- The Child spent the Parent's `vout 1` and paid `0.01990000 LTC` to its recipient.
- Parent mempool entry showed `descendantcount:2`, `spentby` the Child, and `bip125-replaceable:true`.

A `bumpfee` call on the Parent returned:

`Transaction has descendants in the wallet (code -8)`

This is a Wallet RPC-level refusal for the tested wallet and configuration. It does not, by itself, establish the independent mempool policy result for a manually constructed replacement.

### 12.3 Manual Parent replacement: mempool result

A manual replacement was constructed using the same original Parent input and the same 0.02000000 LTC recipient output. The replacement change output was 0.02980000 LTC.

- Replacement TXID: `06e57a37c4e5297be976154c191c9c0cce5a9dd5b88fc014b66450957e0d1b9b`.
- `signrawtransactionwithwallet`: `complete:true`.
- `sendrawtransaction`: accepted and returned the replacement TXID.
- The replacement appeared in `getrawmempool`.
- `getmempoolentry` for the original Parent returned `Transaction not in mempool` (code `-5`).
- `getmempoolentry` for the Child returned the same not-in-mempool result.

**Correct fee calculation:** The actual original input was `0.04995800 LTC`, not the provisional 0.05000000 LTC assumption. The replacement outputs totaled `0.04980000 LTC`, so the actual fee was:

`0.04995800 - 0.04980000 = 0.00015800 LTC`.

The combined Parent and Child fees were `0.00011410 LTC`. The replacement fee exceeded that combined amount by `0.00004390 LTC`.

**Result:** The local Regtest mempool accepted the manual replacement and evicted both the Parent and Child. This separates the Wallet RPC `bumpfee` restriction from the observed mempool replacement result. It must not be generalized to Mainnet relay, public propagation, or all node policy configurations.

## 13. Findings, Anomalies, and Remaining Coverage

### 13.1 Confirmed functional outcomes

The following behaviors were positively demonstrated in the test environment:

- Disposable wallet backup and restore.
- MWEB activation and principal peg-in, peg-out, same-wallet and cross-wallet transfer flows.
- MWEB-only and mixed transparent/MWEB `sendall` destination transactions.
- `sendall` validation and tested fee/confirmation parameter handling.
- Controlled PSBT / `add_to_wallet` behavior, including local mempool admission and subsequent confirmation of the wallet-recorded transaction.
- Construction and signing of an explicit MWEB-input PSBT through `testmempoolaccept` (without broadcast).
- Watch-only descriptor input tracking and `sendall` PSBT creation, followed by signing in the private-key wallet and a confirmed end-to-end spend.
- Clean shutdown/restart persistence.
- Simple opt-in RBF replacement in local Regtest.
- Manual Parent/Child conflict replacement with both descendants removed from local mempool.

### 13.2 Unresolved anomalies — not confirmed bugs

**A. Descriptor Watch-only ownership/spendability classification**

The earlier public-descriptor wallet reported combinations such as `private_keys_enabled:false`, `ismine:true`, `iswatchonly:false`, and `spendable:true`, while signing operations failed in that wallet and succeeded in the corresponding private-key wallet. The exact descriptor import semantics and expected field interpretation have not been established against the v24.0.1-rc1 source or a fully controlled import-path comparison. This remains a potential classification inconsistency, not a confirmed defect.

**B. `simulaterawtransaction` balance-change discrepancy**

The same simulated transaction produced different `balance_change` values in the Watch-only wallet and the private-key wallet, including when `include_watchonly:false` was supplied. Neither wallet's actual balance changed. The expected semantics have not been fully isolated. This is an unresolved observation, not a confirmed bug.

**C. Low-value MWEB peg-out threshold and fee relationship**

The local test configuration rejected 2,939 sat and accepted 2,940 sat, while accepted small peg-outs reported a fee of 8,400 sat. This is not declared a universal minimum or defect. Additional work would be needed to distinguish wallet fee estimation, minimum output constraints, and protocol validation.

**D. Zero-value MWEB versus transparent output**

A zero-value MWEB send was accepted in the tested context while a zero-value transparent output was rejected. The observation is retained without assigning a defect classification.

### 13.3 Public issue cross-reference

The following existing Litecoin issues were reviewed as context. The tests do not claim to reproduce every issue exactly.

| Issue | Reported topic | Result in this campaign |
|---|---|---|
| [#807](https://github.com/litecoin-project/litecoin/issues/807) | Regtest block-432 `bad-txns-vin-empty` | Same error family observed during activation attempt; treated as known historical context. |
| [#1142](https://github.com/litecoin-project/litecoin/issues/1142) | Peg-in PSBT processing | Not tested. |
| [#1145](https://github.com/litecoin-project/litecoin/issues/1145) | MWEB transaction creation before activation | Partial observation only; exact reproduction not completed. |
| [#1146](https://github.com/litecoin-project/litecoin/issues/1146) | `sendall` to MWEB destination causing assertion/abort | MWEB-only and mixed MWEB `sendall` succeeded in the tested setup; bounded non-reproduction only. |
| [#1147](https://github.com/litecoin-project/litecoin/issues/1147) | Unconfirmed incoming MWEB peg-out accounting visibility | Not tested. |
| [#1148](https://github.com/litecoin-project/litecoin/issues/1148) | `listunspent` reused-field behavior for MWEB / `avoid_reuse` | Not tested. |
| [#1150](https://github.com/litecoin-project/litecoin/issues/1150) | MWEB-to-MWEB received coins not confirming | Not reproduced in one cross-wallet Regtest test; bounded non-reproduction only. |

No new public GitHub issue or private security report is claimed by this report. No security vulnerability is asserted. Any suspected security vulnerability should be disclosed privately through the project's designated security channel, not described in a public campaign report.

### 13.4 Remaining optional or untested cases

The principal previously open Watch-only `sendall` case is now **completed**. The following cases remain untested, partial, or inconclusive:

| Area | Status | Notes |
|---|---|---|
| Positive standalone `send_max:true` | Not established | Only its mutual-exclusion error with explicit `inputs` was tested. |
| `sendall` with an explicitly selected MWEB `mweb_out` input | Not established | Validation was exercised and an explicit MWEB-input PSBT was tested separately; no successful `sendall` spend using `mweb_out` is established. |
| Locked-versus-unlocked `sendall` comparison | Inconclusive | Earlier attempts returned insufficient funds in both conditions; the same design should not be repeated. |
| Unconfirmed incoming MWEB peg-out accounting | Not tested | `getbalances`, `getunconfirmedbalance`, and `getwalletinfo` comparison before confirmation remains open. |
| MWEB `listunspent` / `avoid_reuse` behavior | Not tested | Requires a suitable `avoid_reuse` wallet/test path. |
| Peg-in PSBT / `createpsbt` path | Not tested | Should only be pursued if supported and relevant to the tested build. |
| Root cause of Watch-only descriptor flags / simulation discrepancy | Unresolved | No code-level root cause or confirmed bug. |
| Exact pre-activation MWEB issue #1145 reproduction | Incomplete | Early transaction remained unconfirmed, but exact reproduction steps were not completed. |

### 13.5 Out of scope for this report

The following areas were not completed and are not represented as tested:

- Full Mainnet or public Testnet IBD and synchronization.
- Public peer connectivity and transaction propagation testing.
- Prolonged uptime, stress, and resource monitoring (CPU, RAM, disk).
- Crash recovery.
- Broad migration and restoration compatibility across Core versions, Windows editions, or other operating systems.

## 14. Evidence Register — Principal Transaction Identifiers

This table collects key transaction identifiers for convenient review. The detailed test descriptions above define what each identifier proves.

| Test / transaction | TXID |
|---|---|
| Wallet backup/restore return transfer | `ff1237d0f1613cea1e2607acfc5106bf923662c7162e043a37183981b2b5d477` |
| MWEB peg-in | `863bd6d5d21235470e8c25f167f01b9ae9a1c82a1804aa83a61394e8e5dd1c2c` |
| MWEB peg-out | `c73b414eedf2d2551f3d4fc105c7c53f65176acb11a2662f8a7542738e4c755e` |
| Same-wallet MWEB transfer | `a6dbc5b32a5cf852998e9e4e7f126fad131484bcd7759daf66cb7175eb00fccf` |
| Cross-wallet MWEB transfer | `612341f79199b5e5f719f4da7674fe02b942fcbf8e7ae7436a1c907e22205503` |
| Mixed transparent + MWEB `sendall` | `fb1023f9ee6c1467a166888bfef367e8050f54ca56e7381fdc85ac6a748fa8bf` |
| Controlled PSBT / `add_to_wallet` transaction | `a76a4bfce70650d193ecc87cbd1188ce16d22113752f45ef4a4140386aace75c` |
| Explicit MWEB-input PSBT (not broadcast) | `9db19ffec5c56fdd1a8c7dff55bbd6bf5b2b65f39dbe024e9525d4ac73aa5a6a` |
| Simple RBF original | `d6ae0d4ca32aec99586bce689334be3b46c2016ca856d441fb923e02981f5da8` |
| Simple RBF replacement | `0d1c7265b112a6598628ccbd0bff69558f8628b156ab8c9624c1c5abdd8b8b76` |
| Parent/Child RBF Parent | `07d895e1ef9ed6ed39acdc7e8e95cb55adea5b834b9a99f735d8514987e73f9e` |
| Parent/Child RBF Child | `98568da0f82e75d3bdda9c8e7aa9885ee6354df5ef418a29721b1c03eca18e6b` |
| Manual Parent/Child replacement | `06e57a37c4e5297be976154c191c9c0cce5a9dd5b88fc014b66450957e0d1b9b` |
| Dedicated Watch-only funding transaction | `9996d05268f9c38ad29af681812f5769b972ee34cad31a64b8e47d9b7fade294` |
| Dedicated Watch-only `sendall` spend (confirmed, block 462) | `0f9470d9a4e1f281166928c1ce277aa9f27e5cb338a68741a364bc6ff3ea0173` |

The MWEB-only `sendall` TXID from block 446 and the original 10 LTC wallet funding TXID were not retained in the available records.

## 15. Submission Notes and Data Handling

This document is the consolidated technical report. The official Operation Litecoin page presents a single report form with optional supporting links; the campaign form, rather than this document, is where participant details and any required payout address should be entered.

- Participant handle recorded for the campaign: `@Parsa_fi`.
- The payout address supplied in an earlier report should be rechecked in the participant's wallet before submission to confirm that it is a Litecoin Mainnet transparent address controlled by the participant.
- Do not include seed phrases, private keys, wallet passwords, raw wallet backup files, or other credentials in the form or supporting links.
- Raw logs and screenshots should be reviewed for sensitive information before being shared through optional supporting links.
- No GitHub issue or private security report is claimed as submitted by this document.
- No receipt or confirmation of a prior campaign-form submission was present in the reviewed project records. This report therefore makes no claim that the campaign form has already been submitted.
- The campaign deadline was not established from the retained project records. Check the current official campaign page or official LitVM channels before assuming that submissions remain open.

Official campaign page: [https://www.litvm.com/operation-litecoin](https://www.litvm.com/operation-litecoin)

## 16. Final Assessment

The local Regtest testing campaign for Litecoin Core `v24.0.1-rc1` has produced substantial coverage across wallet lifecycle, MWEB activation and transaction flows, `sendall`, wallet RPC validation, PSBT handling, descriptor-based Watch-only behavior, restart persistence, and RBF replacement.

The most important final addition beyond the v6 status report is the successful end-to-end Watch-only `sendall` experiment. A dedicated public-descriptor wallet built the PSBT from its tracked input, the corresponding private-key wallet signed it, finalization and local policy validation succeeded, the raw transaction was broadcast, and the transaction was confirmed in block 462. The source UTXO was observed as spent. The actual fee was `0.00001100 LTC`, with an output of `0.01998900 LTC` from a `0.02000000 LTC` input.

The Parent/Child RBF test also reached a clear conclusion at two separate layers: the Wallet RPC `bumpfee` call refused the parent because of its unconfirmed descendant, while the manually constructed replacement was accepted by the local Regtest mempool and evicted both parent and child. The correctly calculated replacement fee was `0.00015800 LTC`.

The results are useful as a detailed test report, but the scope remains a single local Regtest environment. Several wallet/RPC observations remain unresolved, and selected optional cases remain untested. No confirmed new software defect is declared. No Mainnet or public Testnet behavior is inferred. These limitations are stated to keep the conclusions aligned with the evidence.

---

**End of Final Consolidated Testing Report.**
