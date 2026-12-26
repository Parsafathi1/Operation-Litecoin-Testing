# Litecoin Core v24.0.1-rc1 — Operation Litecoin Interim Testing Report

**Version:** 1.0 — 11 December 2026  
**Status:** Interim; testing ongoing  
**Participant:** `Parsa_fi` (X and Telegram)  
**Mainnet payout address supplied:** `ltc1qzr0sgp4k6cl4p9a0v80jeluxm9cnhkdfxvwl48`

> This document consolidates the testing history available in the conversation record. Regtest results are not claims about Mainnet or Testnet. Observations are not automatically classified as defects.

## 1. System and environments

- Litecoin Core: `v24.0.1-rc1`
- OS: Windows 10; exact edition/build and OS architecture remain to be verified.
- Hardware: Intel Core i5-3320M, 8 GB RAM, NVIDIA GeForce 710M, 512 GB SSD + 500 GB HDD.
- Initial data directory: `C:\LitecoinRegtest`
- Earlier data backup copy: `E:\LitecoinRegtest-Backup`
- Current MWEB Regtest directory: `E:\LitecoinRegtest-MWEB`
- Current wallets: `MWEB-TestWallet`, `MWEB-Receiver`
- Current chain genesis: `530827f38f93b43ed12af0b3ad25a288dc02ed74d6d7857862df51fc56c416f9`
- Last recorded height: `445`
- Mining address: `rltc1q3wwa0zhqdxl8fjxyt3lspql6vzv3ywt9gt7k9x`
- Launch command: `"C:\Program Files\Litecoin\litecoin-qt.exe" -regtest -datadir="E:\LitecoinRegtest-MWEB"`

## 2. Initial wallet and backup tests

- Disposable wallets: `TestWallet1`, `TestWallet2`, `TestWallet2-Restored`.
- 10 LTC was sent to TestWallet2; the initial funding TXID is not retained in the available record.
- TestWallet2 sent 1 LTC back: TXID `ff1237d0f1613cea1e2607acfc5106bf923662c7162e043a37183981b2b5d477`, fee `0.000282 LTC`, block 103.
- `backupwallet` output: `C:\Litecoinregtest\TestWallet2-backup-new.dat`.
- Restored as `TestWallet2-Restored`; balance and transaction count reportedly matched. Recorded snapshot: 8.999718 LTC and 2 transactions.
- `getnewaddress "backup-test"` returned the same address in original and restored wallets: `rltc1qyhkftd8tuppzj93lmx3cwsenvnwv8m36s3g9pf`.
- Assessment: successful disposable-wallet backup/restore check.

## 3. Early MWEB exploration and activation attempts

An early 0.1 LTC MWEB transfer in the initial Regtest environment used address `rmweb1qqw6e9hpn2rr9h8wlh20x6kcnvkn2x0jc0zkcje4pvywjfq74fmlqqqmn5ypzs0cpevupkdxsdyz8m3j6wy5wuzmppze4nj2fdqvm2dkt3yxzf82t` and TXID `1777cf2f588899c23c1fb994d8ec67e5f08dadc190df29639648a949fc88b88a`. At height 105, MWEB was `defined` but `active:false`; the transaction remained unconfirmed.

An activation attempt used `-vbparams=mweb:-1:9223372036854775807:0:0`. The first attempt triggered a reindex dialog and was aborted. A later `-reindex` attempt produced an MSVC assertion at `validation.cpp:5074`, expression `m_blockman.m_block_index.size() <= 1`. The older data was retained separately at `E:\LitecoinRegtest-Backup`; the current isolated environment was created at `E:\LitecoinRegtest-MWEB`.

## 4. MWEB activation in current Regtest

| Height | Observation |
|---:|---|
| 144 | `started` |
| 251 | 108/144 signalling blocks reached; still `started` |
| 287 | `status_next: locked_in` |
| 288 | `locked_in` |
| 431 | `status_next: active` |
| 432 | `mweb` reported `active:true`, `status:active`, `since:432` |

