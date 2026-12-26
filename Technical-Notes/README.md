# Technical Notes

This directory contains topic-based technical notes derived from the sequential Operation Litecoin testing reports.

These documents reorganize and explain specific testing results for easier technical review. They do not represent additional independent tests.

## Planned Documentation

1. **MWEB Testing Notes** — Activation, peg-in, peg-out, transaction behavior, and observed boundary conditions.
2. **Sendall RPC Notes** — Parameter coverage, input selection, fee configuration, and observed behavior.
3. **PSBT and Watch-Only Notes** — Descriptor-based wallets, PSBT construction, signing, finalization, and watch-only observations.
4. **RBF Testing Notes** — Opt-in replacement, wallet RPC behavior, and parent-child transaction replacement.

## Evidence and Scope

All transaction-level experiments described in these notes were conducted in a local Litecoin Core Regtest environment.

The notes distinguish successful tests, unsuccessful attempts, inconclusive results, and observations requiring further investigation.

No observation should be interpreted as a confirmed software defect unless independently established.

For the complete chronological testing record, see the `Progress-Reports` directory and the Final Test Report in the repository root.
