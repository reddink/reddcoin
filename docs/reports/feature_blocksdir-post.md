# feature_blocksdir.py — Post-Adaptation Analysis

## Overview
Previously adapted with wallet guard and `init_wallet()` after datadir wipe. All 3 test cases pass unchanged.

- **Lines:** 43 (unchanged from adapted version)
- **Assertions:** 4 (unchanged)

## PoS Infrastructure
- `skip_if_no_wallet()` — required for `generatetoaddress`
- `init_wallet(0)` — re-imports deterministic key after datadir wipe and restart
- Only 10 blocks generated (all PoW, below height 89) — no PoS interaction

## Summary Table
| Category | Original | Adapted | Skipped | Notes |
|----------|----------|---------|---------|-------|
| Test cases | 3 | 3 | 0 | All preserved |
| Assertions | 4 | 4 | 0 | All preserved |

## New PoS-Specific Tests
None.
