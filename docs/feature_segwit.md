# feature_segwit.py - ReddCoin PoS Adaptation

## Status: COMPLETE

## Overview
Tests the SegWit changeover logic across 3 nodes — pre-activation and post-activation behavior for witness transactions, GBT templates, address handling, signing, and serialization. One of the most complex test adaptations (651 lines).

## Changes Made

### Removed -segwitheight parameter
ReddCoin uses BIP9 signaling for SegWit (nStartTime=0), not a buried height. Replaced with `-staking=0`.

### Block count adjustments for PoS
- `success_mine`: block has ≥2 txs (coinbase + coinstake + user_tx)
- `skip_mine`: witness tx excluded from block (asserted via txid check)
- Segwit activation block: ≥5 txs for witness txs

### GBT template coinstake handling
In PoS, GBT `transactions[0]` is the coinstake. Changed assertions to check `txid in tx_hashes` instead of `transactions[0]['hash'] == txid`.

### Block generation restructuring
Moved 260-block generation BEFORE witness UTXO creation to prevent staking from picking witness outputs pre-activation (causes "unexpected witness data" error).

### Node 2 PoS funding
Funded node 2 with 15×500 RDD early in the test so it has mature UTXOs for skip_mine/success_mine PoS block generation.

### UTXO sizing
Created batches of ~50.01 RDD UTXOs to avoid fee-exceeds-max when `send_to_witness` sends 49.999 from large PoW UTXOs.

### Block height alignment
Adjusted `generate(4)` → `generate(2)` to stay within LOCKED_IN period before SegWit activation at 432. Extra blocks from funding and UTXO creation shifted heights.

### ReddCoin address prefixes
ReddCoin regtest uses PUBKEY_ADDRESS=122 (prefix 'r'), not Bitcoin's 111 (prefix 'm'). Replaced hardcoded Bitcoin addresses with `key_to_p2pkh()` derivations using actual pubkeys from the wallet.

### Coinbase wallet lookup
PoS coinbase (0-value) not tracked by wallet. Changed `gettransaction` → `getrawtransaction` for coinbase witness nonce check.

### Serialization loop
Skip coinbase and coinstake txids in the serialization comparison loop (not wallet-trackable).

## Running the Test
```
python3 test/functional/feature_segwit.py --legacy-wallet
```
Note: Descriptor wallet not supported (test uses importprivkey/importaddress).

## Iterations
16 iterations across: invalid param, GBT coinstake, balance assertions, UTXO sizing, staking-picks-witness, node funding, block height alignment, mempool timing, serialization, address prefixes.
