# feature_fee_estimation.py — Pre-Adaptation Analysis

## Overview
Tests fee estimation across 3 nodes with different block sizes. Creates ~100 txs per block with random fees, mines 40+ blocks, checks estimates.

- **Lines:** 288
- **Nodes:** 3 (node0: splitting, node1: 68k weight, node2: 32k weight stingy)

## Key Bitcoin-specific assumptions
1. Min relay fee `0.00001` BTC → ReddCoin `0.001` RDD (100x)
2. Split fee `0.00001000` → `0.00100000`
3. Mempool sync with trickle relay delay
4. Mocktime synchronization across nodes
