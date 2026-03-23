# mempool_limit.py - ReddCoin PoS Adaptation

## Overview
Tests mempool eviction when the pool reaches its size limit (5MB). Creates 91 confirmed UTXOs, sends a low-fee transaction, then floods the mempool with 90 large high-fee transactions to trigger eviction. Verifies the low-fee tx is evicted and that subsequent low-fee transactions are rejected. Single-node test, uses cache (`setup_clean_chain = False`). No CLI switches.

## Changes Made

### 1. Minimum Relay Fee (lines 31-32, 60)
ReddCoin's `DEFAULT_MIN_RELAY_TX_FEE` is 100000 sat/kB (0.001 RDD), 100x Bitcoin's 1000 sat/kB (0.00001 BTC). Updated all `minrelaytxfee`/`mempoolminfee` assertions from `Decimal('0.00001000')` to `Decimal('0.00100000')`.

### 2. Use Cache Instead of Clean Chain (line 14)
Changed `setup_clean_chain = True` to `False`. With clean chain, `create_confirmed_utxos` generates ~146 blocks from genesis. PoS (blocks 90+) consumes UTXOs via coinstake faster than new ones mature (`nCoinbaseMaturity = 60`), leaving too few spendable UTXOs for the test. The cache provides abundant mature UTXOs from 199 pre-generated blocks.

## Running the Test
```bash
python3 test/functional/mempool_limit.py
python3 test/functional/mempool_limit.py --legacy-wallet
python3 test/functional/mempool_limit.py --descriptors
```

## Iterations
2 iterations:
1. Updated minrelaytxfee assertions from 0.00001 to 0.001 — `pop from empty list` (insufficient mature UTXOs with clean chain + PoS coinstake consumption)
2. Switched to cache (`setup_clean_chain = False`) — passes both wallet types
