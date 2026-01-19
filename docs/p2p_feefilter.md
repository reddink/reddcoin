# P2P Fee Filter Test Adaptation for ReddCoin

This document describes the adaptations made to `test/functional/p2p_feefilter.py` for ReddCoin's PoS consensus and higher minimum relay fee.

## Overview

The fee filter test verifies that nodes correctly filter transaction relay based on fee rate thresholds set by peers via `feefilter` P2P messages.

## Key ReddCoin Differences

### 1. Higher Minimum Relay Fee

ReddCoin has a significantly higher minimum relay fee than Bitcoin:

| Parameter | Bitcoin | ReddCoin | Ratio |
|-----------|---------|----------|-------|
| DEFAULT_MIN_RELAY_TX_FEE | 1,000 sat/kB | 100,000 sat/kB | 100x |
| In coin units | 0.00001 BTC/kB | 0.001 RDD/kB | - |

**Location**: `src/validation.h:66`

### 2. Fee Rate Values Used in Test

| Purpose | Value (RDD/kB) | Satoshis/kB | Description |
|---------|----------------|-------------|-------------|
| Node min relay | 0.001 | 100,000 | `-minrelaytxfee` and `-mintxfee` |
| Low fee (filtered) | 0.00125 | 125,000 | Below filter threshold, should not relay |
| Filter threshold | 0.0015 | 150,000 | `msg_feefilter(150000)` |
| At filter | 0.0015 | 150,000 | Exactly at threshold, should relay |
| High fee | 0.002 | 200,000 | Above filter, should relay |
| Sync tx | 0.003 | 300,000 | 3x min relay for sync verification |

### 3. Mocktime Initialization (Critical Fix)

**Problem**: When nodes restart, their `node.mocktime` Python attribute is unset (0). If the test uses `if self.nodes[1].mocktime` to conditionally pass mocktime to restart args, an unset value results in no mocktime argument, causing the node to start with real time (e.g., 2026) while mempool state is from cache (e.g., 2022). This 4-year mismatch causes incorrect feefilter calculations (e.g., 0.09452957 RDD/kvB instead of the expected minimum).

**Solution**: Initialize mocktime from cache block time at the START of test_feefilter_forcerelay(), before any restarts:

```python
def test_feefilter_forcerelay(self):
    # Initialize mocktime from cache block time BEFORE any restarts
    cache_time = self.nodes[0].getblockheader(self.nodes[0].getbestblockhash())['time']
    for node in self.nodes:
        node.setmocktime(cache_time)
        node.mocktime = cache_time
```

### 4. Trickle Relay and Connection Direction

**Problem**: Transaction relay uses a Poisson-distributed trickle timer that doesn't respect mocktime:
- Inbound peers: 5 second delay (`INBOUND_INVENTORY_BROADCAST_INTERVAL`)
- Outbound peers: 2 second delay (`OUTBOUND_INVENTORY_BROADCAST_INTERVAL`)

The `-whitelist=noban,relay@127.0.0.1` only bypasses trickle for **inbound** connections. Originally, `connect_nodes(1, 0)` had node1 connect to node0, making node0 an outbound peer from node1's perspective, subject to trickle delays.

**Solution**: Change to `connect_nodes(0, 1)` so node1 sees node0 as an inbound (whitelisted) peer:

```python
# Connect node0 to node1 so node1 sees node0 as inbound (whitelisted)
# This allows node1 to relay transactions to node0 without trickle delay
self.connect_nodes(0, 1)
```

### 5. Mempool Synchronization

**Problem**: Transactions created on node1 need time to propagate to node0 before the test connection can receive inv messages for them.

**Solution**: Add `sync_mempools()` after creating transactions to ensure node0 has received them:

```python
txids = [miniwallet.send_self_transfer(fee_rate=Decimal('0.002'), from_node=node1)['wtxid'] for _ in range(3)]
advance_time_for_pos(self.nodes, seconds=10)
self.sync_mempools()  # ensure node0 has received txs from node1
conn.wait_for_invs_to_match(txids)
```

