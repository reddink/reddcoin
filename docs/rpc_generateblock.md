# rpc_generateblock.py — ReddCoin PoS Adaptation

## Overview

The `generateblock` RPC creates a block with a specific set of user-supplied transactions. In Bitcoin Core this always creates PoW blocks. In ReddCoin, blocks after height 89 (regtest `nLastPowHeight`) must be PoS, so both the C++ RPC and the functional test were adapted.

## C++ Changes (`src/rpc/mining.cpp`)

### Problem

The original `generateblock()` unconditionally created a PoW block template via `CreateNewBlock(coinbase_script)` and solved it with `GenerateBlock()` (nonce grinding). This fails on regtest after height 89 because PoS blocks are required.

### Solution

Added a PoW/PoS branching path, following the same pattern used by `generatetoaddress()`:

1. **Check if PoS is needed**: `chainman.ActiveChain().Height() >= nLastPowHeight`
2. **PoS path**:
   - Get wallet via `GetWalletForJSONRPCRequest(request)`
   - Reserve a destination from the wallet keypool
   - Create block template with `CreateNewBlock(scriptPubKey, pwallet, &fPoSCancel)` which builds a coinstake
   - Insert user-specified transactions, call `RegenerateCommitments` and `TestBlockValidity`
   - Sign with `SignBlock()` and submit via `ProcessNewBlock()`
3. **PoW path**: Original behavior unchanged — `CreateNewBlock(coinbase_script)` + `GenerateBlock()` nonce grind

### `output` Parameter Behavior

In PoS mode, the `output` address/descriptor parameter is **not used** for the block template. The coinbase in a PoS block does not carry the block reward — the coinstake does. The `output` parameter is still validated (address parsing, descriptor checks) but has no effect on block contents. This is consistent with how PoS blocks work: the reward destination is determined by the coinstake input, not by the coinbase script.

## Test Changes (`test/functional/rpc_generateblock.py`)

### Setup Changes

| Aspect | Bitcoin Core (original) | ReddCoin (adapted) |
|--------|------------------------|-------------------|
| `setup_clean_chain` | `True` (start from genesis) | `False` (use 199-block cache) |
| Maturity setup | `generatetoaddress(60, addr)` | Not needed (cache provides mature coins) |
| Time advancement | Not needed | `advance_time_for_pos(node, 600)` before staking |

### Assertion Changes

| Test | Bitcoin Core | ReddCoin | Reason |
|------|-------------|----------|--------|
| Empty block tx count | `len(tx) == 1` | `len(tx) == 2` | PoS has coinbase + coinstake |
| Coinbase address check | `tx[0].vout[0].address == address` | Removed | PoS coinbase doesn't carry reward to the specified address |
| Block with user tx count | `len(tx) == 2` | `len(tx) == 3` | coinbase + coinstake + user tx |
| User tx index | `tx[1]` | `tx[2]` | Shifted by coinstake at index 1 |
| `combo_address` variables | Defined and asserted | Removed | No coinbase address to verify |

### Retry Logic

A `generateblock_pos()` wrapper handles PoS probabilistic failures:
- Retries up to 5 times if coinstake search fails
- Advances mocktime by 60 seconds between retries
- Used for all successful-path `generateblock` calls

The out-of-order txs error test adds an explicit `advance_time_for_pos(node, 600)` before the call since it uses `assert_raises_rpc_error` directly (can't use the retry wrapper).

Error tests that fail during input validation (missing txid, invalid raw tx, invalid address, ranged descriptor, missing private key) don't need retry logic because they fail before reaching the PoS block creation path.

### Tests Preserved

All original test scenarios are preserved:

1. Empty block to address — validates block creation
2. Empty block to `addr()` descriptor — validates descriptor parsing
3. Empty block to `combo()` descriptor (compressed key) — validates combo descriptor
4. Empty block to `combo()` descriptor (uncompressed key) — validates combo descriptor
5. Mempool transactions not mined — validates selective tx inclusion
6. Block with txid from mempool — validates txid-based inclusion
7. Block with raw transaction — validates raw tx inclusion and hex roundtrip
8. Out-of-order chained transactions — validates dependency ordering enforcement
9. Missing txid error — validates mempool lookup
10. Invalid raw tx error — validates hex decoding
11. Invalid address error — validates address parsing
12. Ranged descriptor error — validates descriptor constraints
13. Missing private key error — validates descriptor key requirements

### What's Not Tested

The original test's validation that the `output` parameter controls the coinbase destination is not applicable in PoS mode. The `output` parameter is accepted and validated but does not affect the generated block's contents.
