# wallet_groups.py - ReddCoin PoS Adaptation

## Overview
Tests wallet UTXO group functionality: verifying that coin selection avoids partial spends when warranted, and that the `-maxapsfee` option correctly controls the threshold for grouping vs non-grouping behavior.

## Changes Made

### Fee Tolerance Adjustments
ReddCoin's minimum relay fee is 100x Bitcoin's (100000 sat/kB vs 1000 sat/kB). This means transaction fees are significantly higher, causing change outputs to be smaller than Bitcoin tests expect.

- Widened `vspan` from `0.0001` to `0.01` in all `assert_approx` calls to accommodate the higher fees (~0.00023 RDD per typical transaction vs ~0.0000023 BTC)

### Debug Log Fee Values
The exact fee values logged by the wallet differ from Bitcoin due to:
1. 100x higher fee rate
2. Different transaction sizes (ReddCoin transactions include an `nTime` field adding 4 bytes)

Updated fee values in `assert_debug_log` checks:
- First check (2-input grouped): `2820/4160` → `22900/37600`
- Second check (3-input non-grouped): `5520/8240` → `52300/81700`
- Third check (5-input grouped): `5520/8240` → `52300/81700`

### maxapsfee Threshold Calibration
The `-maxapsfee` option sets the maximum additional fee (in coins) a wallet will pay to avoid partial spends. The thresholds must be calibrated to the actual fee difference between grouped and non-grouped coin selection.

For the second/third checks, the fee difference is 81700 - 52300 = 29400 sat = 0.000294 RDD:
- Node 3: `-maxapsfee=0.00029399` (just below → uses non-grouped)
- Node 4: `-maxapsfee=0.00029400` (exactly at → uses grouped)

Original Bitcoin values were `0.00002719`/`0.00002720` for a difference of 2720 sat.

## Running the Test
```bash
python3 test/functional/wallet_groups.py
python3 test/functional/wallet_groups.py --legacy-wallet
python3 test/functional/wallet_groups.py --descriptors
```

## Iterations
3 iterations needed:
1. Initial 100x scaling of all fee values — wrong because tx sizes differ (nTime field)
2. Discovered actual fee values from debug log, updated first check
3. Discovered second check fees, calibrated maxapsfee thresholds to match
