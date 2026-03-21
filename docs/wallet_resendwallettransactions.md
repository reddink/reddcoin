# wallet_resendwallettransactions.py - ReddCoin PoS Adaptation

## Overview
Tests that the wallet periodically rebroadcasts unconfirmed transactions via P2P. A 1-node test that sends a transaction, creates a block that doesn't include it, then verifies the wallet rebroadcasts the tx to new peers after 12-36 hours (controlled via mocktime jumps).

## Changes Made

### 1. Replace Manual PoW Block with generate() (line 55)
The original test manually constructs a PoW block via `create_block()`/`create_coinbase()`/`block.solve()` to create a block that excludes the mempool transaction. At height 200+ (PoS territory), manually constructed PoW blocks are rejected.

**Fix**: Use `node.generate(1)` with `-blockmaxweight=4000` extra_arg to force empty blocks (only coinbase+coinstake, no mempool transactions). This achieves the same effect — a block is created without the test transaction.

### 2. Whitelist for P2P Broadcast (line 20)
Added `-whitelist=127.0.0.1` to bypass trickle relay delay. Without this, the initial `wait_for_broadcast()` times out because the inbound 5-second trickle relay interval delays `inv` messages.

### 3. Peer Timeout for Mocktime Jumps (line 20)
Added `-peertimeout=9999999` to prevent P2P disconnections during 36-hour mocktime jumps. The `InactivityCheck` in `net.cpp` uses `GetTime()` (mocktime) for both `m_last_send` timestamps and timeout checks. A 36-hour mocktime jump exceeds the default 20-minute `TIMEOUT_INTERVAL`, causing all peers to disconnect.

The code comment at `net.cpp:1318-1320` explicitly recommends this approach:
> "Tests that need to avoid timeouts can use -peertimeout=999999999."

### 4. Mocktime Synchronization (lines 31-33, 54, 65, 73, 78)
The cache uses ~2022 timestamps, but this test uses `time.time()` (~2026) for mocktime jumps. All `setmocktime()` calls are paired with `node.mocktime = value` to update the framework's internal tracker. Without this:
- The framework's `generate()` method reads `self.mocktime` (stale 2022 value) and overrides the RPC-level mocktime
- The block ends up only 60s after the tx instead of 6+ minutes, causing `ResendWalletTransactions` to skip the tx (it requires `nTimeReceived < m_best_block_time - 5min`)
- `nNextResend` is initialized at 2022 instead of 2026, breaking the 12h/36h timing checks

### 5. Removed Unused Imports
Removed `create_block` and `create_coinbase` imports from `test_framework.blocktools` since the manual PoW block construction was replaced.

## Running the Test
```bash
python3 test/functional/wallet_resendwallettransactions.py
python3 test/functional/wallet_resendwallettransactions.py --legacy-wallet
python3 test/functional/wallet_resendwallettransactions.py --descriptors
```

## Iterations
4 iterations:
1. Fee fix + replace manual PoW block with `generate()` + `-blockmaxweight=4000` + `-whitelist` — P2P peers disconnected after 36h mocktime jump
2. Added mocktime sync before P2P connections — peers still disconnected (wrong diagnosis; timeout is mocktime-based, not realtime-based)
3. Added `-peertimeout=9999999` — peers stay connected but `ResendWalletTransactions` doesn't fire (nTimeReceived too close to m_best_block_time)
4. Updated `node.mocktime` for all `setmocktime` calls — passes both wallet types
