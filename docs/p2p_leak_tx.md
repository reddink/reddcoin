# p2p_leak_tx.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/p2p_leak_tx.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies that nodes don't leak unannounced transactions to inbound peers. It creates transactions and checks that peers receive `notfound` responses when requesting transactions before they've been announced via `inv`.

## Key Challenges

### MiniWallet Block Generation

The original test uses `MiniWallet.generate()` to create UTXOs:

```python
miniwallet.generate(1)
gen_node.generate(COINBASE_MATURITY)  # 100 blocks
```

In ReddCoin PoS, `MiniWallet.generate()` internally calls `TestNode.generate()` which can fail with "no valid coinstake found" because it lacks retry logic.

### Solution: Manual Block Generation with Retry

Bypass `MiniWallet.generate()` and manually:
1. Generate blocks with retry logic
2. Fund MiniWallet via `sendtoaddress`

```python
def generate_pos_block(self, node):
    """Generate a single PoS block with retry logic."""
    for attempt in range(10):
        try:
            return node.generatetoaddress(1, node.get_deterministic_priv_key().address)[0]
        except Exception as e:
            if "no valid coinstake found" in str(e) and attempt < 9:
                advance_time_for_pos(node, seconds=300)
                continue
            raise

# In run_test:
self.generate_pos_block(gen_node)
if miniwallet._address:
    txid = gen_node.sendtoaddress(miniwallet._address, 10)
    tx = gen_node.getrawtransaction(txid, True)
    miniwallet.scan_tx(tx)

for _ in range(COINBASE_MATURITY):
    self.generate_pos_block(gen_node)
```

## Changes Made

### 1. Test Setup

```python
self.setup_clean_chain = False  # Use cache with 199 blocks
self.extra_args = [["-whitelist=127.0.0.1"]]  # Prevent mocktime timeout
```

### 2. Time Advancement

```python
advance_time_for_pos(gen_node, seconds=600)
```

### 3. Block Generation Helper

Added `generate_pos_block()` method with retry logic for PoS failures.

### 4. MiniWallet Funding

Instead of relying on `MiniWallet.generate()`, manually:
- Generate block with retry logic
- Send coins to MiniWallet's address
- Scan transaction into MiniWallet's UTXO list

## Test Behavior

1. Generate 101 blocks (1 + COINBASE_MATURITY) to create mature UTXOs
2. Fund MiniWallet with 10 RDD
3. Connect inbound peer
4. Create transactions and verify peer gets `notfound` for unannounced txs

## Performance Note

The test generates 101 PoS blocks which takes ~5 seconds with the cache. Without retry logic or time advancement, this would fail immediately.

## Common Issues

### "no valid coinstake found"

PoS block generation fails when coins don't have sufficient age.

**Solution**: Use `generate_pos_block()` helper with retry logic and time advancement.

### MiniWallet has no UTXOs

After bypassing `MiniWallet.generate()`, the wallet won't have UTXOs.

**Solution**: Manually send coins to `miniwallet._address` and call `miniwallet.scan_tx()`.

## Running the Test

```bash
python3 test/functional/p2p_leak_tx.py

# With verbose output
python3 test/functional/p2p_leak_tx.py --loglevel=DEBUG
```

## Related Files

- `test/functional/test_framework/wallet.py`: MiniWallet implementation
- `test/functional/test_framework/test_node.py`: TestNode.generate() method
