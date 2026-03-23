# wallet_taproot.py - ReddCoin PoS Adaptation

## Overview
Comprehensive test for P2TR (taproot) address generation and spending. Tests 9 descriptor patterns (tr, wpkh, wsh) with address derivation, sendtoaddress, and PSBT signing paths. 3-node test with `setup_clean_chain = True`, descriptors required.

## Changes Made

### 1. Bech32 HRP Update (line 170)
ReddCoin regtest uses `rcrt` HRP instead of Bitcoin's `bcrt`. Updated `compute_taproot_address()` to use `encode_segwit_address("rcrt", ...)`.

### 2. SegWit/Taproot Activation via vbparams (lines 178-183)
ReddCoin regtest uses `nStartTime = 0` for SegWit and taproot (BIP9 signaling required), unlike Bitcoin which uses `ALWAYS_ACTIVE`. Since the test starts from genesis with only ~100 blocks, BIP9 activation can't complete. Added `-vbparams=segwit:-1:0 -vbparams=taproot:-1:0` to nodes 0/1 to force always-active. Node 2 keeps `-vbparams=taproot:1:1` to test taproot-disabled import rejection.

### 3. Dedicated Legacy Staking Wallet (lines 368-372, 195-228)
PoS coinstake outputs use P2PK scripts (converted from P2PKH/P2WPKH by `CreateCoinStake`). Descriptor wallets don't track P2PK scripts, so coinstake outputs are invisible to them — the staking pool depletes with each block. Created a dedicated legacy wallet (`descriptors=False`) exclusively for block generation, keeping it separate from the test wallets.

Added `gen_blocks()` helper that routes `generatetoaddress` through the staking wallet RPC endpoint (required when multiple wallets are loaded on the same node), with PoS time advancement and retry logic.

### 4. Address Type for Descriptor Wallets (lines 179-183)
Added `-addresstype=bech32` to all nodes so descriptor wallets can generate bech32 change addresses (ReddCoin defaults to legacy, which descriptor wallets can't produce).

### 5. Fallback Fee (lines 179-180)
Added `-fallbackfee=0.002` (200 sat/vB) to nodes 0/1. ReddCoin's minimum relay fee is 100 sat/vB, and default fee estimation with few blocks can produce fees marginally below the threshold due to transaction size estimation mismatches.

### 6. Send Amount Cap (lines 308, 339)
Capped `to_amnt` at 10% of boring wallet balance (`boring_balance // 10`) to prevent depleting the boring wallet, which would leave insufficient funds for subsequent test patterns.

### 7. Fund Boring from Staking (line 384)
Instead of mining blocks to the boring wallet, fund it explicitly from the staking wallet via `sendtoaddress`. The boring wallet handles test transactions; the staking wallet handles block generation exclusively.

### 8. BDB Requirement (line 190)
Added `self.skip_if_no_bdb()` since the legacy staking wallet requires BDB support.

## C++ Changes

### SignBlock P2WPKH Support (src/pos/signer.cpp lines 37-50)
`SignBlock()` only queried descriptor wallets using P2PKH scripts to find the signing key. When the staking UTXO was P2WPKH (bech32), the key lived in the wpkh() ScriptPubKeyMan which doesn't recognize P2PKH queries. Added a fallback query using P2WPKH script (`WitnessV0KeyHash`).

## Running the Test
```bash
python3 test/functional/wallet_taproot.py
python3 test/functional/wallet_taproot.py --legacy-wallet
python3 test/functional/wallet_taproot.py --descriptors
```

## Iterations
6 iterations:
1. Updated bech32 HRP (`bcrt` → `rcrt`), added vbparams for activation, routed generatetoaddress through boring wallet — hit "Wallet file not specified" (multiple wallets on node)
2. Added `gen_blocks()` helper routing through boring wallet — hit "Failed to sign PoS block" with bech32 addresses
3. Fixed `src/pos/signer.cpp` to try P2WPKH query — hit "min relay fee not met" (14600 < 14700)
4. Added `-fallbackfee=0.002` — hit "no valid coinstake found" (staking UTXO depletion)
5. Capped send amounts + separate staking wallet (descriptor) — still depleted (descriptor wallets can't track P2PK coinstake outputs)
6. Created staking wallet as legacy (`descriptors=False`) — passes both wallet types
