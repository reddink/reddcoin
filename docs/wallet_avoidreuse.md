# wallet_avoidreuse.py - ReddCoin PoS Adaptation

## Overview
Tests the `avoid_reuse` wallet flag and `setwalletflag` features. Validates that reused addresses are detected, that spending from reused addresses can be prevented, and that coin selection properly groups reused address outputs.

## Changes Made

### Batched Sends for PoS Staking Compatibility
Three test methods (`test_getbalances_used`, `test_full_destination_group_is_preferred`, `test_all_destination_groups_are_used`) send 101-202 transactions in bulk from node 0, then generate a block to confirm them. In PoS, `AvailableCoins()` (used by the coinstake search) requires confirmed UTXOs with sufficient coin age. Sending 101+ transactions in a single batch exhausts all confirmed UTXOs, leaving only unconfirmed change — making PoS block generation impossible.

**Fix**: Split bulk sends into batches of 50 with intermediate `generate(1)` + `sync_all()` calls. This confirms change outputs between batches, ensuring the node always has confirmed UTXOs available for coinstake creation.

**Why locking doesn't work**: `AvailableCoins()` in `src/wallet/spend.cpp` skips locked coins (`IsLockedCoin` check at line 155), so `lockunspent` also prevents staking — it cannot be used to reserve UTXOs for coinstake.

### Fee Margin Adjustment
`test_getbalances_used` assertions used `margin=0.01` for balance comparisons. ReddCoin's 100x higher minimum relay fee (100000 sat/kB vs 1000 sat/kB) causes slightly larger fee deductions than Bitcoin. Widened margin to `0.1` to accommodate.

## Running the Test
```bash
python3 test/functional/wallet_avoidreuse.py
python3 test/functional/wallet_avoidreuse.py --legacy-wallet
python3 test/functional/wallet_avoidreuse.py --descriptors
```

## Iterations
- **Iteration 1**: Added `advance_time_for_pos()` before generate calls — failed (coin age wasn't the issue, lack of confirmed UTXOs was)
- **Iteration 2**: Locked UTXOs before bulk sends — failed (`AvailableCoins()` skips locked coins, preventing staking)
- **Iteration 3**: Batched sends with intermediate generates — staking succeeded, but margin too tight
- **Iteration 4**: Widened fee margin from 0.01 to 0.1 — both wallet types pass
