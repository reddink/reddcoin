# feature_versionbits_warning.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/feature_versionbits_warning.py` to work with ReddCoin's Proof-of-Stake consensus mechanism.

## Problem

The original Bitcoin Core test generates ~578 blocks to exercise the BIP9 versionbits warning system. Two issues arise with ReddCoin:

1. **`generatetoaddress(N, addr)` fails at PoS heights** - No automatic time advancement for staking. After height 89 (nLastPowHeight), PoS blocks require mocktime advancement and valid coinstake transactions.

2. **`send_blocks_with_version` builds manual PoW blocks rejected after height 89** - The original function creates blocks with `create_block(tip, create_coinbase(...), block_time)`, which produces structurally PoW blocks (coinbase only, no coinstake). These are rejected by the node at PoS heights.

3. **`MinBIP9WarningHeight` was set to 483840 for regtest** - This value was copied from testnet and prevented BIP9 versionbits warnings from being generated below height 483840. The test only reaches height 578.

## Solution

### 1. Replace `generatetoaddress` with `node.generate`

`node.generate(N)` handles the PoW-to-PoS transition automatically:
- Advances mocktime by 60 seconds per block
- Has internal retry logic for PoS staking failures
- Works for both PoW (heights 0-89) and PoS (heights 90+) blocks

### 2. Adapt `send_blocks_with_version` for PoS

The function now has two paths:

**PoW path (height < 89):** Uses original `create_block` + `create_coinbase` + `solve()` approach. Blocks are batched and sent with a single `sync_with_ping()` at the end.

**PoS path (height >= 90):** Uses `getblocktemplate` + `create_block(tmpl=, version=)` + `sign_block`. Each block requires:
- `advance_time_for_pos()` to age coins for staking
- `getblocktemplate()` to get a valid coinstake from the node's wallet
- `create_block(tmpl=tmpl, version=version)` to build the block with the custom version
- `sign_block()` with the coinstake's private key
- Individual `sync_with_ping()` after each block (since `getblocktemplate` for the next block depends on the previous one being accepted)
- Retry logic for "no valid coinstake found" errors

### 3. Fix regtest `MinBIP9WarningHeight`

Changed from `483840` to `0` in `src/chainparams.cpp`. This is safe because the `WarningBitsConditionChecker::Condition` function already has a guard:

```cpp
((g_versionbitscache.ComputeBlockVersion(pindex->pprev, params) >> bit) & 1) == 0
```

This check ensures warnings only fire for bits NOT set by `ComputeBlockVersion` (i.e., bits not assigned to any known deployment). Known deployments (CSV bit 2, SegWit bit 3, Taproot bit 4) are excluded automatically, regardless of `MinBIP9WarningHeight`.

### 4. Add `-whitelist=127.0.0.1`

Required for P2P tests with mocktime to prevent timeout disconnections caused by the `nLastRecv` mocktime/realtime mismatch in `net.cpp`.

## Files Modified

### `test/functional/feature_versionbits_warning.py`

- Added imports: `key_to_p2pkh`, `sign_block`, `NORMAL_GBT_REQUEST_PARAMS`, `advance_time_for_pos`
- Added `-whitelist=127.0.0.1` to `extra_args`
- Added `get_signing_key()` helper (follows `p2p_filter.py` signing key extraction pattern)
- Adapted `send_blocks_with_version()` with PoW/PoS dual path
- Replaced all `generatetoaddress()` calls with `node.generate()`
- Removed unused `node_deterministic_address` variable

### `src/chainparams.cpp`

- Changed regtest `MinBIP9WarningHeight` from `483840` to `0`

## Key Techniques

### Building PoS Blocks with Custom Version Bits

```python
advance_time_for_pos(node, seconds=60)
tmpl = node.getblocktemplate(NORMAL_GBT_REQUEST_PARAMS)
block = create_block(tmpl=tmpl, version=VB_UNKNOWN_VERSION)
block.solve()

signing_key = self.get_signing_key(node, block)
sign_block(block, signing_key)

peer.send_message(msg_block(block))
peer.sync_with_ping()
```

The `version=` parameter to `create_block` overrides the template's version, allowing custom versionbits to be set while preserving the valid PoS block structure (coinstake, block signature, etc.).

### Signing Key Extraction

The `get_signing_key()` method extracts the private key for signing PoS blocks:

1. Decodes the coinstake transaction (`block.vtx[1]`)
2. Looks for the address in `vout[1].scriptPubKey` (the staking output)
3. For P2PK scripts (no `address` field), parses the pubkey from `asm` and converts via `key_to_p2pkh()`
4. Calls `node.dumpprivkey(address)` to get the WIF private key
5. Falls back to the deterministic key if extraction fails

## Block Height Layout

With VB_PERIOD=144, VB_THRESHOLD=108, and nLastPowHeight=89:

| Heights | Count | Source | Version |
|---------|-------|--------|---------|
| 1-144 | 144 | `node.generate(144)` | Normal (0x2000001c) |
| 145-251 | 107 | `send_blocks_with_version` | 0x28000000 (bit 27) |
| 252-288 | 37 | `node.generate(37)` | Normal |
| 289-396 | 108 | `send_blocks_with_version` | 0x28000000 (bit 27) |
| 397-432 | 36 | `node.generate(36)` | Normal |
| 433-576 | 144 | `node.generate(144)` | Normal |
| 577-578 | 2 | `node.generate(1)` x2 | Normal |

**BIP9 state transitions for bit 27:**
- Period 0 (heights 0-143): DEFINED
- Period 1 (heights 144-287): STARTED (107 signaling < 108 threshold, stays STARTED)
- Period 2 (heights 288-431): STARTED -> LOCKED_IN (108 signaling >= 108 threshold)
- Period 3 (heights 432-575): LOCKED_IN -> ACTIVE
- Period 4 (heights 576+): ACTIVE (warning generated)

## Verification

```bash
python3 test/functional/feature_versionbits_warning.py
```

Test runs in approximately 30 seconds.
