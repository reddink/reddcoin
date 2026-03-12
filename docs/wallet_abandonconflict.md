# wallet_abandonconflict.py - ReddCoin PoS Adaptation

## Overview
Tests the `abandontransaction` RPC which marks transactions and their in-wallet descendants as abandoned, allowing inputs to be respent. Validates the full lifecycle: create tx chain → evict from mempool → abandon → re-accept → double-spend conflict.

## Changes Made

### 1. Balance Assertion with PoS Coinstake Shift
**Problem**: After `generate(1)` confirms transactions, the balance assertion expected only fee loss (`balance - newbalance < 0.01`). In PoS, `generate()` consumes a large UTXO for staking, moving it from trusted to immature balance. This caused a ~135 million RDD apparent loss in trusted balance.

**Solution**: Track total balance (trusted + immature) before and after `generate()`. The coinstake shifts funds between categories but doesn't lose them. The assertion now checks that `(trusted + immature)` only decreased by transaction fees.

```python
# Before generate
immature_baseline = node.getbalances()['mine']['immature']
# ... generate(1) ...
new_immature = node.getbalances()['mine']['immature']
total_before = balance + immature_baseline
total_after = newbalance + new_immature
assert total_before - total_after < Decimal("0.01")
```

### Prior Adaptations (already in place)
The test had already been partially adapted:
- Higher minimum relay fee (`-minrelaytxfee=0.001`)
- Whitelist for both nodes (`-whitelist=127.0.0.1`)
- Adjusted transaction amounts for ReddCoin fees (14.998, 24.996, 24.994, 9.998)
- Coinstake maturation tracking at the double-spend section (lines 169-180)

## Running the Test
```bash
python3 test/functional/wallet_abandonconflict.py
python3 test/functional/wallet_abandonconflict.py --legacy-wallet
python3 test/functional/wallet_abandonconflict.py --descriptors
```

## Iterations
1 iteration: Fixed the balance assertion to use total (trusted + immature) to account for PoS coinstake UTXO consumption during block generation.
