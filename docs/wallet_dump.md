# wallet_dump.py - ReddCoin PoS Adaptation

## Overview
Tests the `dumpwallet` and `importwallet` RPCs. Generates 30 addresses (10 legacy, 10 P2SH-segwit, 10 bech32), dumps the wallet unencrypted and encrypted, verifies address counts and metadata comments, then reimports into a fresh wallet. Also tests the lock-order fix from bitcoin/bitcoin#22489. Legacy-wallet only (`dumpwallet` is not supported with descriptor wallets).

## Changes Made

### 1. Removed Custom `setup_network` Override
The original test overrode `setup_network` to skip `import_deterministic_coinbase_privkeys`, which meant no wallet had cache coins for PoS staking. Removing the override lets the base class import staking keys into the default wallet, enabling `generate()` to create PoS blocks.

### 2. Address Prefix Updates
ReddCoin regtest uses different address prefixes than Bitcoin regtest:

| Type | Bitcoin | ReddCoin |
|------|---------|----------|
| P2PKH | `m`/`n` | `r` |
| P2SH-segwit | `2` | `3` |
| bech32 | `bcrt1` | `rcrt1` |

Order matters in `read_dump()`: `rcrt1` must be checked before `r` since both start with 'r'.

### 3. Wallet RPC Handles
With the base class `setup_network` importing cache keys into the default wallet `""`, the test-specific "dump" wallet needs its own RPC handle (`dump_wallet`) to avoid mixing operations. Node-level RPCs (`generate`, `setmocktime`, `getblockcount`) stay on `self.nodes[0]`. After `restart_node(0)`, the "w2" wallet gets its own handle too.

### 4. Mocktime/Generate Interaction Fix
The original test set `mocktime = int(time.time())` before `generate()`, but the framework's `generate()` overrides mocktime internally (reads tip time, advances by 60s). Fix: generate first, then derive timestamps from the actual block header time.

### 5. Mocktime Restoration After Restart
After `restart_node(0)`, mocktime resets to 0. Must restore it for:
- Correct wallet operation timestamps
- The periodic flush condition (`GetTime() - nLastWalletUpdate >= 2`) which uses mocktime

### 6. Periodic Flush Mocktime Advancement
The "wallet is flushed" assertion expects `MaybeCompactWalletDB()` to trigger within 20 seconds. This requires `GetTime() - nLastWalletUpdate >= 2`, but mocktime is frozen. After `getnewaddress()`, mocktime is advanced by 10 seconds to satisfy the flush condition.

### 7. ReddCoin `encryptwallet` Behavior
ReddCoin's `encryptwallet` does NOT trigger a node shutdown/restart (no `StartShutdown()` call) — it encrypts in-place and returns. No need to re-acquire wallet handles after encryption.

## Running the Test
```bash
# Legacy wallet only (dumpwallet doesn't support descriptors)
python3 test/functional/wallet_dump.py --legacy-wallet
```

## Iterations
- Iteration 1: Applied all planned changes (address prefixes, wallet handles, mocktime, setup_network removal). Failed on `assert_debug_log(['Flushing wallet.dat'])` — periodic flush never triggered because mocktime was frozen.
- Iteration 2: Added mocktime advancement (+10s) after `getnewaddress()` inside the `assert_debug_log` context. Test passes.
