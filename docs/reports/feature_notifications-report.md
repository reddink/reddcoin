# feature_notifications.py — Conversion Report

## Executive Summary
Complete adaptation for legacy wallets. All notification callbacks verified.

## New Patterns Discovered
- `sync_mocktime()` helper pattern: max mocktime across all nodes, applied before every sync operation
- `-peertimeout=9999` needed for tests with disconnect/reconnect during mocktime-advancing sections
- Walletnotify directory must be cleared between test sections when extra blocks are generated
- Node funding: when node A generates blocks, node B needs explicit funding before it can generate PoS blocks

## Conclusion
All notification tests pass with legacy wallet. Descriptor wallet has pre-existing compatibility issues.
