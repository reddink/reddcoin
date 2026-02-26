# rpc_net.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/rpc_net.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies network-related RPC commands including `getconnectioncount`, `getpeerinfo`, `getnettotals`, `getnetworkinfo`, `getaddednodeinfo`, `getnodeaddresses`, and `addpeeraddress`. It generates blocks, creates transactions via MiniWallet, and validates peer info timestamps and fee filter values.

## Changes Made

### 1. Add `skip_if_no_wallet()` Guard

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

Required because `node.generate()` uses the wallet for block generation.

### 2. Changed `time_now` from `time.time()` to Node Tip Block Time

```python
# Original (Bitcoin Core):
time_now = time.time()

# Adapted (ReddCoin):
time_now = self.nodes[0].getblockheader(self.nodes[0].getbestblockhash())['time']
```

**Why**: ReddCoin tests use mocktime for block generation. The `generate()` method advances mocktime by 60 seconds before each block, so after generating `COINBASE_MATURITY + 2` blocks, mocktime has advanced far from the real wall clock time. The `getpeerinfo` fields `last_block` and `last_transaction` are recorded using mocktime. Comparing them against `time.time()` (real wall clock) would fail because the values can differ by thousands of seconds. Using the node's tip block time as the reference aligns with the mocktime-based timestamps in peer info.

### 3. Widened `vspan` from 60s to `(COINBASE_MATURITY + 5) * 60`

```python
# Original (Bitcoin Core):
for node, peer, field in product(range(self.num_nodes), range(2), ['last_block', 'last_transaction']):
    assert_approx(peer_info[node][peer][field], time_now, vspan=60)

# Adapted (ReddCoin):
time_vspan = (COINBASE_MATURITY + 5) * 60
for node, peer, field in product(range(self.num_nodes), range(2), ['last_block', 'last_transaction']):
    if peer_info[node][peer][field] != 0:
        assert_approx(peer_info[node][peer][field], time_now, vspan=time_vspan)
```

**Why**: PoS block generation advances mocktime by 60 seconds per block. After generating `COINBASE_MATURITY + 2` blocks (62 blocks with `COINBASE_MATURITY = 60`), mocktime has advanced by approximately 3720 seconds. The peer info timestamps for `last_block` and `last_transaction` may have been recorded at various points during this generation, so a wide vspan of `(COINBASE_MATURITY + 5) * 60` seconds is needed to accommodate the full range of mocktime values across all generated blocks.

The check also skips values of `0`, which indicate that no block or transaction has been exchanged with that particular peer.

## Running the Test

```bash
python3 test/functional/rpc_net.py
```

## Related Files

- `test/functional/test_framework/test_node.py`: `generate()` method with automatic mocktime advancement (60s per block)
- `test/functional/test_framework/blocktools.py`: Defines `COINBASE_MATURITY` (60 for ReddCoin)
