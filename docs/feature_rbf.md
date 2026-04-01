# feature_rbf.py - ReddCoin PoS Adaptation

## Status: COMPLETE

## Overview
Tests Replace-By-Fee (BIP 125) — transaction replacement rules, fee requirements, too-many-replacements limit, opt-in signaling, and inherited signaling.

## Changes Made

### Fee adjustment (100x)
All `0.0001 * COIN` fee constants changed to `0.01 * COIN` for ReddCoin's 100x minimum relay fee.

### Increased initial value for too-many-replacements
`initial_nValue` increased from `10 * COIN` to `1000 * COIN` in the too-many-replacements test to accommodate the 100x fee (100 replacement txs × 0.01 COIN fee would consume more than 10 COIN).

### MiniWallet → make_utxo/manual txs
`test_no_inherited_signaling` and `test_replacement_relay_fee` replaced MiniWallet usage with `make_utxo` + manual CTransaction construction, since MiniWallet can't find OP_TRUE outputs in PoS blocks.

### testmempoolaccept maxfeerate
Added `maxfeerate=0` to `testmempoolaccept` call to prevent false rejections from the higher fee rates.

## Running the Test
```
python3 test/functional/feature_rbf.py
python3 test/functional/feature_rbf.py --legacy-wallet
python3 test/functional/feature_rbf.py --descriptors
```

## Iterations
6 — fee 100x, initial_nValue increase, MiniWallet replacement, maxfeerate fix.
