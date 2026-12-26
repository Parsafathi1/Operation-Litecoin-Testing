# RBF Technical Notes

## 1. Scope and evidence base

These notes consolidate the Replace-by-Fee (RBF) results recorded in Operation Litecoin reports v4, v5 and v6. They reorganize existing evidence; they do not claim additional testing.

**Environment:** Litecoin Core `v24.0.1-rc1`, Windows 10 x64, isolated local Regtest, data directory `E:\LitecoinRegtest-MWEB`. The Parent/Child replacement tests used a node launched with `-mempoolreplacement=1`.

No experimental transaction described here was broadcast to Litecoin Mainnet or a public Testnet.

## 2. Simple opt-in RBF replacement

The initial simple RBF test created an opt-in replaceable transaction:

- Original TXID: `d6ae0d4ca32aec99586bce689334be3b46c2016ca856d441fb923e02981f5da8`
- Original fee: `0.00001820 LTC`
- Virtual size: 177
- `bip125-replaceable`: `true`

The first `bumpfee` attempt, using fee rate 15, was rejected because the proposed total fee was below the calculated requirement:

- Proposed fee: `0.00002655 LTC`
- Required fee: `0.00002705 LTC`

A subsequent attempt using fee rate 17 constructed a replacement:

- Replacement TXID: `0d1c7265b112a6598628ccbd0bff69558f8628b156ab8c9624c1c5abdd8b8b76`
- Replacement fee: `0.00004692 LTC`

At that point the node had `enablerbf:false`, so the replacement was not in the mempool. The node was restarted with `-mempoolreplacement=1`. After restart, `getmempoolinfo` reported `enablerbf:true`; `getrawmempool` contained the replacement, and wallet records linked the original and replacement through `replaced_by_txid` and `replaces_txid`.

**Result:** Simple opt-in RBF replacement was successfully verified in local Regtest after enabling mempool replacement. The initial rejection was a fee-calculation shortfall; the later non-admission was associated with the node's RBF setting.

## 3. Parent/Child RBF test objective

The Parent/Child test was designed to distinguish two separate behaviors:

1. The wallet RPC's ability or willingness to construct a replacement using `bumpfee`.
2. The mempool's policy when a manually constructed transaction conflicts with a Parent that has an unconfirmed Child.

A `bumpfee` error alone cannot establish the mempool's independent replacement policy.

## 4. Parent and Child transactions

### Parent

The Parent transaction sent `0.02000000 LTC` to the receiver address:

`rltc1q033jauce4z4h0cetcjrp5teyd2n9lgm3x8gy2h`

- Parent TXID: `07d895e1ef9ed6ed39acdc7e8e95cb55adea5b834b9a99f735d8514987e73f9e`
- Recipient output: vout `1`
- Original input: `9ac53044a25ac954299d27be8ac148c7307048b7476ff0d817bcf28b6e135e45:1`

### Child

The Child spent the Parent's vout 1, using sequence `4294967293` (`0xfffffffd`) and `replaceable:true`.

- Child TXID: `98568da0f82e75d3bdda9c8e7aa9885ee6354df5ef418a29721b1c03eca18e6b`
- Child output: `0.01990000 LTC`
- Child fee: `0.00010000 LTC`
- Destination: `rltc1qp2dgmn6s85cl7effeek2uz7ykzvve65eqy2e65`

`signrawtransactionwithwallet` returned `complete:true`, and the signed Child was broadcast to the local Regtest mempool.

## 5. Mempool evidence before replacement

`getmempoolentry` for the Parent reported:

- `descendantcount`: 2
- `descendantsize`: 251
- `ancestorcount`: 1
- `fees.base`: `0.00001410 LTC`
- `fees.descendant`: `0.00011410 LTC`
- `spentby`: the Child TXID
- `bip125-replaceable`: `true`

This confirms that the Parent and Child were both in the mempool and that the Child spent an output of the Parent.

## 6. Wallet RPC `bumpfee` result

The following call was made in `MWEB-TestWallet`:

```text
bumpfee "07d895e1ef9ed6ed39acdc7e8e95cb55adea5b834b9a99f735d8514987e73f9e" "{\"fee_rate\":20}"
```

The RPC returned:

```text
Transaction has descendants in the wallet (code -8)
```

**Interpretation:** In this wallet/test configuration, `bumpfee` refused to construct a replacement because the Parent had descendants in the wallet. This is a Wallet RPC result. It does not prove that the mempool would reject a manually constructed replacement.

## 7. Manual Parent replacement and mempool result

A replacement was manually constructed using the same original Parent input and the same `0.02000000 LTC` recipient output. The replacement change output was `0.02980000 LTC` to:

`rltc1qussv96vptsl6fgspf9v2vkck0fv7r78d42324l`

- Replacement TXID: `06e57a37c4e5297be976154c191c9c0cce5a9dd5b88fc014b66450957e0d1b9b`
- `signrawtransactionwithwallet`: `complete:true`
- `sendrawtransaction`: accepted and returned the replacement TXID.

After submission, `getrawmempool` contained the replacement and the unrelated earlier simple-RBF replacement. Neither the original Parent nor the Child remained in the mempool. Subsequent `getmempoolentry` calls for both original transactions returned:

```text
Transaction not in mempool (code -5)
```

### Fee arithmetic correction

The actual original Parent input amount was `0.04995800 LTC`, not the provisional `0.05000000 LTC` assumption used in an earlier calculation.

Replacement outputs:

- Recipient: `0.02000000 LTC`
- Change: `0.02980000 LTC`
- Total outputs: `0.04980000 LTC`

Therefore:

`0.04995800 - 0.04980000 = 0.00015800 LTC`

The actual replacement fee was **`0.00015800 LTC`**.

The Parent fee was `0.00001410 LTC`; the Child fee was `0.00010000 LTC`; combined evicted-package fees were `0.00011410 LTC`. The replacement fee exceeded that combined amount by `0.00004390 LTC`.

**Result:** In this local Regtest configuration, the mempool accepted the manually constructed replacement and evicted both the unconfirmed Parent and its Child. This is distinct from the wallet RPC's `bumpfee` refusal.

## 8. Conclusions

The tests support the following bounded conclusions:

1. Simple opt-in RBF replacement was verified after mempool replacement was enabled.
2. A `bumpfee` call on the Parent with a wallet-recognized unconfirmed Child returned error `-8`.
3. The Wallet RPC refusal did not prevent a manually constructed conflicting Parent replacement from being accepted by the local Regtest mempool.
4. In the tested Parent/Child case, acceptance of the replacement was accompanied by eviction of both the original Parent and its Child.
5. The corrected manual replacement fee is `0.00015800 LTC`, calculated from the actual `0.04995800 LTC` input.

These results are specific to the tested Litecoin Core version, local Regtest configuration and node policy. They should not be generalized to Mainnet relay, propagation, miner behavior, or other node configurations.

## 9. Evidence boundaries and limitations

- The tests were performed on local Regtest only.
- Mempool acceptance in this local node does not establish propagation or acceptance by other nodes.
- The `bumpfee` wallet error and manual mempool replacement are separate observations and should not be conflated.
- No consensus defect or confirmed software bug is declared by these notes.
- The test does not establish behavior under every possible descendant-package, fee, or replacement-policy configuration.

## 10. Test scope statement

All transaction-level experiments described in this document were conducted on a local Litecoin Core Regtest environment. No experimental transaction was broadcast to Litecoin Mainnet or a public Testnet.

**End of RBF Technical Notes**
