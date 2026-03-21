# wallet_reorgsrestore.py - ReddCoin PoS Adaptation

## Overview
Tests that wallet transaction status is correctly restored after reorgs that happen while the wallet is shut down. A 3-node test (`setup_clean_chain = False`) that creates conflicting transactions across disconnected nodes, forces a reorg, shuts down the wallet, loads it on a different node with a longer chain, and verifies that previously confirmed/conflicted transactions have correct status.

## Changes Made

### 1. Fee Adjustments (lines 59-60)
`Decimal("9.99998")` → `Decimal("9.999")` for both conflicting transaction outputs. The original 0.00002 fee is far below ReddCoin's minimum relay fee (100000 sat/kB vs Bitcoin's 1000 sat/kB). With 0.001 fee per output, transactions meet the relay threshold.

### 2. No Other Changes Needed
- `setup_clean_chain` defaults to `False` (cache) — already correct
- `skip_if_no_wallet()` already present
- `sendtoaddress` amounts of `Decimal("10")` work fine with cache balances
- All 3 nodes get cache staking keys by default
- `generate()` calls work for all nodes (cache provides mature UTXOs)
- Node disconnect/reconnect topology works with PoS
- Wallet backup/restore and `gettransaction` RPCs behave identically
- Mocktime is handled correctly by the framework during restart

## Running the Test
```bash
python3 test/functional/wallet_reorgsrestore.py
python3 test/functional/wallet_reorgsrestore.py --legacy-wallet
python3 test/functional/wallet_reorgsrestore.py --descriptors
```

## Iterations
1 iteration: fee adjustment only.
