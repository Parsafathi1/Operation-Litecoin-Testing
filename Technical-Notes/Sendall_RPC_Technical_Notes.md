# Sendall RPC — Technical Testing Notes

**Project:** Operation Litecoin  
**Software:** Litecoin Core `v24.0.1-rc1`  
**Environment:** Windows 10 x64, local Regtest  
**Primary source:** `Litecoin_Operation_Litecoin_Test_Report_v2_Supplement.md`  
**Supporting context:** `Litecoin_Operation_Litecoin_Test_Report_v1.md` and `Litecoin_Operation_Litecoin_Test_Report_v6_Consolidated_Status.md`

## 1. Purpose and scope

This document reorganizes the recorded `sendall` RPC tests into a topic-based reference for technical review. It is derived from the sequential testing reports and does not claim additional or independent experiments.

The recorded coverage includes destination and amount validation, MWEB and mixed-recipient transactions, fee-rate handling, confirmation targets and estimate modes, explicit input selection, UTXO locking, `sequence`, `replaceable`, `locktime`, and the interaction between PSBT generation and wallet registration.

All transaction-level experiments described here were conducted on a local Regtest environment. No conclusion is made about Mainnet or public Testnet behavior.

## 2. Successful transaction paths

### 2.1 MWEB-only recipient

A `sendall` transaction with an MWEB-only recipient was successfully mined in Regtest block 446. The recorded block hash was:

`f52c7e9753d81582b079afb030232d854af098f14324e73ef9d8d5c8346f7808`

The transaction TXID was not retained in the available report and is therefore not reproduced here.

### 2.2 Mixed transparent and MWEB recipients

A single successful transaction included both transparent and MWEB recipients. Each recipient received `0.049958 LTC`; the sender debit was `0.099916 LTC`, with a fee of `0.000084 LTC` (8,400 satoshis).

- TXID: `fb1023f9ee6c1467a166888bfef367e8050f54ca56e7381fdc85ac6a748fa8bf`
- Block: 448
- Block hash: `93271e9bfe5e1fe974f312d3f0c805b9baa30bfd87c868fd97183825a4f158de`

These tests establish successful examples of MWEB-only and mixed transparent/MWEB destinations. They do not establish coverage of every wallet state or MWEB edge case.

## 3. Destination and amount validation

The following validation outcomes were recorded:

| Test condition | Observed response | Code / interpretation |
|---|---|---|
| Empty destination array `[]` | `Must provide at least one address without a specified amount` | `-8` |
| Every destination has an explicit amount | Same requirement for at least one unspecified amount | `-8` |
| Duplicate destination | `Invalid parameter, duplicated address ...` | `-8` |
| Invalid address among valid destinations | `Invalid Litecoin address: invalid_address_123` | `-5` |
| Malformed destination object, e.g. `{"address":"...","amount":0}` | `key-value pair must contain exactly one key` | `-8` |
| Negative amount `-0.1` | `Amount out of range` | `-3` |
| Sub-satoshi amount `0.000000001` | `Invalid amount` | `-3` |
| Zero amount with an unspecified MWEB destination in the tested context | `Transaction amount too small` | `-4` |
| `send_max:true` together with explicit `inputs` | `Cannot combine send_max with specific inputs.` | `-8` |

The report's help-text review states that each address may appear only once, at least one destination must have an unspecified amount, and any remainder is divided among destinations whose amounts are unspecified.

A test combining a one-satoshi transparent output with an unspecified MWEB destination returned `Assigned more value to outputs than available funds` (`-6`). The receiving wallet had no available balance at that point, so this result is inconclusive as a test of the amount threshold or mixed-output policy.

## 4. Fee-rate handling

The configured wallet minimum observed during these tests was **10 sat/vB**. Both the positional `fee_rate` argument and `options.fee_rate` were tested.

| Input | Result |
|---|---|
| Positional `fee_rate = -1` | `Amount out of range` (`-3`); rejected |
| Positional `fee_rate = 0` or `5` | Minimum-fee-rate error (`-8`); below observed 10 sat/vB minimum |
| Positional `fee_rate = 10`, `20`, or `10.5` | Accepted |
| Positional `fee_rate = 100000` | Accepted at transaction-construction stage only |
| `options.fee_rate = 15` or `10` | Accepted |
| Positional `20` and options `15` together | Rejected: fee rate must be supplied either positionally or in the options object, not both (`-8`) |
| Options `fee_rate = -1` | `Amount out of range` (`-3`); rejected |
| Options `fee_rate = 0` or `5` | Minimum-fee-rate error (`-8`); rejected |
| Options `fee_rate = "15"` or `"10.5"` | Accepted in the tested cases |
| Options `fee_rate = true` | `Amount is not a number or string` (`-3`); rejected |
| Positional or options `fee_rate = null` | Accepted as an unset/default value in the tested cases |
| Positional `"abc"` or empty string | Console JSON/parser error before a valid RPC call |

