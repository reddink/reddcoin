# p2p_addr_relay.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/p2p_addr_relay.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test validates P2P address relay functionality:
- Oversized addr message handling (>1000 addresses)
- Address relay to inbound and outbound peers
- `getaddr` request/response behavior
- Addr relay in `-blocksonly` mode
- Rate limiting of address processing

## Key Challenges

### 1. Port Number Differences

ReddCoin uses different network ports than Bitcoin:
- Bitcoin regtest: 8333
- ReddCoin regtest: 45444

The test creates addr messages with port numbers and validates received addresses have expected ports.

**Solution**: Define `REDDCOIN_REGTEST_PORT = 45444` constant and use it throughout:
- In `setup_addr_msg()` for creating test addresses
- In `setup_rand_addr_msg()` for random addresses
- In `addpeeraddress()` RPC calls
- In `AddrReceiver.on_addr()` for port validation

### 2. Mocktime Synchronization After Restart

The test restarts nodes in `blocksonly_mode_tests()` and `rate_limit_tests()`. After restart, nodes lose their mocktime setting, which can cause issues with addr message timing and P2P timeout checks.

**Solution**: After each `restart_node()`, sync mocktime based on cache block time:
```python
self.mocktime = self.nodes[0].getblockheader(self.nodes[0].getbestblockhash())['time'] + 600
self.nodes[0].setmocktime(self.mocktime)
```

### 3. Wallet Requirement

ReddCoin's test framework requires wallet support for certain operations, even in tests that don't explicitly use transactions.

**Solution**: Add wallet requirement check:
```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

## Changes Made

### 1. Imports and Constants

Added `advance_time_for_pos` import (for future use) and defined `REDDCOIN_REGTEST_PORT`:
```python
from test_framework.util import assert_equal, advance_time_for_pos

REDDCOIN_REGTEST_PORT = 45444
```

### 2. Wallet Requirement

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

### 3. Port Number Updates

All port references changed from `8333` to `REDDCOIN_REGTEST_PORT`:
- `AddrReceiver.on_addr()`: Port validation range
- `setup_addr_msg()`: `addr.port = REDDCOIN_REGTEST_PORT + i`
- `setup_rand_addr_msg()`: `addr.port = REDDCOIN_REGTEST_PORT`
- `getaddr_tests()`: `addpeeraddress(a, REDDCOIN_REGTEST_PORT)`

### 4. Mocktime Initialization

In `run_test()`, initialize mocktime from cache block time instead of real time:
```python
def run_test(self):
    self.mocktime = self.nodes[0].getblockheader(self.nodes[0].getbestblockhash())['time'] + 600
    self.nodes[0].setmocktime(self.mocktime)
```

### 5. Mocktime Sync After Restarts

In both `blocksonly_mode_tests()` and `rate_limit_tests()`, sync mocktime after restart:
```python
self.restart_node(0, [...])
self.mocktime = self.nodes[0].getblockheader(self.nodes[0].getbestblockhash())['time'] + 600
self.nodes[0].setmocktime(self.mocktime)
```

## Test Behavior

1. Uses test cache (`setup_clean_chain = False`) with 199 pre-generated blocks
2. Tests addr message size limits (1010 addresses triggers log warning)
3. Validates addr relay to 7 receivers with branching factor of 2
4. Tests outbound vs inbound peer getaddr behavior
5. Tests addr relay in blocksonly mode
6. Tests rate limiting of addr processing with token bucket algorithm

## Running the Test

```bash
python3 test/functional/p2p_addr_relay.py

# With verbose output
python3 test/functional/p2p_addr_relay.py --loglevel=DEBUG
```

## Related Files

- `src/net_processing.cpp`: Addr message processing and relay logic
- `src/addrman.cpp`: Address manager for peer discovery
- `test/functional/test_framework/p2p.py`: P2PInterface class
- `test/functional/test_framework/messages.py`: CAddress and msg_addr classes
