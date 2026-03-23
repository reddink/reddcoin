# mempool_spend_coinbase.py - ReddCoin PoS Adaptation

## Overview
Tests that coinbase and coinstake spends at the maturity boundary are handled correctly: an output with exactly `COINBASE_MATURITY` confirmations is accepted into the mempool (will be mature when mined), while one with `COINBASE_MATURITY - 1` confirmations is rejected as premature. After mining a block, the previously immature output becomes spendable. Tests both PoW coinbase maturity and PoS coinstake maturity. Single-node test, uses cache (`setup_clean_chain = False`). No CLI switches.

## Changes Made

### 1. MiniWallet → Node Wallet (complete rewrite)
Replaced MiniWallet with the node's built-in wallet. The ReddCoin cache generates coinbase outputs to the deterministic key address (not MiniWallet's OP_TRUE address), so MiniWallet's `scan_blocks` finds no matching UTXOs. The node wallet owns the deterministic key and can sign coinbase spends directly.

### 2. Dynamic Coinbase UTXO Discovery (lines 52-59)
Scans PoW blocks 70-88 for two consecutive blocks with unspent coinbase UTXOs using `gettxout`. PoS coinstake consumes some coinbase UTXOs during cache generation. The test finds the latest consecutive pair (typically blocks 87, 88) to minimize the number of blocks invalidated.

### 3. Coinbase Maturity Constant
Uses `COINBASE_MATURITY` (60) instead of hardcoded 100. The chain is invalidated to `mature_block + COINBASE_MATURITY - 1`, placing the mature coinbase exactly at the mempool acceptance boundary (will mature in the next block).

### 4. PoW Block Requirement
The PoW test specifically uses PoW block (height < 90) coinbase UTXOs because PoS blocks have empty coinbase outputs (0 value). The chain must be rolled back far enough that the coinbase at the target PoW block has exactly the right number of confirmations.

### 5. PoS Coinstake Maturity Test (lines 127-185)
Extended the test to verify PoS coinstake maturity enforcement. Generates `COINBASE_MATURITY + 5` PoS blocks, then invalidates back to the maturity boundary. After invalidation, coinstake vout 1 (staker's return output) becomes unspent again because the later blocks that consumed it for staking are removed. The test verifies:
- Mature coinstake spend is accepted into the mempool
- Immature coinstake spend is rejected with `bad-txns-premature-spend-of-coinbase`
- After mining one block, the previously immature coinstake becomes spendable

### 6. P2PK Coinstake Signing (lines 42-46)
Coinstake outputs use P2PK script type (bare pubkey). The `create_spend` helper passes `prevtxs` with `scriptPubKey` to `signrawtransactionwithwallet` so the wallet can identify the script type and sign correctly.

### 7. Coinstake UTXO Discovery Strategy (lines 140-162)
Coinstake outputs have two challenges: (1) vout 1 (staker's return, ~300000 RDD) gets consumed by later staking, and (2) vout 2 (dev fund, ~1.75 RDD) uses a key the wallet doesn't control. The solution is to invalidate to the maturity boundary FIRST, which makes vout 1 unspent again (the consuming blocks are removed), then discover UTXOs via `gettxout`.

### 8. Added skip_if_no_wallet (line 28)
Added wallet requirement since the test uses the node's wallet for signing.

## Running the Test
```bash
python3 test/functional/mempool_spend_coinbase.py
python3 test/functional/mempool_spend_coinbase.py --legacy-wallet
python3 test/functional/mempool_spend_coinbase.py --descriptors
```

## Iterations
5 iterations:
1. Rewrote with node wallet + dynamic UTXO discovery, chain_height = mature_block + COINBASE_MATURITY — immature coinbase was accepted (off-by-one)
2. Fixed to chain_height = mature_block + COINBASE_MATURITY - 1 — PoW test passes
3. Extended to PoS coinstake maturity — `mandatory-script-verify-flag-failed` (P2PK signing without prevtxs)
4. Added prevtxs with scriptPubKey to create_spend — still failing because get_coinstake_utxo returned dev fund vout (key not in wallet)
5. Restructured to invalidate FIRST then discover UTXOs (vout 1 becomes unspent after invalidation) — passes both wallet types
