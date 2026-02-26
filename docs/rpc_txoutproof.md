# rpc_txoutproof.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/rpc_txoutproof.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies the `gettxoutproof` and `verifytxoutproof` RPC commands, which create and verify merkle inclusion proofs for transactions in blocks. It creates transactions, mines them into blocks, then tests proof generation and verification for both spent and unspent transactions, including error cases for invalid parameters, cross-block transaction lists, and proof tampering.

## Changes Made

### 1. Complete Rewrite from MiniWallet to Node Wallet

```python
# Original (Bitcoin Core):
wallet = MiniWallet(self.nodes[0])
wallet.generate(COINBASE_MATURITY + 2)
txid1 = wallet.send_self_transfer(from_node=self.nodes[0])['txid']
txid2 = wallet.send_self_transfer(from_node=self.nodes[0])['txid']

# Adapted (ReddCoin):
node.generate(COINBASE_MATURITY)
unspents = node.listunspent()
raw1 = node.createrawtransaction(
    [{"txid": utxo1["txid"], "vout": utxo1["vout"]}],
    {addr1: float(utxo1["amount"] - fee)})
signed1 = node.signrawtransactionwithwallet(raw1)
txid1 = node.sendrawtransaction(signed1["hex"])
```

**Why**: MiniWallet's default `RAW_P2PK` mode sets `self._address = None` during the PoS phase (after block 89), which prevents it from creating valid UTXOs. The adapted test uses the node wallet directly with `createrawtransaction` for single-output transactions, giving full control over the spent/unspent state of each output. This is important because the test needs to explicitly spend one transaction's output while leaving another unspent.

### 2. Uses Test Cache Instead of Clean Chain

```python
# Original (Bitcoin Core):
self.setup_clean_chain = True
# ... generates blocks from genesis

# Adapted (ReddCoin):
# Uses default setup_clean_chain = False (199 blocks from cache)
node.generate(COINBASE_MATURITY)
chain_height = self.nodes[1].getblockcount()
assert_equal(chain_height, 199 + COINBASE_MATURITY)
```

**Why**: The test cache provides 199 pre-generated blocks (90 PoW + 109 PoS) with mature coins ready for spending. This avoids the complexity of generating enough blocks from genesis to have spendable coins in PoS mode.

### 3. Sorted Comparisons for `verifytxoutproof`

```python
# Original (Bitcoin Core):
assert_equal(node.verifytxoutproof(node.gettxoutproof([txid1, txid2])), txlist)

# Adapted (ReddCoin):
assert_equal(sorted(node.verifytxoutproof(node.gettxoutproof([txid1, txid2]))), sorted(txlist))
```

**Why**: PoS blocks contain additional transactions (coinbase and coinstake) that may affect the ordering of transactions in the merkle tree. The `verifytxoutproof` result may return transactions in a different order than the send order. Using `sorted()` comparisons ensures the assertion checks for the correct set of transaction IDs regardless of ordering.

### 4. Adapted for `txindex` Always Being Enabled

```python
# Original (Bitcoin Core):
# Node 0 has no txindex, so it cannot find spent txs without a blockhash
assert_raises_rpc_error(-5, "Transaction not yet in block", node.gettxoutproof, [txid_spent])

# Adapted (ReddCoin):
# ReddCoin forces -txindex=1 on all nodes for PoS staking, so
# gettxoutproof can always find confirmed txs via txindex even when fully spent.
assert_equal(node.verifytxoutproof(node.gettxoutproof([txid_spent])), [txid_spent])
```

**Why**: The ReddCoin test framework always adds `-txindex=1` to all nodes because PoS `CreateCoinStake` requires the transaction index. This means both nodes in the test have txindex enabled, so `gettxoutproof` can always locate a confirmed transaction by its txid, even if the transaction's outputs are fully spent. The original test's assertion that a spent transaction cannot be found without txindex no longer applies; it is replaced with a positive assertion that the proof can be obtained.

### 5. Explicit Spending of txid1's Only Output

```python
# Spend txid1's only output to make it fully spent
tx1_detail = node.getrawtransaction(txid1, True)
spend_addr = node.getnewaddress()
raw_spend = node.createrawtransaction(
    [{"txid": txid1, "vout": 0}],
    {spend_addr: float(Decimal(str(tx1_detail["vout"][0]["value"])) - fee)})
signed_spend = node.signrawtransactionwithwallet(raw_spend)
node.sendrawtransaction(signed_spend["hex"])
node.generate(1)
```

**Why**: Since the test creates single-output raw transactions (rather than using MiniWallet's multi-output pattern), it needs to explicitly spend txid1's output to create a fully-spent transaction for the spent/unspent proof test cases. The original test relied on MiniWallet's internal UTXO tracking to have a mix of spent and unspent outputs.

## Running the Test

```bash
python3 test/functional/rpc_txoutproof.py
```

## Related Files

- `test/functional/test_framework/messages.py`: `CMerkleBlock` class for proof serialization/deserialization
- `test/functional/test_framework/blocktools.py`: Defines `COINBASE_MATURITY` (60 for ReddCoin)
