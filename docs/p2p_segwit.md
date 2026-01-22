# p2p_segwit.py ReddCoin Adaptation

This document describes the changes made to adapt Bitcoin Core's `p2p_segwit.py` functional test for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The p2p_segwit.py test validates SegWit consensus rules at the P2P level. Adapting it for ReddCoin required significant changes due to:
1. PoS block generation instead of PoW mining
2. BIP9 signaling for SegWit activation
3. Different transaction and block structure
4. ReddCoin-specific validation rules

## Test Flow

The test now runs in three phases:

### Phase 1: Pre-Activation Tests (SegWit NOT active)
Tests that verify correct behavior before SegWit activation:
- test_non_witness_transaction
- test_unnecessary_witness_before_segwit_activation
- test_v0_outputs_arent_spendable
- test_getblocktemplate_before_lockin
- test_witness_tx_relay_before_segwit_activation
- test_block_relay
- test_standardness_v0

### Phase 2: SegWit Activation
Generate ~220 PoS blocks with SegWit version bit signaling to activate SegWit via BIP9.

### Phase 3: Post-Activation Tests (SegWit active)
Tests that verify correct behavior after SegWit activation (see Passing Tests section below).

## Key Adaptations

### 1. SegWit Activation via BIP9 Signaling

**Bitcoin Original**: Used `-segwitheight=0` to force immediate activation

