# wallet_labels.py - ReddCoin PoS Adaptation

## Overview
Tests wallet label RPCs: `getaddressesbylabel`, `listaddressgroupings`, `setlabel`, `addmultisigaddress`, `listlabels`, `getreceivedbyaddress`, `getreceivedbylabel`. Single-node test, uses `setup_clean_chain = True` (starts from genesis), supports both legacy and descriptor wallets.

## Changes Made

### 1. Coinbase Reward Amounts (lines 42, 54, 61)
ReddCoin's regtest block reward for heights 1-10 is 545,000,000 RDD (premine), not 50 BTC. The test generates 62 blocks from genesis; the first 2 mature blocks (heights 1 and 2) each earn 545,000,000 RDD.

| Original | New | Reason |
|----------|-----|--------|
| `node.getbalance(), 100` | `node.getbalance(), 1090000000` | 2 × 545M RDD |
| `address_group[0][1], 50` | `address_group[0][1], 545000000` | 1 × 545M RDD per address |
| `{common_address: 100}` | `{common_address: 1090000000}` | Send full balance |

### 2. Common Address - Wrong Version Byte (line 59)
`msf4WtN1YQKXvNtvdFYt9JBnUD2FB41kjr` uses Bitcoin regtest PUBKEY_ADDRESS prefix byte `111`, but ReddCoin regtest uses prefix byte `122`. Re-encoded the same hash160 with the correct prefix.

**Fix**: `"msf4WtN1YQKXvNtvdFYt9JBnUD2FB41kjr"` → `"rJNhM5eBMPRAv9RstsDPUgBSPkrd4K7cMk"`

### 3. Mocktime Initialization for PoS Coin Age (lines 34-41)
The original test uses raw `generatetoaddress()` to mine the initial 62 blocks. These calls don't advance mocktime, so all blocks have near-identical timestamps. When the later `generate()` calls cross the PoS boundary at block 90, coins lack sufficient age for staking.

**Fix**: Initialize mocktime at test start, then advance by 60 seconds before each `generatetoaddress()` call in the initial block generation loop.

### 4. Bech32 Addresses - Wrong HRP (lines 153-160)
Hardcoded `bcrt1` addresses are invalid on ReddCoin regtest which uses `rcrt` HRP. Generated dynamically using `encode_segwit_address("rcrt", ...)` for valid addresses and raw `bech32_encode` for intentionally invalid ones.

**Fix**: Import `encode_segwit_address`, `bech32_encode`, `convertbits`, and `Encoding` from `test_framework.segwit_addr` and generate addresses at runtime.

### 5. Error Message (line 173)
`"Invalid Bitcoin address or script"` → `"Invalid Reddcoin address or script"` to match `src/wallet/rpcdump.cpp:310`. This code path is inside `if self.options.descriptors` so only the descriptor path (`"Address is not valid"`) actually triggers, but fixed for correctness.

### 6. Multi-wallet Block Generation in Descriptor Section (lines 152, 165-166)
After the `watch_only` wallet is created, two wallets are loaded. Raw `node.generatetoaddress(1, ad)` bypasses the framework's time advancement and PoS retry logic, and fails in PoS territory (height ~130+).

**Fix**: Use wallet-specific RPC handle `w_main = node.get_wallet_rpc(self.default_wallet_name)` and replace each `node.generatetoaddress(1, ad)` with `advance_time_for_pos(node, seconds=60)` + `w_main.generatetoaddress(1, w_main.getnewaddress())`. The test asserts `getreceivedbylabel == 0` which holds regardless of where the block reward goes.

## Key Constants
| Parameter | Bitcoin | ReddCoin | Source |
|-----------|---------|----------|--------|
| Block reward (height 1-10) | 50 BTC | 545,000,000 RDD | `src/validation.cpp:1180-1187` |
| `COINBASE_MATURITY` | 100 | 60 | `test_framework/blocktools.py:61` |
| Bech32 HRP (regtest) | `bcrt` | `rcrt` | `test_framework/address.py:107` |
| PUBKEY_ADDRESS prefix (regtest) | 111 (`m`/`n`) | 122 (`r`) | `src/chainparams.cpp:699` |
| `DEFAULT_ADDRESS_TYPE` | BECH32 | LEGACY | `src/wallet/wallet.h:124` |
| Error message | `"Invalid Bitcoin address"` | `"Invalid Reddcoin address"` | `src/wallet/rpcdump.cpp:310` |

## Running the Test
```bash
python3 test/functional/wallet_labels.py --legacy-wallet
python3 test/functional/wallet_labels.py --descriptors
```

## Iterations
2 fix iterations needed:
1. Initial run failed with "Invalid Reddcoin address" — `common_address` used Bitcoin's regtest prefix byte `111` instead of ReddCoin's `122`.
2. After address fix, failed with "no valid coinstake found" at block 90 — raw `generatetoaddress()` calls didn't advance mocktime, so coins lacked sufficient age for PoS staking.
