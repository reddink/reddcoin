# feature_notifications.py — Pre-Adaptation Analysis

## Overview
Tests notification callbacks (-alertnotify, -blocknotify, -walletnotify). 188 lines, 2 nodes.

## Key issues
- `generatetoaddress(100, ADDRESS_BCRT1_UNSPENDABLE)` crosses PoS without mocktime
- No `-peertimeout` or `-whitelist` for P2P stability
- Multi-node mocktime drift during block generation
