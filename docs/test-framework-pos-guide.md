# ReddCoin Test Framework - PoS Support

This document describes how to write tests that support ReddCoin's Proof-of-Stake (PoS) consensus mechanism.

## Overview

ReddCoin uses PoS after block 89 on regtest (nLastPowHeight = 89). The test framework has been updated to support PoS block generation, and multi-node tests now work correctly from genesis after fixing `nMinimumChainWork` in regtest.

## Key Concepts

### Coin Age Requirement
- PoS requires coins to have minimum age before they can stake
- Regtest: `nStakeMinAge = 10 seconds`
- Tests use 60-second spacing between blocks to ensure sufficient coinage

### Mocktime Synchronization
- All nodes must have synchronized mocktime to prevent peer disconnections
- The framework automatically syncs time every 10 blocks during generation
- Time drift between nodes can cause socket timeout issues

### Coinbase Maturity
- Coinbase outputs require 100 confirmations before they can be spent
- For multi-node tests where node1 needs to stake, node0 must generate 100+ blocks after sending coins to node1

## Using the Test Cache (Recommended)

The easiest way to test PoS functionality is to use the pre-generated cache with 199 blocks (90 PoW + 109 PoS).

### Setup
```python
class MyPosTest(BitcoinTestFramework):
    def set_test_params(self):
        self.num_nodes = 1
        self.setup_clean_chain = False  # Use cache with 199 blocks
```

### Benefits
- Nodes start with mature, aged coins ready for staking
- Avoids generating 90+ blocks in each test
- Cache blocks have proper time spacing for PoS
- Faster test execution

### Cache Keys
When using the cache (`setup_clean_chain = False`), the framework automatically imports cache staking keys into node wallets. This means:
- Nodes can immediately stake using cache UTXOs
- Node wallets will show large balances from cache coinbase outputs
- For tests that need isolated wallets, override `import_deterministic_coinbase_privkeys()`

### Example: feature_pos_basic.py
```python
def run_test(self):
    node = self.nodes[0]

    # Verify we started with cache
    initial_height = node.getblockcount()
    assert initial_height >= 199

    # Advance time to ensure coins have sufficient age
    advance_time_for_pos(node, seconds=600)

    # Generate PoS blocks with retry logic (PoS is probabilistic)
    max_attempts = 10
    for attempt in range(max_attempts):
        try:
            node.generatetoaddress(1, test_address)
            break
        except Exception as e:
            if "no valid coinstake found" in str(e):
                advance_time_for_pos(node, seconds=60)
            else:
                raise
```

## Generating Blocks from Genesis (Now Working!)

Multi-node tests from genesis now work correctly after the `nMinimumChainWork` fix.

### PoW Blocks (0-89)
```python
def run_test(self):
    # Generate PoW blocks - no special handling needed
    self.nodes[0].generate(89)  # Blocks 0-88
```

### PoS Blocks (90+)
```python
    # After PoW blocks, advance time to age coins
    from test_framework.util import advance_time_for_pos
    advance_time_for_pos(self.nodes[0], seconds=600)

    # Generate PoS blocks
    # Note: generate() automatically advances time by 60s per block
    self.nodes[0].generate(11)  # Blocks 89-99
```

### Multi-Node Tests from Genesis
```python
def run_test(self):
    # Node0 generates blocks
    self.nodes[0].generate(100)

    # Connect and sync to node1
    self.connect_nodes(0, 1)
    self.sync_all()  # Syncs time and blocks

    # Give node1 coins to stake
    node1_addr = self.nodes[1].getnewaddress()
    self.nodes[0].sendtoaddress(node1_addr, 100)
    self.nodes[0].generate(1)  # Confirm transaction

    # Generate 100 more blocks to mature the coins
    self.nodes[0].generate(100)
    self.sync_all()

    # Now node1 can stake
    advance_time_for_pos(self.nodes, seconds=600)
    self.nodes[1].generatetoaddress(1, node1_addr)
```

See `test/functional/feature_pos_sync.py` for a complete working example.

## Helper Functions

### `advance_time_for_pos(nodes, seconds=60)`
Advances mocktime on all specified nodes by the given number of seconds.

