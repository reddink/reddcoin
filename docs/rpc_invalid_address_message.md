# rpc_invalid_address_message.py - ReddCoin Adaptation

## Overview

Tests error messages for `getaddressinfo` and `validateaddress` RPC commands with various invalid address formats.

## Changes

### Bech32 Address Re-encoding (bcrt -> rcrt)

All bech32 test addresses were re-encoded from Bitcoin regtest HRP (`bcrt`) to ReddCoin regtest HRP (`rcrt`). Since bech32 checksums are HRP-dependent, a simple string replacement would produce invalid checksums. Each address was decoded with the old HRP and re-encoded with `rcrt` using proper `bech32_encode`/`bech32m_encode`.

Addresses updated:
- `BECH32_VALID` - valid segwit v0 address
- `BECH32_INVALID_BECH32` - v1+ address with wrong checksum type
- `BECH32_INVALID_BECH32M` - v0 address with wrong checksum type
- `BECH32_INVALID_VERSION` - invalid witness version
- `BECH32_INVALID_SIZE` - invalid data size
- `BECH32_INVALID_V0_SIZE` - invalid v0 data size

### Unchanged Addresses

- `BECH32_INVALID_PREFIX` (`bc1p...`) - intentionally uses wrong prefix; kept as-is since the test verifies prefix rejection
- `BASE58_INVALID_PREFIX` (`17VZN...`) - intentionally uses wrong prefix; kept as-is
- `INVALID_ADDRESS` - arbitrary invalid string; kept as-is

### Base58 Valid Address

```python
# Bitcoin regtest (PUBKEY_ADDRESS=111 -> 'm' prefix):
BASE58_VALID = 'mipcBbFg9gMiCh81Kj8tqqdgoZub1ZJRfn'

# ReddCoin regtest (PUBKEY_ADDRESS=122 -> 'r' prefix):
BASE58_VALID = 'rF43ZrbGxaCqCFbScvAjqYijHNnWGsr9Bb'
```

## Running

```bash
python3 test/functional/rpc_invalid_address_message.py
```
