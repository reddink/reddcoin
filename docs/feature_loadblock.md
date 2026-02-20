# feature_loadblock.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/feature_loadblock.py` (bootstrap.dat loadblock test) for ReddCoin.

## What the Test Does

1. Generates blocks on node 0 (with node 1 disconnected)
2. Uses the `contrib/linearize` scripts to serialize node 0's chain into a `bootstrap.dat` file
3. Restarts node 1 with `-loadblock=bootstrap.dat`
4. Verifies node 1 imported all blocks and matches node 0's chain

## Changes Made

### 1. Add `skip_if_no_wallet()` Guard

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

Required because `generate()` needs a loaded wallet.

### 2. Block Count: `COINBASE_MATURITY` to `num_blocks` Variable

The original used `COINBASE_MATURITY` (100 in Bitcoin) as a hardcoded block count. The adapted version uses a `num_blocks` variable set to 100, which covers both PoW (blocks 0-89) and PoS (blocks 90-99), exercising the bootstrap import across the consensus transition.

```python
# Original:
self.nodes[0].generate(COINBASE_MATURITY)
cfg.write("max_height=100\n")
assert_equal(self.nodes[1].getblockcount(), 100)

# Adapted:
num_blocks = 100  # Generate 100 blocks to cover both PoW and PoS
self.nodes[0].generate(num_blocks)
cfg.write("max_height={}\n".format(num_blocks))
assert_equal(self.nodes[1].getblockcount(), num_blocks)
```

### 3. Network Magic

The linearize config uses ReddCoin's regtest network magic instead of Bitcoin's:

```python
cfg.write("netmagic=fabfb5da\n")
```

This was already set correctly in the codebase.

## Duration

~5 seconds.
