# feature_taproot.py — Post-Adaptation Analysis

## Overview
Tests Taproot softfork (BIPs 340-342) under ReddCoin PoS. 2740 post-activation + 10 pre-activation (×2 runs) = 2760 spending tests pass. 7 fix iterations.

## PoS Infrastructure
- **Setup**: 2 nodes, `setup_clean_chain = True`, `setup_network` override controls connection timing
- **Node0**: taproot inactive via `-vbparams=taproot:-2:0` (NEVER_ACTIVE)
- **Node1**: taproot active (default BIP9 activation at height 432)
- **Block creation**: GBT → `create_block(tmpl=tmpl)` → sigops padding tx → test tx → `sign_block_with_coinstake_key()`
- **Funding**: `sendrawtransaction` + `generate(1)` (avoids coinstake UTXO conflicts)
- **Rejection**: `submitblock` RPC via `block_submit()` — checks `getbestblockhash` unchanged
- **Activation**: 493 blocks (432 BIP9 + 60 maturity + 1) on node1
- **Connection**: Nodes start disconnected; connect after syncing mocktime post-activation

## Test Cases

### Post-activation tests (2740 spenders via `spenders_taproot_active()`)
All categories tested on node1 with taproot active:
- **sighash/**: All sighash type combinations for key/script paths (~200+ tests)
- **codesep/**: OP_CODESEPARATOR interaction with sighash (~50+ tests)
- **taptweak/**: Key tweak validation (~50+ tests)
- **script/**: Tapscript CHECKSIG, CHECKSIGADD, multisig (~200+ tests)
- **schnorr/**: Schnorr signature edge cases (~100+ tests)
- **keypath/**: Key path spending (~100+ tests)
- **scriptpath/**: Script path with control blocks, leaf versions (~200+ tests)
- **controlblock/**: Path length, parity, version validation (~100+ tests)
- **annexrules/**: Annex handling (~50+ tests)
- **unkver/**: Unknown leaf versions (~100+ tests)
- **opsuccess/**: OP_SUCCESS opcode behavior (~100+ tests)
- **siglen/**: Signature length validation (~100+ tests)
- **locktime/**: Locktime interactions (~50+ tests)
- **bigpush/**: Large push data (~50+ tests)
- **compat/**: Legacy and SegWit v0 with CHECKSIGADD (~200+ tests)
- **Adaptation:** Block construction via GBT+sign. Sigops depleted via padding tx. Fees scaled 100x. Standardness check uses version <= 3. Non-standard mempool submission is best-effort.

### Pre-activation tests (10 spenders via `spenders_taproot_inactive()`)
Run twice on node0 with different input counts (`[1]` then `[2, 3]`):
- `inactive/keypath_valid` — valid keypath accepted (anyone-can-spend)
- `inactive/keypath_invalidsig` — invalid sig accepted (anyone-can-spend)
- `inactive/keypath_empty` — empty witness accepted
- `inactive/scriptpath_*` (7 tests) — various script paths accepted
- **Adaptation:** Node0 uses `NEVER_ACTIVE` (-2) for taproot vbparams. Coins transferred from node1 via `sendtoaddress`. Node1's staking key imported into node0 for PoS block generation.

## Connection Flow
1. Nodes start disconnected (prevent mocktime drift during generation)
2. Post-activation: node1 generates 493 blocks, runs 2740 spending tests
3. Sync mocktime to node1's level on all nodes via `set_node_times`
4. Import node1's staking key into node0
5. Connect nodes, sync blocks
6. Transfer 3 × 50k RDD from node1 to node0 via `sendtoaddress`
7. Pre-activation: node0 runs 10 spending tests (×2 runs)

## Summary Table
| Category | Original | Adapted | Skipped | Notes |
|----------|----------|---------|---------|-------|
| Post-activation spenders | 2740 | 2740 | 0 | All passing |
| Pre-activation spenders | 10 | 10 | 0 | All passing via NEVER_ACTIVE |
| Pre-activation runs | 2 | 2 | 0 | input_counts=[1] and [2,3] |
| Funding blocks | ~5 | ~5 | 0 | Via generate() not block_submit |
| Spending blocks | ~5000+ | ~5000+ | 0 | Via GBT block_submit with sigops padding |

## New PoS-Specific Adaptations
- `sign_block_with_coinstake_key()` — P2PK pubkey → hash160 → P2PKH address → dumpprivkey
- GBT retry logic (10 attempts with 120s time advancement)
- Sigops depletion via separate padding transaction (replaces coinbase output approach)
- Fund_tx UTXO limit (3 inputs max to preserve staking UTXOs)
- Fee proportional to tx size (est_size * 200 sat/byte)
- Node connection timing (disconnect during gen, connect after mocktime sync)
- Cross-node staking key import for post-sync PoS generation
- BIP9 NEVER_ACTIVE (-2) override for taproot deactivation
