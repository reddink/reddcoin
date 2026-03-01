# rpc_blockchain.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/rpc_blockchain.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies blockchain-related RPCs: `getblockchaininfo`, `gettxoutsetinfo`, `getdifficulty`, `getbestblockhash`, `getblockhash`, `getblockheader`, `getchaintxstats`, `getnetworkhashps`, `stopatheight`, `waitforblockheight`, `getblock`, and `verifychain`.

## Changes Made

### 1. Removed Pruning Tests

```python
# Original (Bitcoin Core):
self.restart_node(0, extra_args=['-stopatheight=207', '-prune=1'])
# ... tests pruning fields with -prune=1, no-prune, -prune=550

# Adapted (ReddCoin):
self.restart_node(0, extra_args=['-stopatheight=207'])
```

**Why**: ReddCoin requires `-txindex=1` for PoS `CreateCoinStake`, and `-prune` is incompatible with `-txindex`. All pruning-related assertions (pruneheight, automatic_pruning, prune_target_size) are removed.

### 2. Exact Softfork Assertions with Correct Regtest Heights

```python
assert_equal(res['softforks'], {
    'posv': {'type': 'buried', 'active': True, 'height': 90},
    'bip66': {'type': 'buried', 'active': False, 'height': 500},
    'dev': {'type': 'buried', 'active': False, 'height': 500},
    'csv': {'type': 'bip9', 'bip9': {'status': 'started', ...}, 'active': False},
    'segwit': {'type': 'bip9', 'bip9': {'status': 'started', ...}, 'active': False},
    'taproot': {'type': 'bip9', 'bip9': {'status': 'started', ...}, 'active': False},
})
```

**Why**: ReddCoin has different softfork names and deployment types. Buried deployments (posv, bip66, dev) replace Bitcoin's (bip34, bip66, bip65, csv, segwit). BIP9 deployments (csv, segwit, taproot) are signal-based with period=144, threshold=108. NEVER_ACTIVE deployments (testdummy, heightincb, cltv) are excluded from the response. The regtest buried deployment heights were corrected from uninitialized/mainnet values to proper regtest values (POSVHeight=90, BIP66Height=500, DonationHeight=500).

### 3. Deterministic UTXO Set Assertions

```python
# Original (Bitcoin Core):
assert_equal(res['total_amount'], Decimal('8725.00000000'))
assert_equal(res['transactions'], 200)
assert_equal(res['txouts'], 200)
assert_equal(res['bogosize'], 16800)

# Adapted (ReddCoin):
assert_equal(res['total_amount'], Decimal('5476461511.74091084'))
assert_equal(res['transactions'], 241)
assert_equal(res['txouts'], 435)
assert_equal(res['bogosize'], 29015)
```

**Why**: With deterministic keys and fixed 600s block spacing, the ReddCoin chain is fully deterministic across runs. PoS blocks have 2 transactions (coinbase + coinstake) producing more UTXOs than Bitcoin's 1 tx per block. The total amount reflects the regtest premine plus staking rewards.

### 4. Post-Invalidation UTXO State

```python
# Original (Bitcoin Core):
assert_equal(res2['transactions'], 0)
assert_equal(res2['txouts'], 0)
assert_equal(res2['bogosize'], 0)

# Adapted (ReddCoin):
assert_equal(res2['transactions'], 111)
assert_equal(res2['txouts'], 111)
assert_equal(res2['bogosize'], 5550)
```

**Why**: After invalidating back to genesis, 111 zero-value PoS coinbase outputs persist in the UTXO set (one per PoS block, heights 90-200). These are nonstandard outputs with 0 value, so `total_amount` is correctly 0.

### 5. PoS Difficulty from nBits Formula

```python
# Original (Bitcoin Core):
assert abs(difficulty * 2**31 - 1) < 0.0001  # PoW: 1 hash in 2

# Adapted (ReddCoin):
assert_equal(difficulty, Decimal('4.042897173045664E-7'))
```

