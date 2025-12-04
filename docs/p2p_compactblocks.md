# ReddCoin p2p_compactblocks.py Test Adaptation Guide

This document captures all learnings from adapting the Bitcoin Core BIP 152 compact blocks test (`p2p_compactblocks.py`) to work with ReddCoin's Proof-of-Stake consensus mechanism.

## Table of Contents
1. [Overview](#overview)
2. [ReddCoin-Specific Changes](#reddcoin-specific-changes)
3. [Key Technical Challenges](#key-technical-challenges)
4. [Implementation Patterns](#implementation-patterns)
5. [Common Pitfalls](#common-pitfalls)
6. [Test Progression](#test-progression)
7. [Remaining Issues](#remaining-issues)
8. [Proposed Architecture: Two-Phase Testing](#proposed-architecture-two-phase-testing-bitcoin-core-8910b471)
9. [TODO List](#todo-list)
10. [Summary of Adaptations Required](#summary-of-adaptations-required)

## Overview

The p2p_compactblocks.py test validates BIP 152 compact block relay protocol. Bitcoin uses compact blocks to reduce bandwidth by sending only transaction short IDs instead of full transactions. ReddCoin inherits this functionality but requires significant test adaptations due to Proof-of-Stake consensus.

**Commit History:**
- `642ffe54` - Initial PoS adaptations (whitelist, wallet checks, basic block signing)
- `7adc7663` - Fix transaction object handling and descriptor wallet support
- `68ab8726` - Complete PoS block structure adaptation with coinstake handling
- `39112e1b` - Wallet key extraction, segwit always-active, getblocktxn responses

## ReddCoin-Specific Changes

### 1. PoS Block Structure

**Bitcoin Block:**
```
vtx[0] = coinbase transaction
vtx[1+] = user transactions
```

**ReddCoin Block:**
```
vtx[0] = coinbase transaction (empty in PoS)
vtx[1] = coinstake transaction (PoS proof)
vtx[2+] = user transactions
```

**Impact:** All transaction index references must be adjusted by +1 to account for coinstake.

**Example:**
```python
# Bitcoin: First user transaction is vtx[1]
for tx in block.vtx[1:]:
    test_node.send_message(msg_tx(tx))

# ReddCoin: First user transaction is vtx[2], coinstake at vtx[1] cannot go to mempool
for tx in block.vtx[2:]:  # Skip coinstake at vtx[1]
    test_node.send_message(msg_tx(tx))
```

### 2. Coinstake Properties

The coinstake transaction has unique properties:

1. **Cannot be relayed to mempool** - It's part of the PoS proof, not a regular transaction
2. **Must match block timestamp** - `coinstake.nTime == block.nTime`
3. **Contains staking proof** - Links to a previous UTXO that proves stake
4. **Must be signed** - The vout[1] scriptPubKey determines the signing key

**Compact Block Implications:**
```python
# Must prefill BOTH coinbase and coinstake
comp_block.initialize_from_block(
    block,
    prefill_list=[0, 1],  # Coinbase and coinstake
    use_witness=(version == 2)
)
```

### 3. Block Signature Requirement

ReddCoin PoS blocks must be signed with the private key matching the coinstake vout[1] scriptPubKey.

**Challenge:** When using `getblocktemplate`, the wallet creates the coinstake with its own key, not the test's deterministic key.

**Solution Evolution:**

**Initial approach (commit 642ffe54):**
```python
# Simple but wrong - signs with wrong key
block = create_block(tmpl=node.getblocktemplate(...))
sign_block(block, node.get_deterministic_priv_key().key)  # ❌ Wrong key!
```

**Final approach (commit 39112e1b):**
```python
# Extract wallet's key from coinstake for correct signing
coinstake = block.vtx[1]
coinstake_hex = coinstake.serialize().hex()
decoded_tx = node.decoderawtransaction(coinstake_hex)

try:
    coinstake_addresses = decoded_tx['vout'][1]['scriptPubKey'].get('addresses', [])
    if coinstake_addresses:
        coinstake_address = coinstake_addresses[0]
        signing_key = node.dumpprivkey(coinstake_address)  # ✅ Correct key
    else:
        signing_key = node.get_deterministic_priv_key().key
except:
    signing_key = node.get_deterministic_priv_key().key

sign_block(block, signing_key)
```

### 4. Segwit Always Active on Regtest

**Critical Discovery:** ReddCoin regtest has `DEPLOYMENT_SEGWIT` set to `ALWAYS_ACTIVE`:

```cpp
// src/chainparams.cpp - CRegTestParams (line 667)
consensus.vDeployments[Consensus::DEPLOYMENT_SEGWIT].bit = 3;
consensus.vDeployments[Consensus::DEPLOYMENT_SEGWIT].nStartTime =
    Consensus::BIP9Deployment::ALWAYS_ACTIVE;
consensus.vDeployments[Consensus::DEPLOYMENT_SEGWIT].nTimeout =
    Consensus::BIP9Deployment::NO_TIMEOUT;
```

**Impact:** ALL blocks on regtest MUST have witness commitments, regardless of compact block protocol version.

**Fix:**
```python
# Wrong - tries to create non-segwit blocks
block = self.build_block_with_transactions(node, utxo, 5, segwit=use_segwit)

# Right - always use segwit on regtest
block = self.build_block_with_transactions(node, utxo, 5, segwit=True)
```

The `use_witness` parameter for compact blocks only affects P2P serialization format (version 1 vs version 2), NOT whether the block itself contains witness data.

#### Alternative Activation States (Testing Options)

ReddCoin supports multiple segwit activation states via BIP9 deployment parameters:

**1. ALWAYS_ACTIVE (-1)** - Default on regtest
- Segwit is immediately active from genesis
- No activation process required
- Simplifies testing but cannot test activation logic
- **Use case:** Most tests that just need segwit features

**2. NEVER_ACTIVE (-2)** - Used on mainnet currently
- Segwit never activates
- Allows integrating code before deployment
- **Use case:** Testing pre-segwit behavior

**3. BIP9 Time-Based Activation** - Used on testnet
- Activates via miner signaling between start and timeout times
- Example from testnet (line 408):
  ```cpp
  consensus.vDeployments[Consensus::DEPLOYMENT_SEGWIT].nStartTime = 1672531200;  // Jan 1, 2023
  consensus.vDeployments[Consensus::DEPLOYMENT_SEGWIT].nTimeout = 1704067200;    // Jan 1, 2024
  ```
- **Use case:** Testing activation process and transition period

**4. Runtime Override with -vbparams** - Regtest only
- Override deployment parameters at node startup
- Syntax: `-vbparams=deployment:start:end[:min_activation_height]`
- Available deployments: `testdummy`, `heightincb`, `cltv`, `csv`, `segwit`, `taproot`

**Examples:**

```python
# Test segwit activation at specific time (BIP9 signaling)
self.extra_args = [[
    "-vbparams=segwit:0:999999999999",  # Start immediately, very long timeout
]]

# Test with segwit never activating
self.extra_args = [[
    "-vbparams=segwit:-2:999999999999",  # NEVER_ACTIVE
]]

# Test with delayed activation at specific height
self.extra_args = [[
    "-vbparams=segwit:0:999999999999:500",  # Activate at height 500
]]

# Test segwit activation in the past (immediate activation)
self.extra_args = [[
    "-vbparams=segwit:0:1",  # Timeout in past = activated
]]
```

**Bitcoin Core Comparison:**

Bitcoin Core regtest also uses `ALWAYS_ACTIVE` for most tests but provides `-vbparams` for testing activation logic. The key difference is:
- **Bitcoin:** Tests can easily toggle between segwit/non-segwit using `-vbparams`
- **ReddCoin:** Default is ALWAYS_ACTIVE, but same override capability exists

**When to Use Each:**

| State | When to Use | Example Test |
|-------|-------------|--------------|
| ALWAYS_ACTIVE | Most tests needing segwit features | p2p_compactblocks.py (current) |
| NEVER_ACTIVE | Testing pre-segwit compatibility | p2p tests for legacy nodes |
| BIP9 Activation | Testing activation process itself | feature_versionbits_test.py |
| -vbparams override | One-off activation testing | Any test needing custom timing |

**Important:** When using `-vbparams` to test activation, remember:
1. Use `-vbparams=segwit:0:999999999999` for immediate activation
2. Use `-vbparams=segwit:-2:0` for NEVER_ACTIVE
3. Use `-vbparams=segwit:-1:0` for ALWAYS_ACTIVE (explicit)
4. Activation requires BIP9 signaling (75% of blocks in window)
5. Window size on regtest: 144 blocks (faster than mainnet)

### 5. Minimum Relay Fee

**Bitcoin:** `DEFAULT_MIN_RELAY_TX_FEE = 1000` satoshis (0.00001 BTC)
**ReddCoin:** `DEFAULT_MIN_RELAY_TX_FEE = 100000` satoshis (0.001 RDD)

**ReddCoin's fee is 100x higher.**

**Impact:**
```python
# Bitcoin test
tx.vout.append(CTxOut(utxo[2] - 1000, script))  # ❌ Fails on ReddCoin

# ReddCoin adaptation
tx.vout.append(CTxOut(utxo[2] - 100000, script))  # ✅ Meets minimum relay fee
```

### 6. Transaction nTime Field

ReddCoin transactions include an `nTime` field (inherited from Peercoin):

```python
# Transaction serialization (version > 1):
# nVersion | [witness flag] | vin | vout | [witness] | nLockTime | nTime

# Must set nTime for all transactions
tx = CTransaction()
tx.nTime = current_time  # Use mocktime or block.nTime
tx.nVersion = 3  # Version 3 for witness transactions
```

**For PoS validation:** Transaction times should match or be close to block time.

### 7. Mocktime P2P Timeout Bug

**Bug:** ReddCoin has a critical bug in `src/net.cpp` that causes test peer disconnections:

```cpp
// net.cpp - CNode
nLastRecv = GetTime();  // Uses mocktime (e.g., 2022)

// Later in timeout check:
int64_t nTime = GetTimeSeconds();  // Uses REAL time (e.g., 2025)
if (nTime - nLastRecv > timeout) {
    // Disconnect! (2025 - 2022 = 3 years > 60 seconds)
}
```

**Workaround:** Add `-whitelist=127.0.0.1` to bypass timeout checks:

```python
def set_test_params(self):
    self.extra_args = [[
        "-acceptnonstdtxn=1",
        "-whitelist=127.0.0.1",  # Prevents mocktime timeout disconnections
    ]]
```

**Bonus:** Whitelisting also bypasses 5-second inbound trickle relay delay.

### 8. Wallet Requirement

ReddCoin's `generate()` and `generatetoaddress()` require a loaded wallet for PoS block generation.

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

### 9. Time Advancement for PoS

PoS requires coins to have sufficient age (10 seconds on regtest) before staking.

**Pattern:**
```python
from test_framework.util import advance_time_for_pos

# Before generating PoS blocks
advance_time_for_pos(self.nodes[0], seconds=120)  # Safe margin

# The test framework's generate() auto-advances 60s per block
self.nodes[0].generate(10)
```

### 10. Block vchBlockSig in Compact Blocks

PoS blocks include a `vchBlockSig` field that must be included in compact block messages.

**Handled by framework updates:**
- `test_framework/messages.py`: Added `vchBlockSig` to `HeaderAndShortIDs` class
- `test_framework/blocktools.py`: `create_block()` syncs `block.nTime` to `coinstake.nTime`

## Key Technical Challenges

### Challenge 1: make_utxos() Rewrite

**Problem:** Bitcoin's make_utxos() uses coinbase outputs directly. ReddCoin PoS has:
- Empty coinbase (no mining reward in PoS)
- Coinstake that can't be spent until mature (100 confirmations)
- Need anyone-can-spend outputs for test transactions

**Solution:** Multi-step process:
1. Get a wallet UTXO
2. Create funding transaction with OP_TRUE output
3. Sign with wallet and add to block
4. Mature the block (100 confirmations)
5. Spend the OP_TRUE output to create 10 test UTXOs

```python
def make_utxos(self):
    # Step 1: Get wallet UTXO
    unspent = self.nodes[0].listunspent()[1]

    # Step 2: Create OP_TRUE funding transaction
    funding_tx = CTransaction()
    funding_tx.vin.append(CTxIn(COutPoint(int(unspent['txid'], 16), unspent['vout'])))
    funding_tx.vout.append(CTxOut(amount, CScript([OP_TRUE])))

    # Step 3: Sign and add to block
    funding_tx_hex = self.nodes[0].signrawtransactionwithwallet(
        funding_tx.serialize().hex()
    )['hex']

    block = self.build_block_on_tip(self.nodes[0], txlist=[tx_from_hex(funding_tx_hex)])
    self.segwit_node.send_and_ping(msg_no_witness_block(block))

    # Step 4: Mature (100 blocks)
    self.nodes[0].generate(COINBASE_MATURITY)

    # Step 5: Spend OP_TRUE to create 10 UTXOs
    # ... (see code for details)
```

### Challenge 2: Double-Spend Prevention

**Problem:** test_invalid_tx_in_compactblock() used `utxo = self.utxos[0]` (peek), then next test used `utxo = self.utxos.pop(0)` (pop), causing same UTXO to be used twice.

**Result:** Node generates its own valid block while test block is being constructed, creating race condition.

**Fix:**
```python
# Before
utxo = self.utxos[0]  # Peek - doesn't remove

# After
utxo = self.utxos.pop(0)  # Pop - removes from list
```

### Challenge 3: getblocktxn Request Handling

**Problem:** test_invalid_tx_in_compactblock() sends compact block with missing transactions but never responds to the node's `getblocktxn` request. After 11 minutes mocktime, node times out and disconnects peer.

**Solution:** Respond to getblocktxn requests:

```python
def test_invalid_tx_in_compactblock(self, test_node, use_segwit=True):
    # ... create and send compact block ...

    # Node will request missing transaction
    with p2p_lock:
        assert "getblocktxn" in test_node.last_message

    # Send the missing transaction to prevent timeout
    response = msg_blocktxn() if use_segwit else msg_no_witness_blocktxn()
    response.block_transactions = BlockTransactions(block.sha256, [block.vtx[5]])
    test_node.send_and_ping(response)

    # Now check that block was rejected (as expected)
    assert int(node.getbestblockhash(), 16) is not block.sha256
```

### Challenge 4: Witness Commitment After Block Modification

**Problem:** Tests that modify blocks after creation (delete transactions, corrupt witness) must recalculate witness commitment.

**Solution:**
```python
# Create block with witness
block = self.build_block_with_transactions(node, utxo, 5, segwit=True)

# Modify block
del block.vtx[3]
block.hashMerkleRoot = block.calc_merkle_root()

# MUST recalculate witness commitment
add_witness_commitment(block)

# MUST resign block (hash changed)
sign_block(block, signing_key)
```

### Challenge 5: Block Hash Changes After Signing

**Issue:** Block hash changes when vchBlockSig changes. If block is signed twice or signed with different keys, hash will be different.

**Example Problem:**
```python
# Build block and sign with wallet key
block = self.build_block_with_transactions(node, utxo, 5, segwit=True)
hash1 = block.sha256

# Later, modify and sign with different key
block.hashMerkleRoot = block.calc_merkle_root()
sign_block(block, different_key)  # Hash changes!
hash2 = block.sha256  # hash1 != hash2
```

**Solution:** Always use consistent signing key (extract from coinstake).

## Implementation Patterns

### Pattern 1: Building PoS Blocks

```python
def build_block_on_tip(self, node, segwit=False, txlist=None):
    """Build a block on the current tip with optional transactions."""
    block = create_block(tmpl=node.getblocktemplate(NORMAL_GBT_REQUEST_PARAMS), txlist=txlist)

    if segwit:
        add_witness_commitment(block)

    block.hashMerkleRoot = block.calc_merkle_root()
    block.rehash()
    block.solve()

    # Extract wallet's coinstake key for signing
    coinstake = block.vtx[1]
    coinstake_hex = coinstake.serialize().hex()
    decoded_tx = node.decoderawtransaction(coinstake_hex)

    try:
        coinstake_addresses = decoded_tx['vout'][1]['scriptPubKey'].get('addresses', [])
        if coinstake_addresses:
            signing_key = node.dumpprivkey(coinstake_addresses[0])
        else:
            signing_key = node.get_deterministic_priv_key().key
    except:
        signing_key = node.get_deterministic_priv_key().key

    sign_block(block, signing_key)
    return block
```

### Pattern 2: Creating Transactions with Proper Fees and Time

```python
def build_block_with_transactions(self, node, utxo, num_transactions, segwit=False):
    block = self.build_block_on_tip(node, segwit=segwit)
    current_time = block.nTime  # Use block's timestamp

    for _ in range(num_transactions):
        tx = CTransaction()
        if segwit:
            tx.nVersion = 3  # Version 3 for witness support
        tx.nTime = current_time  # Match block time
        tx.vin.append(CTxIn(COutPoint(utxo[0], utxo[1]), b''))
        tx.vout.append(CTxOut(
            utxo[2] - 100000,  # ReddCoin minimum relay fee
            CScript([OP_TRUE, OP_DROP] * 15 + [OP_TRUE])
        ))
        tx.rehash()
        utxo = [tx.sha256, 0, tx.vout[0].nValue]
        block.vtx.append(tx)

    if segwit:
        add_witness_commitment(block)

    block.hashMerkleRoot = block.calc_merkle_root()
    block.rehash()
    block.solve()
    sign_block(block, signing_key)
    return block
```

### Pattern 3: Sending Transactions to Mempool (Skip Coinstake)

```python
# Send user transactions to mempool (skip coinstake at vtx[1])
for tx in block.vtx[2:]:  # Start at 2, not 1
    test_node.send_message(msg_tx(tx))
```

### Pattern 4: Compact Block Prefill Lists

```python
# Must prefill coinbase AND coinstake
cmpct_block = HeaderAndShortIDs()
cmpct_block.initialize_from_block(
    block,
    prefill_list=[0, 1],  # Coinbase and coinstake
    use_witness=(peer.cmpct_version == 2)
)
```

### Pattern 5: Time Advancement for PoS

```python
# Before generating blocks
advance_time_for_pos(self.nodes[0], seconds=120)

# Generate blocks (auto-advances 60s per block internally)
blocks = self.nodes[0].generate(10)
```

## Common Pitfalls

### Pitfall 1: -vbparams segwit:0:0 Causes Activation (CRITICAL)

**Problem:** Using `-vbparams=segwit:0:0` does NOT keep segwit inactive - it actually causes segwit to activate!

**Root Cause:** BIP9 versionbits state machine behavior:
1. `nStartTime=0` causes immediate transition from DEFINED → STARTED (any block MTP > 0)
2. Blocks mined during STARTED state automatically signal for segwit via `ComputeBlockVersion()`
3. After 108 of 144 blocks signal (75% threshold), segwit transitions to LOCKED_IN
4. After 144 more blocks, segwit becomes ACTIVE

**Debug Confirmation:**
```
cmpctblock: pindex height=145, pprev height=144, segwit state=ACTIVE
```

**Wrong:**
```python
# This causes segwit to activate after ~144 blocks!
self.extra_args = [[
    "-vbparams=segwit:0:0",
]]
```

**Correct:**
```python
# Far-future timestamps keep segwit in DEFINED state forever
self.extra_args = [[
    "-vbparams=segwit:2000000000:2000000001",  # Year 2033
]]
```

**Why Far-Future Works:**
- `nStartTime=2000000000` (year 2033) means blocks won't reach STARTED until then
- Segwit stays in DEFINED state, `DeploymentActiveAt()` returns false
- Blocks don't signal for segwit, no activation occurs

### Pitfall 2: Mocktime Divergence Between Nodes (CRITICAL)

**Problem:** When running multi-node tests, advancing mocktime on only one node causes P2P disconnections.

**Root Cause:**
- Node A has mocktime = 1000000 (advanced)
- Node B has mocktime = 100 (not advanced)
- P2P messages include timestamps
- Nodes detect time difference > allowed skew and disconnect

**Wrong:**
```python
# Only advances time on node 0 - other nodes get out of sync
advance_time_for_pos(self.nodes[0], seconds=60)
```

**Correct:**
```python
# Advance time on ALL nodes to keep them synchronized
advance_time_for_pos(self.nodes, seconds=60)
```

**Symptoms of Mocktime Divergence:**
- P2P connections unexpectedly closed
- "Timeout misbehavior" in debug.log
- Blocks accepted by one node but rejected by another
- Test passes first iteration but fails on second

**Best Practice:** Always pass `self.nodes` (all nodes) to `advance_time_for_pos()` unless you have a specific reason to desynchronize nodes.

### Pitfall 3: Using Wrong Transaction Indices

```python
# ❌ Wrong - assumes first user tx is at vtx[1]
first_user_tx = block.vtx[1]

# ✅ Right - first user tx is at vtx[2] in PoS
first_user_tx = block.vtx[2]
```

### Pitfall 4: Sending Coinstake to Mempool

```python
# ❌ Wrong - tries to relay coinstake
for tx in block.vtx[1:]:
    node.send_message(msg_tx(tx))

# ✅ Right - skip coinstake
for tx in block.vtx[2:]:
    node.send_message(msg_tx(tx))
```

### Pitfall 5: Not Advancing Time Before PoS Generation

```python
# ❌ Wrong - might fail with "no valid coinstake found"
node.generate(1)

# ✅ Right - ensure sufficient coin age
advance_time_for_pos(node, seconds=120)
node.generate(1)
```

### Pitfall 6: Using Insufficient Transaction Fees

```python
# ❌ Wrong - Bitcoin fee level
tx.vout.append(CTxOut(utxo[2] - 1000, script))

# ✅ Right - ReddCoin minimum relay fee
tx.vout.append(CTxOut(utxo[2] - 100000, script))
```

### Pitfall 7: Building Segwit=False Blocks on Regtest

```python
# ❌ Wrong - segwit is ALWAYS_ACTIVE on regtest
block = self.build_block_with_transactions(node, utxo, 5, segwit=False)

# ✅ Right - always use segwit=True on regtest
block = self.build_block_with_transactions(node, utxo, 5, segwit=True)
```

### Pitfall 8: Not Resigning After Block Modification

```python
# ❌ Wrong - block hash changed but signature didn't
del block.vtx[3]
block.hashMerkleRoot = block.calc_merkle_root()
block.solve()
# Missing: sign_block(block, key)

# ✅ Right - resign after any modification
del block.vtx[3]
block.hashMerkleRoot = block.calc_merkle_root()
add_witness_commitment(block)  # If segwit
block.solve()
sign_block(block, signing_key)
```

### Pitfall 9: Not Responding to getblocktxn Requests

```python
# ❌ Wrong - node times out waiting for response
test_node.send_and_ping(msg_cmpctblock(comp_block.to_p2p()))
# Test continues without responding to getblocktxn...

# ✅ Right - handle the request
test_node.send_and_ping(msg_cmpctblock(comp_block.to_p2p()))
with p2p_lock:
    if "getblocktxn" in test_node.last_message:
        # Send response
        response = msg_blocktxn()
        response.block_transactions = BlockTransactions(...)
        test_node.send_and_ping(response)
```

### Pitfall 10: Two-Node Architecture with Different Segwit States

**Problem:** When testing compact blocks version 1 (pre-segwit) vs version 2 (segwit), a common approach is using two nodes:
- Node 0: pre-segwit (`-vbparams=segwit:2000000000:2000000001`)
- Node 1: segwit active (`-vbparams=segwit:-1:0` or default ALWAYS_ACTIVE)

**Critical Issue:** Blocks generated by the segwit-active node cannot be submitted to the pre-segwit node.

**Error:**
```
submitblock failed: unexpected-witness, version=0x20000000, unexpected-witness (SCRIPT_VERIFY_WITNESS)
```

**Root Cause:**
- Segwit blocks include witness commitment in coinbase
- Pre-segwit nodes reject blocks with witness data as invalid
- `sync_blocks()` fails because nodes can't share the same chain

**Implications:**
- Cannot use simple `sync_blocks()` to keep nodes aligned
- Each node must mine its own blocks
- Tests must track separate chain tips per node
- Multi-peer tests become significantly more complex

**Workarounds:**
1. **Single-node tests:** Test compact block v1 and v2 separately
2. **Isolation:** Don't try to sync blocks between nodes with different segwit states
3. **Pre-segwit only blocks:** Build blocks without witness data (but this limits testing)

**Example Pattern for Two-Node Tests:**
```python
# Each test maintains separate block state per node
def test_compactblock_requests(self, test_node, version, build_node, target_node):
    """
    build_node: Node to build blocks from (matches P2P connection)
    target_node: Node to check blockchain state
    """
    # Build block using the node that matches the P2P connection
    block = self.build_block_with_transactions(build_node, utxo, 5, segwit=True)

    # Only check state on the target node
    assert_equal(int(target_node.getbestblockhash(), 16), block.sha256)
```

## Test Progression

### Passing Sections (as of commit 39112e1b)

1. ✅ **test_sendcmpct** - SENDCMPCT message handling
2. ✅ **test_compactblock_construction** - Compact block creation from blocks
3. ✅ **test_compactblock_requests** (segwit_node) - Requesting missing transactions
4. ✅ **test_getblocktxn_requests** (segwit_node) - getblocktxn message handling
5. ✅ **test_getblocktxn_handler** (segwit_node) - Sending blocktxn responses with witnesses
6. ✅ **test_compactblocks_not_at_tip** - Compact blocks for non-tip blocks
7. ✅ **test_incorrect_blocktxn_response** - Handling wrong blocktxn responses

### Failing Section

8. ❌ **test_compactblock_reconstruction_multiple_peers** - Multi-peer block reconstruction

**Error:** Block hash mismatch
- Expected: `c56450b3...1b0e`
- Actual: `c56450b3...1b04`

**Analysis:** Last byte differs, suggesting signing issue (vchBlockSig changes block hash).

## Remaining Issues

### Issue 1: Double Signing / Key Mismatch

**Symptoms:**
- "WARNING: Signing key pubkey might not match block's coinstake output" messages
- Block hash changes between creation and validation

**Root Cause:** Block is being signed twice or with different keys:
1. First signed during `build_block_with_transactions()` with wallet key
2. Later signed again (e.g., in test code) with different key

**Status:** Partially addressed by extracting wallet key, but warnings still appear.

**TODO:** Audit all signing calls to ensure consistent key usage.

### Issue 2: ReddCoin Witness Validation Differences

**Discovery:** ReddCoin accepts blocks with corrupted witness data that Bitcoin Core would reject.

**Test Code:**
```python
# This test was skipped - ReddCoin accepts the invalid block
add_witness_commitment(block)
block.vtx[0].wit.vtxinwit = []  # Corrupt witness
block.solve()
# Bitcoin: Rejects block
# ReddCoin: Accepts block ❌
```

**Status:** Test section commented out, marked TODO.

**TODO:** Investigate witness validation in ReddCoin consensus code.

### Issue 3: Multi-Peer Reconstruction

**Status:** Test fails when multiple peers send compact blocks for same height.

**Possible Causes:**
- Race condition where first peer's block accepted before second peer's sent
- Block hash changing due to re-signing
- Transaction propagation timing issues

**TODO:** Debug the exact failure scenario and fix.

### Issue 4: Two-Node Architecture Block Incompatibility (NEW)

**Discovery:** Blocks generated on segwit-active nodes cannot be synced to pre-segwit nodes.

**Error:**
```
submitblock failed: unexpected-witness, version=0x20000000
```

**Root Cause:**
- Segwit blocks include witness commitment in coinbase output
- Pre-segwit nodes treat witness data as invalid/unexpected
- Cannot `sync_blocks()` between nodes with different segwit states

**Impact on Testing:**
- Cannot use simple two-node architecture for compact block v1 vs v2 testing
- Each node operates on its own chain
- `test_compactblock_requests` needs separate `build_node` and `target_node` parameters

**Current Workaround:** Added `build_node/target_node` pattern to avoid cross-node block sharing.

**TODO:** Explore alternatives - possibly single-node architecture or blocks without witness data.

### Issue 5: Debug Logging Added to net_processing.cpp

**Status:** Debug logging was added to `src/net_processing.cpp` (lines ~3618-3635) to trace compact block rejection reasons.

**Logging Added:**
```cpp
// Log detailed versionbits info for debugging
ThresholdState segwit_state = g_versionbitscache.State(pindex->pprev, ...);
LogPrint(BCLog::CMPCTBLOCK, "cmpctblock %s: pindex height=%d, pprev height=%d, segwit state=%s\n", ...);
```

**TODO:** Remove or conditionally disable this debug logging before merge.

## Proposed Architecture: Two-Phase Testing (Bitcoin Core 8910b471)

### Current Problem

The current ReddCoin test uses two nodes with **different segwit states simultaneously**:
- Node 0: Pre-segwit (`-vbparams=segwit:2000000000:2000000001`)
- Node 1: Segwit always active (`-vbparams=segwit:-1:0`)

**Critical Flaw:** Blocks generated on the segwit-active node cannot be synced to the pre-segwit node due to "unexpected-witness" errors. This breaks `sync_blocks()` and causes test failures.

### Original Bitcoin Core Approach (commit 8910b471)

Bitcoin Core's original test used a **two-phase approach** where **both nodes transition together**:

```
┌─────────────────────────────────────────────────────────────────┐
│                    TWO-PHASE TEST ARCHITECTURE                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PHASE 1: Pre-SegWit                                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Both nodes: segwit NOT active                            │  │
│  │ - test_node connects to node 0                           │  │
│  │ - segwit_node connects to node 1 (NODE_WITNESS flag)     │  │
│  │ - old_node connects to node 1 (no NODE_WITNESS flag)     │  │
│  │                                                          │  │
│  │ Tests run with compact blocks VERSION 1 (txid-based)     │  │
│  └──────────────────────────────────────────────────────────┘  │
│                           │                                     │
│                           ▼                                     │
│                    activate_segwit()                            │
│                   (mine ~432 blocks)                            │
│                           │                                     │
│                           ▼                                     │
│  PHASE 2: Post-SegWit                                          │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Both nodes: segwit ACTIVE                                │  │
│  │ - Same peer connections                                  │  │
│  │ - Blocks now include witness commitments                 │  │
│  │                                                          │  │
│  │ Tests run with compact blocks VERSION 2 (wtxid-based)    │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Key Differences

| Aspect | Current ReddCoin | Original Bitcoin |
|--------|------------------|------------------|
| Node segwit states | Different (one pre, one post) | Same (both transition together) |
| Block compatibility | Incompatible between nodes | Compatible (same state) |
| `sync_blocks()` | Fails with "unexpected-witness" | Works normally |
| Test phases | Single phase | Two phases (pre/post activation) |
| Activation method | Static via `-vbparams` | Dynamic via `activate_segwit()` |

### Proposed Changes for ReddCoin

#### Step 1: Start Both Nodes Pre-SegWit

```python
def set_test_params(self):
    self.num_nodes = 2
    self.extra_args = [
        [
            # Both nodes start with segwit NOT active
            # Use BIP9 time-based activation that will trigger during test
            "-vbparams=segwit:0:999999999999",  # Start at 0, no timeout
            "-acceptnonstdtxn=1",
            "-whitelist=127.0.0.1",
        ],
        [
            # Same configuration for node 1
            "-vbparams=segwit:0:999999999999",
            "-acceptnonstdtxn=1",
            "-whitelist=127.0.0.1",
        ]
    ]
```

#### Step 2: Create Activation Method

```python
def activate_segwit(self):
    """Activate segwit via BIP9 signaling.

    ReddCoin regtest BIP9 parameters:
    - Window size: 144 blocks
    - Threshold: 108 blocks (75%)
    - Blocks automatically signal when in STARTED state

    Need: 144 blocks (STARTED → LOCKED_IN) + 144 blocks (LOCKED_IN → ACTIVE)
    """
    # Advance time to ensure mocktime > 0 (triggers STARTED state)
    advance_time_for_pos(self.nodes, seconds=600)

    # Generate enough blocks to trigger activation
    # 144 blocks for signaling window + 144 blocks for lock-in period
    self.log.info("Activating segwit via BIP9 signaling...")
    self.nodes[0].generate(144)  # First window - signals for segwit
    self.sync_all()

    # Check we're in LOCKED_IN state
    status = self.nodes[0].getblockchaininfo()['softforks']['segwit']['bip9']['status']
    self.log.info(f"After first window: segwit status = {status}")
    assert_equal(status, 'locked_in')

    # Generate second window to activate
    advance_time_for_pos(self.nodes, seconds=600)
    self.nodes[0].generate(144)
    self.sync_all()

    # Verify activation
    assert softfork_active(self.nodes[0], "segwit")
    assert softfork_active(self.nodes[1], "segwit")
    self.log.info("SegWit activated on both nodes!")
```

#### Step 3: Restructure run_test()

```python
def run_test(self):
    # ═══════════════════════════════════════════════════════════════
    # PHASE 1: PRE-SEGWIT TESTING (Compact Blocks Version 1)
    # ═══════════════════════════════════════════════════════════════
    self.log.info("=" * 60)
    self.log.info("PHASE 1: Pre-SegWit Testing (Compact Blocks v1)")
    self.log.info("=" * 60)

    # Initial block generation (stay below activation threshold)
    self.nodes[0].generate(100)
    self.sync_all()

    # Verify segwit is NOT active
    assert not softfork_active(self.nodes[0], "segwit")
    assert not softfork_active(self.nodes[1], "segwit")

    # Setup P2P connections
    self.test_node = self.nodes[0].add_p2p_connection(TestP2PConn(cmpct_version=1))
    self.segwit_node = self.nodes[1].add_p2p_connection(TestP2PConn(cmpct_version=1))
    self.old_node = self.nodes[1].add_p2p_connection(TestP2PConn(cmpct_version=1))

    # Create UTXOs for testing
    self.make_utxos()

    # Run Phase 1 tests (compact blocks v1, no witness)
    self.log.info("Testing SENDCMPCT (v1)...")
    self.test_sendcmpct(self.test_node, old_node=self.old_node)

    self.log.info("Testing compactblock construction (v1)...")
    self.test_compactblock_construction(self.test_node, use_witness_address=False)

    # ... more Phase 1 tests ...

    # ═══════════════════════════════════════════════════════════════
    # ACTIVATION: Transition to SegWit
    # ═══════════════════════════════════════════════════════════════
    self.log.info("=" * 60)
    self.log.info("ACTIVATING SEGWIT...")
    self.log.info("=" * 60)

    self.activate_segwit()

    # ═══════════════════════════════════════════════════════════════
    # PHASE 2: POST-SEGWIT TESTING (Compact Blocks Version 2)
    # ═══════════════════════════════════════════════════════════════
    self.log.info("=" * 60)
    self.log.info("PHASE 2: Post-SegWit Testing (Compact Blocks v2)")
    self.log.info("=" * 60)

    # Reconnect P2P with version 2 support
    self.nodes[0].disconnect_p2ps()
    self.nodes[1].disconnect_p2ps()

    self.test_node = self.nodes[0].add_p2p_connection(TestP2PConn(cmpct_version=2))
    self.segwit_node = self.nodes[1].add_p2p_connection(TestP2PConn(cmpct_version=2))
    self.old_node = self.nodes[1].add_p2p_connection(TestP2PConn(cmpct_version=1))

    # Recreate UTXOs (old ones may be spent/matured)
    self.make_utxos()

    # Run Phase 2 tests (compact blocks v2, with witness)
    self.log.info("Testing SENDCMPCT (v2)...")
    self.test_sendcmpct(self.test_node, old_node=self.old_node)

    self.log.info("Testing compactblock construction (v2)...")
    self.test_compactblock_construction(self.test_node, use_witness_address=True)

    # ... more Phase 2 tests ...
```

### ReddCoin-Specific Considerations

#### Challenge 1: PoS Block Signaling

ReddCoin PoS blocks automatically signal for segwit when in STARTED state (via `ComputeBlockVersion()`). This means:
- We cannot stay in STARTED state without activating
- Must carefully control the number of blocks generated before activation

**Solution:** Start with mocktime=0, generate limited blocks in Phase 1, then explicitly trigger activation.

#### Challenge 2: Block Timing

PoS requires coin age and proper mocktime:
- Must advance mocktime before block generation
- Activation requires ~288 blocks (144 + 144)
- Each block advances mocktime by 60 seconds

**Solution:** Use `advance_time_for_pos()` strategically:
```python
# Phase 1: Limited blocks (stay below 144)
advance_time_for_pos(self.nodes, seconds=600)
self.nodes[0].generate(100)  # < 144 blocks

# Activation: Full 288 blocks
advance_time_for_pos(self.nodes, seconds=3600)
self.nodes[0].generate(288)
```

#### Challenge 3: UTXO Management

After activation, the test needs fresh UTXOs:
- Original UTXOs may be spent during Phase 1 tests
- Coinstake maturity adds complexity

**Solution:** Call `make_utxos()` again after activation.

## TODO List

### Critical Priority (Architecture Rework)

- [ ] **Implement two-phase test architecture** - Follow Bitcoin Core 8910b471 approach:
  - Both nodes start with segwit in STARTED state (not active)
  - Run Phase 1 tests (compact blocks v1, pre-segwit)
  - Call `activate_segwit()` to trigger BIP9 activation
  - Run Phase 2 tests (compact blocks v2, post-segwit)

- [ ] **Create `activate_segwit()` method** - Generate ~288 blocks to trigger activation:
  - 144 blocks for signaling window (STARTED → LOCKED_IN)
  - 144 blocks for lock-in period (LOCKED_IN → ACTIVE)
  - Verify activation on both nodes

- [ ] **Restructure `run_test()`** - Split into two phases:
  - Phase 1: All v1 compact block tests
  - Activation transition
  - Phase 2: All v2 compact block tests

- [ ] **Update P2P connections** - Reconnect peers between phases:
  - Phase 1: All peers use cmpct_version=1
  - Phase 2: Segwit peers use cmpct_version=2, old peer stays at v1

### High Priority

- [ ] **Fix mocktime synchronization** - Ensure ALL calls to `advance_time_for_pos()` use `self.nodes` (all nodes) instead of `self.nodes[0]`
- [ ] **Audit block signing** - Ensure consistent signing key across all block modifications

### Medium Priority

- [ ] **Investigate witness validation** - Determine if ReddCoin's acceptance of corrupted witness is intentional or a bug
- [ ] **Multi-peer reconstruction test** - Debug and fix `test_compactblock_reconstruction_multiple_peers`
- [ ] **Clean up debug logging** - Remove or conditionally compile debug statements in `net_processing.cpp`

### Low Priority

- [ ] **Documentation** - Continue updating this document with new findings
- [ ] **Test coverage** - Add tests for ReddCoin-specific compact block behavior
- [ ] **Performance** - Review mocktime advancement intervals (120s may be conservative)

### Completed

- [x] Identify `-vbparams=segwit:0:0` activation issue
- [x] Implement far-future timestamp solution (`2000000000:2000000001`)
- [x] Add `build_node/target_node` pattern to `test_compactblock_requests`
- [x] Fix multiple mocktime advancement calls to use `self.nodes`
- [x] Add debug logging to trace segwit state transitions
- [x] Document pitfalls for future reference

## Summary of Adaptations Required

When adapting Bitcoin Core tests to ReddCoin PoS:

1. **Add wallet requirement check** - `skip_if_no_wallet()`
2. **Add P2P whitelisting** - `-whitelist=127.0.0.1`
3. **Adjust transaction indices** - Account for coinstake at vtx[1]
4. **Skip coinstake in mempool** - Don't relay vtx[1]
5. **Increase transaction fees** - 100x higher minimum relay fee
6. **Set transaction nTime** - Match to mocktime or block.nTime
7. **Extract wallet signing keys** - From coinstake vout[1] address
8. **Always use segwit=True on regtest** - SEGWIT is ALWAYS_ACTIVE
9. **Advance time for PoS** - Before block generation
10. **Prefill coinbase AND coinstake** - In compact blocks
11. **Handle getblocktxn requests** - Respond to prevent timeout
12. **Resign after modifications** - When block merkle root changes
13. **Use far-future -vbparams** - Use `segwit:2000000000:2000000001` NOT `segwit:0:0` for pre-segwit
14. **Synchronize mocktime on ALL nodes** - Use `advance_time_for_pos(self.nodes, ...)` not `self.nodes[0]`
15. **Separate build/target nodes** - When testing across segwit boundaries, blocks cannot be shared

## References

- **BIP 152:** Compact Block Relay - https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki
- **ReddCoin PoS:** Based on Peercoin Proof-of-Stake v2
- **Test Framework Docs:** `test/CLAUDE.md` - ReddCoin-specific test framework adaptations
- **Commit Range:** `642ffe54..39112e1b` - Full adaptation history
