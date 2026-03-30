# feature_asmap.py — Pre-Adaptation Analysis

## Overview
Tests the `-asmap` config argument for ASN-based IP bucketing. Validates 6 startup scenarios with different asmap file configurations. Pure node startup/config test with no consensus, block, or wallet interactions.

- **Lines:** 106
- **Assertions:** 6 (via `assert_debug_log` and `assert_start_raises_init_error`)
- **Log entries:** 7

## Setup
- `setup_clean_chain = False` (default, uses cache)
- `num_nodes = 1`
- No extra_args
- No wallet requirement

## Test Cases

### Test 1: No -asmap arg
- **Tests:** Default IP bucketing uses /16 prefix
- **Expected:** Debug log contains "Using /16 prefix for IP bucketing"

### Test 2: -asmap with absolute path
- **Tests:** Custom asmap file loaded from absolute path
- **Expected:** Debug log confirms file opened with correct version hash

### Test 3: -asmap with relative path
- **Tests:** Custom asmap file loaded from relative path
- **Expected:** Debug log confirms file opened with correct version hash

### Test 4: Default asmap (-asmap / -asmap=)
- **Tests:** Default asmap filename used when no path specified
- **Expected:** Debug log confirms default file opened (tested with both `-asmap` and `-asmap=`)

### Test 5: Missing default asmap
- **Tests:** Node fails to start when default asmap file is missing
- **Expected:** Init error "Could not find asmap file"

### Test 6: Empty asmap file
- **Tests:** Node fails to start with empty/unparsable asmap file
- **Expected:** Init error "Could not parse asmap file"

## Summary
- Total test cases: 6
- Total assertions: 6
- Bitcoin-specific assumptions requiring PoS adaptation: **None**
