# feature_csv_activation.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/feature_csv_activation.py` (BIP 68/112/113 CSV soft fork activation test) to work with ReddCoin's Proof-of-Stake consensus mechanism.

## Problem

The original Bitcoin Core test validates BIP 68 (relative lock times), BIP 112 (OP_CHECKSEQUENCEVERIFY), and BIP 113 (MedianTimePast for nLockTime) by:

1. Mining 83 coinbase blocks via `miniwallet.generate()` to fund test inputs
2. Building hundreds of PoW blocks manually with `create_block()` + `solve()`
3. Submitting test blocks containing BIP-violating transactions via P2P
4. Checking that blocks are accepted pre-activation and rejected post-activation

ReddCoin requires PoS blocks after height 89, which cannot be built from scratch since they need a valid coinstake kernel computed by the node. Additionally, ReddCoin enforces BIP68 at `nVersion >= 3` instead of `>= 2`, and PoS blocks have a different transaction structure (coinbase + coinstake + regular txs).

## ReddCoin Differences

| Feature | Bitcoin | ReddCoin |
|---------|---------|----------|
| BIP68 nVersion threshold | `>= 2` | `>= 3` (`src/consensus/tx_verify.cpp:56`) |
| BIP112 OP_CSV version check | `>= 2` | `>= 3` (`src/script/interpreter.cpp:1768`) |
| PoS transition | N/A | Height 90 (`nLastPowHeight=89`) |
| Transaction nTime | None | v2+ txs have 4-byte nTime field |
| COINBASE_MATURITY | 100 | 60 |
| TX_MAX_STANDARD_VERSION | 2 | 3 |
| PoS coinbase reward | N/A | 0 (reward in coinstake) |
| Block time source (PoS) | N/A | From coinstake nTime (`src/miner.cpp:256`) |
| Block tx structure (PoS) | coinbase + txs | coinbase + coinstake + txs |

## Changes Made

### 1. Chain Building: `generate_blocks` Uses Template-Based PoS Blocks

The original creates PoW blocks manually (`create_block` + `solve()`) and returns them for later P2P submission. The adapted version builds each block via `getblocktemplate`, strips it to coinstake only, signs it, and submits it via P2P immediately.

```python
# Original:
def generate_blocks(self, number):
    test_blocks = []
    for _ in range(number):
        block = self.create_test_block([])
        test_blocks.append(block)
        self.last_block_time += 600
        self.tip = block.sha256
        self.tipheight += 1
    return test_blocks

# Calling code:
test_blocks = self.generate_blocks(N)
self.send_blocks(test_blocks)

# Adapted:
def generate_blocks(self, number):
    for _ in range(number):
        block = self.create_test_block([])
        self.send_blocks([block])
        self.tipheight += 1
    node = self.nodes[0]
    self.tip = int(node.getbestblockhash(), 16)
    self.last_block_time = node.getblockheader(node.getbestblockhash())['time']

# Calling code (no send_blocks needed):
self.generate_blocks(N)
```

**Why not `generatetoaddress`:** The test uses a pattern of `create_test_block` + `send_blocks` + `invalidateblock` to test whether certain transactions are accepted or rejected in blocks. After `invalidateblock`, the transactions return to the mempool. If `generate_blocks` used `generatetoaddress`, those stale test transactions would be mined into subsequent blocks, prematurely spending inputs needed for later tests. By reusing `create_test_block` (which strips the template to coinstake only), `generate_blocks` produces empty blocks that never include stale mempool transactions.

### 2. Test Block Construction: `create_test_block` Uses `getblocktemplate`

The original creates PoW blocks with `create_block(tip, coinbase, time)` + `solve()`. The adapted version uses `getblocktemplate` to get a valid coinstake, strips the template to coinstake only, then adds test transactions via the `txlist` parameter.

