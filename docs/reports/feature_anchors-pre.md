# feature_anchors.py — Pre-Adaptation Analysis

## Overview
Tests block-relay-only anchors functionality — verifying that block-relay-only peer addresses are persisted to `anchors.dat` on shutdown and removed on startup. This is a P2P metadata test with no block generation or wallet operations.

- **Lines:** 92
- **Assertions:** 7
- **Log entries:** 7

## Setup
- `setup_clean_chain = False` (default, uses cache with 199 blocks)
- `num_nodes = 1`
- Custom `setup_network()` that only calls `setup_nodes()` (no inter-node connections)
- No extra_args
- No wallet requirement

## Test Cases

### Test 1: anchors.dat absent on fresh start
- **Tests:** `anchors.dat` does not exist when node starts for the first time
- **Method:** `assert not os.path.exists(node_anchors_path)`
- **Expected:** File does not exist

### Test 2: Establish P2P connections
- **Tests:** Node can accept both block-relay-only outbound and inbound connections
- **Method:** Add 2 block-relay-only outbound + 5 inbound connections
- **Expected:** `connections_in=5`, `connections_out=2`

### Test 3: anchors.dat contains only block-relay-only peers
- **Tests:** On shutdown, only block-relay-only peer addresses are written to anchors.dat
- **Method:** Stop node, read anchors.dat binary, check IP:port presence
- **Expected:** Block-relay-only ports present, inbound ports absent

### Test 4: anchors.dat removed on restart
- **Tests:** `anchors.dat` is consumed (deleted) when the node restarts
- **Method:** Start node, check file no longer exists
- **Expected:** File does not exist

## Chain Structure
No blocks generated. Uses cached chain at height 199.

## Summary
- Total test cases: 4
- Total assertions: 7
- Bitcoin-specific assumptions requiring PoS adaptation: **None** — this test is purely about P2P connection metadata and does not interact with consensus, blocks, transactions, or rewards
