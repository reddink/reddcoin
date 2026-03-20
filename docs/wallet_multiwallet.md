# wallet_multiwallet.py - ReddCoin PoS Adaptation

## Overview
Tests that a node can load multiple wallet files simultaneously. Exercises wallet creation, loading, unloading, directory paths, symlinks, concurrent loading, backups, competing wallet dirs, and wallet lock files. Uses `setup_clean_chain = True` with 2 nodes; total block height stays under 89 (all PoW).

## Changes Made

### 1. Route `generatetoaddress` Through Wallet RPC Endpoint
ReddCoin's `generatetoaddress` requires wallet context even for PoW blocks. When multiple wallets are loaded, the bare `node` RPC returns "Wallet file not specified (-19)".

| Line | Original | Fix |
|------|----------|-----|
| 189 | `node.generatetoaddress(...)` | `w5.generatetoaddress(...)` |
| 222 | `node.generatetoaddress(...)` | `wallets[0].generatetoaddress(...)` |
| 235 | `node.generatetoaddress(...)` | `w1.generatetoaddress(...)` |
| 244 | `node.generatetoaddress(...)` | `w1.generatetoaddress(...)` |

### 2. Block Reward Adjustments
ReddCoin regtest PoW subsidy for blocks 1-10 is 545,000,000 RDD (`COINBASE_REWARD`), not Bitcoin's 50 BTC.

| Line | Original | Fix | Reason |
|------|----------|-----|--------|
| 200 | `50` | `COINBASE_REWARD` | 1 block reward (immature) |
| 225 | `50` | `COINBASE_REWARD` | 1 block reward (immature) |
| 236 | `100` | `2 * COINBASE_REWARD` | 2 matured block rewards |

Added import: `from test_framework.messages import COINBASE_REWARD`

### 3. Error Message: `bitcoind` → `reddcoind`
SQLite exclusive lock error messages reference the daemon name. Two occurrences changed.

| Line | Original | Fix |
|------|----------|-----|
| 207 | `another bitcoind?` | `another reddcoind?` |
| 308 | `another bitcoind?` | `another reddcoind?` |

### 4. No Changes Needed For
- `setup_clean_chain = True` — total height ~63, all PoW (under block 89 limit)
- `COINBASE_MATURITY` — already imported from blocktools (= 60 for ReddCoin)
- Wallet creation/loading/unloading — identical RPC behavior
- Backup/restore logic — no balance-dependent assertions
- Symlink and directory path handling — OS-level, not chain-specific

## Running the Test
```bash
python3 test/functional/wallet_multiwallet.py --legacy-wallet
python3 test/functional/wallet_multiwallet.py --descriptors
```

## Iterations
4 iterations:
1. Fixed `generatetoaddress` wallet routing (both modes failed same way)
2. Fixed block reward amounts (545,000,000 vs 50)
3. Fixed first `bitcoind` → `reddcoind` string (descriptors only)
4. Fixed second `bitcoind` → `reddcoind` string (descriptors only)
