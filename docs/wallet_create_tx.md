# wallet_create_tx.py - ReddCoin PoS Adaptation

## Overview
Tests anti-fee-sniping locktime behavior and maxtxfee enforcement when creating transactions with high fee rates and many outputs.

## Changes Made

### Fee Rate Scaling
ReddCoin's `DEFAULT_TRANSACTION_MAXFEE = COIN` (1 RDD), which is 10x Bitcoin's 0.1 BTC. The test creates a ~12.5 kB transaction (400 bech32 outputs) and needs the total fee to exceed `maxtxfee`.

- Bitcoin: fee rate 0.01 BTC/kB × 12.55 kB = 0.1255 BTC > 0.1 BTC maxtxfee
- ReddCoin: fee rate 0.01 RDD/kB × 12.55 kB = 0.1255 RDD < 1 RDD maxtxfee (FAILS)

Scaled fee rate from `0.01` to `0.1` RDD/kB:
- 0.1 RDD/kB × 12.55 kB = 1.255 RDD > 1 RDD maxtxfee (PASSES)

The value `0.1` is chosen carefully: it equals `HIGH_TX_FEE_PER_KB` (`COIN/10`) exactly, which avoids triggering the "set very high!" stderr warning (the check is strictly greater than). A higher value like `10` would trigger warnings that cause test framework assertion failures on node restart.

### Lines Changed
- Line 51: `-minrelaytxfee=0.01` / `-mintxfee=0.01` / `-paytxfee=0.01` → `0.1` each
- Line 67: `settxfee(0.01)` → `settxfee(0.1)`

### No Other Changes Needed
- `setup_clean_chain = True` is legitimate (test needs 200 blocks with ancient timestamps for anti-fee-sniping)
- Anti-fee-sniping test (lines 33-44) works as-is
- No mocktime sync needed after restarts (test only creates transactions, no block generation)

## Running the Test
```bash
python3 test/functional/wallet_create_tx.py
python3 test/functional/wallet_create_tx.py --legacy-wallet
python3 test/functional/wallet_create_tx.py --descriptors
```

## Iterations
2 iterations needed:
1. Initial attempt with fee rate `10` — triggered "set very high!" stderr warning causing framework assertion failure on node restart
2. Reduced to `0.1` (exactly `HIGH_TX_FEE_PER_KB`) — avoids warning while still exceeding maxtxfee
