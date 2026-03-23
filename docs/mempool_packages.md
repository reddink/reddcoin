# mempool_packages.py - ReddCoin PoS Adaptation

## Overview
Tests descendant package tracking in the mempool. Builds a 25-tx ancestor chain with P2P broadcast verification, checks ancestor/descendant counts/fees/sizes, tests `prioritisetransaction` fee deltas, verifies ancestor/descendant chain limits (default 25 and custom 5/10 on node1), builds a descendant tree with 10-output fan-out, tests reorg handling with `invalidateblock`/`reconsiderblock`, and validates mempool reconnection after block disconnection. Two-node test, uses cache (`setup_clean_chain = False`). No CLI switches.

## Changes Made

### 1. Fee Adjustment (line 55)
Changed fee from `Decimal("0.0001")` to `Decimal("0.003")`. ReddCoin's min relay fee is 100x Bitcoin's (100000 sat/kB vs 1000 sat/kB). The fee must satisfy competing constraints:
- **Min relay fee for 1-output tx** (~170 vsize): needs fee >= 0.00017
- **Min relay fee for 10-output tx** (~400 vsize): needs fee >= 0.0004
- **Max fee rate for 4×fee tx** (line 326, ~200 vsize): feerate must stay < 0.10/kB, so 4×fee < 0.02, meaning fee < 0.005
- 0.003 satisfies all constraints (4×fee = 0.012, feerate ~0.06/kB)

### 2. UTXO Vout Fix (line 61)
Changed `chain_transaction(... [0] ...)` to `chain_transaction(... [vout] ...)` with `vout = 0` set after first iteration. In PoS, coinstake UTXOs use vout=1 (vout=0 is the OP_EMPTY marker). The `listunspent()` UTXO may have `vout=1`, so hardcoding `[0]` causes `bad-txns-in-belowout` (spending the 0-value OP_EMPTY output instead of the actual value output).

## Running the Test
```bash
python3 test/functional/mempool_packages.py
python3 test/functional/mempool_packages.py --legacy-wallet
python3 test/functional/mempool_packages.py --descriptors
```

## Iterations
1 iteration:
1. Changed fee from 0.0001 to 0.003 + fixed vout to use `[vout]` with reset — passes both wallet types
