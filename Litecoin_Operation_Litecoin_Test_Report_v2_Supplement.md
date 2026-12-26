# Litecoin Core v24.0.1-rc1 — Operation Litecoin
## Supplementary Testing Report — Version 2.0

**Relationship to Version 1.0:** This is a continuation supplement, not a replacement or a full restatement of Report v1.0. It records the additional `sendall` and wallet-RPC testing performed after the v1.0 snapshot (which recorded chain height 445). The prior report remains the baseline for installation, initial wallet backup/restore, MWEB activation, peg-in/peg-out, MWEB transfers, and earlier amount-boundary tests.

**Test software:** Litecoin Core `v24.0.1-rc1`  
**Environment:** Windows 10, isolated Regtest, data directory `E:\LitecoinRegtest-MWEB`  
**Wallets:** `MWEB-TestWallet`, `MWEB-Receiver`  
**Supplemental test endpoint:** Block height 454; final PSBT / `add_to_wallet` transaction confirmed in block 454.  
**Report preparation date:** 13 December 2026. The most recent explicitly timestamped RPC output in this batch is from 11 December 2026, 21:51:33 UTC.  
**Evidence basis:** RPC output and transaction details supplied in the test conversation. Where the complete console transcript or TXID was not retained in the available record, that limitation is stated.

> **Evidence and interpretation rule.** Results below are specific to this local Regtest configuration. An RPC error is reported as observed. A surprising result is not called a defect unless an expected behavior and a reproducible deviation have been established. The report does not infer Mainnet or public Testnet behavior.

## 1. What this supplement adds

Version 1.0 listed `sendall`, PSBT and several advanced wallet tests as incomplete or planned. This supplement records the subsequent work actually performed: successful MWEB-only and mixed-recipient `sendall` transactions; destination and amount validation; fee-rate and confirmation-target parsing; explicit input selection; transparent and MWEB input validation; `lock_unspents`; `sequence`, `locktime` and `replaceable`; and a controlled comparison of `psbt` against `add_to_wallet`.

It also updates the operational chain state from the v1.0 recorded height 445 to height 454 and records the current wallet names and restart command. It does not repeat the earlier MWEB activation and transfer history already documented in v1.0.

## 2. Environment delta and funding for the later tests

The isolated Regtest environment remained the same:

- Executable: `C:\Program Files\Litecoin\litecoin-qt.exe`
- Data directory: `E:\LitecoinRegtest-MWEB`
- Launch command:

```bat
"C:\Program Files\Litecoin\litecoin-qt.exe" -regtest -datadir="E:\LitecoinRegtest-MWEB"
```

- Wallets used: `MWEB-TestWallet` (source/mining wallet) and `MWEB-Receiver` (receiving and RPC-test wallet).
- Mining address used in the later tests: `rltc1qtcveutt0tp8r9jmdmm25j5zrs9uswduhav9cgl`.
- New transparent receiving address generated for `MWEB-Receiver`: `rltc1q42gljjh2urd04ppltuc68vmezg6z8lv38p7p66`.

An earlier explicitly selected input (`2e614ab106f37209dce5f6c617544ac12fbe8c0a2812b02f24ba336cf0c4d232:0`) later returned `Input not available ... was already spent (code -8)`. `listunspent` returned an empty array and `getbalances` showed zero trusted, pending and immature balance. This was an input-state issue, not evidence of a PSBT-option conflict.

To continue with a fresh input, `MWEB-TestWallet` sent `0.1 LTC` to the new Receiver address:

- Funding transaction TXID: `46a519e8abb50959f918a07c02aaccb9d3b48c54230e54217f8cd44d77dbe387`
- Mined block hash: `5da68f0c2f5e2198103c046764948462f664a28a458cf49edc4c43afdc383cc1`
- Receiver balance after mining: `0.10000000 LTC` trusted; no pending or immature balance.
- The resulting spendable UTXO was `46a519e8abb50959f918a07c02aaccb9d3b48c54230e54217f8cd44d77dbe387:vout 0`, amount `0.10000000 LTC`, one confirmation, `spendable:true`, `safe:true`, `solvable:true`.

