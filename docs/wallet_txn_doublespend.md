# wallet_txn_doublespend.py - ReddCoin PoS Adaptation

## Overview
Tests wallet accounting when a double-spend transaction wins via reorg. Creates self-sends to specific addresses, constructs a raw double-spend of those outputs, sends legitimate transactions from the same wallet, then has a separate node mine the double-spend and trigger a reorg. Verifies that the legitimate transactions become conflicted and balances update correctly. 3-node test with split network, uses cache (`setup_clean_chain = False`). CLI switch: `--mineblock` (confirm legitimate txns before double-spend reorg).

## Changes Made

### 1. Dynamic Starting Balance (lines 35-36, 46)
ReddCoin cache distributes blocks unevenly across nodes (PoW blocks 1-10 give 545M coins each, PoS rewards vary by coin age). Changed from `starting_balance = 1250` with equality assertion to dynamic `starting_balance = self.nodes[0].getbalance()` and separate `node1_starting` for node1's balance. Positivity check replaces equality check.

### 2. UTXO Locking for Double-Spend Conflict (lines 83-95)
**Critical fix.** In Bitcoin, `fund_foo` (1219) and `fund_bar` (29) consume nearly all of the wallet's 25×50=1250 BTC, so `tx1` and `tx2` must spend those same outputs — creating a conflict with the double-spend. In ReddCoin, the cache provides hundreds of millions in other UTXOs, so the wallet would pick those instead, preventing the conflict.

Fix: Lock all UTXOs except the specific `fund_foo` (1219) and `fund_bar` (29) outputs that the double-spend also targets. This forces `tx1`/`tx2` to spend those outputs, creating the intended conflict.

### 3. Unlock for Staking (lines 101-102)
When `--mineblock` is used, UTXOs must be unlocked before `generate(1)` since staking needs mature UTXOs. The unlock happens after `tx1`/`tx2` are already created.

### 4. Dynamic Block Reward Tracking (lines 103-106, 139-143)
PoS block rewards are variable (based on coin age), not the fixed 50 BTC per block. Replaced hardcoded `expected += 50` with dynamic `mine_delta` from balance before/after generate. Replaced hardcoded `+ 100` in final balance with dynamic `reorg_reward` computation.

### 5. Dynamic Node1 Balance (lines 109, 148)
Used `node1_starting` instead of hardcoded `1250` for node1's balance checks, since ReddCoin cache gives different balances to different nodes.

## Running the Test
```bash
python3 test/functional/wallet_txn_doublespend.py --legacy-wallet
python3 test/functional/wallet_txn_doublespend.py --descriptors
python3 test/functional/wallet_txn_doublespend.py --mineblock --legacy-wallet
python3 test/functional/wallet_txn_doublespend.py --mineblock --descriptors
```

## Iterations
2 iterations:
1. Dynamic starting_balance + fee + block reward tracking — `tx1["confirmations"]` was 0 instead of -2 (no conflict because wallet used large cache UTXOs instead of fund_foo/fund_bar outputs)
2. Added UTXO locking to force conflict + unlock for staking — all 4 combinations pass
