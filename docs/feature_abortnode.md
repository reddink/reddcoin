# feature_abortnode.py - ReddCoin PoS Adaptation

This document describes the status of `test/functional/feature_abortnode.py` (AbortNode on reorg failure test) with respect to ReddCoin's Proof-of-Stake consensus mechanism.

## What the Test Does

1. Starts two disconnected nodes
2. Node 0 generates 3 blocks
3. Deletes node 0's undo data (`rev00000.dat`)
4. Node 1 generates 3 blocks (equal work)
5. Connects the nodes, then node 1 generates 1 more block (triggering a reorg on node 0)
6. Node 0 attempts to disconnect its tip to switch to node 1's chain, fails because undo data is missing, and aborts
7. Verifies that node 0 cannot restart (corrupt state)

## No Adaptations Required

This test passes without modification because:

- **All blocks are PoW**: Both nodes generate only 3-4 blocks each, well below the PoS transition height of 90 (`nLastPowHeight=89`). No PoS block construction is needed.
- **`setup_clean_chain = True`**: Starts from genesis, no cache dependency.
- **`skip_if_no_wallet()`**: Already present (required for `generate()`).
- **No transaction relay**: The test only generates blocks and triggers a reorg — no mempool interaction, no P2P transaction relay, no fee sensitivity.

## Test Configuration

```python
class AbortNodeTest(BitcoinTestFramework):
    def set_test_params(self):
        self.setup_clean_chain = True
        self.num_nodes = 2
        self.rpc_timeout = 240
```

No extra args needed. The framework automatically adds `-txindex=1` and `-whitelist=127.0.0.1`.

## Duration

~32 seconds (most time spent waiting for the node to crash and verifying restart failure).
