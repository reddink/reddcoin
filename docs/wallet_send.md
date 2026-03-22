# wallet_send.py - ReddCoin PoS Adaptation

## Overview
Comprehensive test for the `send` RPC command. Tests wallet send with various options: PSBT, fee rates, inputs, change address/type, locktime, lock_unspents, replaceable, subtract_fee_from_outputs, unsafe inputs, and watch-only wallets. 2-node test using cache (`setup_clean_chain = False`).

## Changes Made

### 1. Fee Rate Adjustments (lines 318-337, 340-343, 364-373)
ReddCoin's minimum relay fee rate is 100 sat/vB (100x Bitcoin's 1 sat/vB). All explicit fee rate test values multiplied by 100:
- `fee_rate=1` → `100`, `fee_rate=7` → `700`, `fee_rate=2` → `200`, `fee_rate=4.531` → `453.1`, `fee_rate=3` → `300`
- `fee_rate=0.999` (below min) → `99.999`
- Error messages updated: `"(1.000 sat/vB)"` → `"(100.000 sat/vB)"`
- `assert_fee_amount` expected rates updated accordingly

### 2. Address Type for Descriptor Wallets (lines 28, 227, 255)
ReddCoin defaults to legacy address type. Descriptor wallets w2/w3 only have wpkh (bech32) descriptors and cannot generate legacy addresses. Two fixes:
- Added `-addresstype=bech32` to node 1's extra_args so w2/w3/w5 default to bech32
- Explicit `getnewaddress("", "bech32")` and `getrawchangeaddress("bech32")` for w2

### 3. ReddCoin Address Prefix (line 416)
ReddCoin regtest uses P2PKH version byte 122 (not Bitcoin's 111), producing addresses starting with 'r' instead of 'm'/'n'. Changed legacy change address assertion from `change_address[0] == "m" or "n"` to `change_address[0] == "r"`.

### 4. Error Message Update (line 416)
`"Change address must be a valid bitcoin address"` → `"Change address must be a valid Reddcoin address"`.

### 5. Dynamic UTXO Amount (lines 403-413)
Bitcoin test hardcodes `assert_equal(utxo1["amount"], 50)` (PoW coinbase). ReddCoin cache UTXOs have different amounts (~2,500,000 RDD). Changed to dynamic: use `utxo1["amount"] + 1` as the "exceeds single UTXO" test amount.

## Running the Test
```bash
python3 test/functional/wallet_send.py
python3 test/functional/wallet_send.py --legacy-wallet
python3 test/functional/wallet_send.py --descriptors
```

## Iterations
4 iterations:
1. Fee rates 100x, address type for w2 `getnewaddress`, dynamic UTXO amounts — hit "bitcoin address" error message
2. Fixed "Reddcoin address" error message — hit legacy address prefix assertion
3. Fixed P2PKH prefix assertion ('r' not 'm'/'n') — hit descriptor wallet w3 change address error
4. Added `-addresstype=bech32` to node 1 — both wallet types pass
