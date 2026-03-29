# feature_block.py - Original Bitcoin Core Test (Pre-PoS)

## Overview

The original `feature_block.py` is Bitcoin Core's most comprehensive consensus validation test. It constructs blocks manually via the P2P interface and verifies that the node correctly accepts valid blocks and rejects invalid ones across all major consensus rules.

- **Lines**: ~1434
- **Test log entries**: ~64
- **Named blocks**: ~90
- **Framework**: P2P mininode (direct block relay)

## Setup

1. **b_dup_cb**: A block with a specific coinbase transaction, used later for BIP30 duplicate coinbase testing.
2. **b0**: The first real block after genesis.
3. **99 maturity buffer blocks**: Mined on top of b0 to mature the coinbase outputs.
4. **33 spendable outputs**: Extracted from the coinbase transactions of earlier blocks. Each `SpendableOutput` wraps a coinbase tx and vout=0, providing 50 BTC inputs for test transactions.

## Block Creation

All blocks are created using the test framework's `create_block()` helper followed by `solve()`:

```
block = create_block(tip_hash, coinbase, timestamp)
block.nVersion = 4
block.solve()  # Increments nNonce until SHA256d(header) < target
```

- **Version**: 4 (post-BIP65/BIP66)
- **Proof-of-Work**: SHA256 double-hash, standard nBits difficulty
- **Coinbase**: `create_coinbase(height)` with block height in scriptSig (BIP34)
- **Submission**: Via P2P `send_blocks()` or `send_blocks_and_test()`

## Chain Structure

```
genesis -> b_dup_cb -> b0 -> [99 maturity blocks] -> b1 -> b2 -> ...
                                                       \-> b3 (fork)
                                                       \-> b4 -> b5 (longer fork, reorg)
```

The test builds a single main chain and periodically creates forks to test reorg behavior, invalid block rejection, and chain selection logic.

---

## Complete Test Catalog

### Category 1: Chain Reorg (b1-b8)

| Block | Description | Expected Result |
|-------|-------------|-----------------|
| b1 | Build basic block on top of maturity chain | Accepted |
| b2 | Extend chain (b1 -> b2) | Accepted, tip = b2 |
| b3 | Fork at b1 with same length as b2 | Not accepted (same height, first seen wins) |
| b4 | Fork at b1 longer than b2 (b1 -> b3 -> b4) | Accepted, reorg to b4 |
| b5 | Extend original chain (b2 -> b5) | Not accepted (still shorter) |
| b6 | Extend further (b5 -> b6) | Accepted, reorg back to b6 |
| b7 | Build block with double-spend of b6's coinbase spend | Rejected |
| b8 | Extend b7 to make it longer | Rejected (double-spend in chain) |

### Category 2: Coinbase Reward (b9-b14)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b9 | Coinbase output exceeds subsidy + fees | Rejected | bad-cb-amount |
| b10 | Fork with excessive coinbase reward | Rejected | bad-cb-amount |
| b11 | Extend b10 fork (still excessive) | Rejected | bad-cb-amount |
| b12 | Valid fork block | Accepted |
| b13 | Extend valid fork | Accepted |
| b14 | Excessive coinbase on the valid fork | Rejected, tip = b13 | bad-cb-amount |

### Category 3: Sigops (b15-b16, b31-b36)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b15 | MAX_BLOCK_SIGOPS - 1 OP_CHECKSIG operations | Accepted |  |
| b16 | MAX_BLOCK_SIGOPS OP_CHECKSIG (exceeds with coinbase sigop) | Rejected | bad-blk-sigops |
| b31 | Max OP_CHECKMULTISIG: 999 x 20 + 19 = 19999 sigops | Accepted |  |
| b32 | Too many OP_CHECKMULTISIG sigops | Rejected | bad-blk-sigops |
| b33 | Max OP_CHECKMULTISIGVERIFY: same limit | Accepted |  |
| b34 | Too many OP_CHECKMULTISIGVERIFY sigops | Rejected | bad-blk-sigops |
| b35 | MAX_BLOCK_SIGOPS - 1 OP_CHECKSIGVERIFY | Accepted |  |
| b36 | MAX_BLOCK_SIGOPS OP_CHECKSIGVERIFY | Rejected | bad-blk-sigops |

### Category 4: Re-org'd Transaction Spending (b17-b19)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b17 | Spend output from a block that was re-org'd out | Rejected | bad-txns-inputs-missingorspent |
| b18 | Same test on a fork chain | Rejected | bad-txns-inputs-missingorspent |
| b19 | Extend the fork | Rejected | bad-txns-inputs-missingorspent |