The recipient used in the subsequent `sendall` tests was `rltc1qnj8z94nd2aywwzqwl0ufxek2ndwmd5lvar4l2z`.

## 3. `sendall`: recipient and amount validation

### 3.1 Destination-list rules

The observed validation results were:

| Test input / condition | Observed response | Code / assessment |
|---|---|---|
| Empty destination array `[]` | `Must provide at least one address without a specified amount` | `-8` |
| Every destination supplied with an explicit amount | Same message: at least one address must have an unspecified amount | `-8` |
| Duplicate destination address | `Invalid parameter, duplicated address ...` | `-8` |
| One invalid plus one valid address | `Invalid Litecoin address: invalid_address_123` | `-5`; invalid address rejected |
| Two invalid addresses | First invalid address encountered was reported | `-5` |
| Malformed destination object such as `{"address":"...","amount":0}` | `key-value pair must contain exactly one key` | `-8` |
| Negative amount `-0.1` | `Amount out of range` | `-3` |
| Sub-satoshi amount `0.000000001` | `Invalid amount` | `-3` |
| Zero amount with an unspecified MWEB destination in the tested context | `Transaction amount too small` | `-4` |
| `send_max:true` combined with explicit `inputs` | `Cannot combine send_max with specific inputs.` | `-8` |

The help text states that each address may appear only once, at least one destination must have no specified amount, and any remainder is divided among destinations whose amounts are unspecified. The tests above are consistent with those constraints.

A test combining a one-satoshi transparent output with an unspecified MWEB destination returned `Assigned more value to outputs than available funds (code -6)`. The Receiver wallet had no available balance at that point; therefore this result is inconclusive as a test of the one-satoshi amount or mixed-output policy.

### 3.2 Successful MWEB and mixed-recipient `sendall`

- **MWEB-only `sendall`:** A transaction with an MWEB-only recipient was successfully mined in block 446. Block hash: `f52c7e9753d81582b079afb030232d854af098f14324e73ef9d8d5c8346f7808`. The transaction TXID was not retained in the available summary, so it is not reproduced here.
- **Mixed transparent + MWEB recipients:** Both recipient types were included in one successful transaction. Each recipient received `0.049958 LTC`; total sender debit was `0.099916 LTC`, and fee was `0.000084 LTC` (8,400 satoshis). TXID: `fb1023f9ee6c1467a166888bfef367e8050f54ca56e7381fdc85ac6a748fa8bf`. Mined in block 448, hash `93271e9bfe5e1fe974f312d3f0c805b9baa30bfd87c868fd97183825a4f158de`.

These two results provide a positive test of `sendall` with MWEB destinations, including a single transaction containing both transparent and MWEB outputs. They do not imply that every wallet state or MWEB edge case is covered.

## 4. `sendall`: fee-rate handling

The configured wallet minimum observed during these tests was **10 sat/vB**. Both the positional `fee_rate` argument and `options.fee_rate` were exercised.

