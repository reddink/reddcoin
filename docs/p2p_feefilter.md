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

### 3. Mocktime and Trickle Relay

ReddCoin tests using mocktime encounter issues with the trickle relay timer:

**Problem**: Transaction relay uses a trickle timer to batch INV messages:
- Inbound peers: 5 second delay (`INBOUND_INVENTORY_BROADCAST_INTERVAL`)
- Outbound peers: 2 second delay (`OUTBOUND_INVENTORY_BROADCAST_INTERVAL`)

When mocktime is frozen (no blocks being generated), the trickle timer never fires for outbound connections, preventing transaction relay.

**Solution**: Call `advance_time_for_pos()` after creating transactions to advance mocktime and trigger the trickle timer:

```python
txids = [miniwallet.send_self_transfer(fee_rate=Decimal('0.002'), from_node=node1)['wtxid'] for _ in range(3)]
advance_time_for_pos(self.nodes, seconds=5)  # Trigger trickle timer
conn.wait_for_invs_to_match(txids)
```

### 4. Mocktime Tracking Fix

The `advance_time_for_pos()` function was updated to track mocktime properly:

**Previous behavior**: Always read time from block header, so multiple calls without generating blocks would not advance time.

**Fixed behavior**: Track mocktime in `node.mocktime` attribute and use it when set:

```python
def advance_time_for_pos(nodes, seconds=60):
    if hasattr(nodes[0], 'mocktime') and nodes[0].mocktime:
        current_time = nodes[0].mocktime
    else:
        current_time = nodes[0].getblockheader(nodes[0].getbestblockhash())['time']
    new_time = current_time + seconds
    set_node_times(nodes, new_time)
    return new_time
```

This allows multiple `advance_time_for_pos()` calls to cumulatively advance time.

### 5. Whitelist Configuration

The test uses `-whitelist=noban,relay@127.0.0.1` to:
1. Prevent timeout disconnections from the mocktime bug in `net.cpp`
2. Bypass trickle relay delays for inbound test connections
3. Speed up test execution

**Note**: Whitelist only applies to inbound connections. Inter-node communication (node1 → node0) uses outbound connections from node1's perspective, which still require the trickle timer to fire.

## Test Structure

### test_feefilter_forcerelay()
Verifies that:
- Normal peers receive feefilter messages
- Peers with `forcerelay` permission do not receive feefilter messages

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

2. Verify mocktime is advancing (add debug logging to `net_processing.cpp`):
   ```cpp
   LogPrintf("FEEFILTER_DEBUG: nNextInvSend=%lld current_time=%lld\n",
             nNextInvSend.count(), current_time.count());
   ```

3. Ensure `advance_time_for_pos()` is called after transaction creation

4. Check that whitelist is applied (only affects inbound connections)
