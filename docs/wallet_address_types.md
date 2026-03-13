# wallet_address_types.py - ReddCoin PoS Adaptation

## Overview
Tests that all 5 node address type configurations (legacy, p2sh-segwit, p2sh-segwit+bech32 change, bech32, p2sh-segwit change) can send and receive using all combinations of address types, including multisig. Also verifies correct change output type selection.

## Changes Made

### SegWit Activation via BIP9
ReddCoin regtest requires 432 blocks for BIP9 SegWit activation (3 full periods of 144 blocks: DEFINED→STARTED→LOCKED_IN→ACTIVE). The cache starts at height 199, so 233 additional blocks are generated to reach height 432 where SegWit becomes ACTIVE. Without active SegWit, witness transactions are rejected by `TestPackageTransactions` in block assembly (`fIncludeWitness=0`).

### Balance Divisor Adjustment
Bitcoin uses `COINBASE_MATURITY + 1 = 101` as the divisor for send amounts. ReddCoin's `COINBASE_MATURITY = 60` would make this 61, but the test sends `100 * to_send` total, requiring a divisor > 100. Kept at 101 to preserve the original math.

### Direct RPC Broadcast
Transactions are broadcast to all nodes via `sendrawtransaction` RPC instead of relying on P2P relay. This avoids trickle timer issues where frozen mocktime prevents `nNextInvSend` from expiring on outbound connections.

### Node4 Balance Check
Changed from absolute `assert_equal(getbalance(), 1)` to relative check against pre-send balance, since node4 has cache coins.

### Whitelist
Added `-whitelist=127.0.0.1` to all nodes to bypass trickle delay and prevent mocktime-related disconnections.

## Running the Test
```bash
python3 test/functional/wallet_address_types.py
python3 test/functional/wallet_address_types.py --legacy-wallet
python3 test/functional/wallet_address_types.py --descriptors
```

## Iterations
- Iteration 1: Mempool sync timeout — fixed with direct RPC broadcast
- Iteration 2: UTXO not found (tx not mined) — diagnosed as SegWit not active
- Iteration 3: Generated 89 blocks (height 288) — only reached LOCKED_IN, not ACTIVE
- Iteration 4: Tried `-vbparams=segwit:-1:999999999999` — rejected to avoid cache invalidation
- Iteration 5: Generated 233 blocks (height 432) for full BIP9 activation — PASS
- Iteration 6: Node4 balance assertion — fixed with relative balance check — PASS