| Input | Result | Recorded TXID / response |
|---|---|---|
| Positional `fee_rate = -1` | `Amount out of range` (`-3`) | Rejected |
| Positional `fee_rate = 0` or `5` | Minimum fee-rate error (`-8`) | Rejected; below 10 sat/vB |
| Positional `fee_rate = 10` | Accepted | `ccf17616dfb56556b3a70b9a3d1964d4ec3472e7fb85a6bbc596b145137fe7dc` |
| Positional `fee_rate = 20` | Accepted | `1430061af3fdeab5ea16282afd328f2930aa91adb23da51d293e2c44c4a543ff` |
| Positional `fee_rate = 100000` | Accepted at transaction-construction stage | `3178c77de3a1889bf0e31eaf8cc0a570a65522690c3378973aea21a1b8e63810` |
| Positional `fee_rate = 10.5` | Accepted | `74a5cfdb68bc239b81eb172dc8451ca288e7c4a4d33ca2f12415eacdaa99789f` |
| `options.fee_rate = 15` | Accepted | `ba2236295a187f2d6b583492d91dc23ce31437da154e17e4f5162fb47fe357d0` |
| Positional `20` and options `15` together | `Pass the fee_rate either as an argument, or in the options object, but not both` (`-8`) | Rejected as duplicate specification |
| Options `fee_rate = -1` | `Amount out of range` (`-3`) | Rejected |
| Options `fee_rate = 0` or `5` | Minimum fee-rate error (`-8`) | Rejected |
| Options `fee_rate = 10` | Accepted | `279cfe49bb37610fc455b2ccc5043d0bff42832080791272e4bef99d9ddf33d1` |
| Options `fee_rate = "15"` | Accepted | `65cc32fbd6420c963916cca86b2596288f0308b907249e37e9391295e2abe567` |
| Options `fee_rate = "10.5"` | Accepted | `de094f88afa72636ac3d44b2c32374ed65dc1b2f000ca087a74f7a766112825d` |
| Options `fee_rate = true` | `Amount is not a number or string` (`-3`) | Rejected |
| Options `fee_rate = null` | Accepted as an unset/default value | `1c727161cd4a60149c27542780969cbeebfac5aeaa6dac72f42dee37815e876b` |
| Positional `fee_rate = null` | Accepted as an unset/default value | `17dd197d14def55b6fb6aa823f806b4c403c34dbd1c3f3a99730f94542b4a6b9` |
| Positional `"abc"` or empty string | Console JSON/parser error before a valid RPC call | No valid transaction result |

Numeric strings were accepted in the tested options cases. Boolean `true` was rejected. `null` behaved as an omitted/default value in the tested cases. The high fee-rate case was only observed at transaction construction; no claim is made here about whether that transaction would be accepted by a public network.

## 5. `sendall`: confirmation target and estimate mode

`estimate_mode` accepted `economical` and `conservative`; `fast` was rejected. The supported help values shown by the wallet were `unset`, `economical` and `conservative`.

| `conf_target` / `estimate_mode` | Observed result |
|---|---|
| `conf_target = 0`, mode unset | `Specify estimate_mode` (`-8`) |
| `conf_target = 0`, mode `economical` | Range error; valid range 1–1008 |
| `conf_target = 1`, mode `economical` | Accepted; TXID `8c474250d85f0abf41dce7e17fe2511f5aa6868573583740bb9162834ecbe0c3` |
| `conf_target = 1008`, mode `economical` | Accepted; TXID `3acd87586a07b6d5fd7d43d46c308e879406a757bc55d967103e512415c3c862` |
| `conf_target = 1009` | Range error; valid range 1–1008 |
| `conf_target = -1` | Range error |
| `conf_target = "10"` | Accepted; TXID `2b70c717623421b3c5da556a5924bcd830fb4451188c54d3d8210a6643a82b38` |
| `conf_target = "1008"` | Accepted; TXID `e556616c01b10c126df2b635fb6f916d16fe1a7ea3a1d532f6e05e45d98d4a7b` |
| `conf_target = 10.5` or `1.0` | `JSON integer out of range` (`-1`) |
| `conf_target = true` | Boolean is not the expected number type (`-1`) |
| `conf_target = null`, mode `economical` | Accepted; TXID `ca61d4506ee3359c284e9eff6d76dd187dfa5758836a636669bff3c81f3a48fa`; actual estimator target not established |
| mode `fast` | Invalid estimate mode |
| mode `economical` | Accepted; TXID `731c47af106c3627e2a5893b65aecea57336c714552916cf26ee562cba3b5290` |
| mode `conservative` | Accepted; TXID `0406f3cc0ac405868a93fa9c2cba5245dbf95e217bac31a939dea37ff32ed061` |

