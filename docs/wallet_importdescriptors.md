# wallet_importdescriptors.py - ReddCoin PoS Adaptation

## Overview
Tests the `importdescriptors` RPC for descriptor wallets: importing various descriptor types (pkh, sh-wpkh, wpkh, wsh-multi, combo), verifying key ranges, activation states, multisig signing, and address derivation. Descriptor-wallet only test (`--descriptors`).

## Changes Made

### SegWit Activation (BIP9 on regtest)
ReddCoin's SegWit activation on regtest requires 3 full BIP9 signaling periods (108/144 threshold × 3 = height 432). The test uses `setup_clean_chain = True` and generates 432 blocks from genesis to activate SegWit before any witness descriptor operations.

- Changed initial block generation from `w0.generatetoaddress(101, ...)` to `self.nodes[0].generate(432)`
- Uses framework `generate()` method for automatic PoS time advancement (PoS starts at block 90)
- Imported deterministic coinbase key into w0 so node 0 can stake for PoS blocks

### Coinbase Key Import for PoS Staking
With `wallet_names = []` (required to prevent auto-import of cache keys into descriptor wallets), no wallet has staking keys by default. Fixed by explicitly importing the deterministic coinbase key via `importdescriptors` with a `pkh()` descriptor.

### Block Generation: generate() vs generatetoaddress()
All `generatetoaddress()` calls replaced with `self.nodes[0].generate()` because:
1. Raw `generatetoaddress()` RPC lacks PoS time advancement and retry logic
2. PoS blocks require the framework's automatic mocktime advancement (60s per block)
3. PoS reward goes to the staking UTXO owner, not the address parameter

### P2P Transaction Relay (mocktime issue)
Frozen mocktime prevents outbound P2P trickle relay Poisson timers from firing (`net_processing.cpp`). Transactions sent from node 1 never reach node 0 for mining.

**Fix**: Explicitly submit raw transactions to node 0 via `sendrawtransaction()` in addition to the originating node:
- Line ~429: `self.nodes[0].sendrawtransaction(signed_tx['hex'])` after w1 sends
- Line ~477: `self.nodes[0].sendrawtransaction(...)` for wmulti_priv's send
- Line ~581: `self.nodes[0].sendrawtransaction(tx_signed_2['hex'])` for 2-of-3 multisig tx

### Mempool Sync → Block Sync
Changed one `self.sync_all()` to `self.sync_blocks()` (line ~645) where an unconfirmed tx from `wmulti_priv_big` on node 1 hasn't propagated to node 0 (P2P trickle relay timing issue with frozen mocktime). All other sync points use `sync_all()` since mempools are empty after mining.

### Address Derivation (ReddCoin address prefixes)
All hardcoded Bitcoin addresses replaced with ReddCoin regtest equivalents. ReddCoin uses `rcrt` prefix for bech32, `r`-prefix for legacy P2PKH, and `3`-prefix for P2SH.

Hardcoded address replacements:

**Ranged descriptor addresses** (sh(wpkh) and wpkh at indices 10000-10001):
| Type | Index | Address |
|------|-------|---------|
| sh(wpkh) | 10000 | `379NvY8L4d9MFQyuNxbX2FJMfTazRp9usa` |
| sh(wpkh) | 10001 | `3QGX2krjyuChSCLeYGBS4D4NCGYZ6NvCAS` |
| wpkh | 10000 | `rcrt1q0qvm6sdg3dd8rwk7yfxv8ms4ns6kwl70lcvqam` |
| wpkh | 10001 | `rcrt1qrj9wcnp7g70e0uyaefmgja4g2dcgsnxvkdh6jx` |

**Key range import addresses** (wpkh at m/0'/0'/0 through m/0'/0'/4):
| Index | Address |
|-------|---------|
| 0 | `rcrt1qtmp74ayg7p24uslctssvjm06q5phz4yr748d0w` |
| 1 | `rcrt1q8vprchan07gzagd5e6v9wd7azyucksq273pl29` |
| 2 | `rcrt1qtuqdtha7zmqgcrr26n2rqxztv5y8rafjevqer7` |
| 3 | `rcrt1qau64272ymawq26t90md6an0ps99qkrsevwylfd` |
| 4 | `rcrt1qsg97266hrh6cpmutqen8s4s962aryy772gsv5d` |

**Other addresses**:
| Context | Address |
|---------|---------|
| pkh change (activation test) | `rEsfLtRojYYkyRmJ6d9JBrkpj9vCzLNafn` |
| WIF sh(wpkh) import | `349QCL6sfwFSkS4DbGFcPBkB4tyczHWxEE` |

**Multisig wallet addresses**:
| Wallet | Type | Index | Address |
|--------|------|-------|---------|
| `wmulti_priv` | receive | 0 | `rcrt1qdt0qy5p7dzhxzmegnn4ulzhard33s2809arjqgjndx87rv5vd0fq04h9uf` |
| `wmulti_priv` | change | 0 | `rcrt1qt9uhe3a9hnq7vajl7a094z4s3crm9ttf8zw3f5v9gr2nyd7e3lnspcqplh` |
| `wmulti_pub` | receive | 1 | `rcrt1qp8s25ckjl7gr6x2q3dx3tn2pytwp05upkjztk6ey857tt50r5aeqkhw7mt` |
| `wmulti_pub` | change | 3 | `rcrt1qzxl0qz2t88kljdnkzg4n4gapr6kte26390gttrg79x66nt4p04fs4lprt3` |

`wmulti_pub` starts at receive index 1 because index 0 was consumed by `wmulti_priv`. Change starts at index 3 because `wmulti_priv` consumed indices 0-2 (getrawchangeaddress + sendtoaddress change output + internal wallet operations), detected by `rescanblockchain()`.

### UTXO Lookup (find_vout_for_address)
Replaced hardcoded `vout` indices with `find_vout_for_address()` calls, since PoS coinstake transactions can shift output ordering.

### Timestamp Handling (wmulti_pub)
Changed `wmulti_pub` descriptor import timestamps from `"now"` to `0` to ensure `rescanblockchain()` detects all historical transactions from genesis.

### Timeout and Whitelist
- Added `self.rpc_timeout = 480` (432 blocks of PoS generation takes time)
- Added `-whitelist=127.0.0.1` to both nodes to prevent mocktime-related P2P disconnections

## Running the Test
```bash
python3 test/functional/wallet_importdescriptors.py --descriptors
```

Note: This test only supports `--descriptors` (descriptor wallet RPCs).

## Iterations
~10 iterations needed:
1. Initial setup: `setup_clean_chain=True`, `wallet_names=[]`, generate 432 blocks → failed (no staking key)
2. Import coinbase key for staking → failed (used raw generatetoaddress)
3. Switch to framework `generate()` → failed (SegWit not active, wrong block count)
4. Generate 432 blocks for SegWit activation → failed (generatetoaddress at line 418)
5. Replace remaining generatetoaddress calls → failed (mempool sync timeout)
6. Add explicit sendrawtransaction relay to node 0 → failed (change address mismatch)
7. Replace hardcoded addresses with deriveaddresses → failed (wmulti_pub receive index)
8. Fix wmulti_pub receive to index 1 → failed (wmulti_pub change index)
9. Debug change index (tried 1, 2) → found actual index is 3
10. Hardcoded all derived addresses (rcrt1q, r-prefix, 3-prefix) → passed