```python
from test_framework.util import advance_time_for_pos

# Advance time on single node
advance_time_for_pos(self.nodes[0], seconds=600)

# Advance time on all nodes
advance_time_for_pos(self.nodes, seconds=600)
```

### `generate()` Method Behavior
The `TestNode.generate()` method automatically:
- Advances mocktime by 60 seconds before each block
- Calls the framework's time sync callback every 10 blocks
- Works for both PoW and PoS blocks

```python
# This will create 10 blocks with 60-second spacing
blocks = self.nodes[0].generate(10)
```

### `sync_all()` Method
The framework's `sync_all()` method:
- Syncs mocktime across all nodes first
- Then syncs blocks via P2P
- Then syncs mempools

```python
# Always call after generating blocks in multi-node tests
self.nodes[0].generate(10)
self.sync_all()
```

## Important Fixes Applied

### nMinimumChainWork Fix (CRITICAL)
**What was fixed**: `src/chainparams.cpp` was using mainnet's `nMinimumChainWork` for regtest, preventing nodes at genesis from serving headers.

**Impact**: Multi-node tests from genesis now work! The "Ignoring getheaders from peer=0 because active chain has too little work" error is resolved.

**Technical details**:
- Regtest genesis has chainwork of only 2
- Mainnet value was 0x00000000000000000000000000000000000000001533efd8d716a517fe2c5008
- Now set to `uint256{}` (0) for regtest to allow any chainwork

## Known Issues and Workarounds

### PoS Block Generation is Probabilistic
**Issue**: `generatetoaddress` may fail with "no valid coinstake found" even with sufficient coin age.

**Workaround**: Use retry logic with time advancement:

```python
max_attempts = 10
for attempt in range(max_attempts):
    try:
        blockhash = node.generatetoaddress(1, address)[0]
        break
    except Exception as e:
        if "no valid coinstake found" in str(e):
            if attempt < max_attempts - 1:
                advance_time_for_pos(node, seconds=60)
        else:
            raise
```

### Block Generation After invalidateblock (FIXED)
**Previous Issue**: After calling `invalidateblock()`, subsequent `generate()` or `generatetoaddress()` calls would fail with "no valid coinstake found" even when many mature UTXOs existed.

**Root Cause**: `src/miner.cpp` line 168 declared a static variable `nLastCoinStakeSearchTime` that tracked the last time a coinstake search was performed. After `invalidateblock()`:

1. Before invalidation: `nLastCoinStakeSearchTime = 1642597003` (last successful block time)
2. Chain tip rolled back to earlier time: `tip_time = 1642596943`
3. Mocktime was still at old value: `GetAdjustedTime() = 1642597003`
4. Check at line 193: `if (nSearchTime > nLastCoinStakeSearchTime)` **FAILED** because `1642597003 <= 1642597003`
5. CreateCoinStake was **never called**, so no coinstake could be found

**Impact**: This affected both production reorgs and test scenarios:
- Reorg tests that invalidate and re-mine blocks
- Tests that explore alternate chains
- Tests validating mempool behavior during reorgs

**The Fix (Implemented)**:
Added global function pointer `g_reset_coinstake_search_time` in `src/miner.cpp`:
- Registered via `std::call_once` for thread safety
- Called from `InvalidateBlock()` in `src/validation.cpp` when blocks are disconnected
- Resets `nLastCoinStakeSearchTime` to 0, allowing staking to resume after reorgs
- Added debug logging to track when resets occur

**Files Modified**:
- `src/miner.cpp` - Added reset function and global function pointer
- `src/miner.h` - Declared extern function pointer
- `src/validation.cpp` - Call reset function in InvalidateBlock()

**Now Works**:
```python
# This pattern now WORKS with the fix:
node.generate(10)  # Generate blocks
node.invalidateblock(node.getbestblockhash())  # Invalidate tip (triggers reset)
node.generate(2)  # ✅ SUCCESS: nLastCoinStakeSearchTime was reset to 0
```

**Status**: ✅ Bug fixed in commits 5163fea34d (pos fix) and b3571ba3d4 (test completion)

**Discovered in**: `feature_bip68_sequence_pos.py` test development (2025-01)

