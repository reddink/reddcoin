# wallet_backup.py - ReddCoin PoS Adaptation

## Overview
Tests wallet backup and restore functionality: `backupwallet`, `dumpwallet`, and `importwallet`. Four nodes send transactions between each other, create backups, then verify balances match after restoring from backups.

## Changes Made

### 1. Block Reward Adjustments
Replaced hardcoded Bitcoin `50` BTC reward with `COINBASE_REWARD` (545M RDD) for initial balance assertions. ReddCoin blocks 1-10 are premine blocks with 545M RDD each.

### 2. Total Balance Sanity Check
The original test asserted `total == 114 * 50 = 5700`. In ReddCoin:
- `COINBASE_MATURITY = 60` (not 100)
- Block rewards differ: 545M (premine, blocks 1-10) and 300K (regular PoW, blocks 11-89)
- PoS blocks (90+) add tiny coin-age rewards and consume UTXOs as coinstake

Replaced the exact total check with a computed PoW supply check that sums `trusted + immature` balances across all nodes and verifies they fall within 0.1% of expected PoW subsidies.

### 3. Mempool Sync with Mocktime Advancement
ReddCoin's `generate()` sets mocktime, which freezes `GetTime()` used by the trickle relay Poisson timer in `net_processing.cpp`. Outbound peers without `NoBan` permission depend on this timer to send `inv` messages.

Added an iterative approach in `do_one_round()` that advances mocktime by 5 seconds between sync attempts, allowing the Poisson timer to fire and relay transactions.

### 4. Whitelist Format
Changed from `-whitelist=noban@127.0.0.1` to `-whitelist=127.0.0.1` to grant full whitelist permissions (including relay bypass for inbound peers).

### 5. Time Advancement Before PoS Generation
Added `advance_time_for_pos()` call before the large `generate(COINBASE_MATURITY + 1)` that spans the PoW/PoS boundary, ensuring staking starts smoothly.

### 6. Docstring Updates
Updated test docstring to reflect ReddCoin rewards and maturity values.

## Running the Test
```bash
python3 test/functional/wallet_backup.py
python3 test/functional/wallet_backup.py --legacy-wallet
python3 test/functional/wallet_backup.py --descriptors
```

## Iterations
5 fix iterations were needed:
1. Initial adaptation (reward values, imports, balance check) — mempool sync timeout
2. Changed whitelist format — still timeout (outbound trickle relay not bypassed)
3. Added 5s time advance before sync — still timeout (single advance insufficient)
4. Iterative time advance with retry sync — passed, but `immature_coinbase` KeyError
5. Fixed key name to `immature` — both wallet types pass
