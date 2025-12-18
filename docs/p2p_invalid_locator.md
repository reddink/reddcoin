# p2p_invalid_locator.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/p2p_invalid_locator.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test validates that nodes properly handle invalid locators in `getheaders` and `getblocks` messages:
- Disconnect peers that send locators exceeding MAX_LOCATOR_SZ (101 hashes)
- Respond normally to locators within the limit

## Changes Made

### 1. Use Test Cache

```python
self.setup_clean_chain = False  # Use cache with 199 blocks
```

The test needs enough blocks to create locators with 101+ hashes. The cache provides 199 blocks, which is sufficient.

### 2. PoS Block Generation

The original test generates 1 block to get out of IBD. In ReddCoin PoS:

```python
# Advance time for PoS staking
advance_time_for_pos(node, seconds=600)

# Retry logic for probabilistic PoS generation
for attempt in range(10):
    try:
        node.generatetoaddress(1, node.get_deterministic_priv_key().address)
        break
    except Exception as e:
        if "no valid coinstake found" in str(e) and attempt < 9:
            advance_time_for_pos(node, seconds=300)
            continue
        raise
```

### 3. Whitelist with noban

```python
self.extra_args = [["-whitelist=noban@127.0.0.1"]]
```

**Why `noban` specifically?**

This test expects peers to be DISCONNECTED when sending invalid locators. Using plain `-whitelist=127.0.0.1` might prevent the expected disconnection.

The `noban` permission:
- Prevents the mocktime timeout bug from disconnecting peers prematurely
- Still allows protocol-level disconnections (like oversized locator rejection)
- Does NOT grant immunity from being disconnected for protocol violations

## Test Behavior

1. **Test oversized locator (102 hashes)**
   - Create locator with MAX_LOCATOR_SZ + 1 hashes
   - Send via `msg_getheaders` or `msg_getblocks`
   - Expect peer to be disconnected

2. **Test valid locator (101 hashes)**
   - Create locator with exactly MAX_LOCATOR_SZ hashes
   - Send via `msg_getheaders` or `msg_getblocks`
   - Expect proper response (headers or block inv)

## Key Constants

- `MAX_LOCATOR_SZ = 101` (defined in `test_framework/messages.py`)
- Cache height: 199 blocks
- Minimum blocks needed: 102 (for locator with 102 hashes referencing blocks 0-101)

## Common Issues

### "no valid coinstake found"

The test tries to generate a PoS block without sufficient coin age.

**Solution**: Add `advance_time_for_pos()` with retry logic before generating.

### Peer disconnected unexpectedly

The mocktime bug in ReddCoin can cause peers to be disconnected due to timeout calculations using mixed real/mock time.

**Solution**: Use `-whitelist=noban@127.0.0.1` to prevent timeout-based disconnections while still allowing protocol violations to trigger disconnection.

## Running the Test

```bash
python3 test/functional/p2p_invalid_locator.py

# With verbose output
python3 test/functional/p2p_invalid_locator.py --loglevel=DEBUG
```

## Related Files

- `test/functional/test_framework/messages.py`: MAX_LOCATOR_SZ constant
- `src/net_processing.cpp`: Locator validation logic
