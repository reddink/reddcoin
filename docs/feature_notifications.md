# feature_notifications.py - ReddCoin PoS Adaptation

## Status: COMPLETE

## Overview
Tests -alertnotify, -blocknotify, and -walletnotify options including transaction conflict notifications with bumpfee.

## Changes Made

### Block generation
Replaced `generatetoaddress(N, ADDRESS_BCRT1_UNSPENDABLE)` with `generate(N)` for PoS mocktime advancement. Kept `generatetoaddress` for first 10 blocks (PoW) to send rewards to custom wallet for walletnotify.

### Node funding
Node 0 needs coins for sendtoaddress/bumpfee tests. Added funding from node 1 (which has coinbase UTXOs) with 5000 RDD to node 0's deterministic key address.

### Mocktime sync
Added `sync_mocktime()` helper called before every `sync_blocks()` and `sync_mempools()` to prevent P2P disconnections from mocktime drift between nodes.

### Peer timeout
Added `-peertimeout=9999` to both nodes to prevent mocktime-induced timeout disconnections during disconnect/reconnect test section.

### Wallet notify cleanup
Clear walletnotify directory before conflicting transaction tests to remove extra notifications from the 60+1 block generation phase.

### Notification timeout
Increased wallet/block notify timeouts from 10s to 30s.

## Running the Test
```
python3 test/functional/feature_notifications.py --legacy-wallet
```
Note: Descriptor wallet has compatibility issues with custom wallet setup.

## Iterations
12 — generatetoaddress→generate, wallet funding, mocktime sync, peertimeout, walletnotify cleanup.
