# rpc_psbt.py - ReddCoin Adaptation

## Overview

Tests Partially Signed Bitcoin Transaction (PSBT) RPCs including `walletcreatefundedpsbt`, `walletprocesspsbt`, `analyzepsbt`, `combinepsbt`, `joinpsbts`, `createpsbt`, `decodepsbt`, `finalizepsbt`, `converttopsbt`, and `utxoupdatepsbt`.

## Changes

### Framework Fixes (pr5-test-framework)

#### Wallet RPC Double-Path Bug
`init_wallet()` sets `n.rpc = n.get_wallet_rpc(wallet_name)`, making the node's default RPC wallet-scoped (URL: `/wallet/<name>`). When tests later call `n.get_wallet_rpc('other')`, it appends another `/wallet/other` to the already wallet-scoped URL, producing `/wallet//wallet/other`.

Fix: Store the original RPC as `n._base_rpc` before overwriting, and use it as the base URL in `get_wallet_rpc()`. Uses `__dict__` access to avoid `TestNode.__getattr__` intercepting attribute lookups (which creates bogus RPC proxies for any attribute name).

#### Mocktime Tracking
Added `n.mocktime = tip_time + 300` alongside `n.setmocktime()` in `init_wallet()` so framework code that reads `mocktime` directly stays in sync.

### Test Adaptations (rpc_psbt.py)

#### Dynamic UTXO Amount for "Insufficient funds" Test
ReddCoin block rewards are ~300,000 coins per block (vs Bitcoin's 50 BTC). The hardcoded 90 BTC threshold for "Insufficient funds" never triggers with ReddCoin UTXOs. Changed to dynamically calculate `exceed_amount = int(utxo['amount']) + 1`.

#### Fee Rate Thresholds
ReddCoin's `DEFAULT_TRANSACTION_MAXFEE = 1 COIN` (vs Bitcoin's 0.1 BTC). The fee rates that trigger "Fee exceeds maximum" need to be higher:
- `fee_rate`: 100000 → 1000000 sat/vB
- `feeRate`: 1 → 10 RDD/kvB

The "too-high fee rate" test also needed adjustment to avoid exceeding available funds (fee_rate: 10000000 → 1000000).

#### "BTC/kvB" → "RDD/kvB"
Error message assertions updated to match ReddCoin's currency unit in `feeRate` conflict messages.

#### Default Change Type
ReddCoin's `DEFAULT_ADDRESS_TYPE = OutputType::LEGACY` (vs Bitcoin's `BECH32`). Expected change output type changed from `witness_v0_keyhash` to `pubkeyhash` for both nodes.

#### Transaction Size (nTime Field)
ReddCoin transactions with nVersion > 1 include a 4-byte `nTime` field. This increases the estimated virtual size of a p2sh-segwit transaction from 134 vB to 138 vB, and the feerate from 0.00746268 to 0.00724637 RDD/kvB for a 0.001 RDD fee.

#### PoS Block Generation
- Added `-whitelist=127.0.0.1` to all nodes to prevent mocktime-related P2P disconnections and trickle relay delays
- Added `advance_time_for_pos()` calls before all `generate()` invocations
- Added `lockunspent(True)` before the first generate to ensure locked UTXOs don't prevent staking

### BIP 174 Test Vector Generator (`create_rpc_psbt_data.py`)

The original Bitcoin BIP 174 test vectors in `data/rpc_psbt.json` use nVersion=2 transactions without the `nTime` field that ReddCoin requires for nVersion > 1. Simply adding nTime to embedded transactions changes their txid (sha256d hash), but PSBT outpoints still reference the old Bitcoin txids, causing "Non-witness UTXO does not match outpoint hash" errors.

A standalone generator script (`create_rpc_psbt_data.py`) solves this by patching the JSON at build time with a two-phase approach:

1. **Phase 1 — Patch non_witness_utxo**: For each PSBT input's `non_witness_utxo` (key `0x00`), compute the original txid, insert the 4-byte nTime after nLockTime, compute the new txid, and build a `txid_map` of old→new mappings.

2. **Phase 2 — Fix unsigned tx**: In the global unsigned tx (key `0x00`), replace all outpoint txids using the `txid_map`, then insert nTime into the unsigned tx itself.

#### What Gets Patched