```python
# Original:
def create_test_block(self, txs):
    block = create_block(self.tip, create_coinbase(self.tipheight + 1), self.last_block_time + 600)
    block.nVersion = 4
    block.vtx.extend(txs)
    block.hashMerkleRoot = block.calc_merkle_root()
    block.rehash()
    block.solve()
    return block

# Adapted:
def create_test_block(self, txs):
    node = self.nodes[0]
    advance_time_for_pos(node, seconds=600)

    for attempt in range(10):
        try:
            tmpl = node.getblocktemplate(NORMAL_GBT_REQUEST_PARAMS)
            break
        except Exception as e:
            if "no valid coinstake found" in str(e) and attempt < 9:
                advance_time_for_pos(node, seconds=60)
            else:
                raise

    # Strip template to coinstake only (avoid mempool conflicts after invalidateblock)
    tmpl['transactions'] = [tmpl['transactions'][0]]

    block = create_block(tmpl=tmpl, txlist=txs)
    block.hashMerkleRoot = block.calc_merkle_root()
    block.rehash()
    block.solve()

    # Sign PoS block (extract key from coinstake, following p2p_filter.py pattern)
    # ... key extraction code ...
    sign_block(block, signing_key)
    return block
```

**Key points:**
- The template is stripped to `[tmpl['transactions'][0]]` (coinstake only) before passing to `create_block`. This prevents mempool transactions from being included, which is critical after `invalidateblock` returns test transactions to the mempool.
- Test transactions are added via the `txlist` parameter, which appends them after the coinbase and coinstake.
- `create_block(tmpl=...)` auto-detects PoS from the coinstake, creates an empty coinbase, and syncs block.nTime to coinstake.nTime.
- Signing key extraction follows the `p2p_filter.py` pattern (see `docs/p2p_filter.md`).

### 3. MiniWallet Funding: Raw Transaction Instead of Coinbase Blocks

The original uses `miniwallet.generate(83)` to create 83 coinbase blocks whose rewards go to MiniWallet. In ReddCoin this fails because:
- PoS coinbase reward is 0 (reward goes to coinstake)
- Sending all coinbase rewards to MiniWallet leaves no coins for PoS staking

The adapted version generates all blocks to the node wallet (for sustained staking), then creates a single funding transaction with 83 outputs to MiniWallet.

```python
# Original:
self.coinbase_blocks = self.miniwallet.generate(COINBASE_BLOCK_COUNT)

# Adapted:
# Generate 410 blocks to node wallet
node.generate(410)

# Fund MiniWallet with 83 P2PK UTXOs
funding_tx = CTransaction()
funding_tx.nVersion = 2
funding_tx.nTime = self.last_block_time
for _ in range(TESTING_TX_COUNT):
    funding_tx.vout.append(CTxOut(1 * COIN, self.miniwallet._scriptPubKey))
funded = node.fundrawtransaction(funding_tx.serialize().hex())
signed = node.signrawtransactionwithwallet(funded['hex'])
txid = node.sendrawtransaction(signed['hex'])
self.miniwallet.scan_tx(node.getrawtransaction(txid, True))

# Mine funding tx
_generate_to_address_with_retry(node, seconds=600)
```

**Key points:**
- `node.generate(410)` uses 60s spacing internally, which is fast for initial chain building.
- `fundrawtransaction` adds inputs and a change output from the node wallet.
- `scan_tx` registers the 83 UTXOs with MiniWallet so `send_self_transfer()` can use them.
- The funding tx uses `nVersion=2` and sets `nTime` to the current tip time (required for ReddCoin v2+ txs).

### 4. `send_generic_input_tx`: Simplified

The original pops block hashes from `coinbase_blocks` to find coinbase UTXOs. The adapted version uses MiniWallet's funded UTXOs directly.

```python
# Original:
def send_generic_input_tx(self, coinbases):
    input_txid = self.nodes[0].getblock(coinbases.pop(), 2)['tx'][0]['txid']
    utxo_to_spend = self.miniwallet.get_utxo(txid=input_txid)
    return self.miniwallet.send_self_transfer(from_node=self.nodes[0], utxo_to_spend=utxo_to_spend)['tx']

# Adapted:
def send_generic_input_tx(self):
    return self.miniwallet.send_self_transfer(from_node=self.nodes[0])['tx']
```

All `self.send_generic_input_tx(self.coinbase_blocks)` call sites become `self.send_generic_input_tx()`. The `self.coinbase_blocks` attribute and `COINBASE_BLOCK_COUNT` constant are removed.

