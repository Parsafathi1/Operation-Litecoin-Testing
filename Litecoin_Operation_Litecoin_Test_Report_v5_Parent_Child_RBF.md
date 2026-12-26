# Litecoin Core v24.0.1-rc1 — Operation Litecoin
## Supplementary Testing Addendum v5 — Parent/Child RBF Conflict

**Status:** Interim technical record; testing continues.  
**Software:** Litecoin Core `v24.0.1-rc1`  
**Environment:** Windows 10 x64; isolated Regtest only; data directory `E:\LitecoinRegtest-MWEB`  
**Wallets:** `MWEB-TestWallet`, `MWEB-Receiver`  
**RBF policy:** node launched with `-mempoolreplacement=1`

> All transactions described here were created and tested only in the local Regtest environment. No Mainnet or public Testnet broadcast occurred.

## 1. Test objective

Determine the behavior of `bumpfee` when an opt-in RBF parent transaction has an unconfirmed child spending one of its outputs. Distinguish wallet-level restrictions from mempool replacement policy.

## 2. Parent transaction

From `MWEB-TestWallet`, sent `0.02000000 LTC` to the `MWEB-Receiver` address:

`rltc1q033jauce4z4h0cetcjrp5teyd2n9lgm3x8gy2h`

Command used:

```text
sendtoaddress "rltc1q033jauce4z4h0cetcjrp5teyd2n9lgm3x8gy2h" 0.02 "" "RBF-Parent-Test" false true null "unset" null 10 true
```

Parent TXID:

`07d895e1ef9ed6ed39acdc7e8e95cb55adea5b834b9a99f735d8514987e73f9e`

In `MWEB-Receiver`, `listunspent 0 9999999` showed the parent output:

- `vout`: 1
- amount: `0.02000000 LTC`
- confirmations: 0
- `spendable:true`
- `safe:false`
- address: `rltc1q033jauce4z4h0cetcjrp5teyd2n9lgm3x8gy2h`

The same list also contained an older, unrelated RBF test output (`0d1c7265...:0`, 0.01 LTC). That output was not used in this Parent/Child test.

## 3. Child transaction construction and broadcast

A destination address previously generated in `MWEB-TestWallet` was used:

`rltc1qp2dgmn6s85cl7effeek2uz7ykzvve65eqy2e65`

In `MWEB-Receiver`, `help createrawtransaction` confirmed that transparent inputs accept explicit `txid`, `vout`, and `sequence`; `replaceable` is an optional fourth argument.

The raw Child was constructed with the Parent's exact outpoint (`vout:1`), sequence `4294967293` (`0xfffffffd`), output amount `0.01990000 LTC`, locktime 0, and `replaceable:true`:

```text
createrawtransaction "[{\"txid\":\"07d895e1ef9ed6ed39acdc7e8e95cb55adea5b834b9a99f735d8514987e73f9e\",\"vout\":1,\"sequence\":4294967293}]" "[{\"rltc1qp2dgmn6s85cl7effeek2uz7ykzvve65eqy2e65\":0.0199}]" 0 true
```

`signrawtransactionwithwallet` returned `complete:true`.

The signed transaction was broadcast with `sendrawtransaction` to the local Regtest mempool. Child TXID:

`98568da0f82e75d3bdda9c8e7aa9885ee6354df5ef418a29721b1c03eca18e6b`

## 4. Mempool evidence for the Parent/Child relationship

`getmempoolentry` for the Parent returned:

- `vsize`: 141
- `weight`: 561
- `descendantcount`: 2
- `descendantsize`: 251
- `ancestorcount`: 1
- `fees.base`: `0.00001410 LTC`
- `fees.descendant`: `0.00011410 LTC`
- `spentby`: Child TXID `98568da0f82e75d3bdda9c8e7aa9885ee6354df5ef418a29721b1c03eca18e6b`
- `bip125-replaceable`: true

This confirms that the Parent was in the mempool and that the Child spent an output of the Parent. The descendant count of 2 represents the Parent plus its Child.

## 5. `bumpfee` attempt and observed result

In `MWEB-TestWallet`, the following command was executed:

```text
bumpfee "07d895e1ef9ed6ed39acdc7e8e95cb55adea5b834b9a99f735d8514987e73f9e" "{\"fee_rate\":20}"
```

The RPC returned:

```text
Transaction has descendants in the wallet (code -8)
```

### Conclusion — wallet-level result

`bumpfee` refused to construct a replacement because the wallet recognized descendants of the Parent. The observed error is explicitly a Wallet RPC error. It establishes the wallet-level restriction for this test configuration.

**It does not, by itself, establish the mempool's independent policy for a manually constructed replacement that conflicts with a Parent having an unconfirmed Child.** That is the next test.

## 6. Next test

Inspect the original Parent transaction's decoded inputs and outputs using `getrawtransaction "<parent_txid>" true`. If the original input and its sequence are available, construct and sign a replacement spending the same original input, with a higher absolute fee, then submit it to the local Regtest mempool. Record whether the mempool accepts it and what happens to both the Parent and Child. Do not infer the mempool result from the `bumpfee` wallet error.

## 7. Remaining test coverage — practical estimate

The current Parent/Child test has completed its wallet-level phase. The remaining high-value local Regtest work is approximately:

1. **Manual Parent replacement with a Child present** — one focused experiment; this completes the current test objective by separating mempool policy from Wallet RPC behavior.
2. **Watch-only `sendall` with a dedicated test input** — one setup plus one sendall experiment. Do not touch the reserved Watch-only UTXO `0bd9c9fca2926e6c2ee195ea17ee5a2960eef4cf515bef7b12e09fc9ab6247f9:0` (0.05 LTC).
3. **Redesigned locked-UTXO `sendall` comparison** — one controlled experiment only if a materially different setup can isolate the lock effect; the earlier attempt was inconclusive and should not simply be repeated.

These are three remaining focused local test areas, not a guarantee that each will require only one command. Mainnet/public Testnet synchronization and prolonged stability testing are broader optional phases, not part of the remaining Regtest checklist. The previously completed wallet, MWEB, PSBT, restart-persistence, and basic RBF tests should not be repeated without a specific evidence gap.