### Reindex Fails for PoS Blocks (FIXED)
**Previous Issue**: When running with `-reindex`, PoS blocks failed validation with "high-hash for POS block" error. The chain was truncated at the point where stake modifier validation failed.

**Root Cause**: Non-deterministic stake modifier computation in `GetLastStakeModifier()` (`src/pos/kernel.cpp`).

The function would return without setting `nModifierTime` when reaching genesis without finding a block with `GeneratedStakeModifier` flag set:

```cpp
if (!pindex->GeneratedStakeModifier()) {
    return true;  // BUG: nModifierTime left uninitialized (0)
}
```

This caused `ComputeNextStakeModifier()` to evaluate the timing check differently:
- **Initial creation**: `nModifierTime=0` → compute modifier at block 1
- **Reindex**: `nModifierTime=genesis_time` → skip modifier at block 1

This one-block offset cascaded through the chain, causing all subsequent stake modifiers to differ.

**The Fix** (`src/pos/kernel.cpp` lines 73-80):
```cpp
if (!pindex->GeneratedStakeModifier()) {
    // Use genesis as the reference point for deterministic behavior
    nStakeModifier = pindex->nStakeModifier;
    nModifierTime = pindex->GetBlockTime();
    return true;
}
```

**Status**: ✅ Fixed in commit 13109c9aa4 (pr/core-fixes)

**Verified on**:
- Regtest: 1000 blocks (90 PoW + 910 PoS)
- Testnet: 1,651,379 blocks with full hash verification against live node
- `wallet_basic.py` `-reindex` test now passes with both legacy and descriptor wallets

## Test Requirements

### Wallet Required
PoS staking requires a wallet with importable keys:
```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

### Transaction Index
The framework automatically adds `-txindex=1` to all nodes because PoS `CreateCoinStake` requires transaction index.

### Whitelist
The framework automatically adds `-whitelist=127.0.0.1` to improve P2P behavior.

### Wallet Types
The test framework supports both legacy and descriptor wallets for staking:
- **Legacy wallets**: Use `importprivkey()` for key import
- **Descriptor wallets**: Use `importdescriptors()` with `pkh()` descriptors

The framework automatically handles key import for both wallet types in `init_wallet()`.

## Isolating Node Wallets

For tests like `wallet_hd.py` that need to verify specific wallet balances without interference from cache coins:

```python
def import_deterministic_coinbase_privkeys(self):
    # Import coinbase key only for nodes that generate blocks
    self.init_wallet(0)
    # Create clean wallet for node1 without coinbase keys
    self.nodes[1].createwallet(wallet_name=self.default_wallet_name,
                               descriptors=False,
                               load_on_startup=True)
```

This prevents node1 from seeing node0's coinbase outputs in its wallet.

## Example Test Structure

### Single Node PoS Test
```python
#!/usr/bin/env python3
from test_framework.test_framework import BitcoinTestFramework
from test_framework.util import assert_equal, advance_time_for_pos

class MyPosTest(BitcoinTestFramework):
    def set_test_params(self):
        self.num_nodes = 1
        self.setup_clean_chain = False  # Use cache

    def skip_test_if_missing_module(self):
        self.skip_if_no_wallet()

    def run_test(self):
        node = self.nodes[0]

        # Verify cache
        initial_height = node.getblockcount()
        assert initial_height >= 199

        # Advance time for staking
        advance_time_for_pos(node, seconds=600)

        # Generate PoS blocks
        blocks = node.generate(5)

        # Verify
        assert_equal(node.getblockcount(), initial_height + 5)

if __name__ == '__main__':
    MyPosTest().main()
```

### Multi-Node PoS Sync Test
```python
#!/usr/bin/env python3
from test_framework.test_framework import BitcoinTestFramework
from test_framework.util import assert_equal, advance_time_for_pos

class PosSyncTest(BitcoinTestFramework):
    def set_test_params(self):
        self.num_nodes = 2
        self.setup_clean_chain = True  # Start from genesis

    def skip_test_if_missing_module(self):
        self.skip_if_no_wallet()

    def run_test(self):
        # Node0 generates PoW blocks
        self.nodes[0].generate(89)

        # Advance time and generate PoS blocks
        advance_time_for_pos(self.nodes[0], seconds=600)
        self.nodes[0].generate(11)

        # Connect and sync
        self.connect_nodes(0, 1)
        self.sync_all()

        # Verify sync
        assert_equal(self.nodes[0].getbestblockhash(),
                    self.nodes[1].getbestblockhash())

