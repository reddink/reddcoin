# feature_dersig.py — Pre-Adaptation Analysis

## Overview
Tests BIP66 (DER signature encoding) soft-fork activation. In Bitcoin Core, activates at height 1251. In ReddCoin, it's a buried deployment at BIP66Height=500 on regtest.

- **Lines:** 155
- **Assertions:** ~10
- **Log entries:** 4

## Setup
- `setup_clean_chain = True`
- `num_nodes = 1`
- `-whitelist=noban@127.0.0.1`, `-par=1`
- MiniWallet with RAW_P2PK mode
- Manual block construction via `create_block()` + `solve()`
- DERSIG_HEIGHT = 1251

## Test Cases

### Test 1: DERSIG not active at genesis
- **Tests:** softforks bip66 inactive
- **Adaptation:** Height changes to 500

### Test 2: Non-DER tx before activation (height 1250)
- **Tests:** Non-DER signature in block before activation → accepted
- **Adaptation:** Height 499; needs PoS block construction

### Test 3: Block version must be ≥3 (height 1251)
- **Tests:** Version 2 block rejected
- **Adaptation:** Height 500; ReddCoin DOES have version check for DERSIG (nVersion < 4)

### Test 4: Non-DER tx rejected after activation
- **Tests:** Non-DER signature rejected in mempool and block
- **Adaptation:** Height 500; GBT block construction

### Test 5: DER-compliant tx accepted after activation
- **Tests:** Valid DER signature in version 3 block
- **Adaptation:** GBT block construction

## Summary
- Bitcoin-specific: Height 1251→500, `create_block`+`solve` in PoS territory, MiniWallet RAW_P2PK
