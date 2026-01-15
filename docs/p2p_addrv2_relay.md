# p2p_addrv2_relay.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/p2p_addrv2_relay.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test validates addrv2 (BIP 155) P2P message relay functionality:
- Oversized addrv2 message handling (>1000 addresses triggers misbehavior)
- Address relay to connected peers
- I2P address handling (not added to addrman without I2P reachability)

## Key Challenges

### 1. Port Number Differences

ReddCoin uses different network ports than Bitcoin:
- Bitcoin regtest: 8333
- ReddCoin regtest: 45444

**Solution**: Define `REDDCOIN_REGTEST_PORT = 45444` constant and use it for test address creation.

### 2. Mocktime-Based Address Timestamps

The original test creates addresses at module load time using `time.time()`. This causes issues when mocktime is used during the test.

**Solution**: Create addresses dynamically in `run_test()` using the initialized mocktime value:
```python
def create_test_addrs(mocktime):
    addrs = []
    for i in range(10):
        addr = CAddress()
        addr.time = mocktime + i
        # ...
    return addrs
```

### 3. Socket Timeout on Mocktime Jump

The original test advances mocktime by 30 minutes in one jump to trigger addr relay. This causes ReddCoin's socket timeout check to disconnect peers (1800 second timeout threshold).

**Solution**: Advance mocktime gradually in 60-second increments with pings to keep connections alive:
```python
for _ in range(30):  # 30 minutes total
    self.mocktime += 60
    self.nodes[0].setmocktime(self.mocktime)
    addr_source.sync_with_ping()
    if "addrv2" in addr_receiver.last_message:
        break
    time.sleep(0.1)
```

### 4. Wallet Requirement

ReddCoin's test framework requires wallet support for certain operations.

**Solution**: Add wallet requirement check:
```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

## Changes Made

### 1. Imports and Constants

Added `REDDCOIN_REGTEST_PORT = 45444` constant.

### 2. Dynamic Address Creation

Moved address creation from module-level to a function called in `run_test()`:
- `create_test_addrs(mocktime)` - Creates 10 test addresses using mocktime
- Uses `REDDCOIN_REGTEST_PORT` instead of Bitcoin's 8333

### 3. AddrReceiver Class

Modified to accept expected addresses as constructor parameter instead of using global `ADDRS`.

### 4. Whitelist Configuration

Added both whitelists to prevent disconnections:
```python
self.extra_args = [["-whitelist=addr@127.0.0.1", "-whitelist=127.0.0.1"]]
```
- `addr@127.0.0.1` - Grants addr relay permissions
- `127.0.0.1` - Prevents timeout disconnections from mocktime jumps

### 5. Gradual Mocktime Advancement

Replaced single 30-minute mocktime jump with gradual advancement loop to avoid socket timeout disconnections.

## Running the Test

```bash
python3 test/functional/p2p_addrv2_relay.py

# With verbose output
python3 test/functional/p2p_addrv2_relay.py --loglevel=DEBUG
```

## Related Files

- `src/net_processing.cpp` - Addrv2 message processing and relay logic
- `src/addrman.cpp` - Address manager for peer discovery
- `test/functional/test_framework/p2p.py` - P2PInterface class
- `test/functional/test_framework/messages.py` - CAddress and msg_addrv2 classes
- `docs/p2p_addr_relay.md` - Similar adaptations for addr (v1) relay test
