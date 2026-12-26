# Operation Litecoin — Technical Testing Reports
Technical testing reports and findings for Litecoin Core v24.0.1-rc1
Independent community testing of Litecoin Core v24.0.1-rc1, organized as part of the Operation Litecoin initiative by LitVM.

## Overview

This repository contains technical testing reports, experimental results, and observations from testing Litecoin Core v24.0.1-rc1.

The objective is to document tested functionality, identify unexpected behavior, and provide useful technical feedback to support Litecoin Core development.

## Testing Environment

- **Litecoin Core:** v24.0.1-rc1
- **Operating System:** Windows 10 x64
- **Testing Environment:** Local Regtest
- **Hardware:** Intel Core i5-3320M, 8 GB RAM, NVIDIA GeForce 710M
- **Storage:** 512 GB SSD + 500 GB HDD

## Areas Covered

- Wallet functionality, backup, and restoration
- MimbleWimble Extension Block (MWEB) functionality
- Peg-in and peg-out operations
- Transparent and MWEB transactions
- `sendall` RPC testing
- PSBT generation, signing, and finalization
- Descriptor-based watch-only wallets
- Transaction validation and mempool acceptance
- Replace-by-Fee (RBF) testing
- Parent-child transaction replacement
- Wallet persistence after shutdown and restart

## Reports

### Final Report

- [Final Test Report — Word](Operation_Litecoin_Final_Test_Report.docx)
- [Final Test Report — Markdown](Operation_Litecoin_Final_Test_Report.md)

### Sequential Testing Reports

- [v1 — Initial Testing Report](Litecoin_Operation_Litecoin_Test_Report_v1.docx)
- [v1 — Markdown](Litecoin_Operation_Litecoin_Test_Report_v1.md)
- [v2 — Supplementary Testing Report](Litecoin_Operation_Litecoin_Test_Report_v2_Supplement.docx)
- [v2 — Markdown](Litecoin_Operation_Litecoin_Test_Report_v2_Supplement.md)
- [v3–v6 — Progress Reports](Progress-Reports/)

All transaction-level experiments documented here were conducted on a local Regtest environment.

No experimental transactions were broadcast to Litecoin Mainnet or a public test network.

Results should not be interpreted as confirmation of behavior on production networks.

## Findings and Limitations

Some unexpected behaviors and areas requiring further investigation were observed.

They are documented as testing observations and potential issues, not as confirmed bugs unless independently reproduced and verified.

## Disclaimer

This repository documents community testing results. It is not an official Litecoin Core repository and is not affiliated with or maintained by the Litecoin Core development team.

Campaign: [Operation Litecoin — LitVM](https://www.litvm.com/operation-litecoin)
