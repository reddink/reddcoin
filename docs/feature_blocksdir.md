# feature_blocksdir.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/feature_blocksdir.py` (blocksdir option test) for ReddCoin.

## What the Test Does

1. Starts a node and verifies blocks directory is in the default location
2. Stops the node, wipes its datadir, and tries to start with a nonexistent `-blocksdir` (expects init error)
3. Creates the directory and starts the node with `-blocksdir`
4. Generates 10 blocks and verifies block data files are in the custom directory

## Changes Made

### 1. Add `skip_if_no_wallet()` Guard

ReddCoin's `generate()` requires a loaded wallet for block creation.

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

### 2. Re-initialize Wallet After Restart

The test wipes the node's datadir and restarts with a custom blocksdir. After restart, the wallet must be re-initialized before calling `generatetoaddress`.

```python
self.start_node(0, ["-blocksdir=" + blocksdir_path])
self.init_wallet(0)  # Re-import deterministic key after datadir wipe
```

## No PoS Impact

The test only generates 10 blocks (all PoW, well below the PoS transition at height 90). No PoS-specific adaptations are required.

## Duration

~2 seconds.
