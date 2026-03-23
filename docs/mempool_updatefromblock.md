# mempool_updatefromblock.py - ReddCoin PoS Adaptation

## Overview
Tests mempool descendant/ancestor information update when transactions are re-added from a disconnected block. Creates 100 transactions in a tournament graph structure, mines them in batches of 25, then invalidates all blocks to put all transactions back in the mempool. Verifies descendant/ancestor counts and sizes for each transaction. Single-node test, uses cache (`setup_clean_chain = False`). No CLI switches.

## Changes Made

### 1. Dynamic Coinbase UTXO Discovery (lines 118-128)
The original test used block 1's coinbase as the initial input (`getblockhash(1)`). In ReddCoin's cache, early coinbase UTXOs are consumed by coinstake during PoS block generation. Replaced with dynamic scanning of PoW blocks 70-88 to find an unspent coinbase UTXO via `gettxout`.

### 2. Fee Increase (line 25)
Increased default fee from `0.001` to `0.02` RDD. The tournament graph creates transactions with up to 99 inputs (tx[K] has K inputs from all previous transactions). The largest transactions have vsizes exceeding 10000 bytes, requiring fees above `0.01` RDD at ReddCoin's 100000 sat/kB minimum relay fee. A fee of `0.02` provides sufficient margin for all 100 transactions.

## Running the Test
```bash
python3 test/functional/mempool_updatefromblock.py
python3 test/functional/mempool_updatefromblock.py --legacy-wallet
python3 test/functional/mempool_updatefromblock.py --descriptors
```

## Iterations
3 iterations:
1. Added dynamic coinbase UTXO discovery — `min relay fee not met` (fee 0.001 too low)
2. Increased fee to 0.01 — still `min relay fee not met` for largest txs (1000013 < 1004700)
3. Increased fee to 0.02 — passes both wallet types
