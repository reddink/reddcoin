# wallet_disable.py - ReddCoin PoS Adaptation

## Overview
Tests that a node running with `-disablewallet` correctly disables wallet RPCs, validates addresses, and rejects block generation without a wallet.

## Changes Made

### Address Prefix Adjustments
ReddCoin regtest uses different base58 prefixes than Bitcoin regtest:
- **PUBKEY_ADDRESS**: 122 (prefix `r`) vs Bitcoin's 111 (prefix `m`/`n`)
- **SCRIPT_ADDRESS**: 5 (prefix `3`) vs Bitcoin's 196 (prefix `2`)

The valid/invalid address roles were swapped:
- `mneYUmWYsuk7kySiURxCi3AGxrAqZxLgPZ` (Bitcoin testnet, version 111) → **invalid** on ReddCoin regtest
- `3J98t1WpEZ73CNmQviecrnyiWrnqRhWNLy` (P2SH, version 5) → **valid** on ReddCoin regtest

### generatetoaddress Wallet Requirement
In Bitcoin Core, `generatetoaddress` works without a wallet for PoW blocks. In ReddCoin, `generatetoaddress` always requires a loaded wallet because the RPC implementation calls `GetWalletForJSONRPCRequest()` for PoS staking support.

Both test cases now verify error responses:
- Valid address → error -18 "No wallet is loaded" (wallet check fails first)
- Invalid address → error -5 "Invalid address" (address validation fails first)

## Running the Test
```bash
python3 test/functional/wallet_disable.py
python3 test/functional/wallet_disable.py --legacy-wallet
python3 test/functional/wallet_disable.py --descriptors
```

## Iterations
3 fix iterations:
1. Swapped valid/invalid addresses for ReddCoin regtest prefixes
2. Changed generatetoaddress with valid address to expect -18 wallet error
3. Fixed invalid address generatetoaddress to expect -5 error (address validation precedes wallet check)
