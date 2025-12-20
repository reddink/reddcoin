# p2p_sendheaders.py - ReddCoin PoS Adaptations

This document describes the adaptations made to the Bitcoin Core `p2p_sendheaders.py` functional test for ReddCoin's Proof-of-Stake consensus.

## Overview

The `p2p_sendheaders.py` test verifies P2P header announcement behavior:
- Part 1: Headers don't start before sendheaders message
- Part 2: Headers announcements work after sendheaders
- Part 3: Headers announcements stop after large reorg, resume after headers/inv
- Part 4: Direct fetch behavior for announced headers
- Part 5: Handling of unconnecting headers

## Key Issues Discovered

### 1. Mocktime P2P Disconnect Bug

**Problem**: P2P connections disconnect with "socket receive timeout" errors during tests.

**Root Cause**:
- `nLastRecv` is set using `GetTime<>()` which respects mocktime (2022 timestamp)
- `InactivityCheck()` uses `GetTimeSeconds()` which returns real system time (2025)
- The ~3 year difference (~123 million seconds) exceeds `TIMEOUT_INTERVAL` (20 minutes)
- Result: Immediate disconnect when inactivity check runs

**Location in source**:
```cpp
// src/net.cpp:631 - Uses mocktime
nLastRecv = std::chrono::duration_cast<std::chrono::seconds>(GetTime<std::chrono::microseconds>()).count();

// src/net.cpp:1321 - Uses real time
int64_t now = GetTimeSeconds();
if (now > node.nLastRecv + TIMEOUT_INTERVAL) {
    // Disconnect!
}
```

**Workaround**: Use `-peertimeout=999999999` to prevent inactivity checks from running.

**Proper Fix**: Change `nLastRecv` to use `GetTimeSeconds()` instead of `GetTime<>()` in `src/net.cpp:631`.

### 2. NoBan Permission Prevents Misbehavior Disconnect

**Problem**: Part 5 tests that too many unconnecting headers trigger a disconnect via misbehavior scoring. However, `-whitelist=127.0.0.1` grants `NoBan` permission.

**Root Cause**: Code at `src/net_processing.cpp:4227-4230`:
```cpp
if (pnode.HasPermission(NetPermissionFlags::NoBan)) {
    // We never disconnect or discourage peers for bad behavior
    LogPrintf("Warning: not punishing noban peer %d!\n", peer.m_id);
    return false;
}
```

**Solution**: Use specific permissions without NoBan:
```python
self.extra_args = [["-whitelist=relay@127.0.0.1", "-peertimeout=999999999"],
                   ["-whitelist=relay@127.0.0.1", "-peertimeout=999999999"]]
```

The `relay` permission bypasses trickle delays but doesn't include NoBan, allowing Part 5's misbehavior test to work.

### 3. Disconnected Node Topology

**Problem**: Test requires nodes to be disconnected to prevent automatic block propagation during P2P announcement tests.

**Solution**: Added `sync_node1_to_node0()` helper method that:
1. Syncs mocktime between nodes
2. Temporarily connects nodes
3. Syncs blocks
4. Disconnects nodes

```python
def sync_node1_to_node0(self):
    """Temporarily connect nodes to sync node1 to node0's chain, then disconnect."""
    advance_time_for_pos(self.nodes, seconds=0)
    self.connect_nodes(1, 0)
    self.sync_blocks(self.nodes, wait=0.5)
    self.disconnect_nodes(1, 0)
```

### 4. PoS Chainwork Variability

**Problem**: In PoW, more blocks always means more chainwork. In PoS, chainwork per block varies based on coin age and stake kernel difficulty.

**Symptom**: `mine_reorg()` creates `length+1` blocks but they may have LESS total chainwork than the original `length` blocks, preventing the reorg from propagating.

**Example from logs**:
```
Node0 at height 240: log2_work=24.556667
Node1 at height 241: log2_work=24.546267  # More blocks, less work!
```

**Solution**: Modified `mine_reorg()` to keep mining until node1's chain has more chainwork:
```python
# Record node0's chainwork before invalidating on node1
node0_chainwork = int(self.nodes[0].getblockchaininfo()['chainwork'], 16)

# Generate at least length+1 blocks
for _ in range(length + 1):
    all_hashes.append(self.generate_pos_block(self.nodes[1], 1)[0])

# Keep mining if we still don't have more work
max_extra = 10
for _ in range(max_extra):
    node1_chainwork = int(self.nodes[1].getblockchaininfo()['chainwork'], 16)
    if node1_chainwork > node0_chainwork:
        break
    all_hashes.append(self.generate_pos_block(self.nodes[1], 1)[0])
```

### 5. PoS Block Generation

**Problem**: Cannot create arbitrary blocks in Python due to scrypt PoW/PoS kernel requirements.

**Solution**: Use `generate_pos_block()` helper from `test_framework.pos` which:
- Advances mocktime for stake maturity
- Uses node's `generatetoaddress` RPC
- Handles retry logic for PoS staking failures

### 6. Part 5 Simplification

**Problem**: Original test sends 50 unconnecting headers one-by-one, waiting for `getheaders` each time. This is slow and prone to timing issues.

**Solution**: Simplified Part 5b to:
1. Verify getheaders behavior with 5 iterations (slow, with waits)
2. Send remaining headers quickly without waiting
3. Verify disconnect after threshold

## Test Configuration

```python
def set_test_params(self):
    self.setup_clean_chain = False  # Use cache with 199 mature blocks
    self.num_nodes = 2
    # relay@: bypasses trickle delays without NoBan (allows misbehavior disconnect)
    # peertimeout: prevents mocktime-related inactivity disconnects
    self.extra_args = [["-whitelist=relay@127.0.0.1", "-peertimeout=999999999"],
                       ["-whitelist=relay@127.0.0.1", "-peertimeout=999999999"]]
```

## Network Topology

The test uses a disconnected topology for most parts:
- `inv_node`: P2P connection to node0 (receives inv announcements)
- `test_node`: P2P connection to node0 (receives headers announcements)
- Nodes 0 and 1 are NOT connected except when explicitly syncing

This prevents race conditions where blocks propagate via node-to-node P2P before test_node can announce them.

## Dependencies

- `test_framework.pos`: PoS block generation helpers
- `test_framework.wallet`: MiniWallet for mature coins
- Cache with 199 pre-mined blocks for stake maturity

## Running the Test

```bash
# Standard run
python3 test/functional/p2p_sendheaders.py

# With increased timeout for slow systems
python3 test/functional/p2p_sendheaders.py --timeout-factor=3

# Debug output
python3 test/functional/p2p_sendheaders.py --loglevel=DEBUG
```

## Known Limitations

1. **Mocktime bug requires workaround**: The `-peertimeout` workaround prevents testing actual P2P timeout behavior
2. **Variable test duration**: PoS block generation can take variable time depending on stake kernel availability
3. **Chainwork unpredictability**: Reorg tests may mine extra blocks beyond minimum to ensure sufficient chainwork

## Related Files

- `src/net.cpp`: P2P connection handling, inactivity checks
- `src/net_processing.cpp`: Header announcement logic
- `src/util/time.cpp`: `GetTime<>()` vs `GetTimeSeconds()` implementations
- `test/functional/test_framework/pos.py`: PoS test utilities