if __name__ == '__main__':
    PosSyncTest().main()
```

## Testing Best Practices

1. **Use the cache** whenever possible - faster and more reliable
2. **Advance time** before attempting PoS block generation (600 seconds is safe)
3. **Use retry logic** for PoS generation (it's probabilistic)
4. **Use sync_all()** after block generation in multi-node tests
5. **For node-to-node staking**: Remember to mature coins (100 confirmations)
6. **For isolated wallets**: Override `import_deterministic_coinbase_privkeys()`

## Framework Modifications Made

The following test framework files have been modified to support PoS:

- `test_framework/test_framework.py`: Cache generation with PoS blocks, time syncing, txindex/whitelist
- `test_framework/test_node.py`: generate() method with automatic time advancement
- `test_framework/address.py`: Reddcoin address formats (rcrt for regtest)
- `test_framework/util.py`: advance_time_for_pos() helper function
- `src/chainparams.cpp`: Fixed nMinimumChainWork for regtest (0 instead of mainnet value)

## Example Tests

- `test/functional/feature_pos_basic.py`: Single-node PoS generation using cache
- `test/functional/feature_pos_sync.py`: Multi-node PoS synchronization from genesis
- `test/functional/wallet_hd.py`: HD wallet test with isolated node wallets

## Reddcoin Transaction `nTime` Field

### Critical Difference from Bitcoin

Reddcoin transactions include an `nTime` field that Bitcoin transactions do not have. This field is **critical** for PoS functionality and affects transaction serialization.

### Transaction Format

**Serialization order:**
```
nVersion (4 bytes)
[witness marker & flag if present]
vin (vector)
vout (vector)
[witness data if present]
nLockTime (4 bytes)
nTime (4 bytes) - ONLY if nVersion > 1
```

### Key Rules

1. **`nTime` is only present when `nVersion > 1`** (POW_TX_VERSION = 1)
2. **`nTime` MUST be non-zero** for version 2+ transactions
3. **`nTime` comes AFTER `nLockTime`** in serialization
4. **`nTime` is included in `txid`** calculation (serialize_without_witness)
5. **`nTime` is included in `wtxid`** calculation (serialize_with_witness)

### Test Framework Changes

The `CTransaction` class in `test/functional/test_framework/messages.py` has been updated to support `nTime`:

```python
class CTransaction:
    __slots__ = (..., "nTime")  # Added nTime field

    def __init__(self, tx=None):
        if tx is None:
            self.nTime = int(time.time())  # Default to current time

    def serialize_without_witness(self):
        # ... existing code ...
        r += struct.pack("<I", self.nLockTime)
        if self.nVersion > 1:
            r += struct.pack("<I", self.nTime)  # Add nTime

    def deserialize(self, f):
        # ... existing code ...
        self.nLockTime = struct.unpack("<I", f.read(4))[0]
        if self.nVersion > 1:
            self.nTime = struct.unpack("<I", f.read(4))[0]  # Read nTime
```

### Important Notes for Test Writers

- **Always set `nTime`** when creating version 2+ transactions manually
- **Use `int(time.time())`** or mocktime for test transactions
- **Remember**: nTime is part of transaction hash, but NOT part of signature hash (BIP143/341)
- **CSV/SegWit/Taproot tests** require proper nTime handling

## ReddCoin-Specific Test Adaptations

When porting Bitcoin Core tests to ReddCoin, the following adaptations are commonly required:

### 1. Wallet Requirement Check

Many tests use `generate()` which requires a wallet to be loaded. Always add:

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

**Why**: ReddCoin's `generate()` method requires a wallet with keys for creating coinbase outputs. Without this check, tests will fail with "Method not found" errors.

### 2. Minimum Relay Fee Adjustments

ReddCoin has a **50x higher minimum relay fee** than Bitcoin:
- Bitcoin: `DEFAULT_MIN_RELAY_TX_FEE = 1000` satoshis (0.00001 BTC)
- ReddCoin: `DEFAULT_MIN_RELAY_TX_FEE = 100000` satoshis (0.001 RDD)

**Location**: `src/validation.h:66`

**Impact**: Tests that create transactions with Bitcoin-level fees will fail with "min relay fee not met" errors.

**Solution**: Increase transaction fees by 50-100x:

```python
# Bitcoin test might use:
parent.vout.append(CTxOut(int(9.99998 * COIN), script_pubkey))  # 0.00002 COIN fee