### Category 5: Coinbase Maturity (b20-b22)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b20 | Spend coinbase before 100-block maturity | Rejected | bad-txns-premature-spend-of-coinbase |
| b21 | Same test on fork | Rejected | bad-txns-premature-spend-of-coinbase |
| b22 | Extend fork with immature spend | Rejected | bad-txns-premature-spend-of-coinbase |

### Category 6: Block Size (b23-b25)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b23 | Block at exactly MAX_BLOCK_BASE_SIZE (1,000,000 bytes) | Accepted |  |
| b24 | Block at MAX_BLOCK_BASE_SIZE + 1 byte | Rejected | bad-blk-length |
| b25 | Extension block built on rejected b24 | Rejected (builds on invalid chain) |  |

### Category 7: Coinbase Script Size (b26-b30)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b26 | Coinbase scriptSig = 1 byte (below minimum of 2) | Rejected | bad-cb-length |
| b28 | Coinbase scriptSig = 101 bytes (above maximum of 100) | Rejected | bad-cb-length |
| b30 | Coinbase scriptSig = 100 bytes (at maximum allowed) | Accepted |  |

### Category 8: Failed Block Spending (b37-b38)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b37 | Block containing a double-spend transaction | Rejected | bad-txns-inputs-missingorspent |
| b38 | Attempt to spend output from rejected b37 | Rejected (b37 was never connected) | bad-txns-inputs-missingorspent |

### Category 9: P2SH Sigops (b39-b43)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b39 | Create ~10000 P2SH outputs (6 sigops each in redeem script) | Accepted |  |
| b40 | Spend too many P2SH outputs (exceeds P2SH sigop limit) | Rejected | bad-blk-sigops |
| b41 | Spend exactly the maximum allowed P2SH sigops | Accepted |  |
| b42 | Continue chain after b41 | Accepted |  |
| b43 | Continue chain | Accepted |  |