The observed accepted `conf_target` boundaries were 1 and 1008 inclusive. Numeric strings were accepted in the tested cases, while floating-point and boolean values were rejected. A null target was accepted but its effective estimator target was not independently measured.

## 6. Explicit input selection and validation

### 6.1 Transparent `txid` / `vout` inputs

A valid explicit input using the earlier UTXO `2e614ab106f37209dce5f6c617544ac12fbe8c0a2812b02f24ba336cf0c4d232:vout 0` built a transaction successfully:

- TXID: `098146e2f6b16c30bb4e50ad0f2d9e0fca5d73085ed3f7fa5c4b049eb21041e9`
- Output to `rltc1qnj8z94nd2aywwzqwl0ufxek2ndwmd5lvar4l2z`: `0.09998900 LTC`
- Fee: `0.00001100 LTC` (1,100 satoshis)
- `complete:true`; the wallet balance remained unchanged with `add_to_wallet:false`.

The following input validation cases were recorded:

| Input condition | Observed response |
|---|---|
| Unknown TXID or nonexistent vout | `Input not found. UTXO (...) is not part of wallet.` (`-8`) |
| Missing `vout` | `Invalid parameter, missing vout key` (`-8`) |
| Missing `txid` | Null value not of expected string type (`-1`) |
| Empty TXID | TXID must be 64 characters (`-8`) |
| 63-character TXID | TXID length error (`-8`) |
| Numeric TXID | Number supplied where string expected (`-1`) |
| String `vout: "0"` | `Invalid parameter, missing vout key` (`-8`); likely type-related, though error text says missing |
| `vout: 0.5` | `JSON integer out of range` (`-1`) |
| `vout: -1` | `vout cannot be negative` (`-8`) |
| `vout: 2147483648` | `JSON integer out of range` (`-1`) |
| `vout: 2147483647` | Integer type accepted, but no matching wallet UTXO (`-8`) |
| `vout: -0` | Accepted as equivalent to zero in the tested case |
| Extra input key `extra:1` | Ignored; valid input still built successfully |
| Empty `inputs: []` | UTXO pool insufficient (`-6`) in the tested wallet state |
| `send_max:true` with explicit inputs | Mutually exclusive; rejected (`-8`) |

For malformed input arrays, `null`, number, string and array elements were rejected because an object was expected (code `-1`). An empty object and an object with `txid:null` produced null/type errors. `vout:null` and `vout:true` produced the missing-vout-key error (`-8`).

### 6.2 MWEB `mweb_out` inputs

The input object supports either an MWEB output identifier (`mweb_out`) or a transparent outpoint (`txid` plus `vout`), not both.

- Invalid, non-hex, empty or 63-character `mweb_out` value: `mweb_out must be a 64-character hexadecimal string` (`-8`).
- Numeric `mweb_out`: number supplied where string expected (`-3`).
- A 64-character hexadecimal but nonexistent MWEB output: `Input not found. UTXO (...) is not part of wallet.` (`-8`).
- Combining `mweb_out` with `txid` and/or `vout`: `specify either mweb_out or txid and vout` (`-8`). This exclusivity check also occurred when `txid` was present without `vout`.
- Empty input object `{}`: null value not of expected string type (`-1`).
- `inputs` elements `null`, number, string or array: rejected as non-object values (`-1`).

These tests validate the reported structure and conflict checks. They do not constitute a successful spend test using a selected `mweb_out` input.

## 7. `lock_unspents`, `sequence`, `replaceable` and `locktime`

### 7.1 `lock_unspents`

With `lock_unspents:true` and a valid explicit transparent input, `sendall` successfully constructed a transaction and the selected UTXO appeared in `listlockunspent`. The UTXO was then unlocked successfully using `lockunspent true`; this returned `true`, and `listlockunspent` returned `[]` again. A separate attempted method named `unlockunspent true` returned `Method not found (code -32601)`; the supported RPC used in the successful unlock was `lockunspent`.

