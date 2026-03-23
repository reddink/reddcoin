# mining_prioritisetransaction.py - ReddCoin PoS Adaptation

## Overview
Tests the `prioritisetransaction` RPC: parameter validation, transaction priority affecting mining order, de-prioritization keeping transactions in mempool, free transaction acceptance via prioritization, and getblocktemplate template changes. Uses 2 nodes, creates batches of large transactions and verifies mining order respects priority adjustments.

## Changes Made

### 1. Use Cache Instead of Clean Chain (line 14)
Changed `setup_clean_chain = True` to `False`. Starting from genesis with `setup_clean_chain = True` causes all PoW coinbase UTXOs to be consumed by coinstake during PoS block generation (blocks 90+), leaving `listunspent()` empty and crashing `create_confirmed_utxos`.

### 2. Reduced UTXO Count (line 48)
Reduced `utxo_count` from 90 to 60. With 90 UTXOs, `create_confirmed_utxos` generates 146 blocks, consuming most stakeable coins. After creating 90 big transactions (using all 90 UTXOs), the wallet had insufficient coins for staking during the mining loop. With 60 UTXOs (3 batches of 20), each batch still exceeds `MAX_BLOCK_BASE_SIZE` (~20 × 66KB = 1.3MB > 1MB) while leaving more coins available for staking.

### 3. Mocktime for getblocktemplate (lines 145-152)
Replaced `int(time.time())` with `advance_time_for_pos()` and the node's tracked mocktime. The original code jumped mocktime to real time (2026) from chain time (~2022), which could confuse PoS coinstake calculations. Now uses `advance_time_for_pos` to advance mocktime incrementally from the current chain time, with explicit `node.mocktime` tracking.

### 4. Removed Unused Import
Removed `import time` since the mocktime section no longer uses `time.time()`.

## Running the Test
```bash
python3 test/functional/mining_prioritisetransaction.py
python3 test/functional/mining_prioritisetransaction.py --legacy-wallet
python3 test/functional/mining_prioritisetransaction.py --descriptors
```

## Iterations
2 iterations:
1. Switched to cache (`setup_clean_chain = False`) — legacy passes, descriptors fails with "no valid coinstake found" at height 347
2. Reduced `utxo_count` from 90 to 60, fixed getblocktemplate mocktime — passes both wallet types
