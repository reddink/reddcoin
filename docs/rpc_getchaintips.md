# rpc_getchaintips.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/rpc_getchaintips.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies the `getchaintips` RPC command, which reports all known chain tips after network splits and joins. It starts with the pre-generated test cache, creates a network split between two groups of nodes, mines blocks of different lengths on each side, then reconnects the network and verifies that `getchaintips` correctly reports both the active chain and the stale fork.

## Changes Made

### 1. Add `skip_if_no_wallet()` Guard

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

Required because `node.generate()` uses the wallet for block generation.

### 2. Height Assertions Changed from 200/210/220 to 199/209/219

```python
# Original (Bitcoin Core):
assert_equal(tips[0]['height'], 200)
assert_equal(shortTip['height'], 210)
assert_equal(longTip['height'], 220)

# Adapted (ReddCoin):
assert_equal(tips[0]['height'], 199)
assert_equal(shortTip['height'], 209)
assert_equal(longTip['height'], 219)
```

**Why**: The ReddCoin test cache produces 199 blocks (90 PoW + 109 PoS), not 200 as in Bitcoin Core. The initial chain height is 199, so after generating 10 and 20 additional blocks on the split network, the heights become 209 and 219 respectively.

### 3. Changed `generatetoaddress()` to `generate()` for Automatic PoS Mocktime Advancement

```python
# Original (Bitcoin Core):
self.nodes[0].generatetoaddress(10, ...)
self.nodes[2].generatetoaddress(20, ...)

# Adapted (ReddCoin):
self.nodes[0].generate(10)
self.nodes[2].generate(20)
```

**Why**: The test uses the cache (199 blocks), so all new blocks are PoS blocks (above height 89). The `node.generate()` method in the ReddCoin test framework automatically advances mocktime by 60 seconds before each block, which is essential for PoS block generation. Using `generatetoaddress()` directly does not advance mocktime, so PoS staking would fail because the coinstake search time would not progress.

## Running the Test

```bash
python3 test/functional/rpc_getchaintips.py
```

## Related Files

- `test/functional/test_framework/test_node.py`: `generate()` method with automatic mocktime advancement