The high-fee case was observed only at transaction-construction stage. The report does not establish whether that transaction would be accepted by a public network. Numeric-string acceptance and `null` handling are limited to the tested cases and should not be generalized beyond them.

## 5. Confirmation target and estimate mode

The wallet help output listed `unset`, `economical`, and `conservative` as estimate modes. `economical` and `conservative` were accepted; `fast` was rejected.

| Tested value | Observed result |
|---|---|
| `conf_target = 0`, mode unset | `Specify estimate_mode` (`-8`) |
| `conf_target = 0`, mode `economical` | Range error; valid range 1–1008 |
| `conf_target = 1` and `1008` | Accepted |
| `conf_target = 1009` or `-1` | Range error |
| `conf_target = "10"` and `"1008"` | Accepted in the tested cases |
| `conf_target = 10.5` or `1.0` | `JSON integer out of range` (`-1`) |
| `conf_target = true` | Boolean rejected as unexpected number type (`-1`) |
| `conf_target = null`, mode `economical` | Accepted; effective estimator target was not independently established |
| `estimate_mode = fast` | Invalid estimate mode |
| `estimate_mode = economical` or `conservative` | Accepted |

The observed accepted `conf_target` boundaries were 1 and 1008 inclusive. This describes the tested RPC validation behavior, not a measurement of actual fee-estimation accuracy.

## 6. Explicit input selection

### 6.1 Transparent outpoints

A valid explicit transparent input using outpoint

`2e614ab106f37209dce5f6c617544ac12fbe8c0a2812b02f24ba336cf0c4d232:0`

successfully constructed a transaction:

- TXID: `098146e2f6b16c30bb4e50ad0f2d9e0fca5d73085ed3f7fa5c4b049eb21041e9`
- Output: `0.09998900 LTC`
- Fee: `0.00001100 LTC` (1,100 satoshis)
- `complete:true`
- Wallet balance remained unchanged with `add_to_wallet:false`.

Recorded validation cases included:

| Input condition | Observed response |
|---|---|
| Unknown TXID or nonexistent `vout` | Input not found / UTXO not part of wallet (`-8`) |
| Missing `vout` | Missing `vout` key (`-8`) |
| Missing `txid` or null `txid` | Null value not of expected string type (`-1`) |
| Empty or 63-character TXID | TXID must be 64 characters (`-8`) |
| Numeric TXID | Number supplied where string expected (`-1`) |
| String `vout: "0"` | Missing-vout-key error (`-8`); report notes possible type-related behavior |
| `vout: 0.5` | `JSON integer out of range` (`-1`) |
| `vout: -1` | `vout cannot be negative` (`-8`) |
| `vout: 2147483648` | `JSON integer out of range` (`-1`) |
| `vout: 2147483647` | Integer type accepted, but no matching wallet UTXO (`-8`) |
| `vout: -0` | Accepted as equivalent to zero in the tested case |
| Extra input key `extra:1` | Ignored; valid input still constructed |
| Empty `inputs: []` | Insufficient available UTXOs (`-6`) in that wallet state; not treated as a dedicated empty-array rule |

### 6.2 MWEB output identifiers

The tested input object structure supports either an MWEB output identifier (`mweb_out`) or a transparent outpoint (`txid` plus `vout`), not both.

- Invalid, empty, non-hex, or 63-character `mweb_out`: required 64-character hexadecimal string error (`-8`).
- Numeric `mweb_out`: number supplied where string expected (`-3`).
- A syntactically valid but nonexistent 64-character hexadecimal identifier: input not found / UTXO not part of wallet (`-8`).
- Combining `mweb_out` with `txid` and/or `vout`: rejected with the either/or constraint (`-8`).
- Empty input object or non-object elements in the inputs array: rejected with type/null errors.

**Evidence limitation:** These tests validate input structure and conflict checks. They do not constitute a successful spend test using a selected `mweb_out` input.

## 7. UTXO locking

With `lock_unspents:true` and a valid explicit transparent input, `sendall` successfully constructed a transaction and the selected UTXO appeared in `listlockunspent`.

The UTXO was subsequently unlocked using `lockunspent true`; the RPC returned `true`, and `listlockunspent` returned an empty array. A separate attempted method named `unlockunspent` returned `Method not found` (`-32601`).

The test demonstrates that `add_to_wallet:false` does not prevent the UTXO-locking side effect when `lock_unspents:true` is set.

## 8. `sequence`, `replaceable`, and `locktime`

### 8.1 Sequence values

| Supplied `sequence` | Raw sequence | Result |
|---:|---|---|
| `0` | `00000000` | Accepted |
| `1` | `01000000` | Accepted |
| `4294967294` | `feffffff` | Accepted |
| `4294967295` | `ffffffff` | Accepted |
| `4294967296`, `-1`, or `9223372036854775807` | — | Out of range (`-8`) |
| `1.5` | — | JSON integer out of range (`-1`) |

