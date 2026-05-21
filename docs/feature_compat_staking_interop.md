# feature_compat_staking_interop — Staking Interoperability Across Wallet Types

## Purpose

Validates that PoS blocks produced by v4.22.10's two wallet backends (legacy and descriptor) are accepted by the v4.22.9 old binary. Confirms that the upgraded descriptor-wallet code path produces consensus-identical coinstake transactions to the legacy code path.

## Why It's Valid

v4.22.10 introduces descriptor wallet support for staking. Descriptor wallets use a different key derivation and storage model (BIP380 descriptors + SQLite) compared to legacy wallets (BDB). The coinstake transaction produced by a descriptor wallet must be structurally identical to one from a legacy wallet at the consensus level — otherwise v4.22.9 nodes would reject blocks from descriptor wallet stakers, fragmenting the network.

This test is particularly important because:
- Descriptor wallets may produce different script types (e.g., `pkh()` descriptors vs raw key import)
- The coinstake signing process differs between wallet types
- v4.22.9 has never seen a descriptor wallet — it must accept the blocks purely on consensus validity

## Lead Staker Constraint

The released v4.22.9 binary cannot generate PoS blocks on regtest (see `project_v4229_pos_regtest_bug.md`). Earlier versions of this test had a "v4.22.9 stakes" phase that silently produced 0 blocks; that phase has been removed. The two v4.22.10 wallets (legacy and descriptor) act as the only stakers, alternating in Phase D.

## Setup

- **Node0**: v4.22.9 (old binary, legacy wallet, sync-only follower)
- **Node1**: v4.22.10 (current binary, legacy wallet, lead staker)
- **Node2**: v4.22.10 (current binary, descriptor wallet created during test, secondary staker)
- Clean chain, all nodes start disconnected
- Node0 funded with 20 × 500 RDD; node2 descriptor wallet funded with 40 × 5000 RDD

## Phases

### Phase A — Bootstrap and Fund (height 250)

Node1 generates 70 PoW blocks, funds node0 (20 × 500 RDD) and node2's descriptor wallet (40 × 5000 RDD), completes PoW phase (height 89), then advances time and generates 161 PoS blocks (height 250). All nodes connect and sync.

**What this validates:**
- Descriptor wallet receives and tracks UTXOs correctly
- Cross-version UTXO distribution works
- All three nodes sync to the same tip at height 250

**Why 40 × 5000 RDD for descriptor wallet:** Smaller UTXOs (500 RDD) have insufficient stake weight for reliable PoS kernel search. 5000 RDD UTXOs provide enough weight for many consecutive blocks.

### Phase B — Node1 Legacy Wallet Stakes (height 280)

Node1 (v4.22.10, legacy wallet) generates 30 PoS blocks while disconnected. All nodes sync after.

**What this validates:**
- v4.22.10 legacy wallet PoS blocks are accepted by v4.22.9 (cross-version)
- v4.22.10 legacy wallet PoS blocks are accepted by v4.22.10 descriptor (cross-wallet-type)
- Coinstake transaction format from the new binary's legacy code path is backward-compatible

### Phase C — Node2 Descriptor Wallet Stakes (height 310, critical)

Node2 (v4.22.10, descriptor wallet) generates 30 PoS blocks while disconnected. All nodes sync after. **This is the highest-risk phase.**

**What this validates:**
- **v4.22.9 accepts 30 consecutive PoS blocks from a descriptor wallet staker**
- The descriptor wallet's coinstake transaction is consensus-valid on old nodes
- Script types produced by descriptor wallets (`pkh()`) are recognized by v4.22.9
- Block signing with descriptor wallet keys is valid

**Why this matters:** If descriptor wallet blocks were rejected by v4.22.9, any mainnet staker who upgrades their wallet to descriptor format would produce blocks that split the network.

### Phase D — Alternating Stakers (5 rounds × 5 blocks)

Five rounds of 5 blocks each, alternating between node1 (legacy) and node2 (descriptor): rounds 1, 3, 5 use node1; rounds 2, 4 use node2. After each round, all three nodes sync. Node0 (v4.22.9) follows along but does not stake.

**What this validates:**
- Continuous chain produced by alternating wallet types over 25 blocks
- Each wallet type extends blocks from the other type
- v4.22.9 keeps up with both staker types in turn
- No fork tips accumulate

**Final verification:** Each node has exactly one active chain tip at height 335.

## Key Findings

- v4.22.9 accepts descriptor wallet PoS blocks without any issues — the descriptor wallet's `pkh()` descriptor generates P2PKH scripts that v4.22.9 recognizes.
- Both v4.22.10 wallet backends produce consensus-compatible coinstake transactions.
- v4.22.9 cannot itself stake on regtest — earlier "node0 stakes" phases were illusory and have been removed (see `project_v4229_pos_regtest_bug.md`).

## Files Tested

| Component | What's Exercised |
|-----------|-----------------|
| `src/pos/stake.cpp` | `CreateCoinStake` with different wallet backends |
| `src/wallet/scriptpubkeyman.cpp` | Legacy vs descriptor key management for staking |
| `src/wallet/wallet.cpp` | `SignBlock` with both wallet types |
| `src/validation.cpp` | Block validation of coinstake from both wallet types |
| `src/miner.cpp` | Block template creation, coinstake signing |
