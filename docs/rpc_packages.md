# rpc_packages.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/rpc_packages.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies the `testmempoolaccept` and `submitpackage` RPCs for transaction packages. It tests package validation rules including chain limits (max 25 transactions), multiple children, multiple parents, conflicting transactions, and RBF behavior within packages.

## Changes Made

### 1. Use Test Cache Instead of Clean Chain

```python
# Original (Bitcoin Core):
self.setup_clean_chain = True
# ... generates 200 blocks from genesis

# Adapted (ReddCoin):
# Uses default setup_clean_chain = False (199 blocks from cache)
node.generate(COINBASE_MATURITY)
```

**Why**: The test cache provides 199 pre-generated blocks (90 PoW + 109 PoS) with mature coins ready for spending. Additional `COINBASE_MATURITY` blocks are generated to mature coins from later cache blocks, ensuring sufficient UTXOs for the test.

### 2. Collect UTXOs via `listunspent` Instead of Scanning Coinbase Blocks

```python
# Original (Bitcoin Core):
for b in node.generatetoaddress(200, self.address)[:100]:
    coinbase = node.getblock(blockhash=b, verbosity=2)["tx"][0]
    self.coins.append({
        "txid": coinbase["txid"],
        "amount": coinbase["vout"][0]["value"],
        "scriptPubKey": coinbase["vout"][0]["scriptPubKey"],
    })

# Adapted (ReddCoin):
for u in node.listunspent(minconf=COINBASE_MATURITY):
    if u["address"] == self.address:
        self.coins.append({
            "txid": u["txid"],
            "amount": u["amount"],
            "scriptPubKey": {"hex": u["scriptPubKey"]},
            "vout": u["vout"],
        })
```

**Why**: In PoS mode, the coinstake transaction consumes coinbase UTXOs as stake inputs. Scanning coinbase transactions by block hash would find UTXOs that have already been spent by coinstake. Using `listunspent` returns only actually unspent coins, and the `vout` index is tracked since coinstake outputs may not be at vout 0.

### 3. Lock Test Coins to Prevent Coinstake Consumption

```python
test_coins = self.coins[:50]
lock_coins = [{"txid": c["txid"], "vout": c["vout"]} for c in test_coins]
node.lockunspent(False, lock_coins)
self.coins = test_coins
```

**Why**: PoS block generation via `generate()` selects UTXOs for coinstake. Without locking, test coins could be consumed by coinstake during `generate(1)` calls within the test, causing "missing inputs" errors when the test tries to spend them. Only 50 coins are locked (the test needs ~45), leaving the remainder available for staking.

### 4. Track `vout` Index from `listunspent`

```python
# Original (Bitcoin Core):
inputs = [{"txid": coin["txid"], "vout": 0}]

# Adapted (ReddCoin):
inputs = [{"txid": coin["txid"], "vout": coin["vout"]}]
```

**Why**: The original test assumed all coins were at `vout: 0` (coinbase outputs). With `listunspent`, coins may be at any vout index (e.g., coinstake reward outputs at vout 1 or 2). The actual vout from `listunspent` is stored and used throughout.

### 5. Increase Transaction Fees

```python
# Original (Bitcoin Core):
{self.address : coin["amount"] - Decimal("0.0001")}

# Adapted (ReddCoin):
{self.address : coin["amount"] - Decimal("0.001")}
```

**Why**: ReddCoin's minimum relay fee (`DEFAULT_MIN_RELAY_TX_FEE = 100000` satoshis) is 100x higher than Bitcoin's (1000 satoshis). Fees of 0.0001 RDD fail with "min relay fee not met". Increased to 0.001 RDD.

### 6. Use Dynamic Amounts Instead of Hardcoded 50 BTC

```python
# Original (Bitcoin Core):
output1 = {node.get_deterministic_priv_key().address: 50 - 0.00125}

# Adapted (ReddCoin):
output_amount = prevtx["amount"] - Decimal("0.00125")
output1 = {node.get_deterministic_priv_key().address: output_amount}
```

**Why**: PoS block rewards vary from the fixed 50-coin coinbase reward. UTXOs from `listunspent` may have different amounts depending on whether they are from coinbase, coinstake rewards, or other sources. Using the actual UTXO amount avoids "insufficient funds" errors.

### 7. Skip `generate(1)` for Mempool Cleanup

```python
# Original (Bitcoin Core):
node.generate(1)  # Clean mempool between tests

# Adapted (ReddCoin):
# Skip - locked test coins shouldn't be consumed by coinstake.
# Later tests use different UTXOs so mempool contents don't conflict.
```

**Why**: Calling `generate(1)` between tests risks consuming a locked test coin for coinstake (locking prevents wallet selection but edge cases exist). Since later test sections use fresh UTXOs from `self.coins.pop()`, mempool contents from prior sections don't cause conflicts.

### 8. Added Wallet Requirement Check

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

**Why**: The test uses `generate()`, `listunspent()`, `signrawtransactionwithkey()`, and other wallet RPCs that require a loaded wallet.

## Running the Test

```bash
python3 test/functional/rpc_packages.py
```

## Related Files

- `test/functional/test_framework/blocktools.py`: Defines `COINBASE_MATURITY` (60 for ReddCoin)
- `test/functional/test_framework/address.py`: Defines `ADDRESS_BCRT1_P2WSH_OP_TRUE` used for multi-child test outputs
