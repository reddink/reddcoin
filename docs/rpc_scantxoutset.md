# rpc_scantxoutset.py - ReddCoin Adaptation

## Overview

Tests the `scantxoutset` RPC call, including scanning for various descriptor types (pkh, wpkh, sh(wpkh), combo) and extended key derivation paths.

## Changes

### P2PKH Addresses for HD Key Derivation Paths

Replaced 12 Bitcoin testnet P2PKH addresses with ReddCoin regtest equivalents. All addresses are derived from the same `tprv8ZgxMBicQKsPd7Uf69XL1XwhmjHopUGep8GuEiJDZmbQz6o58LninorQAfcKZWARbtRtfnLcJ5MQ2AtHcQJCCRUcMRvmDUjyEmNUWwx8UbK` key at various BIP32 paths.

The addresses change because ReddCoin regtest uses `PUBKEY_ADDRESS=122` (`r` prefix) vs Bitcoin testnet's `PUBKEY_ADDRESS=111` (`m`/`n` prefix). The underlying public keys and derivation paths are identical.

| Path | Bitcoin Address | ReddCoin Address | Amount |
|------|----------------|------------------|--------|
| m/0'/0'/0' | mpLQjfK79b7CCV4VMJWEWAj5Mpx8Up5zxB | rB17qPNU9gjyoEyPqAQdHREw1SdKzPQTTb | 0.008 |
| m/0'/0'/1' | myWVMgaVcRfxoCRSriMQnh4xAgNMGjSQCe | r9Y7Gd3Tyi7xrVyt915Q7m8di2e9tc4mTU | 0.016 |
| m/0'/0'/1500' | mtfUoUax9L4tzXARpw1oTGxWyEzzoAXVaR | rTqFzTvGAp6vG7gqLCmMacEX8pfV5UrQka | 0.032 |
| m/0'/0'/0 | mkHV1C6JLqTQfFkSGRe2d45QueNXWuREMD | rG9nG1xJbMRozinCEVLkfaneCjiBBFR9cC | 0.064 |
| m/0'/0'/1 | mjXZwmEi1z1MzveZrKUAo4DBgbdq4sBYT6 | rDBJusmgf2xEh47GzvacZcEG2eQD4Hi6N5 | 0.128 |
| m/0'/0'/1500 | mop5JkwNbSPvvakZmegyHdrXcadbjLazww | rBNX2pNLxTF7eQYfUVVKYgHqDDm61k3hPv | 0.256 |
| m/1/1/0' | mj8zFzrbBcdaWXowCQ1oPZ4qioBVzLzAp7 | r9rd6C8kzbjDWJLtU1gJiw4VeM1sozUx7Q | 0.512 |
| m/1/1/1' | mfnKqvzWzrmvLUobkcc8cfHJdJfyQwbeYP | r6VxeWgQUstMaZkxz9Zrh2P4PbDrheEXK7 | 1.024 |
| m/1/1/1500' | moS3P7TAR3hq8KwQ1EvXhD2K5N3JDqLnjW | rEcjSNHvPN7RN4sy9Ue1RvRbiAuFa9VRov | 2.048 |
| m/1/1/0 | mj3gLTHss7sB7EoUKpRFeRKwftsHKpDfnP | rKP7dfs7xKAXzHhP6YgJnexAuMe4cVRNVr | 4.096 |
| m/1/1/1 | mruae7R1HaHSTWYZtVNKPpZ4wqmMLBi8SY | rPXkmK1JEzGU66fQA3guAsvYoc7eqZN3cw | 8.192 |
| m/1/1/1500 | mft8dVaRK2cFTg3gEGvyVPnPPhMQ5kTB1F | rF7mh12LWo76AeqMghubnxUReiM7z4XfJ9 | 16.384 |

### Unchanged Elements

- The `tprv` and `tpub` extended keys are unchanged (regtest now uses correct testnet prefixes after chainparams fix)
- Descriptor checksums in assertion results are unchanged (checksums are computed from the descriptor string, not the address)
- All scan amounts and derivation logic remain the same

## Running

```bash
python3 test/functional/rpc_scantxoutset.py
```
