# p2p_tx_download.py - ReddCoin PoS Adaptations

This document describes the adaptations made to the Bitcoin Core `p2p_tx_download.py` functional test for ReddCoin's Proof-of-Stake consensus.

## Overview

The `p2p_tx_download.py` test verifies transaction download behavior:
- Expiry fallback: when a peer doesn't respond, another peer is selected
- Disconnect fallback: when a peer disconnects, another peer is selected
- Notfound fallback: when a peer responds with notfound, another peer is selected
- Preferred vs non-preferred peer download timing
- TXID relay delay behavior
- Large inv batch handling with/without relay permission
- In-flight request limits
- Transaction propagation between nodes

## Key ReddCoin Adaptations

### 1. Whitelist and Peertimeout for P2P Stability

ReddCoin tests that jump mocktime forward significantly (e.g., from cache time in 2022 to real time in 2026) can trigger peer disconnections due to timeout calculations. The test uses:
- `-whitelist=noban@127.0.0.1` to prevent banning
- `-peertimeout=999999999` to prevent timeout disconnections when mocktime jumps

```python
def set_test_params(self):
    self.num_nodes = 2
    # ReddCoin: Add whitelist and long peertimeout to prevent mocktime-related
    # P2P disconnections when test jumps mocktime forward significantly
    self.extra_args = [['-whitelist=noban@127.0.0.1', '-peertimeout=999999999']] * self.num_nodes
```

**Why peertimeout is needed**: Even with the mocktime fix (using `GetTime<std::chrono::seconds>()` consistently), tests that call `setmocktime(int(time.time()) + X)` jump from cache time (~2022) to real time (~2026). This 4-year gap exceeds the default 60-second peer timeout, causing immediate disconnection.

### 2. Tip-Based Mocktime

Instead of using `time.time()` for mocktime (which could be years different from cache block timestamps), the test uses tip-based mocktime:

```python
# ReddCoin: Use tip-based mocktime to avoid timestamp mismatch issues
tip_time = self.nodes[0].getblockheader(self.nodes[0].getbestblockhash())['time']
mock_time = tip_time + 300
self.nodes[0].setmocktime(mock_time)
```

This pattern is applied to:
- `test_expiry_fallback` (after restart_node)
- `test_preferred_inv` (both preferred and non-preferred cases)
- `test_txid_inv_delay`
- `test_large_inv_batch` (both with and without relay permission)
- `test_in_flight_max`
- `test_tx_requests`
- The run_test loop for batch tests

### 3. Non-Preferred Peer Testing

To test non-preferred peer behavior (which requires no whitelist), the test explicitly restarts the node without whitelist but keeps peertimeout:

```python
def test_preferred_inv(self, preferred=False):
    if preferred:
        self.restart_node(0, extra_args=['-whitelist=noban@127.0.0.1', '-peertimeout=999999999'])
    else:
        # ReddCoin: Restart WITHOUT whitelist to test non-preferred peer behavior
        # Keep peertimeout to prevent mocktime disconnections
        self.restart_node(0, extra_args=['-peertimeout=999999999'])
```

### 4. Wallet Requirement

The test uses wallet RPCs (`listunspent`, `signrawtransactionwithwallet`), so wallet availability is required:

```python
def skip_test_if_missing_module(self):
    # ReddCoin: test_inv_block uses wallet RPCs
    self.skip_if_no_wallet()
```

### 5. Dynamic UTXO Selection

Instead of hard-coding block 1's coinbase (which may be spent in the cache), the test uses `listunspent` to find available UTXOs:

```python
def test_inv_block(self):
    # ReddCoin: Use listunspent to find an available UTXO instead of hard-coding block 1
    # Block 1's coinbase may have been spent in cache blocks
    utxos = self.nodes[0].listunspent()
    assert len(utxos) > 0, "No UTXOs available for test_inv_block"
    utxo = utxos[0]
```

### 6. Fee Adjustments

ReddCoin uses a smaller reasonable fee to avoid "fee exceeds max" errors:

```python
# ReddCoin: Use a reasonable fee (0.001 RDD) to avoid "fee exceeds max" errors
# For large UTXOs like coinbase (10000+ RDD), we need to output most of the value
fee = 0.001
output_amount = round(float(utxo['amount']) - fee, 8)
```

### 7. Relay Permission Handling

For `test_large_inv_batch`, the test combines `relay` and `noban` permissions with peertimeout:

```python
# ReddCoin: Use relay,noban to get relay permission and prevent mocktime disconnections
self.restart_node(0, extra_args=['-whitelist=relay,noban@127.0.0.1', '-peertimeout=999999999'])
```

### 8. Per-Test Configuration

The run_test loop handles different test requirements:
- `test_in_flight_max`: Needs non-preferred peers (no whitelist, but keeps peertimeout)
- `test_inv_block`: Needs stable inter-node connections (whitelist + peertimeout)
- `test_tx_requests`: Needs stable inter-node connections (whitelist + peertimeout)

```python
for test in [self.test_in_flight_max, self.test_inv_block, self.test_tx_requests]:
    self.stop_nodes()
    # ReddCoin: test_in_flight_max needs non-preferred peers (no whitelist)
    # test_inv_block and test_tx_requests need stable inter-node connections (whitelist)
    # All tests need peertimeout to prevent mocktime disconnections
    if test == self.test_in_flight_max:
        self.start_nodes(extra_args=[['-peertimeout=999999999']] * self.num_nodes)
    else:
        # Use whitelist to prevent mocktime disconnection between nodes
        self.start_nodes()
```

## Address Constant Fix

The `ADDRESS_BCRT1_UNSPENDABLE` constant in `test/functional/test_framework/address.py` was updated with the correct checksum for ReddCoin's `rcrt` HRP:

```python
# Before (invalid checksum):
ADDRESS_BCRT1_UNSPENDABLE = 'rcrt1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqajapww'

# After (valid checksum):
ADDRESS_BCRT1_UNSPENDABLE = 'rcrt1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq5tftuu'
```

## Test Configuration

```python
def set_test_params(self):
    self.num_nodes = 2
    # ReddCoin: Add whitelist and long peertimeout to prevent mocktime-related
    # P2P disconnections when test jumps mocktime forward significantly
    self.extra_args = [['-whitelist=noban@127.0.0.1', '-peertimeout=999999999']] * self.num_nodes

def skip_test_if_missing_module(self):
    # ReddCoin: test_inv_block uses wallet RPCs
    self.skip_if_no_wallet()
```

## Running the Test

```bash
# Standard run
python3 test/functional/p2p_tx_download.py

# With extended timeout (recommended for slower systems)
python3 test/functional/p2p_tx_download.py --timeout-factor=5

# With debug output
python3 test/functional/p2p_tx_download.py --loglevel=DEBUG
```

## Summary of Behavioral Differences

| Scenario | Bitcoin | ReddCoin |
|----------|---------|----------|
| P2P mocktime handling | No issues | Requires peertimeout + whitelist |
| Non-preferred peer test | Uses real time | Requires peertimeout without whitelist |
| Block 1 coinbase | Always available | May be spent in cache |
| Unspendable address | bcrt1q... checksum | rcrt1q... checksum |
| Fee handling | Fixed 0.025 BTC | Dynamic, typically 0.001 RDD |

## Related Files

- `src/net.cpp`: P2P connection management and mocktime bug location
- `src/net_processing.cpp`: Transaction download scheduling
- `test/functional/test_framework/address.py`: Address constants (updated)
- `test/CLAUDE.md`: General ReddCoin test framework documentation
