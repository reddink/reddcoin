# p2p_node_network_limited.py - ReddCoin Test Adaptation

## Overview

The `p2p_node_network_limited.py` test verifies NODE_NETWORK_LIMITED (BIP 159) functionality for pruned nodes. It tests that a node configured with `-prune=550` correctly signals NODE_NETWORK_LIMITED in its service flags and responds appropriately to block requests.

## Test Status: SKIPPED

**This test cannot be adapted for ReddCoin due to a fundamental incompatibility.**

## The Incompatibility

### ReddCoin PoS Requirement
ReddCoin's Proof-of-Stake consensus requires `-txindex=1` for the `CreateCoinStake` function to locate transaction outputs needed for staking. The test framework automatically adds this flag to all nodes.

### NODE_NETWORK_LIMITED Requirement
The NODE_NETWORK_LIMITED test requires `-prune=550` to enable pruning mode, which triggers the node to signal NODE_NETWORK_LIMITED in its service flags.

### Conflict
These two requirements are mutually exclusive:
- `-txindex` maintains a full transaction index
- `-prune` deletes old block data to save disk space
- Bitcoin Core explicitly rejects running with both flags: "Prune mode is incompatible with -txindex"

## What the Test Validates

For reference, the original test validates:

1. **Service Flag Signaling**: Pruned node signals `NODE_NETWORK_LIMITED | NODE_WITNESS`
2. **Block Serving Limits**: Node serves blocks within 288+2 of tip, disconnects peers requesting older blocks
3. **Address Relay**: Node relays its address with correct service flags
4. **IBD Behavior**: Nodes in Initial Block Download cannot sync from NODE_NETWORK_LIMITED peers
5. **Post-IBD Sync**: After exiting IBD, nodes can sync recent blocks from pruned peers

## Skip Implementation

```python
def skip_test_if_missing_module(self):
    # ReddCoin: Prune mode (-prune=550) is incompatible with -txindex
    # which is required for PoS staking. This test cannot be adapted.
    raise SkipTest("Prune mode incompatible with ReddCoin PoS (requires -txindex)")
```

## Potential Future Solutions

1. **Disable txindex for specific tests**: Modify test framework to allow tests to opt-out of automatic `-txindex` addition. However, this would require the test to avoid any block generation (since PoS staking needs txindex).

2. **Mock NODE_NETWORK_LIMITED**: Test the service flag logic without actually running in prune mode. This would require significant code changes.

3. **PoW-only test mode**: Run the test using only PoW blocks (first 89 blocks on regtest), but NODE_NETWORK_LIMITED requires 288+ blocks which exceeds the PoW limit.

None of these solutions are practical, so the test remains skipped.

## Running the Test

```bash
python3 test/functional/p2p_node_network_limited.py
# Output: Test Skipped: Prune mode incompatible with ReddCoin PoS (requires -txindex)
```

## Related Files

- `src/init.cpp` - Prune/txindex incompatibility check
- `src/net_processing.cpp` - NODE_NETWORK_LIMITED block serving logic
- `src/validation.h:66` - `DEFAULT_MIN_RELAY_TX_FEE = 100000`
- `test/functional/test_framework/test_framework.py:401-404` - Automatic txindex addition
