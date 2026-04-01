# feature_nulldummy.py — Pre-Adaptation Analysis

## Overview
Tests NULLDUMMY softfork via SegWit activation. 141 lines, 6 test cases.

## Key issues
- `-segwitheight=65` invalid in ReddCoin
- `block.solve()` for PoS blocks
- Coinbase outputs empty in PoS
- GBT includes mempool txs causing duplicates with manual tx appending
