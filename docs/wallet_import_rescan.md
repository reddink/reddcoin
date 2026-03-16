# wallet_import_rescan.py - ReddCoin PoS Adaptation

## Overview
Tests wallet import RPCs (importaddress, importpubkey, importprivkey, importmulti) with different key types, address types, and rescan options. Verifies that rescanning correctly picks up historical transactions after key import.

## Changes Made

### Removed Prune Variants (txindex incompatibility)
ReddCoin requires `-txindex=1` for PoS block generation (CreateCoinStake needs transaction lookup). The `-prune=1` flag is incompatible with `-txindex=1`, causing nodes to crash during initialization.

**Fix**: Filtered out `prune=True` variants from both `IMPORT_VARIANTS` and `IMPORT_NODES`. This reduces:
- `IMPORT_VARIANTS`: 162 → 81 (all Call × Data × AddressType × Rescan combinations preserved, only prune=False)
- `IMPORT_NODES`: 4 → 2 (only non-pruning nodes with rescan=False and rescan=True)
- Total nodes: 6 → 4

All non-prune test assertions are fully preserved. The prune+rescan interaction is a Bitcoin Core feature that cannot function with ReddCoin's txindex requirement.

## Running the Test
```bash
python3 test/functional/wallet_import_rescan.py --legacy-wallet
```

Note: This test only supports `--legacy-wallet` (uses importprivkey, importaddress, importpubkey, importmulti which are legacy-wallet-only RPCs).

## Iterations
1 iteration needed:
1. Removed prune variants to resolve txindex/prune incompatibility → test passed immediately
