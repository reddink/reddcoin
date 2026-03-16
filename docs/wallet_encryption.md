# wallet_encryption.py - ReddCoin PoS Adaptation

## Overview
Tests wallet encryption: encrypting, passphrase changes, wallet locking/unlocking, timeout bounds checks for `walletpassphrase`.

## Changes Made

### Mocktime-Aware Timeout Bounds (lines 79-97)
The timeout bounds checks compute `expected_time` and compare it against the node's `unlocked_until` value. The node computes `unlocked_until` using `GetTime()` which respects mocktime (set during cache initialization, ~2022). The original test used `time.time()` (real wall-clock ~2026), creating a ~4-year gap that caused assertions to fail.

**Fix**: Replace `time.time()` with `self.nodes[0].mocktime or int(time.time())` to use the same time source as the node.

Additionally, the "buffer" calculation (which accounts for real time advancing between taking the timestamp and completing the RPC call) needed a +1 second explicit buffer. With mocktime, time doesn't advance between Python calls, so `now` and `now_after` are identical, causing `assert_greater_than` (strict) to fail on equality.

### No Change: `time.sleep(3)` (line 53)
The `rpcRunLater` scheduler uses real time (libevent), so `time.sleep(3)` correctly waits for the 2-second wallet relock. No change needed.

## Running the Test
```bash
python3 test/functional/wallet_encryption.py
python3 test/functional/wallet_encryption.py --legacy-wallet
python3 test/functional/wallet_encryption.py --descriptors
```

## Iterations
1 fix iteration needed:
1. Initial attempt used mocktime but without buffer offset — strict greater-than failed on equality. Added +1s buffer to `now_after` to account for mocktime not advancing between calls.
