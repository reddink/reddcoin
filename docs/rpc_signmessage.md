# rpc_signmessage.py - ReddCoin Adaptation

## Overview

Tests `signmessagewithprivkey`, `signmessage`, and `verifymessage` RPCs.

## Changes

### P2PKH Address for Hardcoded WIF Key

```python
# Bitcoin testnet (PUBKEY_ADDRESS=111 -> 'm' prefix):
address = 'mpLQjfK79b7CCV4VMJWEWAj5Mpx8Up5zxB'

# ReddCoin regtest (PUBKEY_ADDRESS=122 -> 'r' prefix):
address = 'rF43ZrbGxaCqCFbScvAjqYijHNnWGsr9Bb'
```

The WIF key (`cUeKHd5...`) and expected signature are unchanged because `SECRET_KEY` prefix (239) is the same for both Bitcoin testnet and ReddCoin regtest. Only the P2PKH address changes due to different `PUBKEY_ADDRESS` prefix.

## Running

```bash
python3 test/functional/rpc_signmessage.py
```
