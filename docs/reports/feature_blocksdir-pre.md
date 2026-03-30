# feature_blocksdir.py — Pre-Adaptation Analysis

## Overview
Tests the `-blocksdir` option for storing block data in a custom directory. Validates error on nonexistent path, correct storage in custom path, and block index remaining in default datadir.

- **Lines:** 43
- **Assertions:** 4 (3 `assert` + 1 `assert_start_raises_init_error`)
- **Log entries:** 2

## Setup
- `setup_clean_chain = True`
- `num_nodes = 1`
- Requires wallet (`skip_if_no_wallet`)

## Test Cases

### Test 1: Default blocks directory location
- **Tests:** Blocks are stored in `<datadir>/regtest/blocks/` by default
- **Expected:** Directory exists; no `<datadir>/blocks/` at top level

### Test 2: Nonexistent blocksdir error
- **Tests:** Node refuses to start with nonexistent `-blocksdir` path
- **Expected:** Init error "Specified blocks directory does not exist"

### Test 3: Custom blocksdir with block generation
- **Tests:** With existing `-blocksdir`, blocks are stored in custom location
- **Method:** Start node with custom path, generate 10 blocks
- **Expected:** `blk00000.dat` in custom dir; block index in default datadir

## Summary
- Total test cases: 3
- Total assertions: 4
- Bitcoin-specific assumptions: `setup_clean_chain = True` generates only 10 PoW blocks (below height 89), so no PoS interaction. Wallet needed for `generatetoaddress`.
