# feature_segwit.py — Conversion Report

## Executive Summary
Successful conversion of the most complex test in the suite. All SegWit functionality validated under PoS. 16 iterations to resolve PoS interactions.

## Conversion Statistics
| Metric | Original | Adapted |
|--------|----------|---------|
| Lines | 651 | ~680 |
| Test sections | 8+ | 8+ |
| Assertions | ~100 | ~100 |
| Wallet support | Both | Legacy only (importaddress is legacy-specific) |

## Key Adaptations
1. **Staking-witness conflict**: PoS staking code picks witness UTXOs, causing pre-activation block failures. Fixed by restructuring block generation order.
2. **Block height timing**: Extra blocks from PoS funding shifted activation boundary. Compensated with adjusted generate counts.
3. **Address prefixes**: ReddCoin regtest PUBKEY_ADDRESS=122 ('r') vs Bitcoin's 111 ('m'). All hardcoded addresses derived from actual pubkeys.
4. **GBT coinstake**: PoS blocks have coinstake as first template transaction. Assertions updated to search tx list.

## New Patterns Discovered
- PoS staking code will pick witness UTXOs for coinstake before SegWit activation, causing "unexpected witness data" — must minimize witness UTXOs pre-activation
- ReddCoin regtest uses unique address prefix (122/'r') despite similar WIF key prefix (239) to Bitcoin
- `generate(N)` block counts must be carefully calibrated around BIP9 period boundaries

## Conclusion
Complete and rigorous adaptation. The test validates the full SegWit lifecycle under PoS.
