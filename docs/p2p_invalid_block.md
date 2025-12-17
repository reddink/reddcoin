# p2p_invalid_block.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/p2p_invalid_block.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test validates node responses to invalid blocks, covering:
1. CVE-2012-2459: Merkle root malleability
2. CVE-2018-17144: Duplicate transaction inputs
3. Modified coinstake output detection
4. Future timestamp rejection and later acceptance

## Key Challenges

### PoS Block Creation

Bitcoin Core's test creates PoW blocks directly using Python's `create_block()` with SHA256 mining. ReddCoin uses scrypt PoW (which Python can't efficiently solve) and transitions to PoS after block 89 on regtest.

**Solution**: Use `getblocktemplate` RPC which returns fully-formed PoS block templates with valid coinstake transactions. The test framework's `create_block()` accepts a `tmpl` parameter for this.

### UTXO Conflict Between Coinstake and Test Transactions

The test needs to create transactions (tx1, tx2) to include in blocks for CVE testing. However, `getblocktemplate` selects a UTXO for the coinstake, and if the test uses the same UTXO for tx1, validation fails with double-spend.

**Solution**: Get the block template FIRST to identify which UTXO the coinstake uses:

```python
tmpl = node.getblocktemplate(NORMAL_GBT_REQUEST_PARAMS)
coinstake_hex = tmpl['transactions'][0]['data']
coinstake_tx = tx_from_hex(coinstake_hex)
coinstake_input = coinstake_tx.vin[0].prevout
coinstake_txid = f"{coinstake_input.hash:064x}"
coinstake_vout = coinstake_input.n

# Select a DIFFERENT UTXO for test transaction
for utxo in node.listunspent():
    if utxo['txid'] == coinstake_txid and utxo['vout'] == coinstake_vout:
        continue  # Skip coinstake UTXO
    unspent = utxo
    break
```

### PoS Block Signing

PoS blocks require a block signature using the coinstake's private key.

**Solution**: Extract the coinstake output address, get its private key via `dumpprivkey`, and sign the block:

```python
def sign_block_with_coinstake_key(self, node, block):
    coinstake = block.vtx[1]
    coinstake_hex = coinstake.serialize().hex()
    decoded_tx = node.decoderawtransaction(coinstake_hex)

    script_pubkey = decoded_tx['vout'][1]['scriptPubKey']
    coinstake_address = script_pubkey.get('address')
    signing_key = node.dumpprivkey(coinstake_address)

    sign_block(block, signing_key)
```

### Coinstake Timestamp Matching

ReddCoin PoS requires `block.nTime == coinstake.nTime`. Modifying only the block timestamp triggers `bad-cs-time` rejection before other checks.

**Solution**: When testing future timestamps, modify BOTH timestamps:

```python
future_time = t + MAX_FUTURE_BLOCK_TIME + 1
block.nTime = future_time
block.vtx[1].nTime = future_time  # Coinstake timestamp must match
block.vtx[1].sha256 = None
block.vtx[1].calc_sha256()
block.hashMerkleRoot = block.calc_merkle_root()
block.rehash()
block.solve()
self.sign_block_with_coinstake_key(node, block)
```

### Mocktime Tracking

The test framework's `advance_time_for_pos()` reads `node.mocktime` attribute, but direct `node.setmocktime()` RPC calls don't update this Python attribute.

**Solution**: Use `set_node_times()` which updates both the RPC and Python attribute:

```python
from test_framework.util import set_node_times

# Instead of: node.setmocktime(t)
set_node_times([node], t)
```

## Test Structure

### Setup
- `setup_clean_chain = False`: Use cache with 199 blocks of mature coins
- Cache provides UTXOs ready for PoS staking without generating blocks

### Helper Methods

**`build_block_on_tip(node, txlist=None)`**
- Advances time for PoS
- Gets block template with retry logic for "no valid coinstake found"
- Returns solved and signed PoS block

**`sign_block_with_coinstake_key(node, block)`**
- Extracts coinstake output address
- Gets private key and signs block

## Expected Rejection Reasons

| Test Case | Bitcoin Core | ReddCoin |
|-----------|--------------|----------|
| Duplicate transaction | `bad-txns-duplicate` | `bad-txns-duplicate` |
| Duplicate inputs | `bad-txns-inputs-duplicate` | `bad-txns-inputs-duplicate` |
| Modified coinbase value | `block-validation-failed` | N/A (uses coinstake) |
| Modified coinstake output | N/A | `bad-posv-amount` |
| Future timestamp | `time-too-new` | `time-too-new` |

## Timing Considerations

When testing future timestamp rejection:

1. Build block at current time
2. Modify block.nTime AND coinstake.nTime to future
3. **Reset mocktime AFTER building** (build_block_on_tip advances time)
4. Submit block - rejected as `time-too-new`
5. Advance mocktime past block timestamp
6. Resubmit - accepted

The 60-second time advance in `build_block_on_tip` can cause the block to be just within the acceptable range if mocktime isn't properly reset.

## Merkle Root Malleability (CVE-2012-2459)

The test creates a block with an odd number of transactions:
- vtx[0]: Coinbase (empty for PoS)
- vtx[1]: Coinstake
- vtx[2]: tx1 (test transaction)

Duplicating tx1 gives 4 transactions but the same merkle root due to the CVE. The node rejects the mutated block but accepts the original with identical hash.

## Key Imports

```python
from test_framework.blocktools import (
    create_block,
    create_tx_with_script,
    NORMAL_GBT_REQUEST_PARAMS,
    sign_block,
)
from test_framework.messages import COIN, tx_from_hex
from test_framework.util import advance_time_for_pos, set_node_times
```

## Running the Test

```bash
python3 test/functional/p2p_invalid_block.py

# With verbose output
python3 test/functional/p2p_invalid_block.py --loglevel=DEBUG
```

## Related Files

- `test/functional/test_framework/blocktools.py`: Block creation utilities
- `test/functional/test_framework/util.py`: `advance_time_for_pos()`, `set_node_times()`
- `src/validation.cpp`: Block validation including PoS checks
- `src/pos/kernel.cpp`: PoS kernel and coinstake validation
