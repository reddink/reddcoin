# interface_bitcoin_cli.py - ReddCoin PoS Adaptation

## Overview
Tests the `reddcoin-cli` command-line interface including `-getinfo`, `-generate`, `-rpcwait`, `-stdinrpcpass`, and multi-wallet RPC routing. This test operates entirely in PoW territory (max height 86 < 89) using `setup_clean_chain = True`.

## Changes Made

### Dynamic Balance Queries
The original test hardcoded `BALANCE = (BLOCKS - 100) * 50` based on Bitcoin's coinbase maturity (100) and block reward (50 BTC). ReddCoin has different maturity (60) and block rewards (545,000,000 RDD in PoW).

Instead of recalculating with ReddCoin constants, all balance checks now query actual wallet balances dynamically:
- `cli_get_info['balance']` compared against `self.nodes[0].getbalance()`
- Multi-wallet `amounts` array populated from `w1.getbalance()`, `w2.getbalance()`, `w3.getbalance()` after sends and mining

### Wallet RPC Endpoint Fix
After `encryptwallet()` restarts the node, the RPC connection is pinned to the default wallet endpoint. When the default wallet is unloaded, subsequent `unloadwallet()` calls for other wallets fail with "RPC endpoint wallet and wallet_name parameter specify different wallets (-8)".

Fixed by using the wallet-specific RPC proxy (`w3`) for the second `unloadwallet` call instead of the base node connection.

## Running the Test
```bash
python3 test/functional/interface_bitcoin_cli.py
python3 test/functional/interface_bitcoin_cli.py --legacy-wallet
python3 test/functional/interface_bitcoin_cli.py --descriptors
```

## Iterations
2 fix iterations:
1. Made balance calculations dynamic (replaced hardcoded BALANCE constant)
2. Fixed wallet RPC endpoint mismatch for unloadwallet call
