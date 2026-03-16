# wallet_createwallet.py - ReddCoin Adaptation

## Overview
Tests `createwallet` RPC arguments including private key disabling, blank wallets, encryption, avoid_reuse flag, and BIP39/BIP44 mnemonic wallet creation.

## Changes Made

### Descriptor Wallet Address Type Fix
The original test called `w3.getnewaddress()` and `w4.getnewaddress()` without specifying an address type after importing only `wpkh` descriptors into blank wallets. Since `getnewaddress()` defaults to legacy address type and no legacy descriptors were imported, this failed with "No legacy addresses available". Fixed by specifying `'bech32'` address type for descriptor wallets.

### BIP39/BIP44 Wallet Creation Tests (Legacy Only)
Added `run_bip39_tests()` method exercising the new `createwallet` RPC parameters (`wallet_type`, `mnemonic`, `mnemonic_passphrase`, `language`, `entropy_bits`):

1. **BIP44 wallet creation** - Verify response contains 24-word mnemonic and `wallet_type=="bip44"`, verify `getwalletinfo` returns `hd_type=="bip44"`
2. **BIP39 with 12 words** - Create with `entropy_bits=128`, verify 12-word mnemonic
3. **Mnemonic restore** - Create BIP44 wallet, save mnemonic, restore into new wallet, verify both generate the same first address
4. **getwalletinfo hd_type** - Verify default wallet returns `hd_type=="bip32"`
5. **gethdwalletinfo** - Verify existing RPC returns matching mnemonic
6. **Encrypted BIP44** - Create with passphrase, verify mnemonic in response
7. **Auto-promote** - Providing mnemonic with default `bip32` type auto-promotes to `bip39`
8. **Error cases** - Invalid mnemonic, bip44+descriptors, bip44+disable_private_keys, bip44+blank, invalid entropy_bits, invalid wallet_type, invalid language

### Test Framework Changes
Updated `RPCOverloadWrapper.createwallet()` in `test_node.py` to accept the 5 new BIP39 parameters. Uses named args (`-named` CLI flag) when any BIP39 parameter is set, avoiding CLI positional null-string issues.

## C++ Changes

### src/wallet/rpcwallet.cpp
- Extended `createwallet` with 5 new optional parameters (indices 8-12): `wallet_type`, `mnemonic`, `mnemonic_passphrase`, `language`, `entropy_bits`
- Added `wallet_type` and `mnemonic` to response object
- Extended `getwalletinfo` with `hd_type` field (bip32/bip39/bip44/none)
- Added `#include <util/bip39.h>`

### src/wallet/db.h
- Added `int language = 0` field to `WalletOptions` struct
- Updated `WalletOptionsToString` to include language

### src/wallet/walletdb.h / walletdb.cpp
- Added `bits` and `language` parameters to `CHDChain::SetMnemonic()` signature
- Changed `CMnemonic::Generate(256)` to `CMnemonic::Generate(bits, language)`

### src/wallet/scriptpubkeyman.cpp
- Removed dead `gArgs` code that read `-hdseed`, `-mnemonic`, `-mnemonicpassphrase` from command line (unused; values come from `walletoptions`)
- Pass `walletoptions.bits` and `walletoptions.language` through to `SetMnemonic()`

### src/rpc/client.cpp
- Added `entropy_bits` (param 12) to `vRPCConvertParam` for CLI JSON conversion

## Running the Test
```bash
python3 test/functional/wallet_createwallet.py --legacy-wallet
python3 test/functional/wallet_createwallet.py --descriptors
python3 test/functional/wallet_createwallet.py --usecli
```

## Iterations
- Iteration 1: Fixed `RPCOverloadWrapper.createwallet()` missing BIP39 params and descriptor wallet `getnewaddress` address type
- Iteration 2: Fixed CLI mode (`--usecli`) sending `"null"` strings for unset optional params by using named args when BIP39 params are present; added `entropy_bits` to CLI conversion table
