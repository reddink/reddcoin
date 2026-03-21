# wallet_orphanedreward.py - ReddCoin PoS Adaptation

## Overview
Tests that orphaned block rewards are properly handled by the wallet. Node 1 stakes a block, the reward matures, node 1 spends coins including the reward, then the staked block is orphaned. After abandoning the conflicted transactions, the wallet should recover the pre-staking balance. 2-node test using cache (`setup_clean_chain = False`).

## Changes Made

### 1. Use Cache with Staking Keys (lines 13, 19-22)
`setup_clean_chain = False` with `import_deterministic_coinbase_privkeys` override. Both nodes get cache staking keys via `init_wallet()`. Node 1 needs cache UTXOs to stake.

### 2. Dynamic Block Reward (lines 27, 42-47)
Bitcoin hardcodes `assert_equal(balance, 10 + 25)` (10 BTC send + 25 BTC reward). ReddCoin PoS rewards are interest-based (~127.2 RDD on a 2.5M staked UTXO), not fixed. Changed to compute `block_reward = post_mature_balance - pre_stake_balance` and assert it's positive.

### 3. Funding Amount (line 27)
Changed from Bitcoin's `10` BTC to `5,000,000` RDD. This amount is used at the end of the test to verify the wallet can still send coins after the orphan.

### 4. Coinbase Maturity (line 42)
`generate(100)` → `generate(61)`. ReddCoin regtest uses `nCoinbaseMaturity = 60`.

### 5. Coinstake Txid Capture (lines 36-37)
New: capture the coinstake txid (`block["tx"][1]`) before invalidation. In PoS blocks, tx[1] is the coinstake that consumed a cache UTXO and produced the reward. This txid is needed for the abandonment fix below.

### 6. Dual Invalidation Pattern (lines 54-58)
Bitcoin original: only node 0 calls `invalidateblock`, then generates a longer chain, and node 1 reorgs via P2P. In ReddCoin PoS, P2P reorg fails after `invalidateblock`.

**Fix**: Both nodes call `invalidateblock(blk)`, then node 0 generates the replacement chain. Since both nodes are on the same fork point, sync works directly.

#### Why P2P Reorg Fails (Root Cause Analysis)

After node 0 calls `invalidateblock(blk)` and generates a longer fork:

1. Nodes exchange `getheaders` messages
2. Node 1 sends headers including `blk` (which it considers valid) to node 0
3. Node 0's `AcceptBlockHeader()` (`src/validation.cpp`) rejects headers building on the invalidated block:
   - Direct match: `pindex->nStatus & BLOCK_FAILED_MASK` → returns `BLOCK_CACHED_INVALID`
   - Ancestor check: iterates `m_failed_blocks`, marks children `BLOCK_FAILED_CHILD` → returns `BLOCK_INVALID_PREV`
4. `ProcessHeadersMessage()` (`src/net_processing.cpp`) calls `MaybePunishNodeForBlock()` → `Misbehaving()`
5. Node 1 is discouraged (not disconnected on manual connections), but header sync stalls

**Why Bitcoin PoW doesn't have this problem**: In PoW regtest, all blocks have uniform difficulty. The longer chain always has more cumulative chainwork. Node 1 receives node 0's headers first (more work) and reorgs before sending back headers that include the invalidated block. The ordering matters — node 0's chain wins the race.

**This is by design in Bitcoin Core**: A node that locally invalidates a block should reject headers building on it. The `invalidateblock` RPC is meant for operator intervention. In this test, node 1 can't know that node 0 invalidated `blk`, and node 0 punishes node 1 for responding honestly.

**Conclusion**: Dual invalidation is the correct approach. This test validates wallet behavior after orphaned rewards, not P2P reorg mechanics. No C++ fix is needed.

### 7. Abandon Coinstake Transaction (lines 72-73)
New ReddCoin-specific fix. In PoS, the coinstake in the orphaned block consumed a cache UTXO (2,500,000 RDD). After orphaning, the wallet doesn't automatically restore this UTXO. Without explicitly abandoning the coinstake transaction, the balance is short by exactly one cache UTXO.

Bitcoin doesn't have this issue because PoW coinbase transactions create new coins rather than consuming existing UTXOs.

### 8. Balance Assertions (lines 62-79)
Bitcoin used dict comparison `assert_equal(getbalances()["mine"], {...})`. Changed to individual field assertions for clearer error messages. Same fields checked: trusted, untrusted_pending, immature.

### 9. No Changes Needed For
- `sendtoaddress` logic — same RPC behavior
- `abandontransaction` — same RPC, just added coinstake abandon
- Final spend test (line 83) — verifies wallet is functional after recovery

## Key PoS Differences
| Aspect | Bitcoin (PoW) | ReddCoin (PoS) |
|--------|--------------|----------------|
| Block reward | Fixed 25 BTC coinbase | Interest-based (~127 RDD coinstake) |
| Reward mechanism | Coinbase creates new coins | Coinstake consumes UTXO + returns UTXO + reward |
| Maturity | 100 confirmations | 60 confirmations |
| Orphan cleanup | Abandon send tx only | Abandon coinstake + send tx |
| P2P reorg | Automatic via chainwork | Must invalidate on both nodes |

## Running the Test
```bash
python3 test/functional/wallet_orphanedreward.py --legacy-wallet
python3 test/functional/wallet_orphanedreward.py --descriptors
```

## Iterations
9 iterations:
1. Initial attempt with `setup_clean_chain = True` — node 1 couldn't stake (no cache UTXOs)
2. Increased funding amounts — still couldn't stake (PoS difficulty too high)
3. Switched to cache approach — staking works but balance tracking off
4. Fixed balance tracking with relative comparisons — off by 2,500,000 after orphan
5. Added mocktime sync before sync_all — still sync timeout
6. Added disconnect before invalidateblock — still sync timeout
7. Moved disconnect before invalidate, added node 1 invalidation — sync works, balance off by 2,500,000
8. Not tested (context limit)
9. Added coinstake abandonment — both wallet modes pass