### Category 10: Manual Block Construction (b44-b50)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b44 | Valid block built entirely by hand (CBlock + create_coinbase + solve) | Accepted |  |
| b45 | First transaction is not a coinbase | Rejected | bad-cb-missing |
| b46 | Empty block (no transactions at all) | Rejected | bad-blk-length |
| b47 | Block with invalid PoW hash (nNonce doesn't satisfy target) | Rejected | high-hash |
| b48 | Block timestamp more than 2 hours in the future | Rejected | time-too-new |
| b49 | Block with incorrect merkle root | Rejected | bad-txnmrklroot |
| b50 | Block with incorrect difficulty bits (nBits) | Rejected | bad-diffbits |

### Category 11: Multiple Coinbases & Duplicates (b51-b52)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b51 | Block with two coinbase transactions | Rejected | bad-cb-multiple |
| b52 | Block with duplicate transaction (same txid twice) | Rejected | bad-txns-duplicate |

### Category 12: Timestamps (b53-b55, b48p)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b53 | Setup block for timestamp tests | Accepted |  |
| b54 | Block timestamp before MedianTimePast | Rejected | time-too-old |
| b55 | Block timestamp exactly at MedianTimePast | Accepted |  |
| b48p | Previously rejected future block (b48) resubmitted after time passes | Accepted |  |

### Category 13: Merkle Malleability CVE-2012-2459 (b56-b57, b56p2-b57p2)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b57 | Good block with 3 transactions (odd count, proper merkle tree) | Accepted |  |
| b56 | Copy of b57 with last tx duplicated (4 txs, same merkle root) | Rejected | bad-txns-duplicate |
| b57p2 | Good block with 6 transactions | Accepted |  |
| b56p2 | Copy of b57p2 with 2 extra duplicates (same merkle root) | Rejected | bad-txns-duplicate |

### Category 14: Transaction Validity (b58-b67)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b58 | Transaction with prevout.n out of range | Rejected | bad-txns-inputs-missingorspent |
| b59 | Transaction outputs exceed inputs | Rejected | bad-txns-in-belowout |
| b60 | Reset chain (valid block to re-establish tip) | Accepted |  |
| b61 | BIP30: duplicate unspent coinbase transaction | Rejected | bad-txns-BIP30 |
| b62 | Non-final transaction (nLockTime in future) | Rejected | bad-txns-nonfinal |
| b63 | Non-final coinbase transaction | Rejected | bad-txns-nonfinal |
| b64a/b64 | Bloated varint encoding test; canonical varint accepted after bloated rejected | Accepted (b64) |  |
| b65 | Same-block spend: tx2 spends output of tx1 in same block | Accepted |  |
| b66 | Spend output created later in same block (forward reference) | Rejected | bad-txns-inputs-missingorspent |
| b67 | Double-spend within same block | Rejected | bad-txns-inputs-missingorspent |

### Category 15: BIP30 Spent Duplicate (b_spend_dup_cb, b_dup_2)

| Block | Description | Expected Result |
|-------|-------------|-----------------|
| b_spend_dup_cb | Spend the duplicate coinbase tx from b_dup_cb | Accepted |
| b_dup_2 | Create identical coinbase to b_dup_cb (OK since original is now spent) | Accepted |

### Category 16: Coinbase Subsidy (b68-b70)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b68 | Excessive coinbase: fee covers only 9 of 10 extra satoshis | Rejected | bad-cb-amount |
| b69 | Correct coinbase: fee covers exactly 10 extra satoshis | Accepted |  |
| b70 | Spend non-existent input (txid exists, vout does not) | Rejected | bad-txns-inputs-missingorspent |

### Category 17: Merkle Malleability Variant (b71-b72)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b72 | Good block with coinbase + tx1 + tx2 (3 txs) | Accepted |  |
| b71 | Copy of b72 with tx2 duplicated (4 txs, same merkle root) | Rejected | bad-txns-duplicate |

### Category 18: Sigops After Large Script Elements (b73-b76)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b73 | Sigops after MAX_SCRIPT_ELEMENT_SIZE data push (counted towards limit) | Rejected | bad-blk-sigops |
| b74 | Sigops before invalid push element (still counted) | Rejected | bad-blk-sigops |
| b75 | Sigops at limit before invalid push element | Accepted |  |
| b76 | OP_CHECKSIG inside push data (not counted as sigop) | Accepted |  |

### Category 19: Transaction Resurrection (b77-b82)

| Block | Description | Expected Result |
|-------|-------------|-----------------|
| b77 | Block containing tx77 | Accepted |
| b78 | Block containing tx78 (spends tx77) | Accepted |
| b79 | Block containing tx79 (spends tx78) | Accepted |
| b80 | Fork at b77 (alternative chain) | Not accepted (shorter) |
| b81 | Extend fork (same length) | Not accepted |
| b82 | Extend fork (longer, triggers reorg) | Accepted, reorg |

After reorg to b82, tx78 and tx79 are resurrected into the mempool (their inputs are available again but they are no longer confirmed).

### Category 20: Dead Code Paths (b83)

| Block | Description | Expected Result |
|-------|-------------|-----------------|
| b83 | Block with OP_INVALIDOPCODE inside an untaken IF branch | Accepted |

The invalid opcode is never executed because it is inside `OP_IF 0 ... OP_ENDIF`, so the script is valid.

### Category 21: OP_RETURN (b84-b89a)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b84 | Block with OP_RETURN outputs (unspendable) | Accepted |  |
| b85 | Fork block with OP_RETURN | Accepted |  |
| b86 | Extend fork (reorg) | Accepted |  |
| b87 | Continue after reorg | Accepted |  |
| b88 | Continue chain | Accepted |  |
| b89a | Attempt to spend OP_RETURN output | Rejected | bad-txns-inputs-missingorspent |

### Category 22: Large Reorg (1088 blocks)

| Step | Description |
|------|-------------|
| Chain 1 | Create 1088 max-size blocks on the main chain |
| Chain 2 | Create 1088 alternate blocks forking from the same point |
| Reorg 1 | Extend chain 2 by 1 block to make it longer -> reorg to chain 2 |
| Reorg 2 | Extend chain 1 by 2 blocks -> reorg back to chain 1 |

This tests the node's ability to handle large-scale chain reorganizations with full-size blocks.

### Category 23: Version & BIP34 (b_v1, b_cb34)

| Block | Description | Expected Result | Error |
|-------|-------------|-----------------|-------|
| b_v1 | Block with version 1 (below minimum required) | Rejected | bad-version |
| b_cb34 | Block with incorrect coinbase height (BIP34 violation) | Rejected | bad-cb-height |

---

## Summary

| Metric | Value |
|--------|-------|
| Total test log entries | ~64 |
| Total named blocks | ~90 |
| Test categories | 23 |
| Consensus rules covered | All major Bitcoin Core rules |
| Block creation method | create_block() + solve() (PoW) |
| Block submission method | P2P send_blocks() |
| Block version | 4 |
| Network | regtest |

This test serves as the gold standard for Bitcoin Core consensus validation and forms the basis for the ReddCoin PoS adaptation documented in `feature_block_post.md`.
