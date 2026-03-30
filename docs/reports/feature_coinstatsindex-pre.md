# feature_coinstatsindex.py — Pre-Adaptation Analysis

## Overview
Tests the coinstatsindex (`-coinstatsindex`) which tracks UTXO set statistics. Verifies that `gettxoutsetinfo()` returns consistent data between a node with the index and one without. Also tests reorg handling and index persistence across restarts.

- **Lines:** 315
- **Assertions:** ~30+
- **Log entries:** 7

## Setup
- `setup_clean_chain = True`
- `num_nodes = 2` (node 0 without index, node 1 with `-coinstatsindex`)
- Requires wallet

## Test Cases

### _test_coin_stats_index
- Generates blocks, creates transactions, checks UTXO stats
- **All amounts hardcoded for Bitcoin's 50 BTC block subsidy**
- Heights 102, 108, 109 assume COINBASE_MATURITY=100
- Uses `create_block()` + `solve()` at height 109 for custom coinbase
- `block_sanity_check()` uses `block_subsidy = 50`
- Custom coinbase with `nValue=35` (partial subsidy claim)

### _test_use_index_option
- Tests `use_index=False` option
- Depends on heights from previous test

### _test_reorg_index
- Tests index handles reorgs correctly
- Uses `invalidateblock`/`reconsiderblock`
- Uses `generatetoaddress()` and `generate()`

### _test_index_rejects_hash_serialized
- Tests hash_serialized_2 rejection
- Uses height 111 (depends on previous test state)

## Summary
- Total test cases: 4 main test methods
- Bitcoin-specific assumptions:
  1. COINBASE_MATURITY=100 → ReddCoin uses 60
  2. Fixed 50 BTC block subsidy → ReddCoin uses interest-based PoS rewards
  3. Exact fee amounts in assertions → fees differ (100x relay fee)
  4. `create_block()` + `solve()` at height 109 → PoS territory
  5. `create_coinbase(109, nValue=35)` → PoS has empty coinbase
  6. All block_info amount assertions are Bitcoin-specific