The test demonstrates that `add_to_wallet:false` does not prevent the side effect of locking a UTXO when `lock_unspents:true` is set.

### 7.2 `sequence` and `replaceable`

| Supplied `sequence` | Accepted / raw sequence | Recorded TXID or result |
|---:|---|---|
| `0` | `00000000` | `f5b2649b4fadf22abdfcb9a343505bdda5e4822bbb98c2005a1e403f711bc5e0` |
| `1` | `01000000` | `4f165295d82c2c2b9714253e0da2cf628d736e4005bff9ba6334114416ac0fd8` |
| `4294967294` | `feffffff` | `e3f75f5c5c90ef46211e51e0f07e47a5887116e8aa6630c24cf7b8e1775b53b2` |
| `4294967295` | `ffffffff` | `098146e2f6b16c30bb4e50ad0f2d9e0fca5d73085ed3f7fa5c4b049eb21041e9` |
| `4294967296`, `-1`, or `9223372036854775807` | Out of range (`-8`) | Rejected |
| `1.5` | JSON integer out of range (`-1`) | Rejected |

Tested non-integer values (`"1"`, `true`, `null`, `"-1"`, `"4294967296"`, `"abc"`, arrays, objects, empty string and `"0"`) were accepted by the call but did not set the requested sequence; the resulting raw sequence was the default `ffffffff`. This is a recorded parser/validation observation, not a generalized claim for every possible JSON value. A special test with `-0` also resulted in raw `ffffffff`, so that case should not be equated with the explicit integer zero test.

When no explicit `sequence` was provided, `replaceable:false` resulted in raw sequence `ffffffff`, while `replaceable:true` resulted in `fdffffff` (4294967293). When `sequence:1` was explicitly supplied, both `replaceable:true` and `replaceable:false` preserved `01000000` and produced the same TXID `4f165295d82c2c2b9714253e0da2cf628d736e4005bff9ba6334114416ac0fd8`. In this sample, `replaceable` controlled the default sequence but did not overwrite an explicit sequence.

### 7.3 `locktime`

| `locktime` value | Observed result / raw locktime |
|---:|---|
| `0` | Accepted; raw `00000000`; TXID `098146e2f6b16c30bb4e50ad0f2d9e0fca5d73085ed3f7fa5c4b049eb21041e9` |
| `100` | Accepted; raw `64000000`; TXID `8037fadeaa6cfa80b2c22a43107c86adf9f939690e2709b5bc34ce2b7180b865` |
| `4294967295` | Accepted; raw `ffffffff`; TXID `c36f92b13b1d7bab632a73bed2bea9b2876039a03a5a855fbe4a3581102b4857` |
| `-1` or `4294967296` | Out of range (`-8`) |
| `"100"` | String not expected number (`-1`) |
| `100.5` | JSON integer out of range (`-1`) |
| `true` | Boolean not expected number (`-1`) |
| `null` | Accepted and behaved like default/zero; same TXID as locktime 0 |

The observed accepted integer range was 0 through 4,294,967,295 inclusive. Strings, booleans and fractional values were rejected. `null` behaved like the default value in the tested case.

## 8. PSBT and `add_to_wallet`: controlled comparison

An earlier explicit `psbt:false` test, using the earlier input `2e614ab106f37209dce5f6c617544ac12fbe8c0a2812b02f24ba336cf0c4d232:vout 0`, returned only `txid` and `complete:true`; neither `psbt` nor `hex` was present. Its TXID was `098146e2f6b16c30bb4e50ad0f2d9e0fca5d73085ed3f7fa5c4b049eb21041e9`. This was a separate earlier run, not part of the fresh-input three-way comparison below. The wallet-side effect of that individual `psbt:false` call was not independently recorded.

