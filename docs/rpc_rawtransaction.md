# rpc_rawtransaction.py - ReddCoin PoS Adaptation

This document describes the adaptations made to `test/functional/rpc_rawtransaction.py` for ReddCoin's Proof-of-Stake consensus mechanism.

## Overview

The test verifies the `createrawtransaction`, `signrawtransactionwithwallet`, `sendrawtransaction`, `decoderawtransaction`, `getrawtransaction`, `combinerawtransaction`, and `testmempoolaccept` RPC commands. It exercises parameter validation, multisig workflows, raw transaction signing and sending, and fee rate limits.

## Changes Made

### 1. "Invalid Bitcoin address" Changed to "Invalid Reddcoin address"

```python
# Original (Bitcoin Core):
assert_raises_rpc_error(-5, "Invalid Bitcoin address", ...)

# Adapted (ReddCoin):
assert_raises_rpc_error(-5, "Invalid Reddcoin address", ...)
```

**Why**: ReddCoin's RPC error messages use "Reddcoin" instead of "Bitcoin" in address validation errors. This is a string substitution in the C++ source code (`src/rpc/rawtransaction.cpp`).

### 2. Balance Assertions Changed from Exact to Relative

```python
# Original (Bitcoin Core):
assert_equal(self.nodes[0].getbalance(), bal + Decimal('50.00000000') + Decimal('2.19000000'))

# Adapted (ReddCoin):
bal_after = self.nodes[0].getbalance()
assert bal_after > bal + Decimal('2.19000000')
```

**Why**: In Bitcoin Core, the block reward is a fixed 50 BTC, allowing exact balance assertions after mining a block. In ReddCoin, PoS block rewards vary depending on the coinstake coin age and other factors, so the exact reward is unpredictable. The adapted assertion verifies that the balance increased by at least the transaction amount (2.19 RDD), which confirms the transaction was included in a block without depending on a specific block reward value.

### 3. Known Ambiguous Tx Hex: nVersion=2 with nTime Appended

```python
# ReddCoin: nVersion=2 for PoS support, nTime (01000000) appended after nLockTime
encrawtx = "020000000001010000000000000000000000000000000000000000000000000000000000000000ffffffff4b03c68708046ff8415c622f4254432e434f4d2ffabe6d6de1965d02c68f928e5b244ab1965115a36f56eb997633c7f690124bbf43644e23080000000ca3d3af6d005a65ff0200fd00000000ffffffff03f4c1fb4b0000000016001497cfc76442fe717f2a3f0cc9c175f7561b6619970000000000000000266a24aa21a9ed957d1036a80343e0d1b659497e1b48a38ebe876a056d45965fac4a85cda84e1900000000000000002952534b424c4f434b3a8e092581ab01986cbadc84f4b43f4fa4bb9e7a2e2a0caf9b7cf64d939028e22c012000000000000000000000000000000000000000000000000000000000000000000000000001000000"
```

**Why**: ReddCoin transactions with `nVersion >= 2` include an `nTime` field after `nLockTime` in the serialization format. The known ambiguous transaction hex (from Bitcoin issue #20579) needed `01000000` (nTime = 1, a minimal valid timestamp) appended after the `nLockTime` bytes so that the ReddCoin transaction deserializer can parse it correctly. Without this, deserialization would fail or produce incorrect results because the node expects the nTime field for v2+ transactions.

### 4. Fee Increased from 10,000 sat to 100,000 sat

```python
# Original (Bitcoin Core):
outputs = { self.nodes[0].getnewaddress() : Decimal("0.99990000") }  # 10,000 sat fee

# Adapted (ReddCoin):
outputs = { self.nodes[0].getnewaddress() : Decimal("0.99900000") }  # 100,000 sat fee
```

**Why**: ReddCoin's minimum relay fee is 100,000 sat/kB (`DEFAULT_MIN_RELAY_TX_FEE = 100000` in `src/validation.h`), which is 100x higher than Bitcoin Core's 1,000 sat/kB. A fee of 10,000 satoshis for a ~104 byte transaction would produce a fee rate of approximately 96 sat/kB, well below the minimum. Increasing the fee to 100,000 satoshis produces a fee rate of approximately 960 sat/kB per the transaction size, which exceeds the minimum relay fee threshold.

### 5. `maxfeerate` Threshold Changed from 0.00001 to 0.001 RDD/kB

```python
# Original (Bitcoin Core):
testres = self.nodes[2].testmempoolaccept([rawTxSigned['hex']], 0.00001000)[0]
assert_equal(testres['allowed'], False)
assert_equal(testres['reject-reason'], 'max-fee-exceeded')

# Adapted (ReddCoin):
testres = self.nodes[2].testmempoolaccept([rawTxSigned['hex']], 0.00100000)[0]
assert_equal(testres['allowed'], False)
assert_equal(testres['reject-reason'], 'max-fee-exceeded')
```

**Why**: With the higher fee (100,000 sat) and the ~104 byte transaction, the effective fee rate is approximately 0.0096 RDD/kB. The `maxfeerate` threshold must be set below this value to trigger the "max-fee-exceeded" rejection. The original threshold of 0.00001 BTC/kB was calibrated for Bitcoin's lower fees. The adapted threshold of 0.001 RDD/kB is below the actual fee rate of ~0.0096 RDD/kB, correctly triggering the rejection.

## Running the Test

```bash
python3 test/functional/rpc_rawtransaction.py
```

## Related Files

- `src/validation.h:66`: `DEFAULT_MIN_RELAY_TX_FEE = 100000` (ReddCoin)
- `src/rpc/rawtransaction.cpp`: "Invalid Reddcoin address" error string
- `test/functional/test_framework/messages.py`: `CTransaction` class with `nTime` support
