# feature_filelock.py — Pre-Adaptation Analysis

## Overview
Tests that a second reddcoind instance can't use the same datadir or wallet. Pure file-locking test.

- **Lines:** 50
- **Assertions:** 3 (datadir lock, BDB wallet lock, SQLite wallet lock)

## Summary
- Only issue: SQLite error message says "bitcoind" but ReddCoin outputs "reddcoind"