### 6. Time Advancement

**Problem**: 5 seconds of mocktime advancement wasn't always sufficient for trickle relay to complete between nodes.

**Solution**: Increase time advancement to 10 seconds for all transaction batches:

```python
advance_time_for_pos(self.nodes, seconds=10)
```

### 7. Whitelist Configuration

The test uses `-whitelist=noban,relay@127.0.0.1` to:
1. Prevent timeout disconnections from the mocktime bug in `net.cpp`
2. Bypass trickle relay delays for inbound test connections
3. Speed up test execution

**Note**: Whitelist only applies to inbound connections. The connection direction fix (point 4) ensures inter-node relay benefits from whitelisting.

## Test Structure

### test_feefilter_forcerelay()
1. **Initialize mocktime** from cache block time for all nodes
2. Verify normal peers receive feefilter messages
3. Verify peers with `forcerelay` permission do not receive feefilter messages
4. **Pass mocktime as startup argument** when restarting nodes

### test_feefilter()
Main fee filter functionality test:

1. **Initial relay test**: Transactions at 0.002 RDD/kB are received
2. **Set filter**: `msg_feefilter(150000)` sets threshold to 0.0015 RDD/kB
3. **At filter test**: Transactions at 0.0015 RDD/kB (at threshold) are received
4. **Below filter test**: Transactions at 0.00125 RDD/kB are NOT relayed to test connection
5. **Sync verification**: High-fee transaction from node0 confirms filtering worked
6. **Remove filter**: `msg_feefilter(0)` removes filter, transactions relay again

### test_feefilter_blocksonly()
Verifies that feefilter messages are not sent:
- To block-relay-only peers
- When node is in `-blocksonly` mode

## Summary of All Changes

1. **Mocktime initialization**: Set mocktime from cache at test start
2. **Mocktime startup arg**: Pass `-mocktime` when restarting nodes
3. **Connection direction**: `connect_nodes(0, 1)` instead of `connect_nodes(1, 0)`
4. **sync_mempools()**: Added after each transaction batch from node1
5. **Time advancement**: Increased from 5s to 10s
6. **Comments**: Updated to explain ReddCoin-specific behavior

## Related Fixes

### nLastRecv Mocktime Bug

**File**: `src/net.cpp:631`

**Problem**: `nLastRecv` was set using `GetTime()` (respects mocktime) while `InactivityCheck` uses `GetTimeSeconds()` (real time). This caused spurious disconnections in tests.

**Fix**: Use `GetTimeSeconds()` for `nLastRecv`:
```cpp
// ReddCoin: Use non-mockable time for nLastRecv to match InactivityCheck
nLastRecv = GetTimeSeconds();
```

## Framework Changes

Files modified to support this test:

1. **test_framework/util.py**
   - `set_node_times()`: Track mocktime in `node.mocktime`
   - `advance_time_for_pos()`: Use tracked mocktime when available

2. **test_framework/test_node.py**
   - Add `self.mocktime = 0` attribute
   - Update `generate()` to track mocktime

3. **test_framework/test_framework.py**
   - Add `sync_time()` to synchronize mocktime across nodes
   - Update `sync_all()` to call `sync_time()`
   - Add `generate()` method with PoS retry logic

## Running the Test

```bash
./test/functional/p2p_feefilter.py
```

With increased timeout for debugging:
```bash
./test/functional/p2p_feefilter.py --timeout-factor=3
```

## Debugging Tips

If transactions are not being relayed:

1. Check debug.log for feefilter receipt:
   ```
   received: feefilter (8 bytes) peer=X
   ```

2. Verify mocktime is initialized:
   ```python
   self.log.info(f"Mocktime: {self.nodes[0].mocktime}")
   ```

3. Ensure `sync_mempools()` is called after creating transactions on node1

4. Check connection direction - node1 should see node0 as inbound for whitelist benefits

5. Verify mocktime is passed as startup argument when restarting nodes