This was the most recent controlled test sequence. It used the same spendable UTXO and destination for all three option combinations. The inputs and resulting signed transaction content were identical; therefore the comparison concerns wallet registration and response shape, not three independent transaction payloads.

**Input UTXO:** `46a519e8abb50959f918a07c02aaccb9d3b48c54230e54217f8cd44d77dbe387:0` (`0.1 LTC`, one confirmation).  
**Destination:** `rltc1qnj8z94nd2aywwzqwl0ufxek2ndwmd5lvar4l2z`.

| Options | RPC response fields | Wallet / UTXO observation |
|---|---|---|
| `{"psbt":true,"add_to_wallet":true,"inputs":[...]}` | `psbt`, `txid`, `hex`, `complete:true` | Receiver balance stayed at 0.1 LTC; original UTXO remained `spendable:true` in `listunspent` |
| `{"add_to_wallet":false,"inputs":[...]}` (psbt omitted / automatic) | `psbt`, `txid`, `hex`, `complete:true` | Same balance and same spendable UTXO |
| `{"add_to_wallet":true,"inputs":[...]}` (psbt omitted / automatic) | Only `txid`, `complete:true` | Balance became zero; transaction was recorded by wallet and the input was treated as spent |

All three calls returned the same transaction ID: `a76a4bfce70650d193ecc87cbd1188ce16d22113752f45ef4a4140386aace75c`. The serialized transaction fields were the same across the returned `hex` where present. The returned `complete:true` indicates the wallet reported the transaction complete; it does not by itself indicate network confirmation.

### 8.1 Wallet-recorded and mempool status in the `add_to_wallet:true` case

After the third call:

- `getbalances` returned trusted balance `0.00000000 LTC`, pending `0.00000000`, immature `0.00000000`.
- `gettransaction` returned amount `-0.09998900 LTC`, fee `-0.00001100 LTC`, `confirmations:0`, `trusted:true`, `abandoned:false`, and `bip125-replaceable:"no"`.
- `getmempoolentry` succeeded for the same TXID, proving the transaction was present in this node's mempool. It reported `vsize:110`, `weight:437`, `mwebweight:0`, one ancestor and one descendant, base fee `0.00001100 LTC`, `bip125-replaceable:false`, and `unbroadcast:true`.
- The `unbroadcast:true` flag coexisted with successful `getmempoolentry`. It is not evidence that the transaction was absent from this node's mempool.

A block was then mined to the mining address. Block hash: `c17ab1c1d872442ead3478e55e5477434df9f2771a33639d7fdaeeda152c60ce`. `gettransaction` subsequently returned `confirmations:1`, `blockheight:454`, `blockindex:1`, and the same TXID. Amount and fee remained `-0.09998900 LTC` and `-0.00001100 LTC`.

**Assessment:** The observed behavior is consistent with the RPC help text: `psbt:true` implies `add_to_wallet:false`. In automatic PSBT mode, `add_to_wallet:false` returned a PSBT, while `add_to_wallet:true` returned only the TXID and registered the transaction in the wallet and entered this node’s mempool. No defect was established by this comparison.

### 8.2 Final transaction identifiers and raw transaction

- TXID: `a76a4bfce70650d193ecc87cbd1188ce16d22113752f45ef4a4140386aace75c`
- WTXID: `d569847a3b04862aba7b2eabdd8a90e2a87af1de81f1b342ac53938dce9a61a7`
- Confirming block: `c17ab1c1d872442ead3478e55e5477434df9f2771a33639d7fdaeeda152c60ce` (height 454)
- Raw transaction hex:

```text
0200000000010187e3db774dd48c7f21540e23548cb4d3b9ccaa027ca018f95909b5abe819a5460000000000ffffffff0134929800000000001600149c8e22d66d5748e7080efbf89366ca9b5db6d3ec0247304402200f23135a05a2609a53620baec0b6a5c9e8aa516c89cd62ba5b3714c2a09c66d902205fcf3f2a7ddb2cd28ad6d6e08e5808b292013cd0b7431fb535030aca57c95dc8012102d11120622a20fc43f4da5a2cafa2a255f9163c18ca26c30c6eac640a47128cd400000000
```

