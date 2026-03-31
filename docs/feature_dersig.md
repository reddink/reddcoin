# feature_dersig.py - ReddCoin PoS Adaptation

## Status: COMPLETE

## Overview
Tests BIP66 (DER signature encoding) soft-fork activation. Adapted from Bitcoin's buried height 1251 to ReddCoin's BIP66Height=500.

## Changes Made

### Activation height
DERSIG_HEIGHT changed from 1251 to 500 (ReddCoin regtest BIP66Height).

### Block construction
Replaced `create_block()` + `solve()` (PoW) with GBT-based `submitblock` for PoS blocks.

### UTXO creation
Replaced MiniWallet RAW_P2PK with `sendtoaddress` + `signrawtransactionwithwallet` for real DER signatures that `unDERify` can modify.

### Version check
Changed version 2→3 for the bad-version test. In ReddCoin, version 2 = PoW block (POW_BLOCK_VERSION=2), version 3 is the lowest PoS version. DERSIG requires version ≥ 4, so version 3 triggers the rejection.

### Staking disabled
Added `-staking=0` to prevent background UTXO consumption.

## Running the Test
```
python3 test/functional/feature_dersig.py
python3 test/functional/feature_dersig.py --legacy-wallet
python3 test/functional/feature_dersig.py --descriptors
```

## Iterations
4 iterations: height fix, unDERify needs real signatures, height off-by-one, version 2→3 for PoS.