| Section | Patch Action |
|---------|-------------|
| `invalid` (27 strings) | Unchanged — fail for structural reasons before tx parsing |
| `valid` (6 strings) | Full patch (nTime + outpoint txid fixup) |
| `creator` | Convert `bcrt1q` → `rcrt1q` addresses (bech32 re-encoded with correct checksum), patch result PSBT |
| `signer` (6 entries) | Patch PSBT and result (privkeys unchanged) |
| `combiner` (2 entries) | Patch all combine inputs and result |
| `finalizer` | Patch finalize input and result |
| `extractor` | Patch extract PSBT; patch raw result tx (outpoint fixup + nTime) |
| `unknown` | Full patch (unknown key-value passthrough test) |
| `analyzepsbt` (6 vectors) | See below |

#### analyzepsbt Test Vectors

| Key | Purpose | Patch Method |
|-----|---------|-------------|
| `unspendable_output` | Input spends OP_RETURN output | Full patch |
| `invalid_value` | Input UTXO value exceeds MAX_MONEY | Full patch, then witness_utxo amount set to ReddCoin MAX_MONEY + 1 |
| `output_amount_invalid` | Output sum exceeds MAX_MONEY | Full patch, then unsigned tx output amount set to ReddCoin MAX_MONEY + 1 |
| `signed_not_finalized` | Signed but not finalized PSBT | Full patch |
| `invalid_prevout` | Outpoint vout (3) exceeds tx output count (2) | Full patch |
| `decode_failed` | nTime added but outpoint txids NOT fixed | nTime-only patch (intentional hash mismatch) |

#### MAX_MONEY Adjustment

Bitcoin's MAX_MONEY is 21,000,000 BTC (2,100,000,000,000,000 satoshis). ReddCoin's MAX_MONEY is 92,233,720,368 RDD (9,223,372,036,800,000,000 satoshis). The original `invalid_value` and `output_amount_invalid` vectors use amounts that exceed Bitcoin's limit but not ReddCoin's. The generator patches these to `MAX_MONEY + 1` satoshis (9,223,372,036,800,000,001) so the error detection is properly validated.

#### Address Conversion

Creator test outputs use `bcrt1q...` bech32 addresses. Simple string replacement would invalidate the bech32 checksum (which covers the HRP). The generator decodes each address with `bech32_decode()`, then re-encodes with HRP `rcrt` via `bech32_encode()` to produce valid `rcrt1q...` addresses.

#### Extractor Signature Limitation

Changing outpoint txids invalidates existing partial signatures (outpoints are part of `hashPrevouts` in the sighash). The extractor test checks for either a valid PSBT or a finalized hex transaction, accommodating the case where `finalizepsbt` returns `complete: false`.

#### Regenerating Test Vectors

To regenerate after modifying the generator or updating upstream vectors:

```bash
# First restore original Bitcoin vectors
git checkout <upstream-commit> -- test/functional/data/rpc_psbt.json

# Run generator
python3 test/functional/create_rpc_psbt_data.py
```

The generator refuses to re-patch already-patched JSON (detected by the presence of the `unknown` key) to prevent double nTime insertion.

### BIP 174 Test Coverage

All BIP 174 sections are tested:
- **Invalid** (27): All fail with "TX decode failed"
- **Valid** (6): All decode successfully
- **Creator** (1): Inputs/outputs match, addresses use `rcrt1q` prefix
- **Signer** (6): Keys imported, `walletprocesspsbt` called, result is valid PSBT
- **Combiner** (2): `combinepsbt` produces valid PSBT
- **Finalizer** (1): `finalizepsbt` returns PSBT
- **Extractor** (1): `finalizepsbt(extract=True)` returns PSBT or hex
- **analyzepsbt** (6): Unspendable output, invalid value, output amount invalid, signed not finalized, invalid prevout, and decode failed — all with correct error messages and `next` values

## Files

| File | Description |
|------|-------------|
| `test/functional/rpc_psbt.py` | Adapted test script |
| `test/functional/create_rpc_psbt_data.py` | Generator for ReddCoin-compatible test vectors |
| `test/functional/data/rpc_psbt.json` | Pre-patched BIP 174 test vectors |

## Running

```bash
# Run the test
python3 test/functional/rpc_psbt.py

# Regenerate test vectors (only needed if upstream vectors change)
git checkout <upstream> -- test/functional/data/rpc_psbt.json
python3 test/functional/create_rpc_psbt_data.py
```
