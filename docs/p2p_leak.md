# p2p_leak.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/p2p_leak.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies that nodes don't send unexpected messages before handshake completion. It connects peers that don't complete the P2P handshake and verifies:
1. Nodes only send VERSION/VERACK and feature negotiation messages (WTXIDRELAY, SENDADDRV2) before VERACK
2. Peers are disconnected after timeout if handshake is incomplete
3. Version messages don't leak local address information
4. Old protocol versions are rejected

## Key Challenges

### 1. Protocol Version Differences

ReddCoin uses different protocol versions than Bitcoin Core:
- `MIN_PEER_PROTO_VERSION = 80001` (Bitcoin: 31800)
- `WTXID_RELAY_VERSION = 80016` (Bitcoin: 70016)

The test's pre-wtxidrelay peer needed to use version 80015 instead of 70015.

### 2. Mocktime vs Real Time Bug

**Critical Issue**: ReddCoin has a bug where `nTimeConnected` uses real time (`GetTimeSeconds()`) but `InactivityCheck` uses mocktime (`GetTime<>()`).

When the cache is loaded with mocktime set to 2022 but real time is 2026:
- `nTimeConnected` = 2026 timestamp
- `InactivityCheck` compares against mocktime (2022)
- Check `nTimeConnected + timeout < mocktime` is always FALSE

**Solution**: Sync mocktime to real time at test start:
```python
self.nodes[0].setmocktime(int(time.time()))
```

### 3. advance_time_for_pos() Overwrites Mocktime

The `advance_time_for_pos()` helper sets mocktime based on the cache's block times (2022), which breaks the peer timeout fix.

**Solution**: Use manual mocktime advancement based on real time:
```python
current_mocktime = int(time.time()) + 600
self.nodes[0].setmocktime(current_mocktime)
```

### 4. No Whitelist for Timeout Testing

Unlike most P2P tests, this test cannot use `-whitelist=127.0.0.1` because it specifically tests peer timeout disconnections, which are bypassed for whitelisted peers.

### 5. SENDADDRV2 Version Check

In ReddCoin, SENDADDRV2 is sent if `version >= 70016` (hardcoded), while WTXIDRELAY requires `version >= 80016`. This means version 80015 peers receive SENDADDRV2 but not WTXIDRELAY.

**Note**: This may be a bug in `src/net_processing.cpp:2642` where the hardcoded 70016 should potentially be updated to use `WTXID_RELAY_VERSION`.

## Changes Made

### 1. Test Setup

```python
def set_test_params(self):
    self.num_nodes = 1
    self.setup_clean_chain = False  # Use cache with 199 blocks
    # Note: No whitelist - this test specifically verifies peer timeout disconnections
    self.extra_args = [[f"-peertimeout={PEER_TIMEOUT}"]]

def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()  # Required for generate()
```

### 2. Mocktime Synchronization

```python
def run_test(self):
    # ReddCoin: Sync mocktime to real time so peer timeout checks work correctly
    self.nodes[0].setmocktime(int(time.time()))
```

### 3. Protocol Version Update

Changed pre-wtxidrelay peer version from 70015 to 80015:
```python
pre_wtxidrelay_peer.send_message(self.create_old_version(80015))
```

### 4. Block Generation with Real-Time Mocktime

```python
current_mocktime = int(time.time()) + 600
self.nodes[0].setmocktime(current_mocktime)
for attempt in range(10):
    try:
        self.nodes[0].generate(nblocks=1)
        break
    except Exception as e:
        if "no valid coinstake found" in str(e) and attempt < 9:
            current_mocktime += 60
            self.nodes[0].setmocktime(current_mocktime)
            continue
        raise
```

### 5. Time Validation Update

Use block time instead of `time.time()` for version message validation:
```python
current_time = self.nodes[0].getblockheader(self.nodes[0].getbestblockhash())['time']
```

### 6. Starting Height Assertion

Updated from 201 to 200 (cache has 199 blocks + 1 generated):
```python
assert_equal(ver.nStartingHeight, 200)
```

## Test Behavior

1. Sync mocktime to real time
2. Connect three test peers with incomplete handshakes
3. Generate a PoS block (using real-time-based mocktime)
4. Wait for peer timeout (5 seconds)
5. Verify peers received only expected messages
6. Verify all incomplete-handshake peers were disconnected
7. Verify version message doesn't leak local address
8. Verify obsolete protocol versions are rejected

## Running the Test

```bash
python3 test/functional/p2p_leak.py

# With verbose output
python3 test/functional/p2p_leak.py --loglevel=DEBUG
```

## Related Files

- `src/net.cpp:1316-1335` - InactivityCheck implementation
- `src/net.cpp:2978` - nTimeConnected set with GetTimeSeconds()
- `src/net_processing.cpp:2637-2648` - WTXIDRELAY and SENDADDRV2 version checks
- `src/version.h` - Protocol version constants

## Known Issues

### nTimeConnected vs Mocktime Bug

The root cause is in `src/net.cpp`:
- Line 2978: `nTimeConnected(GetTimeSeconds())` - uses real time
- Line 1321: `GetTime<std::chrono::seconds>()` - uses mocktime

This mismatch causes timeout checks to fail when mocktime differs significantly from real time. A proper fix would be to use mockable time consistently.