Several tested non-integer values (`"1"`, `true`, `null`, `"-1"`, `"4294967296"`, `"abc"`, arrays, objects, empty string, and `"0"`) did not set the requested sequence; the resulting raw sequence was the default `ffffffff`. This is a recorded parser/validation observation, not a generalized rule for every possible JSON value. The special test with `-0` also resulted in `ffffffff` and should not be equated with the explicit integer-zero test.

### 8.2 Replaceability defaults

When no explicit `sequence` was supplied:

- `replaceable:false` resulted in raw sequence `ffffffff`.
- `replaceable:true` resulted in raw sequence `fdffffff` (4294967293).

When `sequence:1` was explicitly supplied, both `replaceable:true` and `replaceable:false` preserved `01000000` and produced the same TXID:

`4f165295d82c2c2b9714253e0da2cf628d736e4005bff9ba6334114416ac0fd8`

In this sample, `replaceable` controlled the default sequence but did not overwrite an explicitly supplied sequence.

### 8.3 Locktime values

The tested accepted integer values included `0`, `100`, and `4294967295`. Negative values and `4294967296` were rejected as out of range (`-8`); strings, fractional values, and booleans were rejected as type/integer errors. `null` behaved like the default/zero value in the tested case.

The observed accepted integer range was 0 through 4,294,967,295 inclusive.

## 9. PSBT and `add_to_wallet` interaction

A controlled comparison used the same spendable UTXO and destination for three option combinations. The inputs and resulting signed transaction content were identical; the comparison therefore concerns response shape and wallet registration, not three independent transaction payloads.

**Input UTXO:** `46a519e8abb50959f918a07c02aaccb9d3b48c54230e54217f8cd44d77dbe387:0` (`0.1 LTC`, one confirmation).

| Options | Response fields | Observed wallet-side effect |
|---|---|---|
| `{"psbt":true,"add_to_wallet":true,"inputs":[...]}` | `psbt`, `txid`, `hex`, `complete:true` | Receiver balance stayed at 0.1 LTC; original UTXO remained `spendable:true` in `listunspent` |
| `{"add_to_wallet":false,"inputs":[...]}` (PSBT omitted/automatic) | `psbt`, `txid`, `hex`, `complete:true` | Same balance and same spendable UTXO |
| `{"add_to_wallet":true,"inputs":[...]}` (PSBT omitted/automatic) | `txid`, `complete:true` only | Balance became zero; transaction was recorded by the wallet and input treated as spent |

In the `add_to_wallet:true` case:

- `gettransaction` returned amount `-0.09998900 LTC`, fee `-0.00001100 LTC`, `confirmations:0`, `trusted:true`, `abandoned:false`, and `bip125-replaceable:"no"`.
- `getmempoolentry` confirmed presence in the local node's mempool. It reported `vsize:110`, `weight:437`, `mwebweight:0`, one ancestor and one descendant, base fee `0.00001100 LTC`, `bip125-replaceable:false`, and `unbroadcast:true`.

The report assessed this as consistent with the RPC help text: `psbt:true` implies `add_to_wallet:false`. In the tested automatic PSBT mode, `add_to_wallet:false` returned a PSBT, while `add_to_wallet:true` returned only the TXID and registered the transaction in the wallet and local mempool. No defect was established by this comparison.

A separate earlier `add_to_wallet:true` transaction had TXID `2f4975c36ef70a3512803cbc120f75fb5cff0410fa6fbf22fd5a344a5d8885b9`, was recorded with amount `-0.09999290 LTC` and fee `-0.00000710 LTC`, and was confirmed in Regtest block 450. This was a separate transaction from the controlled comparison above.

## 10. Findings, limitations, and follow-up

The recorded work successfully exercised MWEB-only and mixed transparent/MWEB `sendall` transactions, destination and amount validation, fee configuration, confirmation-target parsing, explicit input selection, input structure checks, UTXO locking, sequence/replaceability, locktime, and the PSBT/wallet-registration interaction.

The report does not establish a code-level root cause for any parser or validation behavior. It also does not establish public-network behavior. Specific evidence gaps include:

- The TXID for the MWEB-only transaction mined in block 446 was not retained.
- The exact console transcript for every fee-rate and confirmation-target permutation is not reproduced in the source report.
- The `inputs:[]` result occurred with insufficient available UTXOs and is not treated as a dedicated empty-array validation rule.
- A successful spend using a specifically selected `mweb_out` input was not demonstrated in these tests.
- Additional coverage for locked UTXOs, watch-only inputs, `send_max`, and selected MWEB inputs was listed as follow-up work.

These are testing observations and evidence limitations, not confirmed software defects. No Mainnet or public Testnet conclusion is drawn.

## 11. Source report references

- `Litecoin_Operation_Litecoin_Test_Report_v1.md` — initial testing baseline and planned advanced RPC work.
- `Litecoin_Operation_Litecoin_Test_Report_v2_Supplement.md` — primary detailed record for the `sendall` tests summarized here.
- `Litecoin_Operation_Litecoin_Test_Report_v6_Consolidated_Status.md` — consolidated testing status; consult alongside the detailed sequential report for overall project status.

---

**End of Sendall RPC Technical Testing Notes**
