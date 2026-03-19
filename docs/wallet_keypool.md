# wallet_keypool.py - ReddCoin PoS Adaptation

## Overview
Tests wallet keypool functionality: key generation, keypool exhaustion/refilling, wallet encryption/locking, and PSBT creation with fee-sensitive parameters. Single-node test, uses cache (199 blocks), supports both legacy and descriptor wallets.

## Changes Made

### 1. Default Address Type - Keypool Drain (descriptors only)
ReddCoin defaults to `OutputType::LEGACY` (`src/wallet/wallet.h:124`) while Bitcoin Core defaults to `OutputType::BECH32`. The original test drains only bech32 external keys, then asserts `getnewaddress()` fails. With LEGACY default, the untyped call uses the legacy pool which still has keys.

**Fix**: After draining bech32 keys, also drain legacy and p2sh-segwit pools when using descriptor wallets:
- Lines 116-121: Drain all 3 address type pools after the 6 bech32 keys
- Lines 136-141: Same pattern after keypoolrefill(3)

### 2. Block Generation with Multiple Wallets (line 171-183)
`nodes[0].generate(1)` fails when both the default wallet and 'w2' are loaded because `GetWalletForJSONRPCRequest` can't determine which wallet to use. The framework's `generate()` wrapper also can't be used since it calls through the base node URL.

**Fix**: Use wallet-specific `w1.generatetoaddress()` with PoS retry logic (time advancement on "no valid coinstake found" failures).

### 3. Send Amount (line 171)
`0.00010000` (10,000 sat) scaled to `0.00100000` (100,000 sat). At 100,000 sat/kB fee rate with ~114 vbyte tx, fee alone is ~11,400 sat, which would consume most of the original UTXO.

### 4. PSBT Fee Rate (lines 188, 191, 195, 198, 202, 211)
`feeRate: 0.00010` (10,000 sat/kB) scaled to `feeRate: 0.00100` (100,000 sat/kB) to meet ReddCoin's `DEFAULT_MIN_RELAY_TX_FEE` of 100,000 sat/kB.

### 5. PSBT Output Amounts
All amounts scaled 10x to match the 10x-scaled UTXO:

| Original | New | Purpose |
|----------|-----|---------|
| 0.00005000 | 0.00050000 | Less than UTXO, needs change (should fail) |
| 0.00010000 | 0.00100000 | Equals UTXO, subtractFee (4 occurrences) |
| 0.00008900 | 0.00088600 | Exact fee pre-subtracted, no change needed |
| 0.00008800 | 0.00088500 | Dust change absorbed into fee |

### 6. Max Fee Rate Test (lines 206-208)
Recalculated for ReddCoin tx vsize (~114 bytes with nTime field):
- Target: output = dust threshold (294 sat), fee = 100,000 - 294 = 99,706 sat
- `feeRate: 0.00874614` produces fee of exactly `0.00099706`

## Key Constants
| Parameter | Bitcoin | ReddCoin | Source |
|-----------|---------|----------|--------|
| `DEFAULT_MIN_RELAY_TX_FEE` | 1,000 sat/kB | 100,000 sat/kB | `src/validation.h:66` |
| `DUST_RELAY_TX_FEE` | 3,000 sat/kB | 3,000 sat/kB | `src/policy/policy.h:54` |
| `DEFAULT_ADDRESS_TYPE` | BECH32 | LEGACY | `src/wallet/wallet.h:124` |

## Running the Test
```bash
python3 test/functional/wallet_keypool.py --legacy-wallet
python3 test/functional/wallet_keypool.py --descriptors
```

## Iterations
2 fix iterations needed:
1. Initial `generatetoaddress` with 60s mocktime advance failed (insufficient coin age). Implemented PoS retry logic with escalating time advancement.
2. Descriptor wallet failed at keypool drain assertions due to LEGACY default address type. Added explicit draining of all 3 address type pools.
