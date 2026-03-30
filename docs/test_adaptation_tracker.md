# ReddCoin Test Adaptation Tracker

Tracks progress adapting Bitcoin Core functional tests for ReddCoin PoS.

**Total failed: 119** | **Fixed: 0** | **Remaining: 119**

---

## RPC Tests (30 failures)

### Pattern A: "No wallet is loaded" (8 tests)
- [ ] `rpc_blockchain.py` — needs `skip_if_no_wallet()`
- [ ] `rpc_dumptxoutset.py` — needs `skip_if_no_wallet()`
- [ ] `rpc_getblockfilter.py` — needs `skip_if_no_wallet()`
- [ ] `rpc_invalidateblock.py` — needs `skip_if_no_wallet()`
- [ ] `rpc_net.py` — needs `skip_if_no_wallet()`
- [ ] `rpc_packages.py` — needs `skip_if_no_wallet()`
- [ ] `rpc_preciousblock.py` — needs `skip_if_no_wallet()`
- [ ] `rpc_txoutproof.py` — needs `skip_if_no_wallet()`

### Pattern B: Invalid tprv/tpub key format (4 tests)
- [ ] `rpc_getdescriptorinfo.py` — Bitcoin tpub rejected
- [ ] `rpc_deriveaddresses.py` (x2) — Bitcoin tprv rejected

### Pattern C: Address format mismatch (3 tests)
- [ ] `rpc_signmessage.py` — Invalid address
- [ ] `rpc_scantxoutset.py` — Bitcoin testnet address rejected
- [ ] `rpc_invalid_address_message.py` — Bech32 prefix mismatch

### Pattern D: "Bitcoin" vs "Reddcoin" error string (2 tests)
- [ ] `rpc_rawtransaction.py` (x2) — "Invalid Bitcoin address" → "Invalid Reddcoin address"

### Pattern E: Block sync timeout (4 tests)
- [ ] `rpc_createmultisig.py` (x2) — sync timeout
- [ ] `rpc_fundrawtransaction.py` (x2) — sync timeout

### Pattern F: Default wallet missing (2 tests)
- [ ] `rpc_signrawtransaction.py` (x2) — `get_wallet_rpc(default_wallet_name)` fails

### Pattern G: "pow-ended" block validation (2 tests)
- [ ] `rpc_addresses_deprecation.py` — `generateblock()` past PoW era
- [ ] `rpc_generateblock.py` — `generateblock()` past PoW era

### Pattern H: Block height off-by-one (2 tests)
- [ ] `rpc_getchaintips.py` — expects 200, cache has 199
- [ ] `rpc_misc.py` — getindexinfo expects empty but txindex present, height 199 vs 200

### Pattern I: PSBT insufficient funds (2 tests)
- [ ] `rpc_psbt.py` (x2) — `walletcreatefundedpsbt` doesn't raise expected error

### Pattern J: RPC parameter mismatch (1 test)
- [ ] `rpc_help.py` — staking RPC parameter conversion table mismatch

### Pattern K: Block decode failed (1 test)
- [ ] `rpc_getblockstats.py` — PoS block serialization mismatch

---

## Wallet Tests (56 failures)
- [ ] `wallet_abandonconflict.py` (x2)
- [ ] `wallet_address_types.py` (x2)
- [ ] `wallet_avoidreuse.py` (x2)
- [ ] `wallet_backup.py` (x2)
- [ ] `wallet_balance.py` (x2)
- [ ] `wallet_bumpfee.py` (x2)
- [ ] `wallet_coinbase_category.py` (x2)
- [ ] `wallet_create_tx.py` (x2)
- [ ] `wallet_createwallet.py` (x2)
- [ ] `wallet_descriptor.py`
- [ ] `wallet_disable.py` (x2)
- [ ] `wallet_dump.py`
- [ ] `wallet_encryption.py` (x2)
- [ ] `wallet_groups.py` (x2)
- [ ] `wallet_implicitsegwit.py`
- [ ] `wallet_importdescriptors.py`
- [ ] `wallet_importmulti.py`
- [ ] `wallet_importprunedfunds.py` (x2)
- [ ] `wallet_import_rescan.py`
- [ ] `wallet_keypool.py` (x2)
- [ ] `wallet_labels.py` (x2)
- [ ] `wallet_listdescriptors.py`
- [ ] `wallet_listreceivedby.py` (x2)
- [ ] `wallet_listsinceblock.py` (x2)
- [ ] `wallet_listtransactions.py` (x2)
- [ ] `wallet_multiwallet.py` (x3)
- [ ] `wallet_orphanedreward.py`
- [ ] `wallet_reorgsrestore.py`
- [ ] `wallet_resendwallettransactions.py` (x2)
- [ ] `wallet_send.py` (x2)
- [ ] `wallet_signer.py`
- [ ] `wallet_taproot.py`
- [ ] `wallet_txn_clone.py` (x3)
- [ ] `wallet_txn_doublespend.py` (x3)
- [ ] `wallet_watchonly.py` (x2)

---

## Mempool Tests (8 failures)
- [ ] `mempool_limit.py`
- [ ] `mempool_package_onemore.py`
- [ ] `mempool_packages.py`
- [ ] `mempool_persist.py`
- [ ] `mempool_reorg.py`
- [ ] `mempool_spend_coinbase.py`
- [ ] `mempool_unbroadcast.py`
- [ ] `mempool_updatefromblock.py`

---

## Feature Tests (18 failures)
- [ ] `feature_assumevalid.py`
- [ ] `feature_bip68_sequence_pos.py`
- [ ] `feature_block.py`
- [ ] `feature_blockfilterindex_prune.py`
- [ ] `feature_cltv.py`
- [ ] `feature_coinstatsindex.py`
- [ ] `feature_dersig.py`
- [ ] `feature_fee_estimation.py`
- [ ] `feature_filelock.py`
- [ ] `feature_maxuploadtarget.py`
- [ ] `feature_notifications.py`
- [ ] `feature_nulldummy.py` (x2)
- [ ] `feature_pos_sync.py`
- [ ] `feature_rbf.py`
- [ ] `feature_segwit.py`
- [ ] `feature_signet.py`
- [ ] `feature_taproot.py`

---

## Mining Tests (3 failures)
- [ ] `mining_basic.py`
- [ ] `mining_getblocktemplate_longpoll.py`
- [ ] `mining_prioritisetransaction.py`

---

## Interface Tests (2 failures)
- [ ] `interface_bitcoin_cli.py`
- [ ] `interface_rest.py`

---

## Tool Tests (2 failures)
- [ ] `tool_wallet.py` (x2)
