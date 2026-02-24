# mempool_expiry.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/mempool_expiry.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies mempool transaction expiry after a configurable timeout. It runs `test_transaction_expiry` twice: once with the default 336-hour expiry, once with a custom 10-hour expiry (after `restart_node` with `-mempoolexpiry=10`). Each run generates blocks via `wallet.generate(4)` + `node.generate(COINBASE_MATURITY)`, sends parent/child/independent transactions, then jumps mocktime to verify expiry behavior.

## Key Challenge: PoS Coin Exhaustion from Coinstake Combining

### The Problem

Each call to `test_transaction_expiry` generates 64 blocks (`wallet.generate(4)` + `node.generate(60)`). Without pre-generated blocks, the first run creates blocks 1-64 (all PoW), and the second run creates blocks 65-128, crossing into PoS at height 90 (`nLastPowHeight = 89`).

The second run's PoS blocks (90-128) need mature coins for staking. The node wallet has 60 coinbase outputs from the first run (blocks 5-64). However, `CreateCoinStake` (`src/pos/stake.cpp:336-378`) **combines multiple small inputs** per coinstake transaction:

- ReddCoin regtest block subsidy for heights 11-9999 is **300,000 RDD** (`src/validation.cpp:1190`)
- `nCombineThreshold = 2,000,000 RDD` (`src/pos/stake.cpp:148`)
- Since 300K < 2M, each PoS block combines **~7 small coinbase outputs** into one coinstake
- Heights 1-10 have 545M RDD premine outputs (> 2M threshold, not combined — used 1-at-a-time)

This means PoS blocks consume coins ~7x faster than the naive 1-per-block estimate. After ~10 PoS blocks, all 60 original coinbase outputs are depleted. Coinstake outputs from early PoS blocks need 60 confirmations to mature (COINBASE_MATURITY), creating a **60-block gap** with zero stakeable coins.

At height 126, `AvailableCoins` returns empty, `SelectCoins` fails, and `CreateCoinStake` returns false without ever reaching `CheckStakeKernelHash`:

```
Could not create PoS block at height 126: no valid coinstake found (wallet may need more age)
```

### Why More Retries Don't Help

The `generate()` method's retry logic (`pos_retry_attempts=10`) advances mocktime by 60s per retry. But time advancement doesn't add block confirmations — immature coinstake outputs remain immature. The wallet genuinely has zero mature coins.

### The Fix: Pre-generate PoW Blocks

Generating all 89 PoW blocks (up to `nLastPowHeight`) at the start of `run_test()` builds a large reserve of coinbase outputs (89 coins, including 6 premine coins worth 545M RDD each that are consumed 1-at-a-time). This provides enough staking fuel for both test runs, with new coinstake outputs maturing to replenish the supply as the chain grows.

## Changes Made

### 1. Wallet Requirement Check

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

Required because `node.generate()` uses the wallet for PoS staking.

### 2. Pre-generate PoW Blocks for Staking Reserve

```python
def run_test(self):
    # ReddCoin: Pre-generate all PoW blocks (up to nLastPowHeight=89) so
    # that both test runs have enough mature coins for PoS staking.
    # CreateCoinStake combines multiple small inputs (300K RDD each, up to
    # nCombineThreshold=2M RDD), consuming ~7 coins per PoS block. Without
    # this reserve, the second run exhausts coins before coinstake outputs
    # from earlier PoS blocks have time to mature (60 confirmations).
    self.nodes[0].generate(89)
    ...
```

## Why No Other Changes Are Needed

### MiniWallet PoS Compatibility

`MiniWallet.generate()` detects PoS mode (height >= 89) and switches to `node.generate()` + `sendtoaddress` to fund its internal UTXO list. This works transparently.

### Mocktime Jumps

The 336-hour and 10-hour mocktime jumps only affect mempool expiry checks. No blocks are generated during the jumps. The `generate()` method properly bases mocktime on the tip block time, so block generation resumes correctly after restart.

### Fee Rates

MiniWallet's default fee_rate (0.003 RDD/kB) produces fees of ~30,000 satoshis for a ~100-byte transaction, exceeding ReddCoin's minimum relay fee (100,000 satoshis per 1000 bytes = 10,000 satoshis for 100 bytes).

### No P2P

The test is pure RPC — no `-whitelist=127.0.0.1` needed.

## Running the Test

```bash
python3 test/functional/mempool_expiry.py

# With verbose output
python3 test/functional/mempool_expiry.py --loglevel=DEBUG
```

## Related Files

- `test/functional/test_framework/wallet.py`: MiniWallet PoS-aware `generate()` method
- `test/functional/test_framework/test_node.py`: TestNode `generate()` with time advancement
- `src/pos/stake.cpp`: `CreateCoinStake` coin selection and combining logic
- `src/validation.cpp:1178`: `GetBlockValue` — regtest block subsidy schedule
