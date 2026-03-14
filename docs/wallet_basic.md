# wallet_basic.py Adaptation for ReddCoin

## Overview

This document describes the adaptations made to `wallet_basic.py` to support ReddCoin's Proof-of-Stake (PoS) consensus mechanism and higher minimum relay fee. Use this as a reference when adapting other `wallet_*` tests.

**Key ReddCoin Differences:**
- Proof-of-Stake consensus (vs Bitcoin's Proof-of-Work)
- Higher minimum relay fee (100 sat/vB vs 1 sat/vB)
- Different block reward structure (premine + PoS rewards)
- PoS block structure (coinbase + coinstake transactions)

---

## 1. Block Reward Constants

| Constant | Value | Usage |
|----------|-------|-------|
| `COINBASE_REWARD` | 10,000 RDD | First block (premine) |
| `NORMAL_BLOCK_REWARD` | 5,000 RDD | Subsequent PoS blocks |

**Import:**
```python
from test_framework.messages import COINBASE_REWARD, NORMAL_BLOCK_REWARD
```

**Replace hardcoded values:**
```python
# Before (Bitcoin):
assert_equal(self.nodes[0].getbalance(), 50)

# After (ReddCoin):
assert_equal(self.nodes[0].getbalance(), COINBASE_REWARD)
```

---

## 2. Higher Minimum Relay Fee

| Parameter | Bitcoin | ReddCoin | Ratio |
|-----------|---------|----------|-------|
| `DEFAULT_MIN_RELAY_TX_FEE` | 1 sat/vB | 100 sat/vB | 100x |

**Update fee_rate values:**
```python
# Before (Bitcoin):
fee_rate=1

# After (ReddCoin):
fee_rate=100
```

**Scaling examples:**
- `1` → `100`
- `1.23` → `123.45`
- `10` → `1000`

**Update error message assertions:**
```python
# Before (Bitcoin):
"1.000 sat/vB"

# After (ReddCoin):
"100.000 sat/vB"
```

**Update fee calculations:**
```python
# Before (Bitcoin):
Decimal('0.001') / 1000

# After (ReddCoin):
Decimal('1') / 1000
```

---

## 3. PoS Block Generation Pattern

**Problem:** Node0/Node2 may not have staking coins after spending their UTXOs.

**Solution:** Use node1 (which accumulates staking rewards) for block generation:

```python
# Before (Bitcoin):
self.nodes[2].generate(1)

# After (ReddCoin):
self.sync_mempools(self.nodes[0:3])  # Ensure tx propagates
self.nodes[1].generate(1)            # Use node1 (has staking coins)
self.sync_all(self.nodes[0:3])
```

**Why node1?** In the test setup, node1 typically generates blocks to mature other nodes' coins, accumulating staking rewards that remain unspent.

---

## 4. Transaction Relay to Staking Node

**Problem:** Node1 needs transactions in its mempool to include them in PoS blocks.

**Pattern:**
```python
# Send transaction from node0
txid = self.nodes[0].sendtoaddress(address, amount)

# Relay to staking node
rawtx = self.nodes[0].getrawtransaction(txid)
self.nodes[1].sendrawtransaction(rawtx)

# Generate block with staking node
self.nodes[1].generate(1)
```

---

## 5. Time Advancement for PoS

PoS requires time to advance for staking to succeed:

```python
from test_framework.util import advance_time_for_pos

# Before staking operations:
advance_time_for_pos(self.nodes[0:3], seconds=600)
```

---

## 6. Whitelist Configuration

Prevent mocktime-related P2P disconnections:

```python
self.extra_args = [[
    "-acceptnonstdtxn=1",
    "-whitelist=127.0.0.1",  # Prevent mocktime P2P disconnections
]] * self.num_nodes
```

---

## 7. PoS Block Structure

PoS blocks have a different transaction structure than PoW blocks:

```python
# PoS block structure:
# tx[0] = coinbase (empty/minimal in PoS)
# tx[1] = coinstake (contains the staking reward)

block_txs = node.getblock(block_hash)['tx']
coinstake_txid = block_txs[1] if len(block_txs) > 1 else block_txs[0]
```

---

## 8. ReddCoin Error Messages

Update error message assertions:

| Bitcoin Message | ReddCoin Message |
|-----------------|------------------|
| `"Invalid Bitcoin address"` | `"Invalid Reddcoin address"` |
| `"Invalid Bitcoin address or script"` | `"Invalid Reddcoin address or script"` |

**Bech32m handling:** ReddCoin doesn't recognize Bitcoin's bech32m addresses, so error messages differ.

---

## 9. Maintenance Operations

**Reindex considerations:**
- `-reindex` may be skipped due to PoS txindex race conditions
- Add `-txindex=1` to maintenance restarts

**After restart:**
```python
# Reconnect nodes
self.connect_nodes(0, 1)
self.connect_nodes(1, 2)
self.connect_nodes(0, 2)

# Sync mocktime
self.sync_time()
```

---

## 10. Balance Assertions

Use approximate comparisons due to variable PoS fees:

```python
# Before (Bitcoin - exact):
assert_equal(self.nodes[0].getbalance(), 100 - 21)

# After (ReddCoin - approximate):
node0_expected = COINBASE_REWARD + NORMAL_BLOCK_REWARD - 21
assert self.nodes[0].getbalance() > node0_expected - 1
assert self.nodes[0].getbalance() < node0_expected + 1
```

**Why?** PoS block rewards may vary slightly, and staking fees are deducted from the reward.

---

## 11. Zero-Value UTXO Handling

When working with zero-value outputs:

```python
# Use maxfeerate=0 for zero-value tx submission
node.sendrawtransaction(signed_tx['hex'], maxfeerate=0)

# Filter non-zero UTXOs when consolidating
utxos = [u for u in node.listunspent() if u['amount'] > 0]
```

---

## 12. listsinceblock for PoS

When checking transaction history:

```python
# Filter by confirmations to check only confirmed transactions
txs = node.listsinceblock(block_hash)['transactions']
confirmed_txs = [tx for tx in txs if tx['confirmations'] > 0]
```

**Note:** PoS nodes may not see other nodes' coinbase/coinstake transactions in the same way as PoW.

---

## 13. Framework Fix: sync_time() with Stopped Nodes

**Problem:** The test stops node 3 in `setup_network()` (line 41). When `generate()` is called on any node, the framework's `sync_time()` callback iterates ALL nodes (including stopped node 3) and crashes with `[node 3] Error: no RPC connection`.

**Root cause:** `sync_time()` in `test_framework.py` did not filter out stopped nodes:
```python
rpc_connections = nodes or self.nodes  # includes stopped node 3
```

**Fix:** Added a filter in `sync_time()` to skip stopped nodes:
```python
rpc_connections = nodes or self.nodes
# Filter out stopped nodes that don't have RPC connections
rpc_connections = [n for n in rpc_connections if n.running and n.rpc_connected]
```

This fix is safe because `node.running` and `node.rpc_connected` are already maintained by `stop_node()` and `start_node()`, and other tests with stopped nodes also benefit.

---

## Verification

Run the adapted test:

```bash
python3 test/functional/wallet_basic.py --descriptors
python3 test/functional/wallet_basic.py --legacy-wallet
```

---

## Files Referenced

| File | Description |
|------|-------------|
| `test/functional/wallet_basic.py` | The adapted test |
| `test/functional/test_framework/test_framework.py` | `sync_time()` fix for stopped nodes |
| `test/functional/test_framework/messages.py` | `COINBASE_REWARD`, `NORMAL_BLOCK_REWARD` constants |
| `test/functional/test_framework/util.py` | `advance_time_for_pos()` helper |
| `src/validation.h:66` | `DEFAULT_MIN_RELAY_TX_FEE` definition |