# ReddCoin needs:
parent.vout.append(CTxOut(int(9.9990 * COIN), script_pubkey))   # 0.001 COIN fee
```

**Quick calculation**: For a typical ~200 byte transaction:
- Minimum fee = (200 bytes / 1000) × 100000 = 20000 satoshis
- Safe fee for tests = 100000 satoshis (0.001 RDD)

### 3. P2P Connection Whitelisting

**Critical Issue**: ReddCoin has a **mocktime bug** in `src/net.cpp` that causes P2P peer disconnections in tests.

**The Bug** (`net.cpp:1321-1336`):
- `nLastRecv` is set using `GetTime()` which respects mocktime (e.g., 2022 timestamp)
- Timeout check uses `GetTimeSeconds()` which uses real system time (e.g., 2025 timestamp)
- Result: Node calculates 120+ million second timeout and disconnects test peers

**Solution**: Add `-whitelist=127.0.0.1` to all P2P tests:

```python
def set_test_params(self):
    self.num_nodes = 1
    self.setup_clean_chain = True
    # Whitelist test connections to:
    # 1. Bypass 5s inbound trickle relay delay for faster test execution
    # 2. Prevent timeout disconnections caused by mocktime/realtime mismatch
    self.extra_args = [['-whitelist=127.0.0.1']]
```

**Benefits**:
1. Prevents timeout-based disconnections from mocktime bug
2. Bypasses 5-second inbound trickle relay delay (see below)
3. Improves test reliability and execution speed

**Note**: The test framework does NOT automatically add `-whitelist` (unlike `-txindex`), so it must be added explicitly.

### 4. Trickle Relay Delays

ReddCoin implements transaction trickle relay with time delays:
- **Inbound peers**: 5 second delay (`INBOUND_INVENTORY_BROADCAST_INTERVAL`)
- **Outbound peers**: 2 second delay (`OUTBOUND_INVENTORY_BROADCAST_INTERVAL`)

**Location**: `src/net_processing.cpp:132-136`

**Impact**: Tests that expect immediate P2P transaction broadcast may timeout waiting for `inv` messages.

**Solutions**:
1. **Recommended**: Use `-whitelist=127.0.0.1` which bypasses trickle delay
2. **Alternative**: Increase test timeouts to account for 5+ second delays

**Example**: `wait_for_broadcast()` defaults to 60 second timeout, which is sufficient even without whitelisting, but tests run faster with `-whitelist`.

### Common Test Failure Patterns

#### "min relay fee not met" Error
```
JSONRPCException: min relay fee not met, 2000 < 10900
```
**Fix**: Increase transaction fees (see section 2 above)

#### "socket receive timeout" Disconnection
```
[net] socket receive timeout: 120756500s peer=0
[net] disconnecting peer=0
```
**Fix**: Add `-whitelist=127.0.0.1` (see section 3 above)

#### "wait_for_broadcast" Timeout
```
AssertionError: Predicate not true after 60.0 seconds
```
**Fix**: Add `-whitelist=127.0.0.1` or increase timeout (see sections 3-4 above)

#### "Method not found" on generate()
```
JSONRPCException: Method not found (code -32601)
```
**Fix**: Add `skip_if_no_wallet()` check (see section 1 above)

### Example: Fully Adapted Test

```python
#!/usr/bin/env python3
from test_framework.messages import COIN, CTransaction, CTxOut
from test_framework.p2p import P2PTxInvStore
from test_framework.test_framework import BitcoinTestFramework
from test_framework.util import assert_equal

