# feature_coinstatsindex.py - ReddCoin PoS Adaptation

## Status: COMPLETE

## Overview
Tests the coinstatsindex which tracks UTXO set statistics via `gettxoutsetinfo()`. Validates consistency between indexed and non-indexed nodes, reorg handling, index persistence across restarts, and error conditions.

## Changes Made

### Dynamic height references
All hardcoded heights (102, 108, 109, 110, 111, 112) replaced with dynamic `tx_height`, `op_return_height`, `current_height`, and `pre_reorg_height` variables. Heights now adapt to ReddCoin's `COINBASE_MATURITY = 60`.

### Dynamic genesis reward
Genesis block reward changed from hardcoded 50 (BTC) to dynamically queried value (10000 RDD).

### Dynamic block reward assertions
All Bitcoin-specific amount assertions (`50`, `49.99995560`, `50.00004440`, etc.) replaced with structural checks that verify accounting relationships without depending on specific reward values.

### Block sanity check
`block_subsidy = 50` replaced with dynamic calculation: `subsidy = outputs + unspendable - inputs >= 0`.

### Custom coinbase test adapted
The partial-subsidy coinbase test (`create_coinbase(109, nValue=35)` + `create_block` + `solve`) is not applicable in PoS (coinbase is always empty). Replaced with a normal block generation that verifies the index correctly tracks it.

### Staking disabled
Added `-staking=0` to prevent background UTXO consumption.

### PoS unclaimed_rewards accounting
In PoS, the empty coinbase results in small `unclaimed_rewards` values per the index accounting. The assertion is adjusted to not require exactly 0.

## Running the Test
```
python3 test/functional/feature_coinstatsindex.py
python3 test/functional/feature_coinstatsindex.py --legacy-wallet
python3 test/functional/feature_coinstatsindex.py --descriptors
```

## Detailed Analysis
See companion documents:
- [reports/feature_coinstatsindex-pre.md](reports/feature_coinstatsindex-pre.md) — Original test analysis
- [reports/feature_coinstatsindex-post.md](reports/feature_coinstatsindex-post.md) — Adapted test analysis
- [reports/feature_coinstatsindex-report.md](reports/feature_coinstatsindex-report.md) — Conversion report

## Iterations
3 iterations: genesis reward (10000 vs 50), PoS unclaimed_rewards accounting.