At height 431, mining block 432 without an MWEB peg-in failed with `bad-txns-vin-empty`, tx hash `58338ec7c9e4c6086f9eef6093d79a69d930d7ca695d1759b07180fef29d8f8e`. The same historical error is recorded in Litecoin issue #807; it is not claimed as a new defect.

## 5. Successful MWEB transaction tests

| Test | Amount / flow | TXID | Confirmation and fee |
|---|---|---|---|
| Peg-in | 1 LTC transparent → MWEB | `863bd6d5d21235470e8c25f167f01b9ae9a1c82a1804aa83a61394e8e5dd1c2c` | Block 432; fee 0.00036500 LTC |
| Peg-out | 0.1 LTC MWEB → transparent | `c73b414eedf2d2551f3d4fc105c7c53f65176acb11a2662f8a7542738e4c755e` | Block 433; fee 0.00028200 LTC; received-by-address 0.1 LTC |
| Same-wallet MWEB transfer | 0.1 LTC MWEB address → another MWEB address | `a6dbc5b32a5cf852998e9e4e7f126fad131484bcd7759daf66cb7175eb00fccf` | Block 434; fee 0.00003900 LTC |
| Independent-wallet MWEB transfer | 0.1 LTC MWEB-TestWallet → MWEB-Receiver | `612341f79199b5e5f719f4da7674fe02b942fcbf8e7ae7436a1c907e22205503` | Block 435; receiver `gettransaction` showed +0.1 LTC and 1 confirmation; trusted balance 0.1 LTC |

The independent-wallet transfer did not reproduce public issue #1150 (“MWEB-to-MWEB received coins never confirm”) in this particular setup. This is a bounded non-reproduction, not proof that the issue is invalid or fixed.

## 6. Validation and edge behavior

- Insufficient funds: attempted 0.2 LTC from a wallet holding 0.1 LTC → `Insufficient funds (code -6)`; balance unchanged.
- Negative amount `-0.1` → `Amount out of range (code -3)`.
- Sub-satoshi amount `0.000000001` → `Invalid amount (code -3)`.
- Invalid address `invalid_address_123` → `Invalid Litecoin address ... (code -5)`.
- Zero to transparent address → `Transaction amount too small (code -6)`.
- Zero to MWEB address → accepted, TXID `682c9d21343efe53dee5feb1bb4fd4ebb401633ccba785e54de54ae8447701a0`, confirmed block 436, fee `0.00003900 LTC`.
- 1 satoshi MWEB send → TXID `5ede6adf4c00ad07ec315ec01193ace042d2f83a7010e80cba41805a633152d6`, block 437, fee `0.00003900 LTC`.
- 1,000 satoshi MWEB send → TXID `25013acc346940e77de2e6883be1ba9bb727ba636c15b147f02c9310520bad4c`, block 438, fee `0.00003900 LTC`.

Zero-value MWEB acceptance vs transparent-address rejection is a noteworthy differential observation, not yet a confirmed bug. The one-satoshi and 1,000-satoshi examples show the reported fee exceeded the transferred amount.

## 7. Low-value MWEB peg-out boundary

All rejected values returned `Transaction amount too small (code -6)`. All accepted small peg-outs below showed a fee of `0.00008400 LTC` (8,400 satoshis).

