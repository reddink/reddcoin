# mempool_persist.py - ReddCoin PoS Adaptation

## Overview
Tests mempool persistence across node restarts. Sends 5 transactions, verifies they persist in `mempool.dat` after shutdown/restart, tests `-persistmempool=0` disabling persistence, tests `savemempool` RPC, tests loading another node's `mempool.dat`, and tests that unbroadcast transactions are rebroadcast via P2P after restart. Three-node test, uses cache (`setup_clean_chain = False`). No CLI switches.

## Changes Made

### 1. Mocktime-Aware Time Bounds (lines 62, 67)
Replaced `int(time.time())` with node mocktime for tx creation time bounds checks. The cache sets nodes to mocktime (~2022), but `time.time()` returns real wall-clock time (2026). The mempool entry's `time` field uses the node's `GetTime()` (mocktime), so bounds must use mocktime too.

### 2. Mocktime Preservation Across Restarts (lines 100-105, 127, 133, 148)
Added `-mocktime=<value>` to all `start_node()` calls during the main test. Without this, `LoadMempool` uses real time (2026) and marks all transactions as expired (they were created at mocktime ~2022, exceeding the mempool expiry timeout). The mocktime is saved before the first `stop_nodes()` and passed to every subsequent restart.

### 3. Unbroadcast Rebroadcast Fix (lines 178-185)
In `test_persist_unbroadcast`, the final restart uses `-mocktime` for `LoadMempool` but then advances mocktime via `setmocktime()` RPC before calling `mockscheduler`. This is needed because:
- `-mocktime` freezes `GetTime()` to a fixed value
- `SendMessages` uses `GetTime()` for inv send timing (`nNextInvSend`)
- With frozen time, `GetTime() < nNextInvSend` forever, so invs are never sent
- Advancing mocktime via `setmocktime()` unfreezes time and allows SendMessages to trigger

## Running the Test
```bash
python3 test/functional/mempool_persist.py
python3 test/functional/mempool_persist.py --legacy-wallet
python3 test/functional/mempool_persist.py --descriptors
```

## Iterations
4 iterations:
1. Replaced `time.time()` with node mocktime for time bounds — `6 expired` on mempool reload
2. Added `-mocktime=N` to all `start_node()` calls — unbroadcast rebroadcast timeout
3. Tried advancing mocktime to real time before stop — tx still expired (creation timestamp baked in)
4. Used `-mocktime` for LoadMempool + `setmocktime()` advancement for SendMessages — passes both wallet types
