# feature_compat_tx_versions — BIP68/CSV Transaction Version Compatibility

## Purpose

Validates BIP68 relative-timelock enforcement compatibility between v4.22.9 and v4.22.10 across CSV BIP9 activation. The two versions use different `nVersion` thresholds for BIP68 enforcement:

- **v4.22.9**: `nVersion >= 2` (Bitcoin standard)
- **v4.22.10**: `nVersion >= 3` (PoS-aware — v2 coinstake exempt from BIP68; hardcoded in `tx_verify.cpp` from `pr/core-fixes` commit `5e6d88dc61`)

The test proves the compat surface is **divergence-free for normal wallet activity** (the v4.22.10 wallet default after RED-13 is v3, which both versions enforce identically), and documents the one residual divergence (RED-8) — v2 unsatisfied-lock txs are mempool-accepted and block-accepted by v4.22.10 but rejected by v4.22.9.

## Why It's Valid

This test exercises the most complex compatibility scenario: a consensus rule that changes transaction validation. On mainnet:

- v4.22.9 ships with CSV `NEVER_ACTIVE` — BIP68 is not enforced at the consensus level
- v4.22.10 enables CSV activation via BIP9 signalling
- During the transition, both versions coexist on the same chain

The test validates that:
1. v3 transactions (the wallet default after RED-13) produce identical mempool + consensus behaviour on both versions
2. v2 transactions with satisfied locks produce the same outcome (different reasoning per version)
3. The residual consensus divergence is bounded to v2 unsatisfied-lock blocks — a class of transaction that normal Reddcoin wallets do not produce

## Background: BIP68 Enforcement Layers

BIP68 relative timelocks are checked at two points in the codebase:

1. **Mempool acceptance** (`AcceptToMemoryPool` → `CheckSequenceLocks`): uses `STANDARD_LOCKTIME_VERIFY_FLAGS` which **always** includes `LOCKTIME_VERIFY_SEQUENCE`. The BIP68 threshold check fires on every tx submission regardless of CSV state. The version threshold value is whatever the binary's `tx_verify.cpp` hardcodes — `>= 2` for v4.22.9, `>= 3` for v4.22.10.

2. **Block validation** (`ConnectBlock`): sets `LOCKTIME_VERIFY_SEQUENCE` only when `DeploymentActiveAt(... DEPLOYMENT_CSV)` returns true. Before CSV activates, block-level BIP68 doesn't fire on either version.

This means the **mempool divergence on v2 unsatisfied-lock txs exists from genesis** (because both versions always run their mempool BIP68 check), but the **consensus divergence is gated on CSV activation** (without CSV, block-validation BIP68 is dormant, so even if v4.22.10 mines a v2 unsat tx, v4.22.9 still accepts the block).

## Lead Staker Constraint

v4.22.9 cannot generate PoS blocks on regtest (see `project_v4229_pos_regtest_bug.md`). Node1 (v4.22.10) is the sole staker for every block in every phase, including the BIP9 activation window.

## Setup

- **Node0**: v4.22.9 (old binary, natural state — no `-vbparams` override)
- **Node1**: v4.22.10 (current binary, CSV initially disabled via `-vbparams=csv:-2:0`)
- Clean chain, nodes start disconnected

## Phases (execution order: A, B, C, E, D)

Phase D runs last because it intentionally leaves the chains on different tips. Phase E (v3 convergence) runs before so its assertions fire on a synced chain.

### Phase A — Pre-CSV mempool delta (height 200)

Node1 bootstraps 89 PoW + 111 PoS blocks (height 200) with CSV disabled. Node0 is restarted with mocktime and syncs. A v2 transaction with an unsatisfied 10-block relative lock is submitted to both nodes:

- **node1 (v4.22.10)** accepts the tx into mempool — threshold `>= 3` exempts v2 from BIP68
- **node0 (v4.22.9)** rejects the tx — threshold `>= 2` enforces BIP68 on v2

**What this validates:**
- The version-version mempool delta is observable from genesis (no need to wait for CSV)
- Despite the mempool divergence, the chain stays in sync at height 201 — block-level BIP68 is inactive pre-CSV, so even if node1 mined the tx into a block, node0 would accept it

### Phase B — Activate CSV (height 600)

Node1 restarts with `-vbparams=csv:0:999999999999` (immediate signalling). Node1 generates blocks (in batches of 50) through 3 BIP9 periods to activate CSV. Final height: 600.

**What this validates:**
- BIP9 signalling and activation work correctly on v4.22.10
- v4.22.9 syncs the signalling blocks without issues
- CSV activates on both versions (the `v4.22.9-regtest` binary has CSV signalling enabled per commit `9351eb357c`)

### Phase C — v2 Transaction with Satisfied Lock

A v2 transaction with a 10-block relative lock is created after 11 confirmations (lock satisfied). Both nodes accept it in mempool and in a mined block.

**What this validates:**
- v4.22.9 enforces BIP68 on v2 (threshold `>= 2`), finds lock satisfied → accept
- v4.22.10 exempts v2 from BIP68 entirely (threshold `>= 3`) → accept by default
- Both nodes agree — no consensus divergence on v2 satisfied

This is the convergence case for v2-satisfied: same accept outcome via different rule paths.

### Phase E — v3 Sequence-Lock: Convergent Across Versions

