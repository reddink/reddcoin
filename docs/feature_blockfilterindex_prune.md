# feature_blockfilterindex_prune.py - ReddCoin PoS Adaptation

## Status: SKIPPED (prune incompatible with txindex)

## Overview
Tests blockfilterindex in conjunction with pruning. Cannot run on ReddCoin because PoS requires `-txindex=1` which is incompatible with `-prune`.

## Why Skipped
ReddCoin's PoS consensus requires `-txindex=1` (auto-added by the test framework) for `CreateCoinStake` to look up staking transaction inputs. Bitcoin Core enforces that `-prune` and `-txindex` cannot be used simultaneously: "Prune mode is incompatible with Reddcoin and -txindex."

This is a fundamental architectural constraint, not a test adaptation issue. The same limitation affects `p2p_node_network_limited`.

## Running the Test
Test cannot run — node fails to start with both `-prune=1` and `-txindex=1`.

## Detailed Analysis
See companion documents:
- [reports/feature_blockfilterindex_prune-pre.md](reports/feature_blockfilterindex_prune-pre.md) — Original test analysis
- [reports/feature_blockfilterindex_prune-post.md](reports/feature_blockfilterindex_prune-post.md) — Adapted test analysis
- [reports/feature_blockfilterindex_prune-report.md](reports/feature_blockfilterindex_prune-report.md) — Conversion report

## Iterations
0 — diagnosed as incompatible on first run.
