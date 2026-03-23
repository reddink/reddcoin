# mempool_reorg.py - ReddCoin PoS Adaptation

## Overview
Tests mempool behavior during reorgs involving coinbase spends. Creates transactions spending from coinbase UTXOs (direct and indirect chains), tests timelock enforcement across block boundaries, then uses `invalidateblock` to reorg — verifying that timelocked txns are removed, mined txns return to mempool, and rolling back past coinbase maturity empties the mempool. Two-node test, uses cache (`setup_clean_chain = False`). No CLI switches.

## Changes Made

### 1. MiniWallet → Node Wallet (complete rewrite)
Replaced MiniWallet with the node's built-in wallet for coinbase UTXO spending. The ReddCoin cache generates coinbase outputs to the deterministic key address (not MiniWallet's OP_TRUE address), so MiniWallet's `scan_blocks` finds no matching UTXOs. The node wallet owns the deterministic key and can sign coinbase spends directly via `createrawtransaction` + `signrawtransactionwithwallet`.

### 2. Dynamic Coinbase UTXO Discovery (lines 60-76)
Instead of scanning fixed consecutive blocks (76-79), dynamically scans PoW blocks 70-88 for unspent coinbase UTXOs using `gettxout`. PoS coinstake consumes some coinbase UTXOs as staking inputs during cache generation, so not all PoW coinbase UTXOs survive. The test finds the first 4 unspent ones (typically blocks 72, 77, 78, 83).

### 3. Block Count Adjustment (line 35)
Changed `assert_equal(node.getblockcount(), 200)` to `199`. ReddCoin's cache generates 199 blocks (90 PoW + 109 PoS), not 200.

### 4. Coinbase Maturity Constant (line 109)
Changed `first_block + 100` to `first_block + COINBASE_MATURITY`. ReddCoin's `nCoinbaseMaturity = 60` (not 100). The invalidation target must roll back enough blocks to make the coinbase UTXOs immature (< 60 confirmations).

### 5. Fee for ReddCoin Relay (line 42)
Uses `fee = Decimal("0.01")` for transaction fees, well above ReddCoin's minimum relay fee (100000 sat/kB).

### 6. Added skip_if_no_wallet (line 29)
Added wallet requirement since the test now uses the node's wallet for signing.

## Running the Test
```bash
python3 test/functional/mempool_reorg.py
python3 test/functional/mempool_reorg.py --legacy-wallet
python3 test/functional/mempool_reorg.py --descriptors
```

## Iterations
3 iterations:
1. Changed block count 200→199, added COINBASE_MATURITY import — MiniWallet `StopIteration` (can't find coinbase UTXOs)
2. Rewrote using node wallet, fixed blocks 76-79 — `bad-txns-inputs-missingorspent` (block 76 coinbase spent by coinstake)
3. Dynamic UTXO discovery scanning PoW blocks for unspent coinbases — passes both wallet types
