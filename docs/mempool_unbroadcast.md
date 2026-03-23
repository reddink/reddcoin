# mempool_unbroadcast.py - ReddCoin PoS Adaptation

## Overview
Tests that the mempool ensures transaction delivery by periodically rebroadcasting to peers until a GETDATA is received. Verifies unbroadcast persistence across node restarts, relay after reconnection via `mockscheduler`, and removal from the unbroadcast set when transactions are mined. Two-node test, uses cache (`setup_clean_chain = False`). No CLI switches.

## Changes Made

### 1. Mocktime Preservation Across Restart (lines 68-69)
Saved node mocktime before `restart_node` and passed `-mocktime=N` to preserve it. The cache sets nodes to mocktime (~2022), but without preserving it across restart, `LoadMempool` uses real time (2026) and marks transactions as expired (created at mocktime ~2022, exceeding mempool expiry timeout).

### 2. Mocktime Advancement for SendMessages (lines 74-76)
After restart and reconnect, advanced mocktime via `setmocktime(mock_time + offset)` before calling `mockscheduler`. With frozen `-mocktime`, `GetTime()` returns a fixed value, so `SendMessages` never triggers inv sending because `GetTime() < nNextInvSend` forever. Advancing mocktime unfreezes `GetTime()` and allows the rebroadcast to proceed.

## Running the Test
```bash
python3 test/functional/mempool_unbroadcast.py
python3 test/functional/mempool_unbroadcast.py --legacy-wallet
python3 test/functional/mempool_unbroadcast.py --descriptors
```

## Iterations
1 iteration:
1. Added mocktime preservation across restart + mocktime advancement for SendMessages — passes both wallet types
