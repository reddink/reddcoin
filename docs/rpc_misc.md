# rpc_misc.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/rpc_misc.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies miscellaneous RPC commands including `getmemoryinfo`, `logging`, `echoipc`, and `getindexinfo`. The `getindexinfo` section is the most relevant to ReddCoin adaptations: it checks which indices are running, restarts the node with additional indices, waits for them to sync, and verifies their status.

## Changes Made

### 1. Initial `getindexinfo` Check: Empty `{}` Changed to `["txindex"]`

```python
# Original (Bitcoin Core):
assert_equal(node.getindexinfo(), {})

# Adapted (ReddCoin):
assert_equal(list(node.getindexinfo().keys()), ["txindex"])
```

**Why**: The ReddCoin test framework always adds `-txindex=1` to all nodes because PoS `CreateCoinStake` requires the transaction index to look up coinstake input transactions. As a result, `txindex` is already running when the test starts. In Bitcoin Core, no indices run by default, so the initial check expects an empty result.

### 2. `best_block_height` Changed from 200 to 199

```python
# Original (Bitcoin Core):
values = {"synced": True, "best_block_height": 200}

# Adapted (ReddCoin):
values = {"synced": True, "best_block_height": 199}
```

**Why**: The ReddCoin test cache produces 199 blocks (90 PoW + 109 PoS), not 200 as in Bitcoin Core. This test uses the cache (`setup_clean_chain` is not set to `True`, defaulting to `False`), so the chain height at test start is 199.

## Running the Test

```bash
python3 test/functional/rpc_misc.py
```
