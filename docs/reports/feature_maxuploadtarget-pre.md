# feature_maxuploadtarget.py — Pre-Adaptation Analysis

## Overview
Tests the `-maxuploadtarget` option that limits a node's upload bandwidth for serving historical blocks to peers. The test verifies three key behaviors: old block requests are rejected after the target is reached, recent block requests are always served, and upload counters reset after 24 hours. Also tests that whitelisted peers with `download` permission bypass the limit.

- **Lines:** 167
- **Assertions:** ~1060 (5 unique `assert_equal` + ~1055 in loops + 2 `wait_for_disconnect`)
- **Log entries:** 6

## Setup
- `setup_clean_chain = True` — starts from genesis
- `num_nodes = 1`
- `extra_args`: `-maxuploadtarget=800`, `-acceptnonstdtxn=1`, `-peertimeout=9999`
- `supports_cli = False`
- Requires wallet (`skip_if_no_wallet`)
- Uses `utxo_cache` for UTXO tracking across `mine_large_block` calls
- Mocktime set to 2 weeks in the past before any block generation

## Test Cases

### Test 1: Old block requests exhaust upload target → peer disconnected
- **Lines:** 90–111
- **Tests:** When `-maxuploadtarget` is set to 800MB and a peer repeatedly requests an old (>1 week) large block, the peer should be disconnected once the daily upload allowance is exhausted.
- **Method:**
  1. Sets mocktime to 2 weeks ago
  2. Generates 130 blocks, mines a large block (~1MB)
  3. Advances time to 2 days ago, mines another large block
  4. Peer 0 repeatedly requests the old large block via `getdata`
  5. Calculates max requests: `(800MB - 576MB_buffer) / old_block_size ≈ 235`
  6. After ~235 successful requests + 3 more, peer is disconnected
- **Expected:** Peer 0 disconnected; peer count drops from 3 to 2
- **Dependencies:** Requires large block to have been mined in the "old" timeframe

### Test 2: Recent block requests always succeed
- **Lines:** 113–121
- **Tests:** Requesting a recent block (mined 2 days ago, within 1-week window) should succeed indefinitely even after the upload target is exceeded.
- **Method:** Peer 1 requests the "new" large block 800 times
- **Expected:** All 800 requests succeed; peer remains connected
- **Dependencies:** Upload target already exhausted from Test 1

### Test 3: Old block request after target exceeded → disconnect
- **Lines:** 123–129
- **Tests:** A peer that was serving recent blocks gets disconnected if it requests an old block while the upload target is exceeded.
- **Method:** Peer 1 (which successfully downloaded new blocks) requests the old block
- **Expected:** Peer 1 disconnected; peer count drops to 1
- **Dependencies:** Peer 1 still connected from Test 2

### Test 4: Counter reset after 24 hours
- **Lines:** 131–140
- **Tests:** Upload counters reset after 24 hours, allowing old blocks to be served again.
- **Method:**
  1. Advance mocktime to current real time (was 2 days ago → now)
  2. Peer 2 requests the old block
- **Expected:** Request succeeds; `block_receive_map` count = 1
- **Dependencies:** Only peer 2 remains connected

### Test 5: Download permission bypasses upload limit
- **Lines:** 142–162
- **Tests:** A peer whitelisted with `download` permission can download blocks even after the upload target is exhausted.
- **Method:**
  1. Disconnect all peers, restart node with `-whitelist=download@127.0.0.1` and `-maxuploadtarget=1` (1MB)
  2. New peer requests the new block 20 times (exceeds 1MB limit)
  3. Then requests the old block
  4. Verify peer is still connected with exactly `['download']` permission
- **Expected:** Peer remains connected; permissions = `['download']`
- **Dependencies:** Node restart with new args

## Chain Structure
```
Genesis → [PoW blocks 1-89] → [PoS blocks 90-130] → [Large old block @ ~131] → [Large new block @ ~132]
                                                           ↑                          ↑
                                                    mocktime: 2 weeks ago      mocktime: 2 days ago
```

## Summary
- Total test cases: 5
- Total assertions: ~1060 assert_equal + 2 wait_for_disconnect
- Bitcoin-specific assumptions requiring PoS adaptation:
  1. **`setup_clean_chain = True` with `generate(130)`**: Blocks 90-130 are PoS; mocktime must be synced with `node.mocktime` attribute for `generate()` to work correctly
  2. **`mine_large_block()` in PoS territory**: Creates wallet transactions + calls `generate(1)`; needs mature UTXOs and working PoS block generation
  3. **Mocktime management**: Three explicit `setmocktime()` calls must sync `node.mocktime` attribute
  4. **Background staking**: Could consume UTXOs needed for large block creation; need `-staking=0`
  5. **Node restart**: After restart at line 145, mocktime state and extra args change
  6. **UTXO availability**: At height 130, only PoW coinbase UTXOs (blocks 1-70) are mature (nCoinbaseMaturity=60), giving ~70 UTXOs for two `mine_large_block` calls needing 28 total
