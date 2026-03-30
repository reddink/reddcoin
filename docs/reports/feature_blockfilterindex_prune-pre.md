# feature_blockfilterindex_prune.py — Pre-Adaptation Analysis

## Overview
Tests blockfilterindex (BIP 157) in conjunction with block pruning. Validates that block filters remain accessible after pruning, and that proper errors are raised when the index falls behind pruned data.

- **Lines:** 68
- **Assertions:** 7 (3 assert_greater_than, 1 assert_equal, 1 assert_raises_rpc_error, 1 assert_start_raises_init_error, 1 sync_index wait)
- **Log entries:** 7

## Setup
- `setup_clean_chain = False` (default, uses cache with 200 blocks including genesis)
- `num_nodes = 1`
- `extra_args = [["-fastprune", "-prune=1", "-blockfilterindex=1"]]`
- No wallet requirement specified

## Test Cases

### Test 1: Access blockfilter with pruning enabled but no blocks pruned
- **Tests:** Blockfilter index works when pruning is enabled at height 200
- **Expected:** Filter data is non-empty

### Test 2: Generate blocks and sync index
- **Tests:** Generate 500 blocks (2 × 250) to reach height 700, sync blockfilter index
- **Expected:** Index synced to height 700

### Test 3: Prune and access tip blockfilter
- **Tests:** After pruning to height 400, tip blockfilter still accessible
- **Expected:** `pruneblockchain(400)` returns 248; filter data non-empty

### Test 4: Access pruned block's blockfilter
- **Tests:** Blockfilter of an already-pruned block (height 2) is still accessible
- **Expected:** Filter data non-empty

### Test 5: Restart without blockfilterindex
- **Tests:** Error when accessing blockfilters with index disabled
- **Expected:** RPC error "Index is not enabled for filtertype basic"

### Test 6: Prune below index best block
- **Tests:** Generate 1000 more blocks, prune below the index's last known block
- **Expected:** New prune height > previous prune height

### Test 7: Init error with stale index
- **Tests:** Node refuses to start with blockfilterindex when data has been pruned past the index
- **Expected:** Init error about index going beyond pruned data

### Test 8: Recovery with -reindex
- **Tests:** Node starts successfully with -reindex to rebuild the index
- **Expected:** Node starts

## Summary
- Total test cases: 8
- Total assertions: 7
- Bitcoin-specific assumptions requiring PoS adaptation:
  1. **`-prune=1` is fundamentally incompatible with ReddCoin** — PoS requires `-txindex=1` (auto-added by framework) for coinstake transaction lookups. Bitcoin Core does not allow simultaneous `-prune` and `-txindex`.
  2. **`generate()` calls** (250 + 250 + 1000 blocks) — would need PoS time management if pruning worked
  3. **Prune height assertions** — would differ under PoS block structure
