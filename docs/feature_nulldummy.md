# feature_nulldummy.py - ReddCoin PoS Adaptation

## Status: COMPLETE

## Overview
Tests NULLDUMMY softfork (part of SegWit). Validates that non-NULLDUMMY transactions are rejected after activation.

## Changes Made

### Removed -segwitheight
ReddCoin uses BIP9 SegWit activation at height 432.

### Block generation restructured
Create test UTXOs at height 367, mature by 428, pre-activation tests at 429-430, advance to 432 for post-activation tests 4-6.

### Test UTXOs via sendtoaddress
PoS coinbase is empty. Created 50 RDD UTXOs via `createrawtransaction` + `fundrawtransaction` with `changePosition=1` to ensure output at vout 0.

### PoS block signing
Replaced `block.solve()` with `sign_block_with_coinstake_key()`.

### GBT template filtering
Strip mempool txs from GBT template before manually appending test txs (prevents duplicate inputs).

## Running the Test
```
python3 test/functional/feature_nulldummy.py
python3 test/functional/feature_nulldummy.py --legacy-wallet
python3 test/functional/feature_nulldummy.py --descriptors
```

## Iterations
5 — segwitheight removal, UTXO creation, vout positioning, GBT duplicate filtering, activation timing.