### 5. BIP68 and BIP112 Transaction Version: `2` to `3`

ReddCoin enforces both BIP68 sequence locks and BIP112 OP_CHECKSEQUENCEVERIFY for `nVersion >= 3` (not `>= 2` as in Bitcoin). In ReddCoin, `nVersion=2` means "PoS-aware transaction with nTime field" but does not trigger sequence lock enforcement.

The BIP112 script-level check (`src/script/interpreter.cpp:1768`) was also changed from `nVersion >= 2` to `nVersion >= 3` to close a security gap: without this fix, a nVersion=2 tx could satisfy OP_CSV script checks (the nSequence field value is correct) while BIP68 consensus enforcement was skipped (nVersion < 3), allowing premature spending of CSV-locked outputs.

```python
# Original (Bitcoin):
bip68txs_v2 = self.create_bip68txs(bip68inputs, 2)
bip112txs_vary_nSequence_v2 = self.create_bip112txs(bip112basicinputs[0], False, 2)

# Adapted (ReddCoin):
bip68txs_v2 = self.create_bip68txs(bip68inputs, 3)
bip112txs_vary_nSequence_v2 = self.create_bip112txs(bip112basicinputs[0], False, 3)
```

The `_v2` variable name suffix is kept to maintain structural similarity with Bitcoin's test.

**Source references:**
- BIP68 enforcement: `src/consensus/tx_verify.cpp:56` checks `nVersion >= 3`
- OP_CSV script check: `src/script/interpreter.cpp:1768` checks `nVersion >= 3`

### 5a. BIP113 Version Coverage: v1, v2, and v3

BIP113 (MedianTimePast for nLockTime) is not version-gated — it applies to all transaction versions once the soft fork activates. The original Bitcoin test uses v1 and v2. The adapted version tests v1, v2, and v3 to confirm correct behavior across all ReddCoin transaction versions:

- **v1** (`nVersion=1`): Legacy PoW-era transaction format
- **v2** (`nVersion=2`): PoS-aware transaction with nTime field (does not activate sequence locks)
- **v3** (`nVersion=3`): Standard version that activates BIP68/BIP112 sequence lock enforcement

```python
# Original (Bitcoin - two versions):
bip113tx_v1.nVersion = 1
bip113tx_v2.nVersion = 2

# Adapted (ReddCoin - three versions):
bip113tx_v1.nVersion = 1
bip113tx_v2.nVersion = 2
bip113tx_v3.nVersion = 3
```

Pre-activation: all three pass. Post-activation: all three are rejected when `nLockTime = MTP`, and all three are accepted when `nLockTime < MTP`.

BIP68 and BIP112 do not need separate v2 tests because `nVersion=2 < 3` produces identical behavior to v1 (enforcement skipped). The `_v2` vars already use `nVersion=3` as the enforcing version.

### 6. Input Block Transaction Count: `+1` to `+2`

PoS blocks contain coinbase + coinstake + regular transactions, so the input block has `TESTING_TX_COUNT + 2` transactions instead of `+ 1`.

```python
# Original:
assert_equal(len(node.getblock(inputblockhash, True)["tx"]), TESTING_TX_COUNT + 1)

# Adapted:
assert_equal(len(node.getblock(inputblockhash, True)["tx"]), TESTING_TX_COUNT + 2)
```

### 7. BIP113 nLockTime: Actual MTP from `getblockheader`

The original computes MTP as `self.last_block_time - 600 * 5`, which assumes exact 600s block spacing. With PoS, block times may deviate slightly due to coinstake search. The adapted version reads actual MTP from the node.

```python
# Original:
bip113tx_v1.nLockTime = self.last_block_time - 600 * 5      # = MTP (rejected post-activation)
bip113tx_v1.nLockTime = self.last_block_time - 600 * 5 - 1  # < MTP (accepted post-activation)

# Adapted:
tip_mtp = node.getblockheader(node.getbestblockhash())['mediantime']
bip113tx_v1.nLockTime = tip_mtp      # = MTP (rejected post-activation)
bip113tx_v1.nLockTime = tip_mtp - 1  # < MTP (accepted post-activation)
```

