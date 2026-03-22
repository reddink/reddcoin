# wallet_signer.py - ReddCoin PoS Adaptation

## Overview
Tests external signer (hardware wallet) integration: creating wallets with `disable_private_keys=True`, generating addresses via mock signer, displaying addresses, and signing PSBTs. 2-node test using cache (`setup_clean_chain = False`), descriptors-only (`--descriptors`).

## Changes Made

### 1. Address Prefix Updates (lines 78, 85, 92)
The mock signer produces deterministic keys. The same keys produce different addresses on ReddCoin due to different version bytes and bech32 HRP:
- **bech32**: `bcrt1qm90ugl4d48jv8n6e5t9ln6t9zlpm5th68x4f8g` → `rcrt1qm90ugl4d48jv8n6e5t9ln6t9zlpm5th6l02vm2` (HRP `rcrt` instead of `bcrt`)
- **p2sh-segwit**: `2N2gQKzjUe47gM8p1JZxaAkTcoHPXV6YyVp` → `3B8CGFoT2bcL9MBTdSLhYoUMawBMkg4WjG` (different P2SH version byte)
- **legacy**: `n1LKejAadN6hg2FrBXoU1KrwX4uK16mco9` → `rS3xUvSkSMCLfnnoT9TyLhrbScjgpifgYm` (PUBKEY_ADDRESS=122, 'r' prefix)

### 2. Address Type for Descriptor Wallets (lines 31-34)
ReddCoin defaults to legacy address type. Descriptor wallets (hww, mock, not_hww) only have bech32/p2sh-segwit descriptors and cannot generate legacy change addresses. Added `-addresstype=bech32` to both nodes' extra_args so `walletcreatefundedpsbt` can generate bech32 change addresses.

## Running the Test
```bash
python3 test/functional/wallet_signer.py --descriptors
```

## Iterations
2 iterations:
1. Updated all three address assertions for ReddCoin prefixes — hit "No legacy addresses available" on walletcreatefundedpsbt
2. Added `-addresstype=bech32` to both nodes — passes
