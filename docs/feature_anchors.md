# feature_anchors.py - ReddCoin PoS Adaptation

## Status: COMPLETE (no changes needed)

## Overview
Tests block-relay-only anchors.dat persistence. Pure P2P metadata test with no consensus, block, or wallet interactions. Passes without modification on ReddCoin PoS.

## Changes Made
None. Test passes as-is.

## Running the Test
```
python3 test/functional/feature_anchors.py
python3 test/functional/feature_anchors.py --legacy-wallet
python3 test/functional/feature_anchors.py --descriptors
```

## Detailed Analysis
See companion documents:
- [reports/feature_anchors-pre.md](reports/feature_anchors-pre.md) — Original test analysis
- [reports/feature_anchors-post.md](reports/feature_anchors-post.md) — Adapted test analysis
- [reports/feature_anchors-report.md](reports/feature_anchors-report.md) — Conversion report

## Iterations
0 — test passed on first run with no changes.
