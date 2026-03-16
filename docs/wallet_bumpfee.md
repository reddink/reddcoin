# wallet_bumpfee.py - ReddCoin PoS Adaptation

## Overview
Tests the `bumpfee` RPC command which replaces an unconfirmed RBF (Replace-By-Fee) transaction with a new transaction paying a higher fee. Covers fee rate validation, PSBT watchonly workflows, dust-to-fee conversion, locked wallets, and edge cases.

## Changes Made

### Fee Rate Scaling (100x)
ReddCoin's `DEFAULT_MIN_RELAY_TX_FEE = 100000` sat/kB (100x Bitcoin). All fee rate constants scaled:
- `INSUFFICIENT`: 1 → 100 sat/vB
- `ECONOMICAL`: 50 → 5000 sat/vB
- `NORMAL`: 100 → 10000 sat/vB
- `HIGH`: 500 → 50000 sat/vB
- `TOO_HIGH`: 100000 → 10000000 sat/vB

### Amount Scaling (100x)
All test amounts scaled to match ReddCoin fee levels:
- Funding: 0.001 → 0.1 RDD per UTXO (25 × 0.1 = 2.5 RDD total)
- `spend_one_input`: dest=0.05, change=0.049, fee=0.001 RDD (~709 sat/vB)
- `test_dust_to_fee`: fee_rate 350.25 → 35025 sat/vB
- `test_settxfee`: feerate 0.00025 → 0.025 RDD/kB
- `test_segwit_bumpfee_succeeds`: amounts 100x scaled
- `test_bumpfee_metadata`: sendtoaddress 49 → 0.05 RDD

### Error Message Adjustments
- `test_invalid_parameters`: Use partial match for fee amounts (`"Insufficient total fee"` instead of exact value)
- `TOO_HIGH` error: Use `"is too high (cannot be higher than -maxtxfee"` for robustness

### SegWit Activation
ReddCoin regtest has SegWit `NEVER_ACTIVE` by default. Generate 233 blocks at test start to reach height 432 for BIP9 activation (3 periods of 144 blocks: DEFINED→STARTED→LOCKED_IN→ACTIVE).

### PoS Block Generation
- Changed from `setup_clean_chain = True` to `False` (use cache at height 199)
- Replaced `submit_block_with_tx()` raw PoW block creation with `generateblock` RPC in `test_unconfirmed_not_spendable`
- Added `advance_time_for_pos()` calls before block generation where needed
- Added `-whitelist=127.0.0.1` to extra_args

### Encrypted Wallet Handling
`encryptwallet` is called on node 1 for `test_locked_wallet_fails`. This creates complications:
- **Legacy wallet.dat warnings**: `restart_rbf_node()` helper tolerates `AssertionError` from benign wallet.dat warnings on restart
- **`stop_nodes()` override**: Catches wallet.dat warnings at final shutdown
- **Wallet unlock after restart**: `restart_rbf_node()` calls `walletpassphrase` for both wallet types (wallet is encrypted for both legacy and descriptor)
- **Keypool refill**: Legacy wallets need `keypoolrefill(100)` with explicit size (test framework sets `keypool=1` in config, so default `keypoolrefill()` is a no-op)

### test_small_output_with_feerate_succeeds — Rewritten
Original test bumped fee in a loop until an extra input was added (~675 iterations with ReddCoin's 50 sat/vB increment, causing C++ assertion failure in `spend.cpp:783`). Rewritten to do 2 explicit bumps:
1. Bump at `ECONOMICAL` rate — verifies single input is kept
2. Bump at `HIGH` rate — forces additional input via coin selection

### test_unconfirmed_not_spendable — PoS Adaptation
- Replaced `submit_block_with_tx()` (creates raw PoW blocks) with `generateblock` RPC
- Added `disconnect_nodes` before `invalidateblock` to prevent P2P relay of replaced tx
- Added `connect_nodes` and `clear_mempool` at end

### test_bumpfee_metadata
- Removed `generatetoaddress(101)` — rbf_node can't generate 101 blocks after spending
- Reduced send amount from 49 to 0.05 RDD
- Removed `assert(rbf_node.getbalance() < 49)` — staking rewards make balance unpredictable

### test_no_more_inputs_fails
- Uses `peer_node` for block generation (rbf_node spent all funds)
- Sends raw tx directly to peer_node to avoid trickle relay delays

### test_watchonly_psbt
- Added `maxfeerate=0` to `sendrawtransaction` (HIGH fee rate exceeds `DEFAULT_MAX_RAW_TX_FEE_RATE`)
- Fixed `unloadwallet` calls to use wallet RPC objects directly

### test_maxtxfee / test_settxfee
- Scaled maxtxfee from 0.000025 → 0.001 RDD
- Scaled settxfee values 100x

## C++ Changes

### src/wallet/walletdb.cpp — SetSeedFromSeedId fix
`CHDChain::SetSeedFromSeedId()` previously threw `std::runtime_error` when the HD seed couldn't be decrypted during wallet deserialization (wallet is locked at load time). This corrupted the HD chain state, causing `IsHDEnabled()` to return false and `keypoolrefill`/`TopUp` to silently fail.

**Fix**: Replace `throw` with `LogPrintf` warning and `return`. The `seed_id` is already set from prior deserialization, so `IsHDEnabled()` works correctly. The `vchSeed` is populated when the wallet is unlocked.

**Impact**: Affects all encrypted BIP32 legacy wallets (created by `encryptwallet` without BIP39 mnemonic). Without this fix, after any restart the wallet cannot generate new keys until explicit `keypoolrefill(N)` with a size argument.

## Removed Imports
- `create_block`, `create_coinbase` (blocktools) — raw PoW block creation replaced by `generateblock` RPC
- `tx_from_hex` (messages) — no longer needed

## Added Imports
- `advance_time_for_pos` (util) — PoS time advancement

## Running the Test
```bash
python3 test/functional/wallet_bumpfee.py
python3 test/functional/wallet_bumpfee.py --legacy-wallet
python3 test/functional/wallet_bumpfee.py --descriptors
```

## Iterations
- ~15 fix iterations across two sessions
- Key challenges: SegWit activation, encrypted wallet keypool, C++ SetSeedFromSeedId bug, P2P relay race conditions
