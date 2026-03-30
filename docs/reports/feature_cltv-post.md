# feature_cltv.py — Post-Adaptation Analysis

## Overview
Adapted test validates BIP65 CLTV activation via BIP9 signaling on ReddCoin PoS.

- **Lines:** ~280
- **Assertions:** ~17

## PoS Infrastructure
- Cache with 199 blocks, generates to height 432 for BIP9 activation
- GBT-based block construction via `submitblock` (replaces `create_block` + `solve`)
- OP_TRUE UTXOs created via `signrawtransactionwithwallet` with NOP padding
- `-staking=0` prevents UTXO consumption

## Test Cases

### Test 1: CLTV not active before period 3
- **Tests:** BIP9 status check at height 430
- **Expected:** `active=False`, `type=bip9`
- **Adaptation:** Key changed from `bip65` to `cltv`, format from buried to BIP9

### Test 2: Invalid CLTV txs before enforcement (height 431)
- **Tests:** 5 CLTV failure reasons in a submitblock → accepted
- **Method:** GBT block with 5 invalid CLTV txs via submitblock
- **Expected:** Block accepted (CLTV not enforced at height 431)
- **Adaptation:** Manual PoW block → GBT PoS block via submitblock

### Test 3: Block version check
- **Adaptation:** Skipped — ReddCoin has no block version check for CLTV

### Test 4: Invalid CLTV txs after enforcement (height 432+)
- **Tests:** 5 CLTV failure reasons rejected in mempool and blocks
- **Method:** testmempoolaccept + submitblock rejection
- **Expected:** All 5 rejected with specific CLTV error messages
- **Adaptation:** GBT blocks via submitblock instead of P2P msg_block

### Test 5: Valid CLTV tx after enforcement
- **Tests:** Properly constructed CLTV tx accepted in block
- **Method:** submitblock with valid CLTV tx
- **Expected:** Block accepted, tip advances
- **Adaptation:** submitblock instead of sendrawtransaction (CLEANSTACK policy)

## Summary Table
| Category | Original | Adapted | Skipped | Notes |
|----------|----------|---------|---------|-------|
| Test cases | 5 | 4 | 1 | Block version check N/A for BIP9 |
| testmempoolaccept | 5 | 5 | 0 | All preserved |
| submitblock reject | 5 | 5 | 0 | Replaces P2P msg_block |
| test_cltv_info | 4 | 3 | 1 | BIP9 lookahead changes timing |
