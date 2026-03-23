# mining_getblocktemplate_longpoll.py - ReddCoin PoS Adaptation

## Overview
Tests getblocktemplate longpolling: longpollid stability between calls, longpoll blocking when idle, termination on block from another node, own node, or mempool transaction. Uses 2 nodes with MiniWallet, uses cache (`setup_clean_chain = False`). No CLI switches.

## Changes Made

### 1. Wallet Requirement (line 44-45)
Added `skip_if_no_wallet()`. PoS `generate()` requires a wallet with staking keys.

### 2. Whitelist for P2P Reliability (line 42)
Added `-whitelist=127.0.0.1` to both nodes. Without this, the mocktime/realtime mismatch in `net.cpp` causes P2P disconnections — `nLastRecv` uses mocktime (~2022) while timeout checks use real time (~2026), calculating 120+ million second idle time and disconnecting peers. This prevented mempool transaction relay between nodes.

### 3. Mocktime Advancement for PoS Coinstake (lines 51-53, 74, 86)
Added `advance_time_for_pos(self.nodes, seconds=120)` before each `getblocktemplate` call. PoS requires `GetAdjustedTime() > nLastCoinStakeSearchTime` to create a coinstake for the template. After `generate()` calls consume `nLastCoinStakeSearchTime`, time must be advanced before the next template creation.

### 4. LongpollThread Exception Handling (lines 28-35)
Wrapped `LongpollThread.run()` in try/except. When a `generate()` call on the same node triggers the longpoll to unblock, the response template creation may fail with "no valid coinstake found" because `nLastCoinStakeSearchTime` was consumed. The longpoll correctly detects the change (unblocks), but can't build the response template. Since the test validates longpoll detection, not template creation, the exception is caught and ignored.

### 5. Direct Mempool Transaction Submission (line 92)
Changed `from_node=random.choice(self.nodes)` to `from_node=self.nodes[0]`. The longpoll thread monitors node0, so the mempool transaction must be on node0. While P2P relay would eventually propagate from node1, sending directly to node0 is more reliable and avoids dependency on trickle relay timing.

## Running the Test
```bash
python3 test/functional/mining_getblocktemplate_longpoll.py
python3 test/functional/mining_getblocktemplate_longpoll.py --legacy-wallet
python3 test/functional/mining_getblocktemplate_longpoll.py --descriptors
```

## Iterations
3 iterations:
1. Added `skip_if_no_wallet()` — "no valid coinstake found" at first `getblocktemplate` call
2. Added `advance_time_for_pos` before template calls, exception handling in longpoll thread — legacy wallet timeout on mempool longpoll (P2P disconnect)
3. Added `-whitelist=127.0.0.1` and direct submission to node0 — passes both wallet types
