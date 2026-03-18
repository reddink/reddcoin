# wallet_importmulti.py - ReddCoin PoS Adaptation

## Overview
Tests the `importmulti` RPC for legacy wallets: importing scriptPubKeys, addresses, P2SH multisig, P2WPKH, P2WSH, P2SH-P2WPKH, descriptors, keypool management, and bech32m rejection. Legacy-wallet only test (`--legacy-wallet`).

## Test Structure
- 2 nodes, NOT connected (`setup_network` only calls `setup_nodes`)
- `setup_clean_chain = True` (starts from genesis)
- Node 0: generates 1 PoW block
- Node 1: generates 89 PoW blocks + 4 PoS blocks
- No sync_all/sync_blocks needed (nodes independent)
- COINBASE_MATURITY = 60

## Changes Made

### PoW Block Pre-generation
ReddCoin transitions to PoS at block 90 on regtest (`nLastPowHeight = 89`). All PoW blocks are pre-generated before the test logic begins:

```python
self.nodes[0].generate(1)
self.nodes[1].generate(1)
self.nodes[1].generate(88)  # heights 2-89, all PoW
advance_time_for_pos(self.nodes[1], seconds=600)
```

Height assertion changed from `assert_equal(self.nodes[1].getblockcount(), 1)` to `assert_equal(self.nodes[1].getblockcount(), 89)`.

### Batched Send+Generate Before importmulti

**Root cause**: `CreateCoinStake` (stake.cpp) computes `nAvailable` from ALL coins including watch-only UTXOs, but `SelectCoins` (spend.cpp) skips `!fSpendable` coins. After `importmulti` adds watch-only addresses, `SelectCoins` can never reach the inflated `nAvailable` target, causing `CreateCoinStake` to return false without attempting any stake kernel hashes.

**Fix**: All 4 P2SH send+generate cycles are batched BEFORE any `importmulti` calls. This ensures no watch-only UTXOs exist in the wallet during PoS block generation:

```python
# Pre-send all 4 P2SH transactions
multisig1 = get_multisig(self.nodes[0])
self.nodes[1].sendtoaddress(multisig1.p2sh_addr, 10.00)
self.nodes[1].generate(1, pos_retry_attempts=50)

multisig2 = get_multisig(self.nodes[0])
self.nodes[1].sendtoaddress(multisig2.p2sh_addr, 10.00)
self.nodes[1].generate(1, pos_retry_attempts=50)

# ... multisig3, multisig4 similarly ...

# THEN do all importmulti + assertions (no more generate() needed)
```

Previously, each send+generate was immediately followed by its importmulti, but after the first importmulti added a watch-only P2SH UTXO, subsequent PoS block generation failed.

### Removed generate(COINBASE_MATURITY) Calls
Bitcoin Core's test uses `generate(COINBASE_MATURITY)` calls between send cycles to mature coinbases. These were removed because the 89 pre-generated PoW blocks already provide sufficient mature coinbase outputs for staking and sending.

### Address Derivation (ReddCoin address prefixes)
All hardcoded Bitcoin addresses replaced with ReddCoin regtest equivalents.

**sh(wpkh) descriptor addresses** (from xpriv at m/0'/0'/0' and m/0'/0'/1'):
| Type | Index | Bitcoin | ReddCoin |
|------|-------|---------|----------|
| sh(wpkh) | 0' | `2N7yv4p8G8yEaPddJxY41kPihnWvs39qCMf` | `3GRi15CEXWjEBqzmHQS98SjSaAihJHFnfK` |
| sh(wpkh) | 1' | `2MsHxyb2JS3pAySeNUsJ7mNnurtpeenDzLA` | `31jkur6GpbJpmf1pojgF9RoeeYcUqqPLWE` |
| wpkh | 0' | `bcrt1qrd3n235cj2czsfmsuvqqpr3lu6lg0ju7scl8gn` | `rcrt1qrd3n235cj2czsfmsuvqqpr3lu6lg0ju7g3qz53` |
| wpkh | 1' | `bcrt1qfqeppuvj0ww98r6qghmdkj70tv8qpchehegrg8` | `rcrt1qfqeppuvj0ww98r6qghmdkj70tv8qpche0shx59` |

**P2SH from WIF key** `cTe1f5rdT8A8DFgVWTjyPwACsDPJM9ff4QngFxUixCSvvbg1x6sh`:
| Bitcoin | ReddCoin |
|---------|----------|
| `2MuhcG52uHPknxDgmGPsV18jSHFBnnRgjPg` | `349QCL6sfwFSkS4DbGFcPBkB4tyczHWxEE` |

**Bech32m address** (for rejection test):
| Bitcoin | ReddCoin |
|---------|----------|
| `bcrt1p0xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vqc8gma6` | `rcrt1p0xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vqa2af95` |

**Key range import addresses** (wpkh at m/0'/0'/0 through m/0'/0'/4):
| Index | Bitcoin | ReddCoin |
|-------|---------|----------|
| 0 | `bcrt1qtmp74ayg7p24uslctssvjm06q5phz4yrxucgnv` | `rcrt1qtmp74ayg7p24uslctssvjm06q5phz4yr748d0w` |
| 1 | `bcrt1q8vprchan07gzagd5e6v9wd7azyucksq2xc76k8` | `rcrt1q8vprchan07gzagd5e6v9wd7azyucksq273pl29` |
| 2 | `bcrt1qtuqdtha7zmqgcrr26n2rqxztv5y8rafjp9lulu` | `rcrt1qtuqdtha7zmqgcrr26n2rqxztv5y8rafjevqer7` |
| 3 | `bcrt1qau64272ymawq26t90md6an0ps99qkrse58m640` | `rcrt1qau64272ymawq26t90md6an0ps99qkrsevwylfd` |
| 4 | `bcrt1qsg97266hrh6cpmutqen8s4s962aryy77jp0fg0` | `rcrt1qsg97266hrh6cpmutqen8s4s962aryy772gsv5d` |

### No SegWit Activation Required
Unlike `wallet_importdescriptors.py`, this test only imports and inspects addresses - it never creates or sends witness transactions. The wallet can import/track bech32 addresses without SegWit consensus activation. The 4 `sendtoaddress` calls all go to P2SH addresses (non-witness).

## Known Issue: CreateCoinStake Watch-Only Bug

The test workaround (batching sends before imports) is necessary due to a bug in `CreateCoinStake` (src/pos/stake.cpp):

1. `AvailableCoins` returns ALL UTXOs including watch-only (with `spendable=false`)
2. `nAvailable` is computed by summing all returned coins (line 178-180)
3. `SelectCoins(vAvailableCoins, nAvailable - nReserveBalance, ...)` is called with the inflated target
4. `SelectCoins` (spend.cpp line 383-384) skips `!fSpendable` coins
5. Result: `SelectCoins` cannot reach the target and returns false

This means any test that both imports watch-only addresses AND generates PoS blocks on the same node must ensure all block generation completes before any imports.

## Verification
```bash
python3 test/functional/wallet_importmulti.py --legacy-wallet
```
Expected: `Tests successful`