Proves the v4.22.10 wallet default (v3, after `CTransaction::CURRENT_VERSION` bumped from 2 to 3) is **divergence-free in normal wallet activity**:

1. **v3 unsatisfied lock** — both nodes reject from mempool. v3 meets both thresholds (v3 `>= 2` and v3 `>= 3`), so BIP68 is enforced identically on both versions.
2. **v3 satisfied lock** — both nodes accept in mempool and in a mined block.

**What this validates:**
- v3 sends produce identical mempool + consensus behaviour on both versions
- The v4.22.10 wallet default is safe to ship to a network containing v4.22.9 nodes
- The divergence surface (Phase D) is constrained to v2 traffic, which the wallet doesn't produce

### Phase D — v2 Unsatisfied Lock Post-CSV: Documented Divergence

A v2 transaction with a 10-block relative lock is created with only 1 confirmation (lock NOT satisfied):

- Mempool delta from Phase A re-asserted (node1 accepts, node0 rejects)
- Nodes disconnected; node1 mines a block — its block template **naturally** picks the v2 unsat tx from its own mempool (no `generateblock` force-include needed)
- node1 block contains the v2 unsat tx; the new block hash advances on node1
- Nodes reconnected; node0 receives the block via P2P
- node0's block validation fires BIP68 enforcement (CSV active) → marks the block `status=invalid`
- Chain split: tips differ permanently

**What this validates:**
- The consensus rule difference between the two versions, observable through normal mining
- node0 marks the divergent block as `invalid` (status assertion)

**Why this is the documented residual:** Normal Reddcoin wallets emit v3 (post-RED-13), not v2. A v2 unsatisfied-lock tx is produced only by hand-crafted raw transactions or non-standard tooling. The split materialises only when a v4.22.10 node receives such a tx and mines it. RED-8 documents the mainnet mitigation strategy (coordinated upgrade via CSV's own 95% BIP9 signalling).

**Note:** This is the only phase in the suite that intentionally leaves the two nodes on different chains.

## Critical C++ Changes

### BIP68 Threshold (HEAD's hardcoded `>= 3`)

**`src/consensus/tx_verify.cpp`** (around line 56):
```cpp
bool fEnforceBIP68 = static_cast<uint32_t>(tx.nVersion) >= 3
                  && flags & LOCKTIME_VERIFY_SEQUENCE;
```

**`src/script/interpreter.cpp`** (`CheckSequence`, around line 1770):
```cpp
if (static_cast<uint32_t>(txTo->nVersion) < 3)
    return false;
```

The threshold is `>= 3` on v4.22.10 (HEAD via `pr/core-fixes` commit `5e6d88dc61`). It applies wherever `CalculateSequenceLocks` / `CheckSequence` is called — mempool (always, via `STANDARD_LOCKTIME_VERIFY_FLAGS`) and block validation (post-CSV-activation). No separate `nBIP68V3Height` chainparams field exists (an earlier draft introduced one as a redundant second gate; RED-11 removed it).

### Wallet Default

**`src/primitives/transaction.h:286`:**
```cpp
class CTransaction {
public:
    static const int32_t CURRENT_VERSION=3;  // wallet emits v3 by default after RED-13
    ...
};
```

PoS coinstake/coinbase construction explicitly pins `nVersion = POSV_TX_VERSION` (= 2) at the three default-constructed sites (`miner.cpp:178`, `miner.cpp:194`, inside `CreateCoinStake` at `pos/stake.cpp:161`) so the bump doesn't accidentally turn coinstakes into v3 (RED-12).

### Known Consensus Divergence (RED-8)

At any height where CSV is active, for a v2 transaction with an unsatisfied relative lock:

- v4.22.10: threshold `>= 3`, ignores BIP68 for v2 → mempool accepts, block accepts
- v4.22.9: threshold `>= 2`, enforces BIP68 for v2 → mempool rejects, block rejects

Pre-CSV, only the mempool layer fires (block-validation BIP68 is gated on CSV). The mempool divergence does not split the chain pre-CSV because block-validation accepts the v2 unsat from either version's miner.

Post-CSV, both layers diverge. node0 marks any block containing a v2 unsatisfied-lock tx as `invalid`. Phase D demonstrates this.

### TX_MAX_STANDARD_VERSION

`src/policy/policy.h:98` is `TX_MAX_STANDARD_VERSION{3}` — v3 transactions are mempool-standard on both v4.22.9 and v4.22.10. No relay-policy change is needed for the wallet bump to v3.

## Files Tested

| Component | What's Exercised |
|-----------|-----------------|
| `src/consensus/tx_verify.cpp` | `CalculateSequenceLocks`, BIP68 version threshold |
| `src/script/interpreter.cpp` | `CheckSequence`, BIP112 version threshold |
| `src/policy/policy.h` | `STANDARD_LOCKTIME_VERIFY_FLAGS`, `TX_MAX_STANDARD_VERSION` |
| `src/validation.cpp` | Mempool BIP68 check, block-level BIP68 check |
| `src/versionbits.cpp` | CSV BIP9 activation gating |
| `src/chainparams.cpp` | `DEPLOYMENT_CSV` configuration |
| `src/primitives/transaction.h` | `CURRENT_VERSION` (wallet default), `POSV_TX_VERSION` (PoS pin) |
| `src/miner.cpp` | Coinbase + coinstake nVersion pin |
| `src/pos/stake.cpp` | `CreateCoinStake` nVersion invariant |
