# feature_segwit.py — Pre-Adaptation Analysis

## Overview
Tests the SegWit changeover logic — pre-activation and post-activation behavior across 3 nodes. Validates witness transaction mining, GBT template rules, balance tracking, address generation, signing, and serialization.

- **Lines:** 651
- **Assertions:** ~100+
- **Log entries:** ~20

## Setup
- `setup_clean_chain = True`
- `num_nodes = 3`
- `-segwitheight=432` (invalid in ReddCoin — uses BIP9)
- `-acceptnonstdtxn=1`, `-rpcserialversion=0/1`, `-addresstype=legacy`
- Requires wallet

## Key Bitcoin-Specific Assumptions
1. `-segwitheight=432` param (doesn't exist in ReddCoin)
2. 50 BTC block subsidy in `find_spendable_utxo(50)`, `Decimal("49.999")`, `Decimal("49.998")`
3. Balance checks: `balance_presetup - 60 * 50 + 20 * Decimal("49.999") + 50`
4. `success_mine` asserts block has 2 txs (PoS has 3: coinbase + coinstake + user_tx)
5. `skip_mine` asserts block has 1 tx (PoS has 2: coinbase + coinstake)
6. GBT template checks for sizelimit/weightlimit/sigoplimit
7. Block height 161 from clean chain (crosses PoW→PoS at 89)
8. Exact fee calculations in balance assertions

## Summary
- Extremely complex adaptation requiring changes throughout
- ~100+ assertions, many with hardcoded Bitcoin amounts
- 3-node topology with complex sync patterns
