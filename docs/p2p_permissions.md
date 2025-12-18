# p2p_permissions.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/p2p_permissions.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test validates that P2P permissions (whitelist, forcerelay, noban, etc.) are correctly calculated and applied. It tests both the forcerelay functionality and various permission configurations.

## Key Challenges

### 1. PoS Coinbase is Empty

The original test generates 100 blocks to `ADDRESS_BCRT1_P2WSH_OP_TRUE` and uses the coinbase output:

```python
block_op_true = self.nodes[0].getblock(self.nodes[0].generatetoaddress(100, ADDRESS_BCRT1_P2WSH_OP_TRUE)[0])
tx = ... inputs=[{'txid': block_op_true['tx'][0], 'vout': 0}] ...
```

In ReddCoin PoS, coinbase is empty (block rewards go through coinstake), so this approach doesn't work.

**Solution**: Generate blocks and send coins to the OP_TRUE address manually:

```python
advance_time_for_pos(self.nodes[0], seconds=600)
self.generate_pos_block(self.nodes[0])
self.funding_txid = self.nodes[0].sendtoaddress(ADDRESS_BCRT1_P2WSH_OP_TRUE, 10)
self.generate_pos_block(self.nodes[0])  # Confirm
```

### 2. Mocktime Lost After Node Restart

When `restart_node(1, extra_args=["-whitelist=forcerelay@127.0.0.1"])` is called, node1 loses its mocktime setting. This causes node1 to use real time while node0 uses mocktime, breaking transaction relay scheduling.

**Solution**: Sync mocktime after restart:

```python
self.restart_node(1, extra_args=["-whitelist=forcerelay@127.0.0.1"])
if self.nodes[0].mocktime:
    self.nodes[1].setmocktime(self.nodes[0].mocktime)
```

### 3. Frozen Mocktime Prevents Transaction Relay

This is the most critical issue. ReddCoin's trickle relay and transaction request scheduling both use `GetTime()`, which returns the frozen mocktime value.

**The Problem**:
- Mocktime has second precision (e.g., `1642583287` seconds)
- `nNextInvSend` uses microsecond precision (e.g., `1642583288454183` microseconds)
- `current_time` from `GetTime<std::chrono::microseconds>()` returns `1642583287000000` (frozen)
- Since `current_time < nNextInvSend`, the inv is never sent

**From the logs**:
```
peer=1 fSendTrickle=0 (NoBan=0, timeTriggered=0) invQueueSize=1
nNextInvSend=1642583292454183 current_time=1642583292000000
```

The difference is ~454 milliseconds, but since mocktime doesn't advance, `current_time` stays frozen and never reaches `nNextInvSend`.

**Solution**: Periodically advance mocktime while waiting for the transaction:

```python
for _ in range(60):  # Up to 60 iterations
    advance_time_for_pos(self.nodes, seconds=1)
    time.sleep(0.1)
    if txid in self.nodes[0].getrawmempool():
        break
else:
    raise AssertionError("tx not in node0's mempool after 60 iterations")
```

## Changes Made

### 1. Test Setup

```python
def set_test_params(self):
    self.num_nodes = 2
    self.setup_clean_chain = False  # Use cache with 199 blocks for PoS

def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

### 2. PoS Block Generation Helper

```python
def generate_pos_block(self, node):
    """Generate a single PoS block with retry logic."""
    for attempt in range(10):
        try:
            return node.generatetoaddress(1, node.get_deterministic_priv_key().address)[0]
        except Exception as e:
            if "no valid coinstake found" in str(e) and attempt < 9:
                advance_time_for_pos(node, seconds=300)
                continue
            raise
```

### 3. Funding OP_TRUE Address

Instead of using coinbase outputs:
1. Generate a PoS block
2. Send coins to `ADDRESS_BCRT1_P2WSH_OP_TRUE` via `sendtoaddress`
3. Confirm with another block
4. Find the correct vout in the funding transaction

### 4. Mocktime Synchronization

After any node restart, sync mocktime:
```python
if self.nodes[0].mocktime:
    self.nodes[1].setmocktime(self.nodes[0].mocktime)
```

### 5. Continuous Time Advancement

During the transaction relay wait, continuously advance mocktime to ensure:
- Trickle relay timer expires (`nNextInvSend`)
- Transaction request timer expires

## Technical Deep Dive: GetTime and Mocktime

ReddCoin's `GetTime<T>()` template function returns mocktime when set:

```cpp
template <typename T>
T GetTime()
{
    const std::chrono::seconds mocktime{nMockTime.load(...)};
    return std::chrono::duration_cast<T>(
        mocktime.count() ? mocktime : std::chrono::system_clock::now().time_since_epoch());
}
```

When mocktime is set to second precision (e.g., `1642583287`), calling `GetTime<std::chrono::microseconds>()` returns `1642583287000000` (with zeros for sub-second precision). This never advances unless explicitly updated via `setmocktime` RPC.

The trickle relay code schedules the next inv send time:
```cpp
peer.m_next_inv_send_time = PoissonNextSend(current_time, INBOUND_INVENTORY_BROADCAST_INTERVAL);
```

This adds a random delay (up to 5 seconds for inbound peers). Since the random portion uses real time but the check uses mocktime, the comparison `current_time >= m_next_inv_send_time` may never be true.

## Common Issues

### "no valid coinstake found"

PoS block generation fails when coins don't have sufficient age.

**Solution**: Use `generate_pos_block()` helper with retry logic and time advancement.

### Transaction never reaches mempool

Inv is queued but never sent due to frozen mocktime.

**Solution**: Periodically advance mocktime with `advance_time_for_pos(self.nodes, seconds=1)`.

### Mocktime mismatch between nodes

Node1 restarts and loses mocktime, using real time instead.

**Solution**: Sync mocktime after every `restart_node()` call.

## Running the Test

```bash
python3 test/functional/p2p_permissions.py

# With verbose output
python3 test/functional/p2p_permissions.py --loglevel=DEBUG
```

## Related Files

- `src/net_processing.cpp`: Trickle relay and transaction request scheduling
- `src/util/time.cpp`: `GetTime<T>()` template with mocktime support
- `test/functional/test_framework/util.py`: `advance_time_for_pos()` helper
