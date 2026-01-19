# p2p_invalid_tx.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/p2p_invalid_tx.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test validates node responses to invalid transactions, covering:
1. Various invalid transaction types from `data/invalid_txs.py` templates
2. Orphan transaction handling and eviction
3. Orphan pool overflow behavior
4. Rejection of orphans with rejected parents

## Key Challenges

### Manual Block Creation Removal

**Problem**: The original test creates a PoW block manually at height 1 using `create_block()` and `block.solve()`. This approach doesn't work well with ReddCoin PoS since:
- We want to test with the PoS phase (block 90+)
- Manual PoW block creation is inefficient
- Coinbase outputs need maturity (100 confirmations)

**Solution**: Use the pre-generated cache (`setup_clean_chain = False`) with 199 blocks of mature coins, then create a funding transaction with an anyone-can-spend output.

### Creating Anyone-Can-Spend Outputs

**Problem**: The `invalid_txs.py` templates expect to spend a transaction output with an empty `scriptSig`. This requires an anyone-can-spend output (e.g., `OP_TRUE`), but wallet RPCs don't directly support creating such outputs.

**Solution**: Create a transaction with a standard output, then modify it before signing:

```python
# Create tx with dummy output
outputs = {dummy_addr: funding_value / COIN}
raw_tx = node.createrawtransaction(inputs, outputs)

# Parse and modify to use OP_TRUE output
funding_tx = CTransaction()
funding_tx.deserialize(BytesIO(bytes.fromhex(raw_tx)))
funding_tx.vout[0].scriptPubKey = CScript([OP_TRUE])

# Sign (wallet signs input, doesn't care about output script)
signed = node.signrawtransactionwithwallet(funding_tx.serialize().hex())
```

The `-acceptnonstdtxn=1` flag allows the non-standard output.

### Single Output Requirement

**Problem**: The `BadTxTemplate` class calculates `spend_avail` as the sum of ALL outputs:
```python
self.spend_avail = sum(o.nValue for o in self.spend_tx.vout)
```

If the funding transaction has a change output, `spend_avail` becomes much larger than expected, causing templates like `InvalidOPIFConstruction` to create invalid transactions.

**Solution**: Create an intermediate transaction with exactly the required amount, then use that to create the final funding transaction with only one output (no change).

### No Whitelist for Disconnect Tests

**Problem**: The test expects peers to be disconnected when they send invalid transactions that cause misbehavior. However, `-whitelist=127.0.0.1` prevents disconnections with the message: "Warning: not punishing noban peer".

**Solution**: Don't use `-whitelist` for this test since it explicitly validates peer disconnection behavior.

### Fee Adjustments

**Problem**: ReddCoin has 100x higher minimum relay fees than Bitcoin (100000 vs 1000 satoshis).

**Solution**:
- Fees increased from 12000 to 1200000 satoshis (100x)
- Use 0.001 COIN (100000 satoshis) for the funding transaction fee

### Transaction Version for nTime

**Problem**: ReddCoin version 2+ transactions require an `nTime` field in serialization.

**Solution**: Use `nVersion = 1` for all manually created test transactions to avoid nTime serialization complexity:
```python
tx = CTransaction()
tx.nVersion = 1  # Use v1 to avoid nTime
```

## Changes Summary

### Test Setup
- `setup_clean_chain = False` - Use cache with 199 blocks
- `skip_if_no_wallet()` - Required for block generation
- No `-whitelist` to allow expected peer disconnections
- `-acceptnonstdtxn=1` - Allow non-standard anyone-can-spend outputs

### Funding Transaction
- Created via intermediate transaction to ensure exact amount
- Modified to use `OP_TRUE` scriptPubKey
- Single output (no change) for correct `spend_avail` calculation

### Orphan Transactions
- All manually created transactions use `nVersion = 1`
- Fees increased 100x (12000 → 1200000 satoshis)
- Script variable renamed to `SCRIPT_PUB_KEY_OP_TRUE_LONG`

### Block Generation
- Uses `advance_time_for_pos()` before generation
- Retry logic for "no valid coinstake found" errors

## Test Flow

1. **Setup**: Start with cache (199 blocks), establish P2P connection
2. **Funding**:
   - Send intermediate tx with exact funding amount
   - Mine to confirm (with PoS retry logic)
   - Create funding tx with OP_TRUE output
   - Mine to confirm
3. **Invalid TX Templates**: Iterate through all `BadTxTemplate` subclasses
   - Send invalid tx via P2P
   - Verify rejection and disconnection (where expected)
   - Reconnect after disconnection
4. **Orphan Handling**:
   - Create orphan transaction chain
   - Send orphans before their parent
   - Verify orphan pool behavior
   - Test overflow and rejected parent handling

## Running the Test

```bash
python3 test/functional/p2p_invalid_tx.py

# With verbose output
python3 test/functional/p2p_invalid_tx.py --loglevel=DEBUG
```

## Related Files

- `test/functional/data/invalid_txs.py` - Invalid transaction templates
- `test/functional/test_framework/p2p.py` - P2P connection handling
- `test/functional/test_framework/util.py` - `advance_time_for_pos()`
- `docs/p2p_invalid_block.md` - Similar adaptation for invalid blocks
