# wallet_coinbase_category.py - ReddCoin PoS Adaptation

## Overview
Tests that block reward transactions return correct categories via `listtransactions`, `listsinceblock`, and `gettransaction`.

## PoS Category Model

ReddCoin uses a different category model for coinstake transactions compared to Bitcoin's coinbase:

| State | Bitcoin (coinbase) | ReddCoin (coinstake) |
|-------|-------------------|---------------------|
| Active, immature | `immature` | `stake` |
| Active, mature | `generate` | `stake` |
| Orphaned | `orphan` | `stake-orphan` |

In ReddCoin PoS:
- Coinstake category is always `"stake"` regardless of maturity (maturity only affects spendability)
- There is no `immature → generate` transition like Bitcoin's coinbase
- Orphaned coinstakes use `"stake-orphan"` (not `"orphan"`)

## Changes Made

### 1. Coinstake Instead of Coinbase
**Problem**: In PoS blocks (height 90+ on regtest), coinbase outputs are empty (0 value). The coinbase transaction is not tracked by the wallet. Block rewards are in the coinstake transaction (tx[1]).

**Solution**: Track coinstake (tx[1]) instead of coinbase (tx[0]). Find the reward address from the coinstake's positive-amount detail entry.

### 2. PoS Category Values
**Problem**: ReddCoin uses `"stake"` and `"stake-orphan"` categories, not Bitcoin's `"immature"`, `"generate"`, `"orphan"`.

**Solution**: Assert against ReddCoin's actual category values: `"stake"` for active coinstakes, `"stake-orphan"` for orphaned.

### 3. Coinbase Maturity (nCoinbaseMaturity = 60)
ReddCoin regtest uses `nCoinbaseMaturity = 60` (not Bitcoin's 100). While the coinstake category doesn't change at maturity, the test still verifies categories at pre-maturity (60 confs) and post-maturity (61 confs).

### 4. listtransactions Pagination
**Problem**: PoS coinstake transactions add extra wallet entries, making fixed `skip` values unreliable.

**Solution**: Use `listtransactions("*", 9999)` and match by both `txid` and `address` for precision.

### 5. advance_time_for_pos
Added `advance_time_for_pos(node, seconds=600)` before block generation to ensure coins have sufficient age for staking.

## Running the Test
```bash
python3 test/functional/wallet_coinbase_category.py
python3 test/functional/wallet_coinbase_category.py --legacy-wallet
python3 test/functional/wallet_coinbase_category.py --descriptors
```

## Iterations
3 iterations needed:
1. Full PoS rewrite with coinstake tracking — failed because coinstake uses "stake" category, not "immature"/"generate"
2. Debugged actual coinstake transaction structure and category values
3. Updated to use "stake" and "stake-orphan" categories — passed
