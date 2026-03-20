# wallet_listtransactions.py - ReddCoin PoS Adaptation

## Overview
Tests the `listtransactions` RPC. 2-node test using cache (`setup_clean_chain` defaults to `False`). Tests send/receive, send-to-self, sendmany, watchonly (legacy only), and RBF opt-in signaling with a 4-tx chain.

## Changes Made

### None to the Python test
The test passes as-is with no modifications to `wallet_listtransactions.py`. All addresses are generated dynamically, no SegWit-specific code, and `assert_array_result` searches the returned list for matching txids (cache entries don't interfere).

### C++ fixes required (framework-level)

#### 1. CreateCoinStake: Bypass SelectCoins (`src/pos/stake.cpp`)
`SelectCoins` applies confirmation-based eligibility filters (e.g., 6 confirmations for received coins) that reject recently-received UTXOs. When the staking target equals the sum of all available coins but some are filtered, `SelectCoins` fails — even though staking only needs a single UTXO with sufficient age.

**Fix**: Use all `AvailableCoins` directly as the staking candidate set instead of calling `SelectCoins`. The min-age check in the kernel search loop already filters ineligible coins.

#### 2. CreateNewBlock: Non-zero initial search interval (`src/miner.cpp`)
The static `nLastCoinStakeSearchTime` was initialized to `GetAdjustedTime()`, which equals `nSearchTime` on the first call, producing a zero search interval. The staking search loop never executes.

**Fix**: Initialize to `GetAdjustedTime() - 61` so the first call has a 61-second search window (capped to 60 iterations by `nMaxStakeSearchInterval`).

## Key Observations
- **Cache**: Already uses cache (default `setup_clean_chain = False`). Both nodes get cache keys via `import_deterministic_coinbase_privkeys`.
- **listtransactions default count=10**: Test txs are the most recent entries and appear in the last 10. `assert_array_result` searches for matching txids, so older cache entries don't break assertions.
- **Fees**: Each RBF hop deducts 0.001 RDD (100,000 sat). ReddCoin min relay fee is 100,000 sat/kB; for ~200-byte txs the actual minimum is ~20,000 sat. All fees are sufficient.
- **RBF bump (0.004 RDD = 400,000 sat)**: `WALLET_INCREMENTAL_RELAY_FEE` is 50,000 sat. The bump easily covers the incremental relay fee.
- **No SegWit code**: No bech32 addresses or witness-specific operations.
- **No hardcoded addresses**: All addresses generated dynamically.

## Running the Test
```bash
python3 test/functional/wallet_listtransactions.py --legacy-wallet
python3 test/functional/wallet_listtransactions.py --descriptors
```
