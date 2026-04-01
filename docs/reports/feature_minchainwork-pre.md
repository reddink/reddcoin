# feature_minchainwork.py — Pre-Adaptation Analysis

## Overview
Tests nMinimumChainWork — 3 nodes, chain relay gated by minimum work threshold. 50 PoW blocks.

## Summary
- `generatetoaddress()` doesn't advance mocktime → P2P relay frozen
- Mocktime mismatch between nodes after block generation
