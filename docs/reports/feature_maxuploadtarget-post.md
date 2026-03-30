# feature_maxuploadtarget.py — Post-Adaptation Analysis

## Overview
Adapted test validates `-maxuploadtarget` bandwidth limiting under ReddCoin PoS. All 5 original test cases preserved with PoS-compatible mocktime and buffer management.

- **Lines:** 176
- **Test cases:** 5
- **Assertions:** 10 assert_equal + 2 wait_for_disconnect (unchanged from original)

## PoS Infrastructure
- `setup_clean_chain = True` with `generate(130)` from genesis (89 PoW + 41 PoS blocks)
- `-staking=0` prevents background UTXO consumption
- `node.mocktime` synced after each `setmocktime()` for correct `generate()` time advancement
- `mine_large_block()` works in PoS territory using mature PoW coinbase UTXOs
- Dynamic buffer via `getnettotals()['uploadtarget']` instead of hardcoded 144 × 4MB

## Test Cases

### Test 1: Old block requests exhaust upload target
- **Tests:** Repeated historical block requests → peer disconnect
- **Method:** Generate 130 blocks + large block at old_time, large block at two_days_ago. Request old block ~281 times.
- **Expected:** Peer 0 disconnected after ~281 successful requests + 3 extra
- **Adaptation:** Mocktime synced so blocks are correctly ~12 days apart. Buffer calculated dynamically from `time_left_in_cycle` to account for PoS time advancement shifting the buffer from 576MB to ~572MB.

### Test 2: Recent block requests always succeed
- **Tests:** Recent block requests bypass upload target
- **Method:** Peer 1 requests "new" block 800 times
- **Expected:** All 800 succeed
- **Adaptation:** Unchanged — mocktime fix ensures the "new" block is correctly recognized as recent (within 1-week window)

### Test 3: Old block after target → disconnect
- **Tests:** Peer serving recent blocks gets disconnected on old block request
- **Method:** Peer 1 requests old block
- **Expected:** Peer 1 disconnected
- **Adaptation:** Unchanged

### Test 4: Counter reset after 24 hours
- **Tests:** Upload counters reset after time advancement
- **Method:** Advance mocktime to current time, request old block
- **Expected:** Request succeeds
- **Adaptation:** `node.mocktime` synced after `setmocktime(current_time)`

### Test 5: Download permission bypasses limit
- **Tests:** `-whitelist=download@127.0.0.1` allows unlimited downloads
- **Method:** Restart node with 1MB target + download permission, request blocks
- **Expected:** Peer stays connected with `['download']` permissions
- **Adaptation:** Unchanged — restart doesn't need PoS-specific changes since blocks already exist on disk

## Summary Table
| Category | Original | Adapted | Skipped | Notes |
|----------|----------|---------|---------|-------|
| Test cases | 5 | 5 | 0 | All preserved |
| assert_equal | 10 | 10 | 0 | All preserved |
| wait_for_disconnect | 2 | 2 | 0 | All preserved |

## New PoS-Specific Tests
None added — all original tests preserved as-is.
