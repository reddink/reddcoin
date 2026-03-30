# feature_maxuploadtarget.py - ReddCoin PoS Adaptation

## Status: COMPLETE

## Overview
Tests the `-maxuploadtarget` option that limits a node's upload bandwidth for serving historical blocks. Verifies that old block requests are rejected after the target is reached, recent block requests are always served, upload counters reset after 24 hours, and whitelisted peers with `download` permission bypass the limit.

## Changes Made

### Mocktime Synchronization
After each explicit `setmocktime()` call, the Python `node.mocktime` attribute is also updated. Without this, `generate()` would advance mocktime from the wrong base (genesis block time ~2022 instead of the intended ~2026 timestamp), making all blocks appear to be from the same time period and preventing the "historical block" detection from working.

Three sync points added:
- After `old_time` (2 weeks ago)
- After `two_days_ago`
- After `current_time`

### Background Staking Disabled
Added `-staking=0` to prevent the staking thread from consuming UTXOs needed for `mine_large_block()`.

### Dynamic Buffer Calculation
Replaced the hardcoded `daily_buffer = 144 * 4000000` with a dynamic calculation using `getnettotals()['uploadtarget']['time_left_in_cycle']`. ReddCoin's `generate()` advances mocktime by 60 seconds per block, causing `time_left_in_cycle` to be ~86340 instead of the theoretical 86400. This shifts the buffer from 576MB to 572MB, requiring ~5 more blocks before the upload target is reached.

## C++ Changes
None required.

## Running the Test
```
python3 test/functional/feature_maxuploadtarget.py
python3 test/functional/feature_maxuploadtarget.py --legacy-wallet
python3 test/functional/feature_maxuploadtarget.py --descriptors
```

## Detailed Analysis
See companion documents:
- [reports/feature_maxuploadtarget-pre.md](reports/feature_maxuploadtarget-pre.md) — Original test analysis
- [reports/feature_maxuploadtarget-post.md](reports/feature_maxuploadtarget-post.md) — Adapted test analysis
- [reports/feature_maxuploadtarget-report.md](reports/feature_maxuploadtarget-report.md) — Conversion report

## Iterations
- **Iteration 1**: Added mocktime sync + `-staking=0`. Mocktime fix worked (blocks now correctly timestamped 2 weeks apart), but upload target disconnect still didn't trigger.
- **Iteration 2**: Diagnosed buffer calculation mismatch via `getnettotals()` debug output. Replaced hardcoded buffer with dynamic calculation. Test passes.

Total: 2 iterations.