**Why**: PoS difficulty is computed by `GetDifficulty()` in `pos/kernel.cpp` using the formula `0x0000ffff / (nBits & 0x00ffffff)` with shift adjustment. With deterministic chain generation, `nBits` at height 200 is always `0x1f25bddc`, giving `65535 / 2473436 / 256^2 = 4.042897173045664e-7`.

### 6. Network Hash Rate

```python
# Original (Bitcoin Core):
assert abs(hashes_per_second * 300 - 1) < 0.0001  # 1/300

# Adapted (ReddCoin):
assert_equal(hashes_per_second, Decimal('8.309944444444444'))
```

**Why**: `getnetworkhashps` computes hash rate from block timestamps and difficulty over the default 120-block window. With deterministic chain generation, this value is consistent across runs.

### 7. Transaction Count Adjustments

```python
# Original: 201 total txs (200 blocks + genesis)
assert_equal(chaintxstats['txcount'], 312)
# 1 (genesis) + 89 (PoW) + 222 (111 PoS blocks × 2 txs) = 312
```

**Why**: PoS blocks have 2 transactions each (empty coinbase + coinstake), doubling the per-block count after height 89.

### 8. Use `generate()` Instead of `generatetoaddress()` for stopatheight

```python
# Original (Bitcoin Core):
self.nodes[0].generatetoaddress(6, ADDRESS_BCRT1_P2WSH_OP_TRUE)

# Adapted (ReddCoin):
self.nodes[0].generate(6)
```

**Why**: After daemon restart, `nLastCoinStakeSearchTime` initializes to system time (2026), causing `generatetoaddress` to fail with "no valid coinstake found" because the search interval is ~0. The framework's `generate()` method advances mocktime by 60s per block and retries up to 10 times.

### 9. Use `submitblock` Instead of P2P for Fork Blocks

```python
# Original (Bitcoin Core):
peer.send_and_ping(msg_block(b))

# Adapted (ReddCoin):
node.submitblock(b.serialize().hex())
```

**Why**: `AcceptBlock` silently skips unrequested P2P blocks with less chainwork than the tip (`if (!fHasMoreOrSameWork) return true`). Fork blocks at heights 21-22 have much less work than the tip at height 207. `submitblock` forces processing via `force_processing=true`.

### 10. Node Wallet Instead of MiniWallet for getblock Fee Test

```python
# Original (Bitcoin Core):
miniwallet = MiniWallet(node)
miniwallet.send_self_transfer(fee_rate=fee_per_kb, from_node=node)

# Adapted (ReddCoin):
utxo = node.listunspent()[0]
raw = node.createrawtransaction(...)
signed = node.signrawtransactionwithwallet(raw)
txid = node.sendrawtransaction(signed["hex"])
```

**Why**: MiniWallet uses witness (P2WSH) transactions, but SegWit is not active at test height (~209, activation at 288). Witness transactions are excluded from block templates when SegWit is inactive. The node wallet creates non-witness P2PKH transactions.

## C++ Fixes Required

This test depends on two C++ fixes:

1. **GetCoinAge coins view parameter** (`src/pos/kernel.cpp`, `src/validation.cpp`): Allows `verifychain(4, 0)` to pass by providing the correct coins view during VerifyDB level 4 block reconnection.

2. **Regtest buried deployment heights** (`src/chainparams.cpp`): Sets `POSVHeight=90`, `BIP66Height=500`, `DonationHeight=500` to replace uninitialized/mainnet values.

## Running the Test

```bash
python3 test/functional/rpc_blockchain.py
```

## Related Files

- `src/pos/kernel.cpp`: `GetDifficulty()` function for PoS difficulty calculation
- `src/chainparams.cpp`: Regtest buried deployment heights and consensus parameters
- `test/functional/test_framework/blocktools.py`: `create_block()`, `create_coinbase()`, `TIME_GENESIS_BLOCK`
