# mempool_resurrect.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/mempool_resurrect.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies that mined transactions are resurrected back into the mempool when their containing blocks are invalidated via `invalidateblock`. It uses `setup_clean_chain = True`, generates blocks to mature coinbase outputs, sends transactions, mines them into blocks, invalidates those blocks, and checks the transactions return to the mempool.

## Changes Made

### 1. Wallet Requirement Check

```python
def skip_test_if_missing_module(self):
    self.skip_if_no_wallet()
```

Required because `node.generate()` uses the wallet for block generation.

### 2. MiniWallet Mode: RAW_P2PK Instead of Default ADDRESS_OP_TRUE

```python
wallet = MiniWallet(node, mode=MiniWalletMode.RAW_P2PK)
```

**Root cause**: MiniWallet's default `ADDRESS_OP_TRUE` mode creates P2WSH witness transactions (bech32 address with OP_TRUE witness stack). SegWit on ReddCoin regtest requires BIP9 signaling activation (108/144 blocks in a window), unlike Bitcoin Core regtest where SegWit is `ALWAYS_ACTIVE` from genesis.

**The problem**: The test generates only 65 blocks total (3 + 60 maturity + 2 mining blocks). At this height, SegWit is not yet active. In `CreateNewBlock` (`src/miner.cpp:234`), `fIncludeWitness` is set based on SegWit deployment status:

```cpp
fIncludeWitness = DeploymentActiveAfter(pindexPrev, chainparams.GetConsensus(), Consensus::DEPLOYMENT_SEGWIT);
```

When `fIncludeWitness` is false, `TestPackageTransactions` (`src/miner.cpp:311`) rejects any transaction with witness data:

```cpp
if (!fIncludeWitness && it->GetTx().HasWitness())
    return false;
```

This causes `CreateNewBlock` to produce blocks with 0 mempool transactions, even though the witness transactions are valid in the mempool.

**The fix**: Using `RAW_P2PK` mode creates non-witness P2PK transactions that are included in blocks regardless of SegWit activation status.

## Why No Other Changes Are Needed

### Block Heights Are All PoW

Maximum height reached is 65, well under `nLastPowHeight = 89`. All blocks are PoW, so no PoS staking is involved.

### invalidateblock Safety

The `invalidateblock` + `generate(1)` pattern only involves PoW blocks, so the `nLastCoinStakeSearchTime` reset fix is not relevant.

### Fee Rates

MiniWallet's default `fee_rate` (0.003 RDD/kB) produces fees of ~51,600 satoshis for a ~172-byte P2PK transaction, exceeding both the minimum relay fee (100,000 sat/kB) and the block minimum fee (1,000 sat/kB).

### No P2P

The test is pure RPC — no `-whitelist=127.0.0.1` needed.

## Running the Test

```bash
python3 test/functional/mempool_resurrect.py

# With verbose output
python3 test/functional/mempool_resurrect.py --loglevel=DEBUG
```

## Related Files

- `test/functional/test_framework/wallet.py`: MiniWallet modes and transaction creation
- `src/miner.cpp:234`: `fIncludeWitness` check in `CreateNewBlock`
- `src/miner.cpp:306-314`: `TestPackageTransactions` witness rejection
- `src/chainparams.cpp:667-670`: Regtest SegWit deployment parameters
