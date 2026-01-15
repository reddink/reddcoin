# p2p_getaddr_caching.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/p2p_getaddr_caching.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test validates addr response caching behavior:
- Multiple getaddr requests within a short time should return the same cached response
- After cache timeout (3 days), a new getaddr request should return a different response
- Tests that MAX_ADDR_TO_SEND (1000) addresses are returned in responses

## Key Challenges

### 1. Port Number Differences

ReddCoin uses different network ports than Bitcoin:
- Bitcoin regtest: 8333
- ReddCoin regtest: 45444

The test uses `addpeeraddress` RPC to populate AddrMan with test addresses.

**Solution**: Define `REDDCOIN_REGTEST_PORT = 45444` constant and use it in `addpeeraddress()` calls.

### 2. Mocktime Initialization

The original test used `int(time.time())` for mocktime, which can cause issues with ReddCoin's P2P timeout checks when there's a mismatch between mocktime and real time.

**Solution**: Initialize mocktime from cache block time:
```python
self.mocktime = self.nodes[0].getblockheader(self.nodes[0].getbestblockhash())['time'] + 600
self.nodes[0].setmocktime(self.mocktime)
```

### 3. P2P Connection Reliability

ReddCoin has a mocktime bug that can cause P2P peer disconnections when mocktime differs significantly from real time.

**Solution**: Add `-whitelist=127.0.0.1` to prevent timeout-based disconnections.

## Changes Made

### 1. Imports and Constants

Removed `import time` (no longer needed), added `advance_time_for_pos` import for consistency, and defined `REDDCOIN_REGTEST_PORT`:
```python
from test_framework.util import (
    advance_time_for_pos,
    assert_equal,
)

REDDCOIN_REGTEST_PORT = 45444
```

### 2. Test Setup

Added wallet requirement and P2P whitelist:
```python
def set_test_params(self):
    self.num_nodes = 1
    self.extra_args = [['-whitelist=127.0.0.1']]

def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

### 3. Mocktime Handling

Changed from `int(time.time())` to cache-based mocktime:
```python
def run_test(self):
    # Initialize mocktime from cache block time
    self.mocktime = self.nodes[0].getblockheader(self.nodes[0].getbestblockhash())['time'] + 600
    self.nodes[0].setmocktime(self.mocktime)
```

### 4. Port Number Update

Changed from Bitcoin port to ReddCoin port:
```python
self.nodes[0].addpeeraddress(a, REDDCOIN_REGTEST_PORT)
```

## Test Behavior

1. Uses test cache (`setup_clean_chain = False` by default) with 199 pre-generated blocks
2. Populates AddrMan with 10,000 test addresses
3. Sends 5 getaddr requests within short time intervals (5 minutes apart)
4. Verifies all 5 responses are identical (cached)
5. Advances time by 3 days to invalidate cache
6. Sends new getaddr request and verifies response is different

## Running the Test

```bash
python3 test/functional/p2p_getaddr_caching.py

# With verbose output
python3 test/functional/p2p_getaddr_caching.py --loglevel=DEBUG
```

## Related Files

- `src/net_processing.cpp`: Addr message processing and caching logic
- `src/addrman.cpp`: Address manager for peer discovery
- `test/functional/test_framework/p2p.py`: P2PInterface class
- `test/functional/test_framework/messages.py`: msg_getaddr class
