# wallet_listsinceblock.py - ReddCoin PoS Adaptation

## Overview
Tests the `listsinceblock` RPC under reorg scenarios (split/join network). 4-node test, tests double-spends, double-sends, transaction filtering during chain reorganizations, and `target_confirmations` behavior. Supports both legacy and descriptor wallets.

## Changes Made

### 1. Use Cache Instead of Clean Chain (line 23)
`setup_clean_chain = True` → `False`. Cache provides 199 blocks with mature PoS coins, avoiding the need to generate blocks from genesis.

### 2. Isolated Node Wallets (new `import_deterministic_coinbase_privkeys` method)
Nodes 0 and 3 only receive transactions — they must not see the 199+ cache coinbase transactions. Nodes 1 and 2 need cache staking keys to generate blocks on split networks.

- Nodes 1, 2: `init_wallet()` — imports cache staking keys
- Nodes 0, 3: `createwallet()` only — clean wallets without cache coinbase keys

Pattern from `wallet_hd.py`.

### 3. SegWit Activation (line 41)
Replaced `connect_nodes(1,2)` + `generate(COINBASE_MATURITY + 1)` with 233-block generation from node 2. Cache starts at height 199; 199 + 233 = 432 blocks activates SegWit via BIP9 (3 × 144 period). Required for `key_to_p2wpkh` used in `test_double_spend`. Removed `COINBASE_MATURITY` import.

### 4. Fee Adjustments
ReddCoin's minimum relay fee is 100,000 sat/kB (100× Bitcoin's 1,000 sat/kB).

| Location | Original | New | Reason |
|----------|----------|-----|--------|
| `test_double_spend` (line 213) | `1.0003` | `1.001` | 0.001 RDD fee |
| `test_double_send` (line 289) | `1.0003` | `1.001` | 0.001 RDD fee |
| `double_spends_filtered` (line 355) | `Decimal("0.00051000")` | `Decimal("0.051")` | 0.001 RDD fee |
| `double_spends_filtered` (line 356) | `Decimal("0.00050000")` | `Decimal("0.05")` | Change output above dust |

### 5. UTXO Locking in `test_double_send` (lines 304-313)
PoS coinstake consumes UTXOs during block generation. In `test_double_send`, `nodes[2].generate(2)` was consuming the UTXO that the signed transaction needs to spend, causing `bad-txns-inputs-missingorspent` when `sendrawtransaction` was called afterwards.

**Fix**: Lock the UTXO with `lockunspent(False)` before generating blocks, then unlock with `lockunspent(True)` before sending the raw transaction. This prevents coinstake from selecting that UTXO while still allowing the explicit raw transaction to use it.

### 6. No Changes Needed For
- `key_to_p2wpkh` — already uses `rcrt` HRP via `address.py:107`
- `split_network()`/`join_network()` — framework handles this
- `generate()` calls during splits — framework has PoS retry logic
- Error messages in `test_invalid_blockhash` — generic RPC errors
- `sendtoaddress` amounts (1, 10) — transfer amounts, not fees
- `BIP125_SEQUENCE_NUMBER` / `bumpfee` — RBF works the same way

## Key Constants
| Parameter | Bitcoin | ReddCoin | Source |
|-----------|---------|----------|--------|
| `COINBASE_MATURITY` | 100 | 60 | `test_framework/blocktools.py:61` |
| Min relay fee | 1,000 sat/kB | 100,000 sat/kB | `src/validation.h:66` |
| PoS start | N/A | block 90 | regtest `nLastPowHeight` |
| SegWit activation | always active | 432 blocks (3×144 BIP9) | `src/chainparams.cpp:668-671` |

## Running the Test
```bash
python3 test/functional/wallet_listsinceblock.py --legacy-wallet
python3 test/functional/wallet_listsinceblock.py --descriptors
```