class MyAdaptedTest(BitcoinTestFramework):
    def set_test_params(self):
        self.num_nodes = 1
        self.setup_clean_chain = True
        # Required for P2P tests to prevent mocktime timeout bug
        self.extra_args = [['-whitelist=127.0.0.1']]

    def skip_test_if_missing_module(self):
        # Required because we use generate()
        self.skip_if_no_wallet()

    def run_test(self):
        node = self.nodes[0]

        # Generate blocks (requires wallet)
        node.generate(101)

        # Create transaction with ReddCoin-appropriate fees
        tx = CTransaction()
        # ... set inputs ...
        # Output with 0.001 COIN fee (100000 satoshis)
        tx.vout.append(CTxOut(int(9.999 * COIN), script_pubkey))

        # P2P connection won't timeout due to -whitelist
        peer = node.add_p2p_connection(P2PTxInvStore())

        # Broadcast happens immediately (no 5s trickle delay)
        node.sendrawtransaction(tx.serialize().hex())
        peer.wait_for_broadcast([tx.rehash()])

if __name__ == '__main__':
    MyAdaptedTest().main()
```

### Test Framework Automatic Configuration

The test framework automatically adds these flags to ALL nodes:
- ✅ `-txindex=1` - Required for PoS CreateCoinStake
- ❌ `-whitelist=127.0.0.1` - **NOT automatic**, must add explicitly for P2P tests

### Reference Tests

Examples of properly adapted tests:
- `test/functional/mempool_accept_wtxid.py` - P2P test with whitelist, wallet check, and adjusted fees
- `test/functional/feature_pos_basic.py` - PoS-specific test patterns
- `test/functional/wallet_hd.py` - Wallet test with isolated node wallets

### Related Documentation

- `docs/feature_pos_sync.md` - Multi-node PoS block synchronization test documentation
- `docs/p2p_addr_relay.md` - Adapting addr relay test for ReddCoin ports and mocktime
- `docs/p2p_addrv2_relay.md` - Adapting addrv2 relay test for ReddCoin ports and mocktime
- `docs/p2p_compactblocks.md` - Comprehensive guide for adapting BIP 152 compact blocks test to ReddCoin PoS
- `docs/p2p_feefilter.md` - Adapting feefilter test for ReddCoin fee rates and PoS
- `docs/p2p_filter.md` - Adapting BIP 37 bloom filter test for ReddCoin PoS block generation
- `docs/p2p_fingerprint.md` - Adapting fingerprint test for ReddCoin block version
- `docs/p2p_getaddr_caching.md` - Adapting getaddr caching test for ReddCoin ports and mocktime
- `docs/p2p_ibd_txrelay.md` - Adapting IBD transaction relay test for ReddCoin fee rates
- `docs/p2p_invalid_block.md` - Adapting invalid block test for ReddCoin PoS (CVE-2012-2459, CVE-2018-17144)
- `docs/p2p_invalid_locator.md` - Adapting invalid locator test for ReddCoin PoS
- `docs/p2p_invalid_tx.md` - Adapting invalid tx test for ReddCoin PoS (anyone-can-spend outputs, orphan handling)
- `docs/p2p_leak_tx.md` - Adapting tx leak test for ReddCoin PoS and MiniWallet
- `docs/p2p_permissions.md` - Adapting permissions test for ReddCoin PoS and mocktime
- `docs/p2p_sendheaders.md` - Adapting sendheaders test for ReddCoin PoS (mocktime bug, chainwork variability)
- `docs/p2p_segwit.md` - Adapting SegWit test for ReddCoin PoS (BIP9 activation, pre/post-activation tests)
- `docs/p2p_node_network_limited.md` - NODE_NETWORK_LIMITED test skipped (prune incompatible with txindex)
- `docs/segwit_activation_plan.md` - SegWit activation strategy for ReddCoin

## Summary

The ReddCoin test framework now fully supports PoS testing with:
- ✅ Multi-node tests working from genesis
- ✅ Automatic time advancement during block generation
- ✅ Pre-generated cache with mature PoS coins
- ✅ Fixed nMinimumChainWork for proper P2P sync
- ✅ Helper functions for common PoS operations
- ✅ CTransaction class with nTime support for soft fork testing
- ✅ Both legacy and descriptor wallet support
- ✅ Reindex working correctly for PoS chains
- ✅ Example tests demonstrating best practices
- ✅ Documentation for adapting Bitcoin Core tests to ReddCoin
