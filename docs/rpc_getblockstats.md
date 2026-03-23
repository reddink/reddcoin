# rpc_getblockstats.py - ReddCoin PoS Adaptation

## Overview
Tests the `getblockstats` RPC which returns per-block statistics (fees, sizes, transaction counts, etc.). Generates 3 PoS blocks (one with 1 user tx, one with 3 user txs, one empty), captures their stats, and verifies all statistics match expected values. Also tests error handling for invalid parameters. Single-node test, uses cache (`setup_clean_chain = False`). CLI switches: `--gen-test-data` (regenerate reference JSON).

## Changes Made

### 1. C++ Fix: Skip Coinstake in Fee Calculation (src/rpc/blockchain.cpp)
`getblockstats` computes `txfee = tx_total_in - tx_total_out` for each transaction. Coinstake outputs exceed inputs (staking reward is added), producing a negative fee that fails the `MoneyRange(txfee)` assertion. Fixed by skipping coinstake like coinbase since both are block-creation infrastructure with no user-paid fee.

### 2. Use Test Cache Instead of Clean Chain
Changed from `setup_clean_chain = True` to `False`. Uses the 199-block cache (90 PoW + 109 PoS) so blocks generated are PoS.

### 3. Generate PoS Block Data
The `generate_test_data` method starts from the cached chain (height 199) and generates 3 additional PoS blocks with user transactions, producing stats at heights 200-202.

### 4. Regenerated JSON Data (data/rpc_getblockstats.json)
The JSON test data file contains serialized blocks and their expected `getblockstats` output. Must be regenerated when the cache changes, since PoS blocks contain coinstake transactions referencing specific cache UTXOs. Regenerate with `--gen-test-data`.

## Running the Test
```bash
python3 test/functional/rpc_getblockstats.py
python3 test/functional/rpc_getblockstats.py --legacy-wallet
python3 test/functional/rpc_getblockstats.py --descriptors
python3 test/functional/rpc_getblockstats.py --gen-test-data  # regenerate reference data
```

## Iterations
Previous adaptation: C++ fix for coinstake fee assertion, cache usage, PoS block generation.
This run: 1 iteration — stale JSON test data (blocks from old cache had invalid coinstake UTXOs). Regenerated with `--gen-test-data` — all combinations pass.