| Amount | Result | Evidence |
|---:|---|---|
| 1,000 sat | Rejected | -6 |
| 10,000 sat | Accepted | `267412f5e57e0310902c94147a0888ec99b655a89f643f811e9b30f6a034ba01`, block 439 |
| 5,000 sat | Accepted | `c0709edc08e8407b5997ba645aad1ce98f9c98f67e81dc2fd12295b00391d566`, block 440 |
| 2,500 sat | Rejected | -6 |
| 3,750 sat | Accepted | `a1e29f1508d3e818e6bf0994413fbf1a24189ff4cbca5391155482b87ca2a96f`, block 441 |
| 3,125 sat | Accepted | `28606822953854de65e3b8a98450f13ec9e51d7ddb6bec8bb0afd8dac540f128`, block 442 |
| 2,812 sat | Rejected | -6 |
| 2,968 sat | Accepted | `fa8fae62fc0206f5d8acb729cb5d9007abf57f96b1d4d6ed2735ab678eb7d497`, block 443 |
| 2,890 sat | Rejected | -6 |
| 2,910 / 2,920 / 2,930 sat | Rejected | -6 |
| 2,940 sat | Accepted | `ca804b16b5e98503bd0700870782350e87c4c2ca7428d1c727dc286b8f2b3d28`, block 444 |
| 2,932 / 2,934 / 2,936 / 2,938 / 2,939 sat | Rejected | -6 |
| 2,940 sat (repeat) | Accepted | `bd3a6f5149db1d36645ae432853e8c7e1cd388bab2138e03683514aba1a91605`, block 445 |

Observed boundary for this exact configuration: 2,939 sat rejected / 2,940 sat accepted twice. This is not yet established as a universal protocol minimum. The constant 8,400-sat reported fee is higher than the output amount in these accepted cases; wallet fee calculation and minimum-output policy need further inspection before classifying this as a defect.

## 8. Public GitHub issues reviewed (not all independently reproduced)

- [#807](https://github.com/litecoin-project/litecoin/issues/807): historical Regtest block 432 `bad-txns-vin-empty` report; the same error family occurred in our activation attempt.
- [#1142](https://github.com/litecoin-project/litecoin/issues/1142): reported createpsbt peg-in PSBT processing problem; not tested.
- [#1145](https://github.com/litecoin-project/litecoin/issues/1145): reported MWEB transaction creation before activation; our early pre-activation transaction remained unconfirmed, but exact reproduction steps were not completed.
- [#1146](https://github.com/litecoin-project/litecoin/issues/1146): reported sendall to MWEB address abort; not yet tested and planned next.
- [#1147](https://github.com/litecoin-project/litecoin/issues/1147): reported accounting visibility issue for unconfirmed incoming MWEB peg-outs; not tested.
- [#1148](https://github.com/litecoin-project/litecoin/issues/1148): reported missing reused field in listunspent for MWEB UTXOs; not tested.
- [#1150](https://github.com/litecoin-project/litecoin/issues/1150): reported MWEB-to-MWEB receive confirmation issue; not reproduced in our single two-wallet Regtest test.

No new public issue was filed by the participant. No private security report has been submitted. Potential security vulnerabilities must be reported privately to `dev@litecoin.org`, not disclosed in the campaign form.

## 9. Remaining tests

1. `sendall` to an MWEB address using disposable Regtest wallet(s); capture result, process behavior and debug.log.
2. Clean shutdown/restart; confirm chain height, wallet loading and balances.
3. Unconfirmed incoming MWEB peg-out accounting (`getbalances`, `getunconfirmedbalance`, `getwalletinfo`).
4. `listunspent` / avoid_reuse MWEB field behavior.
5. PSBT and createpsbt peg-in paths.
6. Descriptor migration only with disposable wallets and verified backups.
7. Optional IBD/peer testing in a separate data directory, if feasible.
8. Longer node stability and resource-use monitoring.

## 10. Data still needed before final submission

- Exact Windows 10 edition and build number.
- OS architecture (64-bit or 32-bit).
- Confirm payout address is a Litecoin Mainnet address controlled by the participant.
- Original funding TXID for the 10 LTC wallet test, if available.
- Screenshots or exported console/debug.log excerpts for key cases, if available.
- Any exact campaign form submission constraints or requested fields, if not already shown on the campaign page.

## References

- [Operation Litecoin campaign page](https://www.litvm.com/operation-litecoin)
- [Litecoin Core GitHub issue tracker](https://github.com/litecoin-project/litecoin/issues)
