# rpc_getblockstats.py - ReddCoin PoS Adaptation

## Overview

Tests the `getblockstats` RPC which returns per-block statistics (fees, sizes, transaction counts, etc.).

## Root Cause

Two issues:

1. **Pre-recorded Bitcoin block data**: The original test loads blocks from `data/rpc_getblockstats.json` via `submitblock`. Bitcoin blocks have different serialization than ReddCoin PoS blocks (no nTime in transactions, no block signature), causing "Block decode failed" errors.

2. **Coinstake negative fee assertion**: `getblockstats` computes `txfee = tx_total_in - tx_total_out` for each transaction. Coinstake outputs exceed inputs (staking reward is added), producing a negative fee that fails the `MoneyRange(txfee)` assertion.

## C++ Fix Required

**File:** `src/rpc/blockchain.cpp` (line ~2130)

```cpp
// BEFORE:
if (tx->IsCoinBase()) {
    continue;
}

// AFTER:
if (tx->IsCoinBase() || tx->IsCoinStake()) {
    continue;
}
```

Coinstake is skipped like coinbase since both are block-creation infrastructure with no user-paid fee. This is a read-only RPC change with no consensus impact.

## Test Changes

### Use Test Cache Instead of Clean Chain

```python
# BEFORE:
self.setup_clean_chain = True

# AFTER:
self.setup_clean_chain = False  # Use cache with 199 blocks (90 PoW + 109 PoS)
```

### Generate PoS Block Data

The `generate_test_data` method starts from the cached chain (height 199) and generates 3 additional PoS blocks with user transactions, producing stats at heights 200-202.

### Regenerated JSON Data

`data/rpc_getblockstats.json` contains 203 ReddCoin blocks (genesis through height 202) with PoS block statistics. The `start_height` field is stored in JSON for portability.

## Running the Test

```bash
# Default: load blocks from JSON
python3 test/functional/rpc_getblockstats.py

# Regenerate test data
python3 test/functional/rpc_getblockstats.py --gen-test-data
```
