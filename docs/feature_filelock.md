# feature_filelock.py - ReddCoin PoS Adaptation

## Status: COMPLETE

## Overview
Tests file locking for datadir and wallet files. One-line fix: SQLite error message brand name.

## Changes Made
Changed `bitcoind` to `reddcoind` in expected SQLite lock error message.

## Running the Test
```
python3 test/functional/feature_filelock.py
```

## Iterations
1 — single string fix.
