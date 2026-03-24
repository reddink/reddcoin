# feature_assumevalid.py - ReddCoin PoS Adaptation

## Overview
Tests the `-assumevalid` flag which skips signature validation on blocks that are ancestors of a known-valid block, provided sufficient burial depth (>2 weeks equivalent work time).

## Changes Made

### Hybrid PoW/PoS Chain Structure
The original Bitcoin test builds 2202 PoW blocks via P2P. ReddCoin's PoW ends at block 89 (`nLastPowHeight=89`), so the test uses a hybrid approach:

- **Blocks 1-89**: Real PoW blocks (version 2) with valid scrypt solutions, including a bad block at height 62 (COINBASE_MATURITY+2) containing a transaction with an invalid signature
- **Headers 90-2289**: Fake PoS-versioned headers (version 5, no block bodies) that extend the chain to provide burial depth exceeding two weeks' equivalent work time

PoS headers (`nVersion > POW_BLOCK_VERSION`) skip the PoW hash check in `CheckBlockHeader`, so they don't need valid scrypt solutions. They're accepted as headers but never downloaded as full blocks.

### Block Version Requirements
- **PoW blocks**: Version 2 (`POW_BLOCK_VERSION`) — required for blocks at heights 1-89
- **PoS headers**: Version 5 — must satisfy all buried deployment version requirements (POSV≥3, DERSIG≥4, DEV≥5) to pass `ContextualCheckBlockHeader`

### Block Timestamp Fix (Critical)
Block timestamps use current real time (`time.time() - 600`) instead of genesis-relative time. This is essential because:
- `ConnectBlock` sets `fScriptChecks = !IsInitialBlockDownload()`
- `IsInitialBlockDownload()` returns true when chain tip time is more than `DEFAULT_MAX_TIP_AGE` (8 hours) behind real time
- With genesis-relative timestamps (from 2022), nodes would be in IBD during the entire test, causing `fScriptChecks = false` and making the bad block accepted even without assumevalid

### Header Sending Strategy
Headers are sent in batches to stay within `MAX_HEADERS_RESULTS` (2000):
- Batch 1: headers 0-1999 (89 PoW + 1911 PoS)
- Batch 2: headers 2000-2288 (289 PoS)

Node2 only receives 200 headers (insufficient burial depth).

### Burial Depth Calculation
- `nPowTargetSpacing = 600` seconds (10 minutes) on regtest
- Node1 has 2289 headers, bad block at 62: burial = 2227 blocks × 600s = ~15.5 days > 2 weeks → script checks skipped
- Node2 has 200 headers, bad block at 62: burial = 138 blocks × 600s = ~23 hours < 2 weeks → script checks run

## Running the Test
```bash
python3 test/functional/feature_assumevalid.py
python3 test/functional/feature_assumevalid.py --legacy-wallet
python3 test/functional/feature_assumevalid.py --descriptors
```

## Iterations
4 fix iterations:
1. Rewrote from skip-test to hybrid PoW/PoS approach (user feedback: "we should be testing POS")
2. Fixed block versions: version 1 → version 2 for PoW blocks (ReddCoin rejects outdated versions)
3. Fixed PoS header version: version 3 → version 5 (must satisfy all buried deployment version requirements)
4. Fixed block timestamps: genesis-relative → real time (prevents IBD from disabling script checks)
