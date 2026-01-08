# p2p_unrequested_blocks.py - ReddCoin PoS Adaptations

This document describes the adaptations made to the Bitcoin Core `p2p_unrequested_blocks.py` functional test for ReddCoin's Proof-of-Stake consensus.

## Overview

The `p2p_unrequested_blocks.py` test verifies handling of unrequested blocks:
- Part 1: Generate blocks to leave IBD state
- Part 2: Send blocks that build on tips; verify nMinimumChainWork enforcement
- Part 3: Send block forking from genesis; verify headers-only status
- Part 4a-b: Test ReddCoin's out-of-order block rejection (PoS security)
- Part 4c: Test headers-first approach for proper fork chain processing
- Part 5: (Skipped - Bitcoin behavior not applicable to ReddCoin)
- Part 6-7: Test headers-first block delivery pattern
- Part 8: Test invalid chain detection
- Part 9: Verify node sync works when connecting nodes

## Key ReddCoin Difference: Out-of-Order Block Rejection

### Bitcoin Behavior
In Bitcoin Core, blocks whose parent is "headers-only" (has header but no block data) can still be accepted if they have sufficient chainwork.

### ReddCoin Behavior
ReddCoin has stricter out-of-order block handling for PoS security:
- Blocks whose parent is "headers-only" are **REJECTED** and NOT passed to `ProcessNewBlock`
- This is logged as "Received block out of order"
- This is intentional PoS security behavior

### Code Location
`src/net_processing.cpp` lines 3897-3906:
```cpp
fOutoforder = headerPrev && ((headerPrev->nStatus & BLOCK_HAVE_DATA) == 0);
if (fOutoforder) {
    LogPrint(BCLog::NET, "Received block out of order: %s\n", pblock->GetHash().ToString());
    // Block is NOT passed to ProcessNewBlock
}
```

### Why This Matters for PoS
Unlike Bitcoin's PoW where any valid block can be verified independently, PoS requires:
- Parent's UTXO set for stake validation
- Stake modifier computation from parent chain
- Coinstake transaction verification

## Test Adaptations

### Parts 1-3: Unchanged
- Part 1: Generate blocks to leave IBD - works as-is
- Part 2: nMinimumChainWork enforcement - works as-is
- Part 3: Fork block stored as headers-only - works as-is

### Part 4a-b: Adapted to Test Rejection Behavior
**Original Bitcoin Test**: Expects blocks building on headers-only parents to be accepted.

**Adapted ReddCoin Test**: Verifies blocks building on headers-only parents are REJECTED:
```python
# Send block building on headers-only parent
test_node.send_and_ping(msg_block(block_h2f))

# Verify the block was REJECTED (not in getchaintips)
block_h2f_in_tips = any(x['hash'] == block_h2f.hash for x in chaintips)
assert not block_h2f_in_tips, "block should NOT be in getchaintips"
```

### Part 4c: Adapted to Test Headers-First Pattern
Tests the **correct way** to deliver fork chains in ReddCoin:
1. Send all headers first via `msg_headers()`
2. Send blocks in order
3. Verify chain reorgs correctly

```python
# Send all headers first
headers_message = msg_headers()
headers_message.headers.append(CBlockHeader(block_h1f_new))
headers_message.headers.append(CBlockHeader(block_h2f_new))
headers_message.headers.append(CBlockHeader(block_h3f_new))
test_node.send_and_ping(headers_message)

# Now send blocks in order - they should be accepted
test_node.send_and_ping(msg_block(block_h1f_new))
test_node.send_and_ping(msg_block(block_h2f_new))
test_node.send_and_ping(msg_block(block_h3f_new))
```

### Part 5: Skipped
Original test depends on Bitcoin's behavior of accepting blocks that build on headers-only parents. Not applicable to ReddCoin.

### Parts 6-7: Simplified
Tests block delivery using headers-first pattern rather than inv/getdata mechanism.

### Part 8: Invalid Chain Detection
Tests that invalid blocks are correctly rejected:
1. Send headers for an invalid chain
2. Send valid blocks leading up to invalid block
3. Send invalid block (spending immature coinbase)
4. Verify node rejects invalid block and stays on valid chain

**Note on Whitelist**: With `-whitelist=noban@127.0.0.1`, peers are not disconnected for misbehavior. The test verifies that invalid headers are rejected rather than expecting disconnection.

### Part 9: Node Sync
Unchanged - verifies nodes can sync after all the above tests.

## Test Configuration

```python
def set_test_params(self):
    self.setup_clean_chain = True
    self.num_nodes = 2
    self.extra_args = [
        ["-whitelist=noban@127.0.0.1", "-peertimeout=999999999"],
        ["-minimumchainwork=0x10", "-whitelist=noban@127.0.0.1", "-peertimeout=999999999"]
    ]
```

### Configuration Notes

- **setup_clean_chain=True**: Start from genesis for PoW block creation
- **noban@whitelist**: Prevents disconnection for misbehavior, allows testing rejection behavior
- **peertimeout**: Prevents mocktime-related inactivity disconnects
- **minimumchainwork**: Retains original test's minimum work enforcement testing

## Key Test Assertions

### Out-of-Order Block Rejection
```python
# Verify block was rejected (not in getchaintips, header unknown)
block_in_tips = any(x['hash'] == block.hash for x in node.getchaintips())
assert not block_in_tips
assert_raises_rpc_error(-5, "Block not found", node.getblockheader, block.hash)
```

### Headers-First Success
```python
# Send headers, verify headers-only status
# Send blocks, verify chain reorg
assert_equal(node.getbestblockhash(), expected_tip.hash)
```

### Invalid Block Handling
```python
# After sending invalid block
assert_equal(node.getblock(invalid_block.hash)["confirmations"], -1)
assert_equal(node.getbestblockhash(), last_valid_block.hash)
```

## Running the Test

```bash
# Standard run
python3 test/functional/p2p_unrequested_blocks.py

# With debug output
python3 test/functional/p2p_unrequested_blocks.py --loglevel=DEBUG
```

## Summary of Behavioral Differences

| Scenario | Bitcoin | ReddCoin |
|----------|---------|----------|
| Block with headers-only parent | Accepted if sufficient work | REJECTED |
| Headers-first, then blocks | Works | Required for fork chains |
| Invalid chain headers | Peer disconnected | Headers rejected (no disconnect with whitelist) |

## Related Files

- `src/net_processing.cpp`: Out-of-order block rejection logic
- `src/validation.cpp`: Block acceptance and chain management
- `src/chainparams.cpp`: nMinimumChainWork configuration
- `test/CLAUDE.md`: General ReddCoin test framework documentation
