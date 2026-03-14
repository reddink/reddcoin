# wallet_balance.py - ReddCoin PoS Adaptation

## Overview
Tests the wallet balance RPC methods (`getbalance`, `getbalances`, `getunconfirmedbalance`, `getwalletinfo`) including behavior with unconfirmed inputs, unsafe inputs, conflicted transactions, descendant chain limits, transaction replacement, and reorg recovery.

## Changes Made

### 3-Node Architecture
Added a third node (node 2) as a dedicated miner/bank with cache staking keys. Nodes 0 and 1 get fresh isolated wallets via `import_deterministic_coinbase_privkeys()` override, preventing cache coinbase outputs from polluting their balances.

### PoS Block Generation
- `setup_clean_chain = False` — uses cache at height 199 (PoS territory)
- All `generatetoaddress(n, ADDRESS_WATCHONLY)` replaced with `miner.generate(n)`
- Added `advance_time_for_pos(self.nodes, seconds=60)` before each `miner.generate()` call

### Funding via sendtoaddress
Since PoS coinbase outputs are empty (rewards go through coinstake), nodes are funded explicitly via `miner.sendtoaddress()`. Watchonly balance becomes `trusted` (not `immature` as in Bitcoin's coinbase model).

### Amount Scaling
Bitcoin's 50 BTC coinbase reward replaced with controlled `FUND = 1000` balance:

| Value | Bitcoin | ReddCoin | Formula |
|-------|---------|----------|---------|
| Starting balance | 50 | 1000 (FUND) | Funded from miner |
| Send 0→1 | 40 | 990 (SEND_0_TO_1) | FUND - 10 |
| Send 1→0 | 60 | 1020 (SEND_1_TO_0) | FUND + 20 |
| Node 0 change | 9.99 | 9.99 | FUND - SEND_0_TO_1 - 0.01 |
| Node 1 change | 30-fee | 970-fee | FUND + SEND_0_TO_1 - SEND_1_TO_0 - fee |
| Confirmed node 0 | 69.99 | 1029.99 | 9.99 + SEND_1_TO_0 |
| Confirmed node 1 | 29.98 | 969.98 | NODE1_CHANGE - 0.02 |

Key semantic: `SEND_1_TO_0 (1020) > FUND (1000)` forces node 1 to use an unsafe unconfirmed input.

### Explicit Transaction Relay
With 3 nodes, P2P trickle relay is unreliable for test timing. All transactions are sent explicitly to nodes that need them via `sendrawtransaction()`, bypassing P2P propagation:
- First/second sends: relayed to all 3 nodes
- Fee-bumped send: relayed to all 3 nodes
- Node 1 balance send: relayed to miner
- Descendant chain parent txs: sorted by ancestor count and relayed to nodes 1 and miner
- Dynamic wallet load test: `getrawtransaction` + `sendrawtransaction` to target node

### Descendant Chain with Dynamic Amounts
The `large_send = node0_bal - 1` pattern replaces hardcoded `99`, adapting to the actual balance. The `struct.pack` replacement uses `large_send` dynamically.

### Reorg Section — Miner Mempool Management
After `invalidateblock`, the miner's mempool retains `tx_replace` from the disconnected block. To match the original test semantics (replacement block must NOT include `tx_replace`):
1. Invalidate on miner, then restart with `-persistmempool=0` to clear mempool
2. Relay parent txs (but not `tx_replace`) from node 0 to miner
3. Miner generates replacement block with only parent txs
4. After node 1 restart, relay `tx_orig` to both node 1 and miner

### Removed Unused Import
`COINBASE_MATURITY` import removed (no longer used with PoS funding model).

## Running the Test
```bash
python3 test/functional/wallet_balance.py
python3 test/functional/wallet_balance.py --legacy-wallet
python3 test/functional/wallet_balance.py --descriptors
```

## Iterations
5 fix iterations were needed:
1. Initial implementation from plan — mempool sync timeout (3 nodes, trickle relay)
2. Added explicit `sendrawtransaction` to miner for first/second/fee-bump sends — still timing out at wallet load test
3. Used targeted `sync_mempools([nodes[0], nodes[1]])` — still timing out
4. Replaced P2P-dependent sync with explicit `getrawtransaction`/`sendrawtransaction` relay — reorg balance assertion failed (miner re-confirmed tx_replace)
5. Added miner restart with `-persistmempool=0` after invalidateblock + parent tx relay — all tests pass