### 8. Block Spacing: 600s for BIP68 Time Lock Correctness

BIP68 time-based relative lock times use `nSequence * 512` seconds. The test uses `BASE_RELATIVE_LOCKTIME = 10`, so the time lock is `10 * 512 = 5120` seconds. With 600s block spacing:
- 8 blocks: `8 * 600 = 4800 < 5120` (time lock not met, correctly rejected)
- 9 blocks: `9 * 600 = 5400 > 5120` (time lock met, correctly accepted)

The initial 410 blocks use 60s spacing (via `node.generate(410)`), which is fast. The remaining 16+ blocks before the test area use 600s spacing (via `generate_blocks`) to ensure correct BIP68 time delta calculations.

### 9. Imports

```python
# Added:
from test_framework.address import key_to_p2pkh        # P2PK coinstake key extraction
from test_framework.blocktools import sign_block         # PoS block signing
from test_framework.blocktools import NORMAL_GBT_REQUEST_PARAMS  # getblocktemplate params
from test_framework.messages import COIN, CTransaction, CTxOut   # funding tx construction
from test_framework.util import advance_time_for_pos     # PoS time advancement

# Removed:
import time              # no longer needed (mocktime handled by framework)
from test_framework.blocktools import create_coinbase  # create_block(tmpl=) handles this
```

### 10. Removed Constants

- `COINBASE_BLOCK_COUNT` - no longer needed since MiniWallet is funded via raw transaction

## Mempool Contamination Problem

The most subtle issue discovered during adaptation is **mempool contamination after `invalidateblock`**.

### How It Manifests

1. Pre-activation v1 test block is created, sent, accepted, then invalidated
2. The v1 test transactions return to the mempool
3. `generate_blocks(1)` creates the CSV activation block
4. If `generate_blocks` uses `generatetoaddress`, the activation block includes the mempool v1 transactions
5. This spends inputs needed for post-activation v1 tests
6. Post-activation BIP68 v1 test fails with `bad-txns-inputs-missingorspent`

### Solution

`generate_blocks` uses the same `create_test_block([])` + `send_blocks` approach as the test blocks themselves. Since `create_test_block` strips the template to coinstake only, blocks from `generate_blocks` never include stale mempool transactions.

Only blocks that intentionally need mempool transactions use `generatetoaddress`:
- The funding block (to mine the MiniWallet funding tx)
- The input block (to mine the 83 input transactions)

## Test Flow

```
Height 0-410:   node.generate(410) - fast initial chain (60s spacing)
Height 411:     Mine MiniWallet funding tx (generatetoaddress, includes mempool)
Height 412-427: generate_blocks(16) - 600s spacing (template-based, no mempool)
                Send 83 input txs to mempool
Height 428:     Mine input block (generatetoaddress, includes 83 mempool txs)
Height 429-430: generate_blocks(2) - reach CSV_ACTIVATION_HEIGHT - 2
                Pre-activation tests v1, v2, v3 (create_test_block + send + invalidate)
Height 431:     generate_blocks(1) - CSV activation
                Post-activation BIP113 tests (v1, v2, v3)
                Post-activation BIP68 tests (v1, v3)
                Post-activation BIP112 tests (v1, v3)
```

## Summary

The key adaptations for this test are:

1. **Template-based blocks everywhere** - both `generate_blocks` and `create_test_block` use `getblocktemplate` + strip to coinstake + P2P submission, preventing mempool contamination
2. **Funding via raw transaction** - replaces coinbase-based MiniWallet funding since PoS coinbase reward is 0
3. **BIP68 and BIP112 at nVersion 3** - ReddCoin's version threshold for both BIP68 consensus enforcement and BIP112 OP_CSV script checks (closes security gap where v2 txs could satisfy OP_CSV without BIP68 backing)
4. **Three-version BIP113 coverage** - tests v1, v2, and v3 to confirm MTP enforcement applies across all ReddCoin transaction versions
5. **Actual MTP from node** - replaces computed MTP since PoS block times may vary
6. **600s block spacing** - required for BIP68 time-based lock tests to produce correct pass/fail deltas
