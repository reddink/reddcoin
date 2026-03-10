# rpc_addresses_deprecation.py — ReddCoin PoS Adaptation

## Overview

Tests the deprecation of `reqSigs` and `addresses` fields in RPC `scriptPubKey` output. Node 0 (default) should omit these fields; node 1 (`-deprecatedrpc=addresses`) should include them.

## Original Bitcoin Core Test

1. Create a transaction, replace its output with a bare 2-of-3 multisig scriptPubKey
2. Mine it with `generateblock(txid)` — only that tx is in the block
3. Access the tx via `tx[-1]` (last tx in block)
4. Node 0: assert `addresses` and `reqSigs` are absent
5. Node 1: assert `addresses` and `reqSigs` are present with correct values

## Changes Made

### Previous Workaround (Removed)

The test previously used `node.generate(1)` instead of `generateblock` because `generateblock` didn't support PoS. This required searching the block for the multisig tx by txid since `generate(1)` mines all mempool transactions.

### Current Adaptation

Now that `generateblock` supports PoS, the test uses it directly — matching the original Bitcoin Core pattern:

| Aspect | Bitcoin Core | ReddCoin |
|--------|-------------|----------|
| Block generation | `self.generateblock(node, txid)` | `node.generateblock(output, transactions=[txid])` with retry |
| Accessing user tx | `tx[-1]` | `tx[-1]` (works for both PoW and PoS) |
| Time advancement | Not needed | `advance_time_for_pos(self.nodes, seconds=600)` |
| Coinstake retry | Not needed | Up to 5 attempts with 60s time advance |
| Multisig addresses | Bitcoin testnet addresses | ReddCoin regtest addresses |

### Address Changes

The 2-of-3 multisig addresses were updated from Bitcoin testnet to ReddCoin regtest:

| Bitcoin Core | ReddCoin |
|-------------|----------|
| `mvKDK6D54HU8wQumJBLHY95eq5iHFqXSBz` | `rM2r9HVEsGZmwBSiZnznsX5JkdYf1Gas9i` |
| `mv3rHCQSwKp2BLSuMHD8uCS32LW5xiNAA5` | `rLmV7PgckJufB6yrctseEaRgwtLTsExM6e` |
| `mirrsyhAQYzo5CwVhcaYJKwUJu1WJRCRJe` | `r9aViAyLDY6S4yUSyEF3dhw8ESqt7cSZwA` |

### Setup

- `setup_clean_chain` not set (defaults to `False`) — uses 199-block cache, runs in PoS range
- 2-node test: node 0 default, node 1 with `-deprecatedrpc=addresses`
- `hex_str_to_bytes` used instead of `bytes.fromhex` (existing import convention)

## Tests Preserved

All original assertions are preserved:
1. `addresses` and `reqSigs` absent from scriptPubKey on default node
2. `addresses` and `reqSigs` present with correct values on deprecated-rpc node
3. `reqSigs` equals 2 (2-of-3 multisig)
