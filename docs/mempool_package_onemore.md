# mempool_package_onemore.py - ReddCoin PoS Adaptation

## Overview
Tests the CPFP carve-out rule: allows one additional transaction in an otherwise-full ancestor/descendant package (limit 25) as long as it has only one parent and is <= 10k weight. Builds a 25-tx chain, verifies extra transactions are rejected, tests the carve-out exception, and performs RBF replacement of the carve-out transaction. Single-node test, uses cache (`setup_clean_chain = False`). No CLI switches.

## Changes Made

### 1. Fee Adjustment (line 39)
Changed fee from `Decimal("0.0002")` to `Decimal("0.013")`. ReddCoin's min relay fee is 100x Bitcoin's (100000 sat/kB vs 1000 sat/kB). The fee must satisfy competing constraints:
- **Min relay fee for 350-output tx** (~12kB): needs fee >= 0.012
- **Max fee rate for small txs** (~170 vsize): fee must keep feerate < 0.10/kB, so fee < ~0.017
- 0.013 satisfies both constraints

### 2. RBF Bump Reduction (line 71)
Changed RBF fee bump from `Decimal(1) / Decimal(100)` (0.01) to `Decimal("0.001")`. With the higher base fee of 0.013, the original 0.01 bump would create a replacement fee of 0.023, giving a feerate of ~0.135/kB on a ~170-vsize tx — exceeding the default `maxfeerate` of 0.10/kB. A 0.001 bump gives replacement fee 0.014, feerate ~0.082/kB, safely under the limit. The bump still exceeds the minimum incremental relay fee (100000 sat/kB × 0.17kB = 17000 sat = 0.00017).

## Running the Test
```bash
python3 test/functional/mempool_package_onemore.py
python3 test/functional/mempool_package_onemore.py --legacy-wallet
python3 test/functional/mempool_package_onemore.py --descriptors
```

## Iterations
3 iterations:
1. Changed fee from 0.0002 to 0.02 — "Fee exceeds maximum configured by user" (feerate 0.118/kB > 0.10/kB maxfeerate on small segwit txs)
2. Added maxfeerate=0 on RBF sendrawtransaction — still fails on chain_transaction's internal sendrawtransaction
3. Changed fee to 0.013 (balances min relay and maxfeerate constraints) + reduced RBF bump to 0.001 — passes both wallet types
