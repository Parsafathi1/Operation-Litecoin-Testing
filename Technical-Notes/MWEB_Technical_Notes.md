# MWEB Technical Notes

**Project:** Operation Litecoin  
**Tested software:** Litecoin Core `v24.0.1-rc1`  
**Environment:** Windows 10 x64, local Regtest  
**Document type:** Topic-based supporting notes derived from the sequential testing reports

## 1. Purpose and scope

This document consolidates the MWEB-related observations recorded in the Operation Litecoin testing reports. It is an indexable, topic-based summary of previously documented work; it does not claim additional independent testing.

All transaction-level experiments summarized here were conducted on a local Regtest environment. The results do not establish behavior on Litecoin Mainnet or a public test network.

## 2. Activation sequence

The recorded activation progression in the isolated Regtest environment was:

| Block height | Recorded state |
|---:|---|
| 144 | `started` |
| 251 | 108/144 signalling blocks reached; state remained `started` |
| 287 | `status_next: locked_in` |
| 288 | `locked_in` |
| 431 | `status_next: active` |
| 432 | `active:true`, `status:active`, `since:432` |

An earlier attempt to activate MWEB using `-vbparams=mweb:-1:9223372036854775807:0:0` encountered a reindex dialog and was aborted. A later attempt using `-reindex` produced an MSVC assertion at `validation.cpp:5074` (`m_blockman.m_block_index.size() <= 1`). The report records that the earlier data directory was preserved separately and a fresh isolated Regtest data directory was used for the subsequent activation work.

At height 431, an attempt to mine block 432 without an MWEB peg-in failed with `bad-txns-vin-empty`. The original report notes that the same historical error is recorded in Litecoin issue #807; this test does not claim a new defect.

## 3. Successful MWEB transaction flows

The following transactions were recorded as successful and confirmed in the local Regtest chain:

| Flow | Amount | Confirmation | Fee |
|---|---:|---:|---:|
| Transparent → MWEB (peg-in) | 1 LTC | Block 432 | 0.00036500 LTC |
| MWEB → transparent (peg-out) | 0.1 LTC | Block 433 | 0.00028200 LTC |
| MWEB address → another MWEB address, same wallet | 0.1 LTC | Block 434 | 0.00003900 LTC |
| `MWEB-TestWallet` → `MWEB-Receiver` | 0.1 LTC | Block 435 | 0.00003900 LTC |

For the cross-wallet transfer, the receiving wallet's `gettransaction` result showed +0.1 LTC and one confirmation; its trusted balance was 0.1 LTC.

The cross-wallet transfer did not reproduce issue #1150 in that particular test. This is a bounded non-reproduction in one local setup, not evidence that the issue is invalid or fixed.

## 4. Amount validation and observed boundaries

The v1 report recorded these MWEB send observations:

- Insufficient balance: attempting to send 0.2 LTC from a wallet holding 0.1 LTC returned `Insufficient funds (code -6)`; the balance remained unchanged.
- Negative amount (`-0.1`) returned `Amount out of range (code -3)`.
- Sub-satoshi amount (`0.000000001`) returned `Invalid amount (code -3)`.
- Invalid address returned `Invalid Litecoin address ... (code -5)`.
- A zero-value output to a transparent address returned `Transaction amount too small (code -6)`.
- A zero-value send to an MWEB address was accepted and confirmed in block 436; the recorded fee was 0.00003900 LTC.
- A 1-satoshi MWEB send was accepted and confirmed in block 437; the recorded fee was 0.00003900 LTC.
- A 1,000-satoshi MWEB send was accepted and confirmed in block 438; the recorded fee was 0.00003900 LTC.

The difference between zero-value MWEB acceptance and zero-value transparent-output rejection is a differential observation from this test configuration. It is not classified as a confirmed bug. In the 1-satoshi and 1,000-satoshi examples, the recorded fee exceeded the transferred amount.

### 4.1 Low-value peg-out boundary

The recorded low-value peg-out tests produced the following results:

