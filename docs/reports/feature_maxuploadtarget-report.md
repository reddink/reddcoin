# feature_maxuploadtarget.py — Conversion Report

## Executive Summary
Conversion fully meets PoS criteria. All 5 test cases pass with both legacy and descriptor wallets. No tests skipped, no assertions removed. The test operates entirely in PoS territory (blocks 90+) and correctly validates the maxuploadtarget bandwidth limiting behavior.

## Conversion Statistics
| Metric | Original | Adapted |
|--------|----------|---------|
| Test cases | 5 | 5 |
| Active tests | 5 | 5 |
| Skipped tests | 0 | 0 |
| New PoS tests | 0 | 0 |
| Assertions (assert_equal) | 10 | 10 |
| wait_for_disconnect | 2 | 2 |

## What Changed

### Structural Changes
1. **Mocktime sync** (3 lines added): After each `setmocktime()`, `node.mocktime` is also set so `generate()` advances from the correct base time
2. **Background staking disabled** (1 line added): `-staking=0` prevents UTXO consumption
3. **Dynamic buffer calculation** (5 lines changed): Replaced hardcoded `144 * 4000000` with `(time_left // 600) * 4000000` queried from `getnettotals()`

### Root Cause: Mocktime Desync
The ReddCoin `generate()` method auto-advances mocktime by 60s per block (for PoS coin age). If `node.mocktime` (Python attribute) isn't synced with `node.setmocktime()` (RPC call), `generate()` uses `max(node.mocktime, block_time) + 60` where `node.mocktime=0`, causing it to advance from the genesis block time (~2022) instead of the intended test time (~2026). This made all blocks appear to be within seconds of each other, preventing the HISTORICAL_BLOCK_AGE (7-day) threshold from being triggered.

### Root Cause: Buffer Mismatch
The upload target buffer calculation uses `(time_left_in_cycle / 600) * MAX_BLOCK_SERIALIZED_SIZE`. In Bitcoin Core, `time_left_in_cycle` is very close to 86400 (full 24h cycle). In ReddCoin, `generate()` advancing mocktime by 60s causes the upload cycle to start ~60s before the getdata loop, giving `time_left_in_cycle=86340` instead of 86400. This shifts the buffer from `144 * 4MB = 576MB` to `143 * 4MB = 572MB`, increasing the available bandwidth for historical blocks by ~4MB (~5 additional blocks).

## Error Message Mapping
| Bitcoin (PoW) | ReddCoin (PoS) | Context |
|---------------|----------------|---------|
| N/A | N/A | No error message changes — this test validates bandwidth, not consensus |

## Tests Skipped
None.

## Consensus Rules Coverage
| Rule | Tested in Original? | Tested in Adapted? | How |
|------|---------------------|-------------------|-----|
| Historical block rejection at upload limit | Yes | Yes | Peer 0 disconnect after ~281 requests |
| Recent block exemption | Yes | Yes | Peer 1 sends 800 requests successfully |
| Upload counter reset (24h cycle) | Yes | Yes | Mocktime advance clears counters |
| Download permission bypass | Yes | Yes | Whitelisted peer serves old blocks |

## New Patterns Discovered
- **Mocktime sync is critical for P2P timing tests**: Any test that uses `setmocktime()` followed by `generate()` must also set `node.mocktime` to prevent the generate method from resetting to genesis time
- **Dynamic buffer query**: Tests that calculate upload thresholds should use `getnettotals()['uploadtarget']` rather than hardcoded values, since PoS time advancement shifts the upload cycle timing
- **`-staking=0` for UTXO-sensitive tests**: Tests that rely on specific UTXO availability should disable background staking

## Known Limitations
None. Both legacy and descriptor wallets pass.

## Conclusion
Clean conversion with 100% test coverage preserved. Three targeted changes (mocktime sync, staking disable, dynamic buffer) address the PoS-specific timing differences without altering test logic or weakening assertions.
