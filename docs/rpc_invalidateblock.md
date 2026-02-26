# rpc_invalidateblock.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/rpc_invalidateblock.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies the `invalidateblock` and `reconsiderblock` RPC commands for chain reorganization. It uses three disconnected nodes to create competing chains of different lengths, connects them to trigger reorgs, and then tests various invalidation and reconsideration scenarios. This includes verifying that `invalidateblock` causes the node to revert to its original chain, that reconsidering a descendant also reconsiders its ancestors, and that reconsidering a parent also reconsiders its descendants.

## Changes Made

### 1. Add `skip_if_no_wallet()` Guard

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

Required because `generatetoaddress()` uses the wallet for block generation. Without a loaded wallet, the generation calls fail.

## Why No Other Changes Are Needed

### All Blocks Are PoW

The test uses `setup_clean_chain = True` and generates at most ~24 blocks per node (the highest is node 1 with 4 + 10 + 10 = 24 blocks). All blocks are well below `nLastPowHeight = 89`, so no PoS staking is involved and `generatetoaddress()` works without mocktime advancement.

### Uses `generatetoaddress()` Appropriately

Since all blocks are PoW, `generatetoaddress()` (which does not advance mocktime) works correctly. There is no need to switch to `generate()`.

### No Transaction or Fee Sensitivity

The test only generates blocks and manipulates chain state via `invalidateblock`/`reconsiderblock`. No user transactions are created, so there are no fee rate concerns.

### No Deterministic Hash Assertions

The test compares block hashes between nodes (relative comparisons) rather than asserting specific hardcoded hash values, so PoW nonce differences do not affect the test.

## Running the Test

```bash
python3 test/functional/rpc_invalidateblock.py
```
