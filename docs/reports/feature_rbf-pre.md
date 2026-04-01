# feature_rbf.py — Pre-Adaptation Analysis

## Overview
Tests RBF (BIP 125). 644 lines, ~50 assertions. Uses `make_utxo` + MiniWallet.

## Key issues
- Fee `0.0001 * COIN` below ReddCoin min relay (100x)
- MiniWallet can't find UTXOs in PoS blocks
- `initial_nValue` too small for 100x fees in replacement limits test
