# wallet_watchonly.py - ReddCoin PoS Adaptation

## Overview
Tests that `include_watchonly` defaults to `true` for watch-only wallets across all wallet RPCs (`getbalance`, `listtransactions`, `listreceivedbyaddress`, `listreceivedbylabel`, `listsinceblock`, `gettransaction`, `walletcreatefundedpsbt`, `fundrawtransaction`). Creates a 'default' wallet with keys and a 'wo' wallet with imported public keys (no private keys). Sends 1 RDD to the watch-only address and verifies all RPCs respect the `include_watchonly` parameter. Single-node test, uses cache (`setup_clean_chain = False`). CLI switches: `--usecli`.

## Changes Made

### 1. Explicit Funding via Framework Wallet (lines 43-60)
In Bitcoin, `generatetoaddress(COINBASE_MATURITY + 1, a1)` generates 101 blocks with coinbase paying to `a1`, funding the default wallet. In ReddCoin PoS, coinbase outputs are empty — rewards go to the staking UTXO owner, not the target address. Also, with multiple wallets loaded, bare-node `generatetoaddress` fails with "Wallet file not specified" in CLI mode.

Fix: Get a reference to the framework's wallet (`fw_wallet`) which has cache coins, then fund the default wallet explicitly via `sendtoaddress`.

### 2. Wallet-Routed Block Generation (lines 25-40)
Added `gen_block()` helper that routes `generatetoaddress` through the framework wallet RPC (`-rpcwallet=` in CLI mode). This is necessary because `self.nodes[0].generate()` uses the bare node RPC, which with `--usecli` and multiple wallets fails ("Wallet file not specified"). The helper includes PoS time advancement and retry logic.

### 3. Removed COINBASE_MATURITY Import (line 8)
No longer needed — the test doesn't generate `COINBASE_MATURITY + 1` blocks. Cache coins are already mature.

### 4. BDB Requirement (line 22)
Added `self.skip_if_no_bdb()` since the test uses `importpubkey`, which is a legacy-wallet-only RPC. Descriptor wallets use `importdescriptors` and handle `include_watchonly` differently.

### 5. Force Legacy Wallets (lines 46, 53)
Added `descriptors=False` to both `createwallet` calls. When `--descriptors` is passed, the default wallet type would be descriptor, but `importpubkey` and the watch-only filtering semantics tested here are legacy-only concepts.

## Running the Test
```bash
python3 test/functional/wallet_watchonly.py --legacy-wallet
python3 test/functional/wallet_watchonly.py --descriptors
python3 test/functional/wallet_watchonly.py --usecli --legacy-wallet
```
Note: `--descriptors` skips the test (requires BDB for legacy wallets).

## Iterations
3 iterations:
1. Replaced `generatetoaddress(COINBASE_MATURITY + 1, a1)` with `fw_wallet.sendtoaddress` + `self.nodes[0].generate(1)` — `fw_wallet.generate(1)` failed ("generate has been replaced by the -generate cli option" — `generate()` is a TestNode method, not a wallet RPC)
2. Changed to `self.nodes[0].generate(1)` + added `skip_if_no_bdb` + forced `descriptors=False` — passes `--legacy-wallet` and `--descriptors`
3. `--usecli` failed ("Wallet file not specified" — bare-node CLI can't pick a wallet with multiple wallets loaded). Added `gen_block()` helper routing through framework wallet RPC — all 3 combinations pass
