# rpc_deriveaddresses.py & rpc_getdescriptorinfo.py - ReddCoin Adaptation

## Overview

These tests verify the `deriveaddresses` and `getdescriptorinfo` RPCs, which parse output descriptors containing extended keys (tpub/tprv) and derive addresses from them.

## Root Cause

ReddCoin's regtest chainparams incorrectly used **mainnet** extended key prefixes (`0x0488B21E`/`0x0488ADE4` → xpub/xprv) instead of **testnet** prefixes (`0x043587CF`/`0x04358394` → tpub/tprv). Since all test descriptors use tpub/tprv keys, `DecodeExtPubKey()`/`DecodeExtKey()` in `src/key_io.cpp` rejected them due to prefix mismatch.

## C++ Fix Required

**File:** `src/chainparams.cpp` (regtest section)

```cpp
// BEFORE (incorrect — mainnet prefixes):
base58Prefixes[EXT_PUBLIC_KEY] = {0x04, 0x88, 0xB2, 0x1E};  // xpub
base58Prefixes[EXT_SECRET_KEY] = {0x04, 0x88, 0xAD, 0xE4};  // xprv

// AFTER (correct — testnet prefixes, matching Bitcoin Core):
base58Prefixes[EXT_PUBLIC_KEY] = {0x04, 0x35, 0x87, 0xCF};  // tpub
base58Prefixes[EXT_SECRET_KEY] = {0x04, 0x35, 0x83, 0x94};  // tprv
```

## Test Changes

### rpc_getdescriptorinfo.py — No Changes Needed

This test only checks descriptor metadata (isrange, issolvable, hasprivatekeys) and checksums, not derived addresses. With the C++ fix, it passes unmodified.

### rpc_deriveaddresses.py — Address Format Updates

The descriptor checksums and tprv/tpub keys are unchanged (checksums are computed from the descriptor string, not affected by chainparams). Only the derived addresses change due to ReddCoin's different bech32 HRP and base58 prefixes.

| Type | Bitcoin regtest | ReddCoin regtest |
|------|----------------|-----------------|
| Bech32 HRP | `bcrt` | `rcrt` |
| P2PKH prefix | 111 (`m`/`n`) | 122 (`r`) |
| P2SH prefix | 196 (`2`) | 5 (`3`) |

```python
# Bech32 addresses:
"bcrt1qjqmxmkpmxt80xz4y3746zgt0q3u3ferr34acd5"  # Bitcoin
"rcrt1qjqmxmkpmxt80xz4y3746zgt0q3u3ferrfuza3k"  # ReddCoin

# P2PKH addresses (combo descriptor):
"mtfUoUax9L4tzXARpw1oTGxWyoogp52KhJ"  # Bitcoin
"rKP7dfs7xKAXzHhP6YgJnexAuMe4cVRNVr"  # ReddCoin

# P2SH addresses (combo descriptor):
"2NDvEwGfpEqJWfybzpKPHF2XH3jwoQV3D7x"  # Bitcoin
"3NN2sXjndNoAUByT9BmQd5Y1qPjdd5Hhss"  # ReddCoin
```

## Running the Tests

```bash
python3 test/functional/rpc_deriveaddresses.py
python3 test/functional/rpc_getdescriptorinfo.py
```