| Amount | Result | Confirmation / note |
|---:|---|---|
| 1,000 sat | Rejected | `Transaction amount too small (code -6)` |
| 10,000 sat | Accepted | Block 439 |
| 5,000 sat | Accepted | Block 440 |
| 2,500 sat | Rejected | `Transaction amount too small (code -6)` |
| 3,750 sat | Accepted | Block 441 |
| 3,125 sat | Accepted | Block 442 |
| 2,812 sat | Rejected | `Transaction amount too small (code -6)` |
| 2,968 sat | Accepted | Block 443 |

The report's recorded boundary search states that 2,939 sat was rejected and 2,940 sat was accepted twice. Accepted small peg-outs in this test reported a fee of 0.00008400 LTC (8,400 sat).

**Interpretation limit:** 2,940 sat is an observed acceptance boundary for the tested wallet/configuration and fee conditions. It must not be presented as a universal Litecoin protocol minimum. The reported fee is likewise an observation of the tested configuration and wallet fee policy.

## 5. MWEB-related `sendall` evidence

The consolidated report records successful `sendall` cases involving MWEB destinations:

- An MWEB-only `sendall` transaction was mined in block 446. Its TXID was not retained in the available summary; the block hash was retained.
- A mixed transparent + MWEB transaction paid 0.049958 LTC to each recipient, debited 0.099916 LTC in total, and charged 0.000084 LTC. It was confirmed in block 448.
- A separate MWEB-related `sendall` transaction using `add_to_wallet:true` was confirmed in block 450.

These cases establish that ordinary `sendall` to MWEB destinations, including a mixed transparent/MWEB output transaction, was tested successfully in the recorded Regtest setup. They do not establish every possible `sendall` input mode or parameter combination.

In particular, the consolidated report says that a successful `sendall` spend using an explicitly selected MWEB `mweb_out` input was not established. MWEB `mweb_out` validation and a separate explicit-MWEB-input PSBT workflow were tested, but those are not equivalent to a successful `sendall` spend with that selected input.

## 6. Items not tested or not conclusively established

The consolidated report explicitly leaves the following MWEB-related areas open or incomplete:

- Peg-out accounting while the incoming peg-out is unconfirmed (`getbalances`, `getunconfirmedbalance`, and `getwalletinfo` comparison).
- `listunspent` / `avoid_reuse` behavior for MWEB UTXOs.
- Peg-in PSBT / `createpsbt` processing (issue #1142 was noted, but this path was not tested).
- Exact reproduction of pre-activation MWEB transaction behavior associated with issue #1145. An early transaction remained unconfirmed while MWEB was inactive, but the reproduction was incomplete.
- A successful `sendall` spend using an explicitly selected MWEB `mweb_out` input.

The consolidated report also notes that issue #1146 (reported `sendall` to MWEB destination abort) was not reproduced in the tested MWEB-only and mixed-output cases. This is bounded non-reproduction, not proof of a fix. Issue #1147 (unconfirmed incoming peg-out accounting) and issue #1148 (`listunspent` reused-field behavior in `avoid_reuse` wallets) were not tested.

## 7. Evidence references

This note is derived primarily from:

- `Litecoin_Operation_Litecoin_Test_Report_v1.md` — MWEB activation, peg-in/peg-out, MWEB transfers, validation cases, and low-value peg-out boundary.
- `Litecoin_Operation_Litecoin_Test_Report_v2_Supplement.md` — subsequent wallet-RPC and `sendall` testing; the supplement does not restate the earlier MWEB activation and transfer history.
- `Litecoin_Operation_Litecoin_Test_Report_v6_Consolidated_Status.md` — consolidated MWEB-related `sendall` evidence, open coverage, and limitations.

See the repository's `Progress-Reports/` directory for the chronological reports and the root directory for the final consolidated report.

## 8. Reporting discipline

The observations in this note should be described using the following distinctions:

- **Successful test:** the documented operation completed in the stated local Regtest setup.
- **Rejected test input:** the software returned the recorded validation or transaction error.
- **Bounded non-reproduction:** a reported behavior did not occur in the specific test performed; this does not establish a general fix.
- **Not tested / incomplete:** the report does not contain sufficient evidence to claim the test was completed.
- **Potential issue / observation:** a result that may merit further investigation but has not been established as a confirmed defect.

No Mainnet or public Testnet conclusion is drawn from these Regtest results.