**ReddCoin Adaptation**:
- VB_WITNESS_BIT = 3 (not Bitcoin's bit 1)
- BIP9 signaling window: 144 blocks
- Activation threshold: 75%
- Generated ~220 signaling blocks to activate SegWit naturally
- Height 199 (cache) -> 431 (activation)

```python
VB_WITNESS_BIT = 3  # ReddCoin uses bit 3 for SegWit signaling
# Generate signaling blocks with version (7 << VB_WITNESS_BIT) | 0x20000000
```

### 2. PoS Block Generation

**Bitcoin Original**: Used `generatetoaddress()` for PoW mining

**ReddCoin Adaptation**:
- `build_next_block()` method creates blocks via `getblocktemplate()`
- Coinstake transaction handling (vtx[1])
- Block signing with coinstake private key extraction
- P2PK address derivation for signing keys

Key helper methods:
```python
def build_next_block(self, version=None):
    """Build a PoS block using getblocktemplate."""

def solve_and_sign(self, block):
    """Solve PoS block and sign with coinstake key."""

def generate_pos_block(self, node, count):
    """Generate PoS blocks using node.generate()."""
```

### 3. Fee Adjustments

ReddCoin has 100x higher minimum relay fee than Bitcoin:
- Bitcoin: 1000 satoshis/kvB
- ReddCoin: 100000 satoshis/kvB

All transaction fees increased accordingly:
```python
tx.vout.append(CTxOut(value - 100000, script_pubkey))  # 0.001 RDD fee
```

For `testmempoolaccept` calls with high fees, added `maxfeerate=1.0` parameter:
```python
self.nodes[0].testmempoolaccept([tx.serialize_with_witness().hex()], 1.0)
```

### 4. Address Prefix

Changed Bech32 address prefix:
- Bitcoin regtest: `bcrt1`
- ReddCoin regtest: `rcrt1`

### 5. Transaction nTime Field

ReddCoin transactions include an `nTime` field not present in Bitcoin.

**Critical Fix**: Legacy signature hash (pre-BIP143) must NOT include nTime.

Added `serialize_for_legacy_sighash()` method to CTransaction:
```python
def serialize_for_legacy_sighash(self):
    """Serialize for legacy signature hash - excludes nTime."""
    r = b""
    r += struct.pack("<i", self.nVersion)
    r += ser_vector(self.vin)
    r += ser_vector(self.vout)
    r += struct.pack("<I", self.nLockTime)
    # nTime intentionally NOT included for legacy sighash
    return r
```

Modified `LegacySignatureHash()` in script.py to use this method.

**Pre-activation tests**: All transactions created before SegWit activation must have `nTime` set:
```python
tx.nTime = int(time.time())  # ReddCoin: Set nTime for version 2+ transactions
```

### 6. Transaction Relay Behavior

ReddCoin doesn't follow the same inv->getdata pattern for transaction relay:
- Modified `announce_tx_and_wait_for_getdata()` to use `sync_with_ping()` instead
- Skipped getdata-related assertions throughout the test

### 7. Block Version for PoS Rewards

ReddCoin has version-dependent stake reward calculation:
- Version <= 4: Old calculation
- Version > 4: New calculation

Blocks using getblocktemplate must use version >= 5 for correct coinstake rewards.

### 8. test_getblocktemplate_before_lockin Adaptation

**Bitcoin Original**: Tested node2 (configured to never activate SegWit) vs SegWit-aware nodes

**ReddCoin BIP9 Adaptation**:
- All nodes are SegWit-aware (they understand the protocol)
- Before LOCKED_IN state, `default_witness_commitment` is NOT included in getblocktemplate
- Only test on node0 (has cache keys for staking - PoS getblocktemplate requires valid coinstake)
- Test verifies getblocktemplate works pre-activation without errors

## Skipped Tests

The following tests are skipped due to PoS incompatibility:

### test_premature_coinbase_witness_spend
- **Reason**: PoS blocks must have empty coinbase (no outputs)
- **Bitcoin test**: Modifies coinbase output to be a witness output
- **ReddCoin**: Coinbase is always empty; rewards are in coinstake (vtx[1])

### test_upgrade_after_activation
- **Reason**: BIP9 signaling activates SegWit network-wide
- **Bitcoin test**: Tests a node starting without SegWit then upgrading
- **ReddCoin**: All nodes see signaling blocks and activate together

### test_witness_sigops
- **Reason**: PoS coinstake transaction contributes extra sigops
- **Bitcoin test**: Calculates precise sigop limits
- **ReddCoin**: Coinstake adds ~1-2 sigops, breaking exact limit calculations

## Test Configuration

```python
self.setup_clean_chain = False  # Use cache with 199 blocks of mature coins
# ReddCoin: Added -maxtxfee=0.5 to allow high test fees (100x higher than Bitcoin)
self.extra_args = [
    ["-acceptnonstdtxn=1", "-whitelist=127.0.0.1", "-maxtxfee=0.5"],
    ["-acceptnonstdtxn=0", "-whitelist=127.0.0.1", "-maxtxfee=0.5"],
    ["-acceptnonstdtxn=1", "-whitelist=127.0.0.1", "-maxtxfee=0.5"],
]
```

Configuration flags:
- `-whitelist=127.0.0.1`: Bypass mocktime timeout disconnection bug in net.cpp, disable trickle relay delay
- `-maxtxfee=0.5`: Allow high test fees (ReddCoin's 100x higher fee structure)
- `-acceptnonstdtxn`: Control standardness rules for different test nodes

## Passing Tests

### Pre-Activation Tests (7 tests)
1. test_non_witness_transaction - Non-witness tx acceptance before activation
2. test_unnecessary_witness_before_segwit_activation - Witness rejection before activation
3. test_v0_outputs_arent_spendable - V0 outputs locked before activation
4. test_getblocktemplate_before_lockin - GBT behavior before SegWit locks in
5. test_witness_tx_relay_before_segwit_activation - Witness tx relay rejection
6. test_block_relay - Block relay (pre-activation version)
7. test_standardness_v0 - V0 standardness (pre-activation version)

### Post-Activation Tests (15 tests)
1. test_p2sh_witness - P2SH-wrapped witness scripts
2. test_witness_commitments - Witness commitment validation
3. test_block_malleability - Third-party malleability protection
4. test_witness_block_size - Block weight calculations
5. test_submit_block - submitblock RPC with witness data
6. test_extra_witness_data - Extra witness data handling
7. test_max_witness_push_length - Witness push size limits
8. test_max_witness_program_length - Witness program length limits
9. test_witness_input_length - Witness input length validation
10. test_block_relay - Block relay with witness data
11. test_tx_relay_after_segwit_activation - Transaction relay post-activation
12. test_standardness_v0 - Version 0 witness standardness
13. test_segwit_versions - Various witness versions
14. test_uncompressed_pubkey - Uncompressed pubkey handling
15. test_signature_version_1 - BIP143 signature hashing
16. test_non_standard_witness_blinding - Non-standard witness blinding
17. test_non_standard_witness - Non-standard witness transactions
18. test_superfluous_witness - Witness flag handling
19. test_wtxid_relay - WTXID-based relay

## Test Framework Changes

### messages.py
- Added `serialize_for_legacy_sighash()` method to CTransaction

### script.py
- Modified `LegacySignatureHash()` to use `serialize_for_legacy_sighash()`

## Running the Test

```bash
test/functional/p2p_segwit.py
```

Expected output:
```
TestFramework (INFO): Starting PRE-ACTIVATION SegWit tests (segwit_active=False)
...
TestFramework (INFO): ReddCoin: SegWit activated at height 431 after 220 signaling blocks
TestFramework (INFO): Starting POST-ACTIVATION SegWit tests (segwit_active=True)
...
TestFramework (INFO): Tests successful
```

## Performance

Test runtime: ~50 seconds
- ~1 second for pre-activation tests
- ~20 seconds for SegWit activation (generating signaling blocks)
- ~30 seconds for post-activation tests
