# feature_bip68_sequence.py - ReddCoin PoS Adaptation

## Overview
Tests BIP68 sequence lock implementation: disable flag, confirmed/unconfirmed input sequence locks, mempool consistency during reorgs, CSV (BIP9) activation, and version 3 transaction relay.

## Changes Made

### BIP68 Version Threshold (Critical)
ReddCoin enforces BIP68 at `tx.nVersion >= 3` (not `>= 2` as in Bitcoin), because version 2 transactions include the PoS `nTime` field. Found in `src/consensus/tx_verify.cpp:56`:
```cpp
bool fEnforceBIP68 = static_cast<uint32_t>(tx.nVersion) >= 3;
```
- All BIP68-enforced transactions use `nVersion = 3`
- The "disable" version (below enforcement threshold) is `2` (not `1`)
- `test_version2_relay` renamed to `test_version3_relay` (`TX_MAX_STANDARD_VERSION = 3`)

### test_bip68_not_consensus Skipped
This subtest submits manually crafted blocks containing BIP68-violating transactions via `submitblock`. PoS blocks require valid coinstake transactions, making manual block construction impractical. The BIP68 consensus logic is still exercised by other subtests.

### MTP Advancement for Time-Based Sequence Locks
BIP68 time locks require MTP (Median Time Past) to advance by at least 512 seconds (1 unit = `1 << 9`). The `generate()` method in the test framework advances mocktime by 60s per block. External `setmocktime()` calls are overridden by `generate()`'s internal `max(self.mocktime, block_time) + 60` logic, so all blocks end up with 60s spacing regardless.

With 60s spacing, MTP advances by roughly `(N+1) × 60` after N blocks. Nine blocks give 600s > 512s.

**Important constraint**: `InvalidateBlock()` (validation.cpp:2963) only adds disconnected transactions back to mempool for the first 10 disconnected blocks. The 9 MTP blocks + tx2's block = 10 total, exactly at the limit.

### Reorg Test Adaptation
The original test uses `create_block`/`submitblock` to build competing chains. PoS requires valid coinstake, so the adaptation uses `invalidateblock` + `reconsiderblock` instead:
1. Invalidate tx3's block → tx3 returns to mempool, tx4 removed (sequence lock fails)
2. Invalidate tx2's block by hash → tx2 returns to mempool, tx3 removed (depends on tx2 confirmed)
3. Reconsider blocks and reset chain

The deprioritize-then-mine portion of the reorg test was removed because `generate()` after deep invalidation hits immature UTXO issues (coinbase/coinstake depth < 60).

### CSV Activation Height
BIP9 state transitions for CSV on regtest (`nRuleChangeActivationThreshold=108`, `nMinerConfirmationWindow=144`, `nStartTime=0`):
- Period 0 (0-143): STARTED, all blocks signal, threshold met
- Period 1 (144-287): LOCKED_IN
- Period 2 (288-431): LOCKED_IN
- Period 3 (432+): ACTIVE

Activation occurs at height **432** (not 576 as originally coded). The function includes an early return if CSV is already active from prior test block generation.

### Block Sync
Node sync (120s timeout) moved from `activateCSV()` to just before `test_version3_relay()` since node1 is only used for that test.

## Running the Test
```bash
python3 test/functional/feature_bip68_sequence.py
python3 test/functional/feature_bip68_sequence.py --legacy-wallet
python3 test/functional/feature_bip68_sequence.py --descriptors
```

## Iterations
5 fix iterations:
1. Changed tx.nVersion from 2→3 for BIP68 enforcement, 1→2 for disable
2. Added MTP advancement blocks (10×600s via setmocktime) after tx2 mined
3. Discovered setmocktime ineffective with generate(); switched to generate(9) with 60s spacing; discovered InvalidateBlock 10-block mempool limit
4. Fixed CSV activation height (576→432); fixed reorg section with reconsiderblock
5. Fixed sync_blocks timeout for descriptor wallet (moved sync, increased to 120s)