## 9. Additional sendall wallet-side-effect observation

A separate earlier `sendall` test with `add_to_wallet:true` produced TXID `2f4975c36ef70a3512803cbc120f75fb5cff0410fa6fbf22fd5a344a5d8885b9`. The wallet recorded amount `-0.09999290 LTC` and fee `-0.00000710 LTC`. Its mempool entry reported `vsize:31`, `weight:124`, `mwebweight:4`, fee 710 satoshis, and `unbroadcast:true`. It was then confirmed in block 450, hash `53f70c7c84ae6ccbc638acf8f5eceaf489c99bdc9c821fdd0d5ad0b6d044e512`. This is a separate transaction from the controlled PSBT comparison in Section 8.

## 10. Current environment state and restart procedure

The last recorded chain height is **454**. The most recent confirmed transaction in this supplement is the `sendall` transaction in Section 8, confirmed in block 454. The current data directory remains `E:\LitecoinRegtest-MWEB`; the two test wallets are `MWEB-TestWallet` and `MWEB-Receiver`.

To reopen the same Regtest environment after a clean shutdown:

```bat
"C:\Program Files\Litecoin\litecoin-qt.exe" -regtest -datadir="E:\LitecoinRegtest-MWEB"
```

The wallet files and chain state are expected to remain in that data directory; do not delete or move it. If the wallet files are not opened automatically by the GUI, use **File → Open Wallet** or the wallet RPC loading procedure. This report does not claim that a shutdown/restart test was executed after the version 1.0 report; it records the known launch path for the next session.

## 11. Follow-up tests and evidence gaps

The next planned test remains `include_watching`, using an isolated watch-only scenario and a known wallet-owned/watch-only UTXO. The following items also remain open:

1. `include_watching` behavior: compare the default and explicit false/true behavior with a watch-only wallet or descriptor imported without private keys.
2. Clean shutdown and restart verification: confirm height 454, wallet loading and balances after reopening the data directory.
3. RBF behavior in practice: test replacement only in a disposable setup; current PSBT comparison transaction was non-replaceable.
4. Additional `sendall` coverage for locked UTXOs, watch-only inputs, `send_max`, and MWEB-selected inputs where safe and supported.
5. Retain raw console transcripts / screenshots and `debug.log` snippets for key failures if preparing a campaign submission.

Evidence limitations:

- The TXID for the MWEB-only `sendall` mined in block 446 was not retained in the available summary.
- The exact console transcript for every fee-rate and `conf_target` permutation is not reproduced; the report records the retained observed values and responses.
- The `inputs:[]` result occurred in a wallet state with insufficient available UTXOs; it is not treated as a dedicated empty-array validation rule.
- No code-level root-cause analysis has been performed for any parsing behavior or wallet policy.
- The current report records one local Regtest environment only; no Mainnet or public Testnet conclusion is drawn.

## 12. Summary assessment

The post-v1 work substantially advanced the advanced-wallet/RPC portion of the test plan. `sendall` successfully created MWEB-only and mixed transparent/MWEB transactions. Destination validation, amount checks, fee configuration, confirmation-target parsing, explicit input selection, input structure checks, UTXO locking, sequence/replaceability and locktime were exercised. The controlled PSBT comparison was completed through mempool presence and block confirmation.

The PSBT / wallet-registration behavior matched the documented implication of `psbt:true` in the tests performed. The observed differences were response shape and whether the transaction was registered in the wallet, while the resulting transaction ID remained the same. No new defect is declared in this supplement.

---

**End of Supplementary Testing Report v2.0**  
**Baseline document:** `Litecoin_Operation_Litecoin_Test_Report_v1.docx` / `.md`  
**Suggested next test:** `include_watching`.
