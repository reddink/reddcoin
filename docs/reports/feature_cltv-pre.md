# feature_cltv.py — Pre-Adaptation Analysis

## Overview
Tests BIP65 (CHECKLOCKTIMEVERIFY) soft-fork activation. In Bitcoin Core, BIP65 is a buried deployment activating at height 1351. In ReddCoin, it's a BIP9 deployment that activates at height 433 via signaling (window=144, 75% threshold).

- **Lines:** 199
- **Assertions:** ~20
- **Log entries:** 4

## Setup
- `setup_clean_chain = True`
- `num_nodes = 1`
- `extra_args`: `-whitelist=noban@127.0.0.1`, `-par=1`, `-acceptnonstdtxn=1`
- Uses MiniWallet (RAW_OP_TRUE mode)
- Manual block construction via `create_block()` + `solve()`
- CLTV_HEIGHT = 1351

## Test Cases

### Test 1: CLTV not active at genesis
- **Tests:** softforks shows bip65 inactive
- **Adaptation needed:** Key is `cltv` not `bip65`; format is BIP9 not buried

### Test 2: Invalid CLTV txs before activation (height 1350)
- **Tests:** 5 CLTV failure reasons in a block before activation → accepted
- **Adaptation needed:** PoS block construction; height changes to 432

### Test 3: Block version must be 4+ (height 1351)
- **Tests:** Version 3 block rejected
- **Adaptation needed:** ReddCoin has NO block version check for CLTV — this sub-test doesn't apply

### Test 4: Invalid CLTV txs after activation (height 1351)
- **Tests:** 5 CLTV failure reasons rejected in mempool and blocks
- **Adaptation needed:** PoS block construction for rejection; height 433

### Test 5: Valid CLTV tx after activation
- **Tests:** Valid CLTV tx accepted
- **Adaptation needed:** PoS block construction; height 433

## Summary
- Total test cases: 5
- Bitcoin-specific assumptions:
  1. BIP65 is buried → ReddCoin uses BIP9, key is `cltv`, activation at 433
  2. Block version 4 required → No version check for CLTV in ReddCoin
  3. `create_block()` + `solve()` at height 1350+ → Need PoS GBT blocks
  4. MiniWallet.generate() → PoS rewards don't go to MiniWallet descriptor
