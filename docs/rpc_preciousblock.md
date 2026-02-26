# rpc_preciousblock.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/rpc_preciousblock.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies the `preciousblock` RPC command, which allows manually preferring a specific chain tip without adding work. It creates three disconnected nodes, builds competing chains of equal work, syncs them via RPC (using `submitblock`), and then uses `preciousblock` to switch between competing tips. It also verifies that `preciousblock` cannot override a chain with strictly more work.

## Changes Made

### 1. Add `skip_if_no_wallet()` Guard

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

Required because `generatetoaddress()` uses the wallet for block generation. Without a loaded wallet, the generation calls fail.

## Why No Other Changes Are Needed

### All Blocks Are PoW

The test uses `setup_clean_chain = True` and generates at most 6 blocks per node. All blocks are well below `nLastPowHeight = 89`, so no PoS staking is involved.

### Uses `generatetoaddress()` Appropriately

Since all blocks are PoW, `generatetoaddress()` works correctly without mocktime advancement.

### Syncs Blocks via RPC, Not P2P

The test uses a custom `node_sync_via_rpc()` function that copies blocks between nodes using `getblock` and `submitblock` rather than relying on P2P relay. This avoids any mocktime-related P2P disconnection issues.

### No Deterministic Hash Assertions

The test compares block hashes between nodes (relative comparisons) rather than asserting specific hardcoded values, so PoW nonce differences do not affect correctness.

## Running the Test

```bash
python3 test/functional/rpc_preciousblock.py
```
