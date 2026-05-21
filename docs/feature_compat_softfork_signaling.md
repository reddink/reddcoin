# feature_compat_softfork_signaling — BIP9 Softfork Signaling Compatibility

## Purpose

Validates that both node versions agree on BIP9 softfork deployment status after observing the same chain. Tests all 7 deployments (posv, bip66, dev, cltv, csv, segwit, taproot) and verifies that post-activation consensus rules are enforced identically.

## Why It's Valid

v4.22.10 modifies regtest chainparams to enable BIP9 signaling for CLTV, CSV, SegWit, and Taproot (which were `NEVER_ACTIVE` or differently configured in earlier versions). If the v4.22.9-regtest binary has the same cherry-picked BIP9 configuration, both nodes should transition through the same BIP9 states. This test verifies that assumption and catches any deployment configuration mismatches.

On mainnet, soft fork activation is the mechanism for rolling out new consensus rules. If the two versions disagree on deployment status for the same chain, they would enforce different rules and potentially split.

## Lead Staker Constraint

The released v4.22.9 binary cannot generate PoS blocks on regtest (see `project_v4229_pos_regtest_bug.md`). Node1 (v4.22.10) is the only block producer in this test; node0 acts as a sync-only follower that must end up on the same tip with the same deployment status.

## Setup

- **Node0**: v4.22.9 (old binary, sync-only follower)
- **Node1**: v4.22.10 (current binary, lead staker — generates the entire chain)
- Clean chain, nodes start disconnected
- `-peertimeout=9999` on both to tolerate long batch generation

## Phases

### Phase A — Baseline Deployment Status (height 0)

Query `getblockchaininfo` on both nodes before any blocks are generated. Log all softfork names and their `defined`/`started`/`active` status.

**What this validates:**
- Both nodes recognize the same set of BIP9 deployments
- Initial status matches (all should be `defined` at height 0)

### Phase B — Generate Through Activation (height 600)

Node1 generates 89 PoW + ~511 PoS blocks (in batches of 50). Block versions are sampled every 50 blocks to observe BIP9 signaling bits. After bootstrap, node0 connects and syncs the entire chain.

**What this validates:**
- Block version bits include correct signaling for STARTED/LOCKED_IN deployments
- Both versions process the same blocks and transition through BIP9 states together
- The signaling window (144 blocks) and threshold (108 blocks) are consistent
- Generation reaches comfortably past activation (432) and provides headroom for Phase D

### Phase C — Deployment Status Comparison

Side-by-side comparison of every deployment's `active` status on both nodes.

**What this validates:**
- All deployments agree: posv, bip66, dev, cltv, csv, segwit, taproot
- CSV is specifically asserted as active (required for Phase E)

**Test result:** All deployments matched as expected — CLTV, CSV, SegWit, Taproot, posv, bip66 and dev all active by height 600.

### Phase D — Lead Staker Extends Chain (+30 blocks while disconnected)

Disconnect, node1 mines 30 PoS blocks while isolated, reconnect, node0 catches up.

**What this validates:**
- v4.22.9 accepts a 30-block batch of v4.22.10-signaled blocks past activation
- Long-gap sync after partition continues to work post-activation
- Final tip is identical on both nodes

**Note:** Earlier versions of this phase had each node "generate 10 blocks independently" to test mixed signaling. That design was misleading because v4.22.9 silently produces 0 blocks on regtest, so the phase reduced to a one-sided extension that the test "passed" by virtue of node1's longer chain winning trivially. The phase has been redesigned to be honest about the constraint: only node1 mines, and node0's job is to catch up.

### Phase E — Post-Activation Verification

Creates a CSV-enforced BIP68 v3 transaction with a satisfied relative lock. Broadcasts to the new node, relays to the old node, mines in a block. Verifies both nodes agree on the final chain tip.

**What this validates:**
- CSV/BIP68 enforcement works identically on both versions post-activation
- A v3 transaction (Reddcoin's PoS tx version) with sequence locks is properly validated
- No chain split from soft-fork-activated consensus rules

## Key Findings

- All BIP9 deployments agree between versions on regtest
- The v4.22.9-regtest binary has the same BIP9 configuration as v4.22.10 (cherry-picked during test setup)
- Post-activation consensus rules (CSV/BIP68) are enforced identically
- v4.22.9 cannot itself stake on regtest, so all block production in this test is by v4.22.10

## Files Tested

| Component | What's Exercised |
|-----------|-----------------|
| `src/versionbits.cpp` | BIP9 state machine, `ComputeBlockVersion`, threshold counting |
| `src/chainparams.cpp` | Deployment configurations, `nStartTime`, `nTimeout` |
| `src/consensus/tx_verify.cpp` | BIP68 `CalculateSequenceLocks` |
| `src/validation.cpp` | `DeploymentActiveAt`, `ContextualCheckBlockHeader` |
