# rpc_getblockfilter.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/rpc_getblockfilter.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies the `getblockfilter` RPC command, which returns BIP 157 compact block filters. It creates two short chains by disconnecting and reconnecting nodes, then checks that block filters can be retrieved for blocks on both the active chain and stale (orphaned) chain. It also tests error handling for unknown block hashes, undefined filter types, and nodes without the block filter index enabled.

## Changes Made

### 1. Add `skip_if_no_wallet()` Guard

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

Required because both `self.nodes[0].generate(3)` and `self.nodes[1].generate(4)` use the wallet for block generation. Without a loaded wallet, these calls fail with a "Method not found" error.

## Why No Other Changes Are Needed

### All Blocks Are PoW

The test uses `setup_clean_chain = True` and generates only 3-4 blocks per node, well below the PoS transition height of 90 (`nLastPowHeight = 89`). No PoS staking is involved.

### No Deterministic Hash Assertions

The test does not assert specific block hashes or filter values. It only checks that the returned filter is a valid hex string (`assert_is_hex_string`), which works identically for PoW and PoS blocks.

### No Fee or Transaction Sensitivity

The test only generates blocks and queries block filters. No transactions are created, so there are no fee rate concerns.

## Running the Test

```bash
python3 test/functional/rpc_getblockfilter.py
```
