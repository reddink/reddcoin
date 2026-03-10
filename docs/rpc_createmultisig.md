# rpc_createmultisig.py — ReddCoin PoS Adaptation

## Overview

Tests `createmultisig` and `addmultisigaddress` RPCs across all output types (bech32, p2sh-segwit, legacy), with signing via `signrawtransactionwithkey`. Also tests BIP67 sorted multisig descriptors and mixed compressed/uncompressed key handling.

## Original Bitcoin Core Test

1. `setup_clean_chain = True`, generates 149 blocks from genesis
2. Iterates 12 combinations: nkeys(3,5) x nsigs(2,3) x output_type(bech32, p2sh-segwit, legacy)
3. Each iteration: create multisig, send to it, mine, spend from it, mine, verify inclusion
4. Final balance check: node1=0, node2=moved amount, node0=remainder
5. Tests mixed compressed/uncompressed keys (should fall back to legacy)
6. BIP67 test vectors for `sh(sortedmulti(...))` descriptor address derivation

## Root Cause of Failure

SegWit is not active at the heights where the test runs. With `setup_clean_chain = True` and 149 blocks:

- ReddCoin regtest BIP9: `nMinerConfirmationWindow = 144`, `nRuleChangeActivationThreshold = 108`
- PoW blocks (0-89) use version 1 and don't signal BIP9 bit 3 (SegWit)
- Only PoS blocks (90+) signal with version `0x2000001c`

Window [0,143]: Only 54 PoS blocks signal (< 108 threshold) — SegWit stays STARTED. At block 149, SegWit is still STARTED, not even LOCKED_IN.

When `do_multisig()` creates a bech32 (SegWit) transaction and calls `generate(1)`:
1. `CreateNewBlock` sets `fIncludeWitness = DeploymentActiveAfter(...)` → **false**
2. `TestPackageTransactions` rejects the witness tx
3. Block is generated with 0 mempool transactions
4. `assert tx in node0.getblock(blk)["tx"]` fails

## Changes Made

### Cache and SegWit Activation

| Aspect | Bitcoin Core | ReddCoin |
|--------|-------------|----------|
| `setup_clean_chain` | `True` | `False` (use 199-block cache) |
| Initial blocks | `node0.generate(149)` | Generate to height 432 for SegWit activation |
| SegWit status | Active by default on regtest | Requires 3 BIP9 windows (432 blocks) |
| Time management | Not needed | `advance_time_for_pos(self.nodes, seconds=600)` |

### SegWit BIP9 Activation Timeline (regtest)

| Window | Blocks | Signal Count | Result |
|--------|--------|-------------|--------|
| [0, 143] | 90 PoW + 54 PoS | 54 (PoS only) | STARTED (< 108) |
| [144, 287] | 144 PoS | 144 | LOCKED_IN (>= 108) |
| [288, 431] | 144 PoS | — | Lock-in period |
| 432+ | — | — | **ACTIVE** |

### Wallet Isolation

Override `import_deterministic_coinbase_privkeys` to only import cache coinbase keys for node0. Node1 and node2 get empty wallets so balance assertions work:

```python
def import_deterministic_coinbase_privkeys(self):
    self.init_wallet(0)
    for i in [1, 2]:
        self.nodes[i].createwallet(
            wallet_name=self.default_wallet_name,
            descriptors=self.options.descriptors,
            load_on_startup=True,
        )
```

Without this, all three nodes would see cache coinbase outputs, breaking `assert bal1 == 0` and `assert bal2 == self.moved`.

### Wallet Path Error Detection

Simplified the `loadwallet('wmulti')` error handling — the wallet path format differs from Bitcoin Core:

```python
# Bitcoin Core checked exact path
if e.error['code'] == -18 and "...wallets/wmulti..." in e.error['message']:

# ReddCoin uses simpler check
if e.error['code'] == -18 and "Path does not exist" in e.error['message']:
```

### Transaction Fee

Increased spend fee from `0.00001` to `0.001` RDD to meet ReddCoin's higher minimum relay fee (`DEFAULT_MIN_RELAY_TX_FEE = 100000` satoshis vs Bitcoin's 1000).

### BIP67 Test Vector Addresses

Updated `data/rpc_bip67.json` with ReddCoin P2SH addresses (base58 prefix differs from Bitcoin testnet):

| Bitcoin Core | ReddCoin |
|-------------|----------|
| `2N19tNw3Ss4L9QDERtCw7FhXb6jBsYmeXNu` | `39bgKC7RFbpoCRbtD5KEdkYKtNyhpsNa3Z` |
| `2N3sVXU7MZefmYnZhrVX2bA7LyH6vygFZZ7` | `3CKHTjBKxCARLzwABMu9yD85kvtm7WnMfH` |
| `2Mt3L9TcDUAfLpSoyB3SNYtJGLiU49DKEWJ` | `32V85igBri9zcfBRVupVvwK18NFtS37FuD` |
| `2NFd5JqpwmQNz3gevZJ3rz9ofuHvqaP9Cye` | `3Q4sF6tv9wsdqu2NtARzNCpQgwifm2rAba` |

### Bech32 Address Prefix

```python
# Bitcoin Core
assert madd[0:4] == "bcrt"

# ReddCoin
assert madd[0:4] == "rcrt"
```

## Tests Preserved

All original test coverage is maintained:

1. 12 multisig iterations (2 nkeys x 2 nsigs x 3 output types) with create, sign, spend
2. `createmultisig` and `addmultisigaddress` produce identical results
3. Balance verification (node1=0, node2=moved, node0>0)
4. Mixed compressed/uncompressed key handling (falls back to legacy)
5. BIP67 sorted multisig descriptor address derivation
6. Error cases: missing redeemScript, witnessScript mismatch, scriptPubKey mismatch
7. `bech32m` disallowed for both `createmultisig` and `addmultisigaddress` (legacy wallets)
8. Both `--legacy-wallet` and `--descriptors` modes pass
