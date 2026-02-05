# p2p_filter.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/p2p_filter.py` (BIP 37 bloom filter test) to work with ReddCoin's Proof-of-Stake consensus mechanism.

## Problem

The original Bitcoin Core test uses `generatetoaddress()` to mine blocks, which:
1. Relies on Proof-of-Work mining
2. Creates a coinbase paying to a specific address (used to test filter matching)

ReddCoin uses PoS after block 89 on regtest, so `generatetoaddress()` fails with "no valid coinstake found" errors.

## Solution

Use `create_block()` with `getblocktemplate()` to build PoS blocks programmatically, then sign and submit them via P2P.

## Key Techniques

### 1. Building PoS Blocks with getblocktemplate

```python
from test_framework.blocktools import create_block, sign_block, NORMAL_GBT_REQUEST_PARAMS
from test_framework.util import advance_time_for_pos

def build_block_on_tip(self, node):
    # Advance time to ensure staking can succeed
    advance_time_for_pos(node, seconds=60)

    # Retry logic for intermittent staking failures
    max_attempts = 5
    for attempt in range(max_attempts):
        try:
            block = create_block(tmpl=node.getblocktemplate(NORMAL_GBT_REQUEST_PARAMS))
            break
        except Exception as e:
            if "no valid coinstake found" in str(e) and attempt < max_attempts - 1:
                advance_time_for_pos(node, seconds=120)
                continue
            raise

    block.hashMerkleRoot = block.calc_merkle_root()
    block.rehash()
    block.solve()

    # Sign the block (see below)
    sign_block(block, signing_key)
    return block
```

**Key points:**
- `getblocktemplate()` automatically includes mempool transactions
- Don't add witness commitment if SegWit isn't active on regtest
- Retry logic handles intermittent "no valid coinstake found" errors

### 2. Extracting the Signing Key from P2PK Coinstake Outputs

ReddCoin coinstakes use P2PK (pay-to-public-key) outputs, which don't have an `address` field in the decoded transaction. The signing key must be extracted by:

1. Parsing the pubkey from the script's `asm` field
2. Converting the pubkey to a P2PKH address
3. Using `dumpprivkey` to get the private key

```python
from test_framework.address import key_to_p2pkh

# Get the coinstake transaction
coinstake = block.vtx[1]
coinstake_hex = coinstake.serialize().hex()
decoded_tx = node.decoderawtransaction(coinstake_hex)

signing_key = None
try:
    script_pubkey = decoded_tx['vout'][1]['scriptPubKey']

    # Try 'address' first (newer format), then 'addresses' (older format)
    coinstake_address = script_pubkey.get('address')
    if not coinstake_address:
        addresses = script_pubkey.get('addresses', [])
        if addresses:
            coinstake_address = addresses[0]

    # If no address found but it's a P2PK script, extract pubkey and compute P2PKH address
    if not coinstake_address and script_pubkey.get('type') == 'pubkey':
        # P2PK script asm format: "<pubkey> OP_CHECKSIG"
        asm = script_pubkey.get('asm', '')
        parts = asm.split()
        if len(parts) >= 1 and parts[0] != 'OP_CHECKSIG':
            pubkey_hex = parts[0]
            # Convert pubkey to P2PKH address (regtest uses main=False)
            coinstake_address = key_to_p2pkh(pubkey_hex, main=False)

    if coinstake_address:
        signing_key = node.dumpprivkey(coinstake_address)
except Exception as e:
    pass  # Fall back to deterministic key

if not signing_key:
    signing_key = node.get_deterministic_priv_key().key

sign_block(block, signing_key)
```

**Why this is necessary:**
- P2PK outputs only contain a pubkey, not an address
- `decoderawtransaction` shows `type: "pubkey"` with no `address` field
- The pubkey must be hashed (HASH160) to get the corresponding P2PKH address
- `key_to_p2pkh()` handles this conversion

### 3. Submitting Blocks via P2P

```python
from test_framework.messages import msg_block

def submit_block(self, node, block, peer):
    """Submit a block via P2P and wait for it to be accepted."""
    peer.send_and_ping(msg_block(block))
    assert int(node.getbestblockhash(), 16) == block.sha256
    return block.hash
```

### 4. Including Transactions in Blocks

Instead of `generatetoaddress(1, filter_address)` which creates a coinbase to the filter address, we:

1. Send a transaction to the filter address (goes to mempool)
2. Build a block - `getblocktemplate` automatically includes mempool transactions

```python
# Send tx to filter address (goes to mempool)
filter_txid = self.nodes[0].sendtoaddress(filter_address, 10)

# Build block - getblocktemplate includes the mempool tx automatically
block = self.build_block_on_tip(self.nodes[0])
block_hash = self.submit_block(self.nodes[0], block, filter_peer)

# The matching tx is the one we added (filter_txid), not the coinbase
filter_peer.wait_for_merkleblock(block_hash)
filter_peer.wait_for_tx(filter_txid)
```

**Important:** Do NOT pass the transaction via `txlist` parameter to `create_block()` - this would cause "duplicate transaction" errors since `getblocktemplate` already includes it.

## Test Configuration Changes

```python
class FilterTest(BitcoinTestFramework):
    def set_test_params(self):
        self.num_nodes = 1
        self.setup_clean_chain = False  # Use cache with mature PoS coins
        self.extra_args = [[
            '-peerbloomfilters',
            '-whitelist=noban@127.0.0.1',  # immediate tx relay
        ]]

    def skip_test_if_missing_module(self):
        self.skip_if_no_wallet()  # Required for PoS staking
```

**Key settings:**
- `setup_clean_chain = False` - Uses the pre-generated cache with 199 blocks and mature coins
- `skip_if_no_wallet()` - Required because PoS staking needs a wallet

## Common Errors and Solutions

### "no valid coinstake found"
- **Cause:** Insufficient coin age or time not advanced enough
- **Solution:** Call `advance_time_for_pos(node, seconds=60)` before `getblocktemplate`

### "bad-blk-sign, bad block signature"
- **Cause:** Wrong signing key used
- **Solution:** Extract pubkey from P2PK output and convert to P2PKH address to get correct key

### "unexpected-witness, ContextualCheckBlock : unexpected witness data found"
- **Cause:** Adding witness commitment when SegWit isn't active
- **Solution:** Don't call `add_witness_commitment()` on regtest (SegWit is NEVER_ACTIVE)

### "bad-txns-duplicate, duplicate transaction"
- **Cause:** Passing a transaction via `txlist` that's already in the mempool
- **Solution:** Don't pass `txlist` - let `getblocktemplate` include mempool transactions automatically

## Required Imports

```python
from test_framework.address import key_to_p2pkh
from test_framework.blocktools import (
    create_block,
    sign_block,
    NORMAL_GBT_REQUEST_PARAMS,
)
from test_framework.messages import msg_block
from test_framework.util import advance_time_for_pos
```

## Summary

The key insight is that for PoS:
1. Use `getblocktemplate()` + `create_block()` instead of `generate()`/`generatetoaddress()`
2. Extract signing keys from P2PK outputs by converting pubkeys to P2PKH addresses
3. Let `getblocktemplate` handle mempool transaction inclusion automatically
4. Always sign PoS blocks with `sign_block()`

This pattern can be applied to other tests that need to create blocks programmatically on ReddCoin's PoS network.
