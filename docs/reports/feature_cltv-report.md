# feature_cltv.py — Conversion Report

## Executive Summary
Conversion meets PoS criteria. All CLTV validation tests preserved (5 failure reasons tested pre- and post-activation). One sub-test (block version) removed as it doesn't apply to BIP9 deployments. Required a C++ chainparams change to enable CLTV signaling in regtest.

## Conversion Statistics
| Metric | Original | Adapted |
|--------|----------|---------|
| Test cases | 5 | 4 |
| Active tests | 5 | 4 |
| Skipped tests | 0 | 1 |
| Assertions | ~20 | ~17 |

## What Changed
1. **C++ chainparams**: Enabled CLTV BIP9 signaling in regtest (`nStartTime=0`)
2. **Activation model**: Buried at height 1351 → BIP9 at height 432
3. **Block construction**: `create_block` + `solve` → GBT + `submitblock`
4. **UTXO creation**: MiniWallet → manual OP_TRUE with wallet signing
5. **Locktime values**: 500 → 400 (below activation height)

## Tests Skipped
| Test | Original Purpose | Why Skipped | Impact |
|------|-----------------|-------------|--------|
| Block version ≥ 4 | BIP65 requires version 4+ blocks | ReddCoin has no CLTV version check (version checks are for other deployments) | Low — version enforcement exists for other soft forks |

## Consensus Rules Coverage
| Rule | Tested in Original? | Tested in Adapted? | How |
|------|---------------------|-------------------|-----|
| CLTV empty stack | Yes | Yes | Failure reason 0 |
| CLTV negative locktime | Yes | Yes | Failure reason 1 |
| CLTV type mismatch | Yes | Yes | Failure reason 2 |
| CLTV stack > nLockTime | Yes | Yes | Failure reason 3 |
| CLTV nSequence=max | Yes | Yes | Failure reason 4 |
| CLTV valid tx | Yes | Yes | cltv_validate |
| Pre-activation permissive | Yes | Yes | Block 431 accepts invalid txs |
| Block version requirement | Yes | No | N/A for BIP9 |

## New Patterns Discovered
- BIP9 `State(tip)` looks ahead to next period — RPC reports `active=True` one block before enforcement starts
- `DeploymentActiveAt(N)` checks `State(N-1)` — enforcement starts one block after RPC reports active
- OP_TRUE transactions need NOP padding for minimum tx size (82 bytes)
- Mempool always enforces CLTV as policy — must use submitblock for pre-activation tests
- CLEANSTACK mempool policy rejects OP_TRUE spends — use submitblock for all OP_TRUE block tests

## Known Limitations
None. Both wallet types pass.

## Conclusion
Comprehensive adaptation that required both C++ and Python changes. The C++ change (enabling CLTV in regtest) is the most significant — it aligns CLTV with the other BIP9 deployments (CSV, SegWit, Taproot) that were already enabled. All 5 CLTV failure reasons are tested both pre- and post-activation.
