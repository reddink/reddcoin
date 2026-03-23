# interface_rest.py - ReddCoin PoS Adaptation

## Overview
Tests the REST API endpoints: `/tx`, `/getutxos`, `/block`, `/headers`, `/blockhashbyheight`, `/mempool/info`, `/mempool/contents`, `/chaininfo`. Exercises JSON, binary, and hex response formats, UTXO queries with and without mempool checking, block/header retrieval, and transaction inclusion verification. Uses 2 nodes, 52 assertions.

## Changes Made

### 1. Use Cache with Isolated Node 1 Wallet (lines 44, 56-62)
Removed `setup_clean_chain = True` to use the cache (199 blocks). Added `import_deterministic_coinbase_privkeys()` override to give node 1 a clean wallet (no cache coinbase keys), ensuring node 1 starts with zero balance. This is required because the test asserts node 1's balance equals exactly 0.1 after receiving a single send.

### 2. Valid ReddCoin Address (line 96)
Replaced hardcoded Bitcoin P2SH address `"2MxqoHEdNQTyYeX1mHcbrrpzgojbosTpCvJ"` with `self.nodes[0].getnewaddress()`. The Bitcoin address is invalid on ReddCoin regtest. The address is used as a send destination (not for balance tracking), so a node 0 address works.

### 3. Dynamic Balance and Height Assertions (lines 100, 160)
- Changed `assert_equal(getbalance(), 50)` to `assert_greater_than(getbalance(), 50)` — cache provides many mature UTXOs with varying rewards.
- Changed `assert_equal(chain_height, 102)` to `assert_equal(chain_height, self.nodes[0].getblockcount())` — chain height varies with cache starting at 199.

### 4. All Block Generation via Node 0 (lines 113, 279, 307)
Changed `self.nodes[1].generatetoaddress(100, ...)`, `self.nodes[1].generate(5)`, and `self.nodes[1].generate(1)` to use node 0 instead. Node 1 has an isolated wallet with no staking coins, so it cannot generate PoS blocks.

### 5. UTXO Locking for Transaction Chaining (lines 292-305)
Before creating the 3 test transactions, lock all UTXOs except the largest. This forces the wallet to use a single UTXO and chain subsequent sends through change outputs, preserving the `spentby`/`depends` mempool relationship assertions. UTXOs are unlocked after sending for subsequent staking.

### 6. PoS Block Transaction Filtering (line 322)
Changed `assert_equal(non_coinbase_txs, set(txs))` to `assert set(txs).issubset(non_coinbase_txs)`. In PoS blocks, the coinstake transaction (tx[1]) is also a non-coinbase tx, so the set includes one extra transaction beyond the 3 user txs.

## Running the Test
```bash
python3 test/functional/interface_rest.py
python3 test/functional/interface_rest.py --legacy-wallet
python3 test/functional/interface_rest.py --descriptors
```

## Iterations
3 iterations:
1. Fixed address, cache, balance/height, block generation — mempool `spentby`/`depends` chain broken (multiple UTXOs)
2. Added UTXO consolidation — all UTXOs consumed, staking fails
3. Replaced consolidation with UTXO locking — passes both wallet types
