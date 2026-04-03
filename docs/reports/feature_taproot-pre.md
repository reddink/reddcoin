# feature_taproot.py — Pre-Adaptation Analysis

## Overview
Tests the Taproot softfork (BIPs 340-342) — Schnorr signatures, tapscript, and key/script path spending. One of the largest Bitcoin Core functional tests at 1505 lines, with ~2740 post-activation and ~10 pre-activation spending test cases generated programmatically.

## Setup
- **Nodes**: 2 (node0 = taproot inactive via `-vbparams=taproot:1:1`, node1 = taproot active)
- **Chain**: `setup_clean_chain = True`
- **Override**: `setup_nodes()` (NOT `setup_network`) — nodes connected via framework default
- **Block generation**: `COINBASE_MATURITY + 1` (101 in Bitcoin) blocks on node1

## Architecture

### Spender Framework (lines 99-598)
A context-based expression evaluation framework that generates spending transactions with configurable:
- Key paths (internal key, tweaked key)
- Script paths (tapscript leaves, control blocks)
- Sighash types (DEFAULT, ALL, NONE, SINGLE, ANYONECANPAY)
- Failure modes (bit-flipped sighashes, wrong keys, invalid signatures)

Each `Spender` has: `script`, `sat_function`, `err_msg`, `is_standard`, `no_fail`, `need_vin_vout_mismatch`, `sigops_weight`, `comment`.

### Constants
- `DUST_LIMIT = 600` (same as Bitcoin)
- `MIN_FEE = 50000` (0.0005 BTC — too low for ReddCoin at 100000 sat/kB min relay)

### Test Cases

#### Post-activation (`spenders_taproot_active()`, ~2740 spenders)
Tests organized by category:
- **sighash/**: All sighash type combinations for key and script paths (~200+ tests)
- **codesep/**: OP_CODESEPARATOR interaction with sighash (~50+ tests)
- **taptweak/**: Key tweak validation (~50+ tests)
- **script/**: Tapscript validation (signatures, CHECKSIGADD, etc.) (~200+ tests)
- **schnorr/**: Schnorr signature edge cases (~100+ tests)
- **keypath/**: Key path spending (~100+ tests)
- **scriptpath/**: Script path spending (~200+ tests)
- **controlblock/**: Control block validation (~100+ tests)
- **annexrules/**: Annex handling (~50+ tests)
- **unkver/**: Unknown leaf versions (~100+ tests)
- **opsuccess/**: OP_SUCCESS opcodes (~100+ tests)
- **siglen/**: Signature length validation (~100+ tests)
- **locktime/**: Locktime interactions (~50+ tests)
- **bigpush/**: Large push data (~50+ tests)
- **compat/**: Legacy/SegWit compatibility (~200+ tests)

#### Pre-activation (`spenders_taproot_inactive()`, 10 spenders)
Tests that taproot outputs are treated as anyone-can-spend when taproot is inactive:
- `inactive/keypath_valid` — valid keypath accepted
- `inactive/keypath_invalidsig` — invalid sig also accepted (anyone-can-spend)
- `inactive/keypath_empty` — empty witness accepted
- `inactive/scriptpath_*` — various script path tests, all accepted

### `block_submit()` (lines 1227-1254)
Core block construction method:
1. Creates sigops-depleting coinbase output (fills block sigops budget)
2. Creates PoW block with `create_block()` + `block.solve()`
3. Appends test transactions
4. Adds witness commitment if needed
5. Submits via `submitblock` RPC
6. Asserts acceptance or rejection with expected error message

### `test_spenders()` (lines 1256-1459)
Main test engine:
1. Creates 16 return-to-wallet addresses
2. **Funding phase**: Creates fund_txs with up to 50 wallet inputs, outputs to spender scripts. Mines each via `block_submit` with `accept=True`.
3. **Spending phase**: For each group of spenders:
   - Creates spending tx with random nVersion, nLockTime
   - Precomputes valid and invalid scriptSig/witness for each input
   - For each input: tests with that input invalid (expects rejection), then all valid (expects acceptance)
   - Standard txs also tested via `sendrawtransaction` mempool submission
   - Each test iteration calls `block_submit`

### `run_test()` (lines 1461-1501)
1. Generate `COINBASE_MATURITY + 1` blocks on node1
2. Run `test_spenders(node1, spenders_taproot_active(), [1,2,2,2,2,3])`
3. Connect nodes, transfer coins from node1 to node0
4. Run `test_spenders(node0, spenders_taproot_inactive(), [1])`
5. Run `test_spenders(node0, spenders_taproot_inactive(), [2,3])`

## Bitcoin-Specific Assumptions Requiring PoS Adaptation

| Assumption | Impact |
|-----------|--------|
| `block.solve()` for PoW | Must use GBT + coinstake signing for PoS blocks |
| `COINBASE_MATURITY + 1 = 101` blocks for activation | Need 432+ blocks for BIP9 SegWit+Taproot activation |
| `COINBASE_MATURITY = 100` | ReddCoin uses 60 |
| Fund_tx uses 50 wallet inputs | Would exhaust PoS stakeable UTXOs (~89 available) |
| Fund_tx fee = 10000 sat | Too low for ReddCoin (need ~200 sat/byte) |
| `MIN_FEE = 50000` | Too low for 100000 sat/kB relay fee with large taproot txs |
| `is_standard_tx` checks `nVersion <= 2` | ReddCoin TX_MAX_STANDARD_VERSION = 3 |
| `setup_nodes()` override | Framework still auto-connects nodes in `setup_network()` |
| Pre-activation uses `-vbparams=taproot:1:1` | Must use `-2:0` (NEVER_ACTIVE); `1:1` still activates because blocks signal and meet threshold |
| `block.nVersion = 4` | ReddCoin uses nVersion=5 for PoS blocks |
| Coinbase sigops depletion | PoS coinbase is empty; can't add sigops to it |
| Non-standard tx mempool rejection | ReddCoin has different standardness rules (annex, etc.) |

## Summary
- Total spender test cases: ~2750 (2740 active + 10 inactive)
- Total assertions: 26 explicit `assert_` calls + thousands of implicit assertions in `block_submit`
- Critical adaptations needed: PoS block construction, activation height, fee scaling, UTXO preservation, standardness rules, pre-activation handling
