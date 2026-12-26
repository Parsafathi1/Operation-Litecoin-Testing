# PSBT and Watch-Only Technical Notes

## 1. Scope and evidence base

These notes reorganize the PSBT and descriptor-based watch-only findings recorded in the Operation Litecoin sequential reports, principally v2, v3, v4 and v6.

They are supporting documentation, not a record of additional tests. All transaction-level experiments described here were performed on an isolated Litecoin Core `v24.0.1-rc1` Regtest environment on Windows 10 x64. No experimental transaction described in these findings was broadcast to Litecoin Mainnet or a public Testnet.

## 2. Descriptor-based watch-only wallet

The wallet `MWEB-WatchOnly` was examined with a public-key-only `wpkh` descriptor. The canonical descriptor information previously reported:

- `hasprivatekeys:false`
- `issolvable:true`

The wallet's `getwalletinfo` reported `private_keys_enabled:false`, `descriptors:true`, and `keypoolsize:0`.

The tested address was associated with a reserved UTXO:

- Outpoint: `0bd9c9fca2926e6c2ee195ea17ee5a2960eef4cf515bef7b12e09fc9ab6247f9:0`
- Amount: `0.05000000 LTC`
- Address: `rltc1q3fc6qtqak270e5jdzt20na5w6f2a0j3vxt4hqh`
- Confirmations at the latest v3 check: 6

The wallet tracked this UTXO. `getbalances` reported `mine.trusted: 0.05000000 LTC`; `getunconfirmedbalance` returned zero; and `listunspent` included the output with `spendable:true`, `safe:true`, and `solvable:true`.

However, `getaddressinfo` returned `ismine:true` and `iswatchonly:false`, while the wallet had no private keys. `signmessage` failed with `Address does not refer to key (code -3)`. These RPC classifications should not be treated as proof that the wallet possesses signing keys.

**Safety restriction:** The 0.05 LTC UTXO above was explicitly reserved for watch-only testing. It must not be spent, locked, unlocked, finalized for broadcast, or otherwise consumed without explicit user authorization.

## 3. PSBT creation and signing comparison

The watch-only wallet's PSBT workflow was examined in comparison with `MWEB-TestWallet`, which held the corresponding private key.

Observed sequence:

1. A PSBT was constructed for the tracked watch-only input.
2. `walletprocesspsbt` in `MWEB-WatchOnly` returned `complete:false`.
3. `analyzepsbt` identified the next role as `signer` and reported the missing input signature.
4. The same PSBT was processed by `MWEB-TestWallet`.
5. The signing wallet returned `complete:true`; decoded PSBT data showed a final witness signature and public key, and `analyzepsbt` reported `is_final:true` and `next:"extractor"`.

The signed PSBT was not finalized/extracted for broadcast and was not broadcast. The reserved UTXO remained unspent, and the watch-only wallet balance remained `0.05000000 LTC`.

This comparison demonstrates the distinction between tracking/solvability and possession of private signing material. The watch-only wallet could recognize the output and participate in PSBT construction, but it could not produce the required signature itself.

## 4. Explicit MWEB-input PSBT

A separate PSBT test used an explicitly selected MWEB input from `MWEB-TestWallet` and a transparent recipient in `MWEB-Receiver`.

Recorded transaction parameters:

- Input transaction: `a6dbc5b32a5cf852998e9e4e7f126fad131484bcd7759daf66cb7175eb00fccf`
- MWEB output identifier (`mweb_out`): `29b62de6c7b8f418492c8f4d97a898bd15b194441f9f8ad55357021eebf4d2ed`
- Input amount: `0.10000000 LTC`
- Transparent recipient amount: `0.09000000 LTC`
- MWEB change: `0.00997490 LTC`
- Fee: `0.00002510 LTC`
- PSBT version: 2; decoded counts: 1 input, 1 output, 1 kernel

`walletprocesspsbt` returned `complete:true`. `finalizepsbt` also returned `complete:true` and raw transaction hex. `testmempoolaccept` returned `allowed:true`, with TXID `9db19ffec5c56fdd1a8c7dff55bbd6bf5b2b65f39dbe024e9525d4ac73aa5a6a`, vsize 31, MWEB weight 22, and fee `0.00002510 LTC`.

**Evidence boundary:** This transaction was deliberately not broadcast. The result establishes PSBT construction, signing, finalization, and a positive `testmempoolaccept` policy check. It does not establish actual mempool admission or block confirmation for this transaction.

## 5. `simulaterawtransaction` observation

A raw transaction was constructed for simulation only using the reserved 0.05 LTC watch-only input and a 0.049 LTC output. It was not broadcast.

Reported results:

- In `MWEB-WatchOnly`, `simulaterawtransaction` returned `balance_change:-0.05000000 LTC`, including when `include_watchonly:false` was supplied.
- In `MWEB-TestWallet`, simulation of the same raw transaction returned `balance_change:-0.00100000 LTC`.
- `getbalance` remained unchanged in both wallets.

This wallet-dependent difference is recorded as an observation requiring further investigation. The reports do not establish its root cause or classify it as a confirmed defect.

## 6. Persistence and wallet state

The watch-only wallet's state was checked across wallet unload/load and a clean GUI shutdown/restart. The reserved UTXO and its balance persisted. The v4/v6 restart record also reports that `MWEB-WatchOnly` persisted with the reserved 0.05 LTC output and unchanged balance.

Persistence of wallet metadata and UTXO tracking does not imply signing capability.

## 7. Remaining coverage and limitations

The reports identify the following boundaries:

- A meaningful `sendall` test using a watch-only input was **not completed**. The earlier `MWEB-PubkeyWatch` wallet had an empty `listunspent` result, so there was no eligible input for a meaningful test.
- The reserved 0.05 LTC UTXO is not an eligible test input and must remain untouched.
- A future watch-only `sendall` test, if pursued, requires a new dedicated disposable Regtest UTXO in a controlled public-descriptor wallet.
- The descriptor import route and the expected semantics of `ismine`, `iswatchonly`, `spendable`, and related fields were not isolated sufficiently to establish a root cause.
- The `simulaterawtransaction` balance-change discrepancy remains an observation, not a confirmed defect.

## 8. Interpretation

The evidence supports these limited conclusions:

1. The descriptor-based wallet recognized and tracked the reserved UTXO.
2. The watch-only wallet could construct/process a PSBT but could not sign it without the corresponding private key.
3. A separate explicit MWEB-input PSBT was successfully constructed, signed, finalized, and accepted by `testmempoolaccept`, but was not broadcast.
4. RPC ownership/spendability classifications and simulation accounting produced observations that require further investigation.

Do not collapse `solvable:true`, `spendable:true`, `ismine:true`, `iswatchonly:false`, `private_keys_enabled:false`, and PSBT signing completion into a single concept. They represent distinct reported properties and capabilities.

No confirmed software defect is declared in these notes.

## 9. Safety and scope

- All transaction-level work described here was performed on local Regtest.
- No experimental transaction described here was broadcast to Mainnet or public Testnet.
- Do not spend, lock, unlock, finalize for broadcast, or otherwise consume the reserved outpoint `0bd9c9fca2926e6c2ee195ea17ee5a2960eef4cf515bef7b12e09fc9ab6247f9:0` (0.05 LTC) without explicit authorization.
- Keep PSBT construction, signing, finalization, `testmempoolaccept`, actual mempool admission, and block confirmation as separate evidence stages.

---

**End of PSBT and Watch-Only Technical Notes**
