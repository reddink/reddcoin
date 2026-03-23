# tool_wallet.py - ReddCoin PoS Adaptation

## Overview
Tests the `reddcoin-wallet` (formerly `bitcoin-wallet`) offline CLI tool. Validates info, create, dump, createfromdump, and salvage commands. Tests error handling for invalid commands/arguments, wallet file permissions, dump format versioning, checksum validation, and cross-format wallet loading. Single-node test with `setup_clean_chain = True` (generates 1 PoW block to mutate wallet). No CLI switches beyond `--legacy-wallet`/`--descriptors`.

## Changes Made

### 1. Binary Name (line 32)
Changed `bitcoin-wallet` to `reddcoin-wallet` — the ReddCoin build produces `src/reddcoin-wallet`.

### 2. Error Message Updates (lines 191, 196, 362, 367)
Updated expected error strings to match ReddCoin binary output:
- `Run \`bitcoin-wallet -help\`` → `Run \`reddcoin-wallet -help\``
- `another bitcoind?` → `another reddcoind?`
- `This version of bitcoin-wallet` → `This version of reddcoin-wallet`

### 3. No PoS Changes Needed
The test uses `setup_clean_chain = True` and only generates 1 block (height 1, which is PoW). The test is about the offline wallet tool, not block generation or consensus. The `BITCOIN_CORE_WALLET_DUMP` magic string is unchanged (it's a dump format identifier, not a display string).

## Running the Test
```bash
python3 test/functional/tool_wallet.py --legacy-wallet
python3 test/functional/tool_wallet.py --descriptors
```

## Iterations
1 iteration:
1. Updated binary name `bitcoin-wallet` → `reddcoin-wallet` and error message strings — both wallet types pass
