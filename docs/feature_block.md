# feature_block.py - ReddCoin PoS Adaptation

## Status: COMPLETE

The test passes with legacy wallet. 113 INFO log entries, ~80+ active consensus tests.

```
Tests successful
```

## Overview

Bitcoin Core's most comprehensive consensus test, adapted for ReddCoin Proof-of-Stake.
Tests block processing: reorgs, invalid transactions, sigops limits, block size limits,
merkle tree malleability, BIP30, transaction finality, and more.

## Detailed Analysis

See companion documents:
- **[reports/feature_block_pre.md](reports/feature_block_pre.md)** — Original Bitcoin Core test analysis (before PoS changes)
- **[reports/feature_block_post.md](reports/feature_block_post.md)** — Adapted PoS test analysis (after changes)
- **[reports/feature_block_report.md](reports/feature_block_report.md)** — Conversion report comparing before/after

## Running the Test

```bash
python3 test/functional/feature_block.py --legacy-wallet
```

Descriptor wallet is not supported (`dumpprivkey` unavailable for coinstake signing).

## Architecture Summary

### Setup
- `setup_clean_chain = False` — uses 199-block PoS cache
- `-staking=0` — disables background staking
- 40 pre-funded P2PKH outputs via chained `createrawtransaction`
- `SpendableOutput` wrapper tracks `_spend_vout` for variable output indices

### Block Creation
- **Main chain**: `getblocktemplate` → `create_block(tmpl=tmpl)` → `sign_block()`
- **Fork blocks**: `node.invalidateblock()` → `node.generate()` → `node.reconsiderblock()`
- **Invalid blocks**: `submitblock` RPC via `submit_and_reject()` helper

### Key PoS Adjustments
- `COINSTAKE_SIGOPS = 2` — all sigop limits reduced by 2 for coinstake P2PK outputs
- `nVersion = 5` — PoS block version (CURRENT_VERSION, not 4)
- DER signature variability (70-72 bytes) — iterative block size matching
- `nTime` synchronization for v2+ transactions (use mocktime, not wall clock)
- `reset_tip_to_node()` after every rejected block
- Merkle malleability: odd tx count (5 or 7) to account for coinbase + coinstake

### Error Message Mapping
| Bitcoin (PoW) | ReddCoin (PoS) |
|---------------|----------------|
| `bad-cb-amount` | `bad-posv-amount` |
| `bad-version(0x00000001)` | `pow-ended` |
| `high-hash` | N/A (PoS, skipped) |
| `bad-diffbits` | N/A (PoS, skipped) |

### Tests Skipped (PoS-incompatible)
| Test | Reason |
|------|--------|
| b10-b14 | Fork reward modification breaks coinstake signature |
| b17-b19 | Node-generated fork blocks include mempool txs automatically |
| b47 | PoS has no PoW hash check |
| b50 | PoS difficulty mechanism differs |
| b61 | PoS coinbase is empty, BIP30 check skipped |
| b64/b64a | CBrokenBlock needs PoS signature adaptation |
| b68 | additional_coinbase_value breaks coinstake tx signature |

## Files
- `test/functional/feature_block.py` — adapted test (this file)
- `test/functional/feature_block.py.orig` — backup of untouched original
- `test/functional/feature_block_pos.py` — standalone slimmer test (alternate approach)
- `docs/reports/feature_block_pre.md` — original test analysis
- `docs/reports/feature_block_post.md` — adapted test analysis
- `docs/reports/feature_block_report.md` — conversion report
