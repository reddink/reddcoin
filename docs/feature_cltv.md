# feature_cltv.py - ReddCoin PoS Adaptation

## Status: COMPLETE

## Overview
Tests BIP65 (CHECKLOCKTIMEVERIFY) soft-fork activation. Adapted from Bitcoin Core's buried deployment (height 1351) to ReddCoin's BIP9 signaling deployment (activates at height 432 on regtest).

## Changes Made

### C++ Change: Enable CLTV signaling in regtest
Changed `src/chainparams.cpp` regtest CLTV deployment from `NEVER_ACTIVE` to `nStartTime=0`, matching CSV/SegWit/Taproot pattern. CLTV now activates at height 432 via BIP9 signaling (window=144, 75% threshold).

### Softfork info check
Changed from `softforks['bip65']` (buried type) to `softforks['cltv']` (BIP9 type). Adjusted assertion structure for BIP9 format.

### Activation height
CLTV_HEIGHT changed from 1351 to 432 (BIP9 period boundary). Locktime values in `cltv_invalidate` adjusted from 500 to 400 to avoid `bad-txns-nonfinal` at the lower height.

### Block construction
Replaced `create_block()` + `solve()` (PoW) with GBT-based `submitblock` for PoS. All block submission uses `submitblock` since OP_TRUE transactions fail CLEANSTACK mempool policy.

### OP_TRUE UTXO creation
Replaced MiniWallet with manual OP_TRUE UTXO creation via `signrawtransactionwithwallet`. Added OP_NOP padding to meet minimum transaction size (82 bytes).

### Block version test removed
Bitcoin Core requires block version >= 4 after BIP65 activation. ReddCoin has no block version check for CLTV (version checks are tied to HEIGHTINCB/POSV/DERSIG/DEV, not CLTV). This sub-test is not applicable.

## C++ Changes
- `src/chainparams.cpp:658-661` — regtest DEPLOYMENT_CLTV nStartTime changed to 0

## Running the Test
```
python3 test/functional/feature_cltv.py
python3 test/functional/feature_cltv.py --legacy-wallet
python3 test/functional/feature_cltv.py --descriptors
```

## Detailed Analysis
See companion documents:
- [reports/feature_cltv-pre.md](reports/feature_cltv-pre.md) — Original test analysis
- [reports/feature_cltv-post.md](reports/feature_cltv-post.md) — Adapted test analysis
- [reports/feature_cltv-report.md](reports/feature_cltv-report.md) — Conversion report

## Iterations
7 iterations:
1. Softfork key error (`bip65` → `cltv`)
2. Tx-size-small (added OP_NOP padding)
3. Mempool rejects CLTV-invalid txs (switched to submitblock for pre-activation)
4. bad-txns-nonfinal (adjusted locktime from 500 to 400)
5-6. BIP9 state timing (CLTV_HEIGHT 433→432, adjusted assertion points)
7. CLEANSTACK mempool rejection (used submitblock for valid tx too)
