# Revocation & Connector Quarantine Protocol

## 1. The Synchronous Cutoff Model

Model weights cannot be "unlearned" without retraining, so this framework makes no such claim. Revocation instead cuts off everything the runtime controls, synchronously: evaluation, retrieval, and discovery.

When an asset's rights are withdrawn via `AssetStore.withdraw(asset_id)`:

1. **Registry flip:** the asset is marked withdrawn (monotonic — withdrawal cannot be undone through the store) and the revocation timestamp is recorded.
2. **Synchronous fan-out:** registered revocation listeners fire before `withdraw()` returns. The connector registry flips every connector to `Quarantined` and records the revoked asset, refusing subsequent reads until explicit acknowledgment after revalidation.
3. **Gateway cutoff:** the very next policy evaluation for the asset returns `Blocked` ("asset rights withdrawn") — no polling interval, no redeploy.
4. **Discovery suppression:** withdrawn assets are excluded from catalog results by default, so discovery can never hand out revoked handles.

Consent tokens previously minted for the asset become inert: evaluation fails at the withdrawal check before token verification, and the single-use nonce store additionally rejects any replay.

## 2. Benchmark Verification

Under the k6 stress suite (`benchmarks/k6_gateway_stress.js`), each of 8 revocation iterations asserts immediate block and `revoke_to_block_ms < 50` (the gateway service measures its own revoke-to-probe latency server-side). Results: 8/8 blocked immediately, all under 50ms — see `evidence/benchmarks/k6_results.json`.

The in-process bound is covered independently by `tests/test_runtime.py::test_withdrawal_propagation_bound` (revoke-to-block under 50ms) and `::test_concurrent_withdrawal_blocks_all_workers` (32 parallel workers, all `Blocked`). The latest evidence run recorded revocation-to-block of `0.03ms` (`evidence/claims.csv`).
